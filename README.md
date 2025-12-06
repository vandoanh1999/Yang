import React, { useState, useRef, useEffect } from "react";
import { LineChart, Line, XAxis, YAxis, Tooltip, CartesianGrid, ResponsiveContainer } from "recharts";
import { motion } from "framer-motion";

// Default-export React component previewable in canvas
export default function VsnYangMillsCanvas() {
  const [L, setL] = useState(8);
  const [betaSequence, setBetaSequence] = useState("0.1,1.0,2.3");
  const [sweepsPerBeta, setSweepsPerBeta] = useState(20);
  const [running, setRunning] = useState(false);
  const [progress, setProgress] = useState(0);
  const [plaquettes, setPlaquettes] = useState([]);
  const [log, setLog] = useState([]);
  const canvasRef = useRef(null);

  // Small, deterministic pseudo-SU2 Monte Carlo implemented in JS for demo
  // Note: intentionally simplified for interactive frontend demonstration.
  function pseudoInitLattice(size) {
    // Represent each link by a single real number in [-1,1] that proxies Re(Tr(U))
    // Shape: [L^4 sites * 4 links]
    const nLinks = Math.pow(size, 4) * 4;
    const arr = new Float32Array(nLinks).fill(1.0); // cold start
    return arr;
  }

  function pseudoStapleEstimate(lattice, idx) {
    // simple local average to mimic staple influence
    const n = lattice.length;
    const neighbors = 8;
    let s = 0.0;
    for (let k = 1; k <= neighbors; k++) {
      const j = (idx + k) % n;
      s += lattice[j];
    }
    return s / neighbors;
  }

  function runPseudoSweep(lattice, beta, updates = 2000) {
    // Perform sparse random updates
    const n = lattice.length;
    let accept = 0;
    for (let u = 0; u < updates; u++) {
      const idx = Math.floor(Math.random() * n);
      const staple = pseudoStapleEstimate(lattice, idx);
      // propose small rotation
      const step = (Math.random() - 0.5) * 0.2; // small step
      const old = lattice[idx];
      const prop = Math.tanh(old + step); // keep in (-1,1)
      // action proxy: -beta * prop * staple
      const oldAction = -beta * old * staple;
      const newAction = -beta * prop * staple;
      const dS = newAction - oldAction;
      if (dS < 0 || Math.random() < Math.exp(-dS)) {
        lattice[idx] = prop;
        accept += 1;
      }
    }
    const acceptRate = accept / updates;
    // plaquette proxy is average link value
    const avgPlaquette = lattice.reduce((a, b) => a + b, 0) / n;
    return { lattice, acceptRate, avgPlaquette };
  }

  async function handleRun() {
    setRunning(true);
    setPlaquettes([]);
    setLog([]);
    setProgress(0);

    const betas = betaSequence.split(",").map(s => parseFloat(s.trim())).filter(x => !Number.isNaN(x));
    const totalSweeps = betas.length * sweepsPerBeta;
    let completed = 0;

    // initialize pseudo lattice
    let lattice = pseudoInitLattice(L);

    for (let ib = 0; ib < betas.length; ib++) {
      const beta = betas[ib];
      pushLog(`Set Beta = ${beta}`);

      for (let step = 0; step < sweepsPerBeta; step++) {
        // run sweep (non-blocking chunked)
        const { lattice: newL, acceptRate, avgPlaquette } = runPseudoSweep(lattice, beta, Math.max(200, Math.floor(lattice.length * 0.02)));
        lattice = newL;

        // record
        setPlaquettes(prev => [...prev, { step: completed, plaquette: parseFloat(avgPlaquette.toFixed(6)), beta }]);
        pushLog(`Beta ${beta} Step ${step}: Plaquette=${avgPlaquette.toFixed(6)} (Acc=${(acceptRate*100).toFixed(1)}%)`);

        completed += 1;
        setProgress(Math.round((completed / totalSweeps) * 100));

        // yield to render
        await new Promise(r => setTimeout(r, 10));
      }
    }

    setRunning(false);
    pushLog("Simulation finished. Generated demo data only (client-side proxy). Use backend for full SU(2) accuracy.");
    // draw summary to downloadable canvas image
    drawSummaryImage();
  }

  function pushLog(msg) {
    setLog(prev => {
      const p = [...prev, msg];
      if (p.length > 200) p.shift();
      return p;
    });
  }

  function drawSummaryImage() {
    const c = canvasRef.current;
    if (!c) return;
    const ctx = c.getContext("2d");
    ctx.fillStyle = "#0f172a"; // slate-900
    ctx.fillRect(0, 0, c.width, c.height);

    // title
    ctx.fillStyle = "#fff";
    ctx.font = "20px monospace";
    ctx.fillText("VSN Module 3 — Yang-Mills (Demo)", 20, 30);
    ctx.font = "12px monospace";
    ctx.fillText(`Lattice: ${L}^4  | Betas: ${betaSequence} | Sweeps/beta: ${sweepsPerBeta}`, 20, 50);

    // draw small chart of plaquettes
    const data = plaquettes.slice(-200);
    if (data.length > 1) {
      const margin = { l: 40, r: 20, t: 70, b: 30 };
      const cw = c.width - margin.l - margin.r;
      const ch = 120;
      const minP = Math.min(...data.map(d => d.plaquette));
      const maxP = Math.max(...data.map(d => d.plaquette));
      for (let i = 0; i < data.length - 1; i++) {
        const x1 = margin.l + (i / (data.length - 1)) * cw;
        const y1 = 80 + (1 - (data[i].plaquette - minP) / (maxP - minP + 1e-9)) * ch;
        const x2 = margin.l + ((i + 1) / (data.length - 1)) * cw;
        const y2 = 80 + (1 - (data[i + 1].plaquette - minP) / (maxP - minP + 1e-9)) * ch;
        ctx.strokeStyle = "#ef4444";
        ctx.lineWidth = 2;
        ctx.beginPath();
        ctx.moveTo(x1, y1);
        ctx.lineTo(x2, y2);
        ctx.stroke();
      }
    }

    // footer
    ctx.fillStyle = "#9ca3af";
    ctx.fillText(`Generated: ${new Date().toLocaleString()}`, 20, c.height - 20);
  }

  function handleDownloadPNG() {
    const c = canvasRef.current;
    if (!c) return;
    const url = c.toDataURL("image/png");
    const a = document.createElement("a");
    a.href = url;
    a.download = "vsn_yang_mills_demo.png";
    a.click();
  }

  useEffect(() => {
    // initialize canvas size for export
    const c = canvasRef.current;
    if (c) {
      c.width = 1200;
      c.height = 360;
      drawSummaryImage();
    }
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, []);

  return (
    <div className="p-4 max-w-5xl mx-auto">
      <motion.h2 className="text-2xl font-semibold mb-3" initial={{ opacity: 0, y: -8 }} animate={{ opacity: 1, y: 0 }}>
        VSN Module 3 — Yang-Mills SU(2) (Interactive Demo)
      </motion.h2>

      <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
        <div className="col-span-1 space-y-3 p-4 rounded-2xl shadow-md bg-white">
          <label className="block text-sm font-medium">Lattice size (L)</label>
          <input type="number" min={4} max={16} value={L} onChange={e => setL(Math.max(4, Math.min(16, parseInt(e.target.value || 8))))} className="w-full p-2 border rounded" />

          <label className="block text-sm font-medium">Beta sequence (comma separated)</label>
          <input value={betaSequence} onChange={e => setBetaSequence(e.target.value)} className="w-full p-2 border rounded" />

          <label className="block text-sm font-medium">Sweeps per beta</label>
          <input type="number" min={1} max={200} value={sweepsPerBeta} onChange={e => setSweepsPerBeta(Math.max(1, Math.min(200, parseInt(e.target.value || 20))))} className="w-full p-2 border rounded" />

          <div className="flex gap-2">
            <button className={`px-3 py-2 rounded-lg shadow ${running ? 'bg-gray-400' : 'bg-emerald-600 text-white'}`} onClick={handleRun} disabled={running}>Run Simulation</button>
            <button className="px-3 py-2 rounded-lg bg-slate-700 text-white" onClick={() => { setPlaquettes([]); setLog([]); setProgress(0); }}>Reset</button>
          </div>

          <div className="mt-3">
            <div className="text-sm">Progress: {progress}%</div>
            <div className="w-full bg-gray-200 h-2 rounded mt-1 overflow-hidden"><div style={{ width: `${progress}%` }} className="h-full bg-emerald-500" /></div>
          </div>

          <div className="mt-3 text-xs text-gray-600">
            Note: This demo runs a simplified, client-side proxy of SU(2) Monte Carlo for interactive exploration. For full, production-grade SU(2) lattice gauge computations, run a backend implementation with precise SU(2) matrix operations and full staple/backward terms.
          </div>
        </div>

        <div className="col-span-2 p-4 rounded-2xl shadow-md bg-white">
          <div style={{ height: 320 }}>
            <ResponsiveContainer width="100%" height="100%">
              <LineChart data={plaquettes.map(p => ({ x: p.step, y: p.plaquette })) }>
                <CartesianGrid strokeDasharray="3 3" />
                <XAxis dataKey="x" />
                <YAxis domain={["auto", "auto"]} />
                <Tooltip />
                <Line type="monotone" dataKey="y" stroke="#ef4444" strokeWidth={2} dot={false} />
              </LineChart>
            </ResponsiveContainer>
          </div>

          <div className="mt-3 grid grid-cols-2 gap-2">
            <div className="p-2 border rounded">
              <div className="text-sm font-medium">Log</div>
              <div className="text-xs h-40 overflow-auto font-mono bg-gray-50 p-2">
                {log.map((l, i) => <div key={i}>{l}</div>)}
              </div>
            </div>

            <div className="p-2 border rounded flex flex-col">
              <div className="text-sm font-medium">Canvas Export</div>
              <canvas ref={canvasRef} className="w-full border mt-2" />
              <div className="mt-2 flex gap-2">
                <button onClick={drawSummaryImage} className="px-3 py-2 bg-sky-600 text-white rounded">Redraw</button>
                <button onClick={handleDownloadPNG} className="px-3 py-2 bg-indigo-600 text-white rounded">Download PNG</button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
}
