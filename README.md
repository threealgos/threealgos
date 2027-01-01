<h1 align="center">threealgos · Quantum Networks</h1>

<p align="center">
  <img src="Upload-it.png" alt="Quantum Measurements — measuring a qubit in the Hadamard basis (collapse to 0 or 1), then applying the outcome as a phase rotation to build a controlled superposition" width="100%">
</p>

<p align="center"><i><b>Quantum Measurements</b> — measure in the Hadamard basis → collapse to 0 or 1 →
apply the outcome as a phase rotation → controlled superposition.</i></p>

---

## 🔬 Featured project — [Quantum-Networks](https://github.com/threealgos/Quantum-Networks)

Educational quantum-computing attack stack against the
[Bitcoin puzzle transaction](https://privatekeys.pw/puzzles/bitcoin-puzzle-tx) bounty challenge
(a legitimate, long-running public bounty).

- **Shor & Regev** solvers with a complete coherent reversible secp256k1 point-add oracle
  (**quantum-only** — no BSGS, no kangaroo, no classical interval solver, by design)
- Runs on **IBM Quantum, IQM, OriginQC, Rigetti (via qBraid)** and the Aer statevector simulator
- Toy-curve proofs of the full pipeline on Aer (verified end-to-end with `[k]G == Q` checks)
- Honest engineering: every report states exactly what is simulated, what fits which hardware
  budget, and what genuinely needs a future fault-tolerant machine

> Main solver: [`CODE-SMART-MAX` (v4.11.2)](https://github.com/threealgos/Quantum-Networks/blob/main/CODE-SMART-MAX-v4.10.py) —
> one CLI for all solvers, platforms and credentials, with auto-scaling puzzle → qubits and an
> unlimited default time budget.
