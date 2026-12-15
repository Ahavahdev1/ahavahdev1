<div align="center">

# Bruno Loureiro Desidera (`Ahavahdev1`)

**Computational Systems Architect & Applied Optimization / Security Engineer**  
`Numba/LLVM & C/C++ High-Throughput Solvers` • `L7 API Security & PQC` • `QUBO/Ising Heuristics` • `Formal Verification`

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](SEU_LINK_LINKEDIN)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:SEU_EMAIL)
[![Harvard CS50](https://img.shields.io/badge/Harvard-CS50%20Certified-A51C30?style=flat-square)](https://cs50.harvard.edu/certificates/c50dface-93d3-4b70-82d3-e349ab43fb99.pdf)

> *"The complexity of nature is not an obstacle to computation; it is its specification."*

</div>

---

## Overview

I design deterministic verification harnesses, low-latency combinatorial solvers, and production security middleware under the **MEA (Modular Evolution Agent)** ecosystem.

My engineering focus spans **high-throughput numerical computing** (Numba/LLVM JIT, Compressed Sparse Row kernels, L3 cache-aware thread pinning), **deterministic L7 API security** (recursive payload deobfuscation, contract anti-tampering, and lattice-based post-quantum envelopes), and **rigorous empirical validation** (zero-trust CLI verifiers, exact brute-force sanity checks, and Spec+Test pipelines).

---

## Architecture Overview

```mermaid
flowchart LR
    A["Problem Spec & Payloads"] --> B
    subgraph B["Core Engines (Numba/LLVM & C/C++)"]
        B1["CSR QUBO / Ising Annealer"]
        B2["L7 Lexical & PQC Engine"]
        B3["Constrained LLM Decoding"]
    end
    B --> C
    subgraph C["Verification & Resilience"]
        C1["Brute-Force & Baseline Audits"]
        C2["Fail-Open 250ms & Spec+Test"]
        C3["SHA256 Audit Bundles"]
    end
    C --> D["Applied Systems"]
    D --> D1["CYP450 Q4Bio Thrust D"]
    D --> D2["MEA.GUARD (L7 WAF + Kyber)"]
    D --> D3["COBOL APR, CAN IDS & 1M-Qubits"]
```

---

## Featured Flagship Systems

### 1. 🔬 [CYP450 Site-of-Metabolism QUBO & Steric Pipeline (Thrust D PoC)](https://github.com/Ahavahdev1/quantum-inspired-metabolism-audit)
*Classical conformational/kinetic integration targeting Wellcome Leap Q4Bio 2.0 Thrust D (explicitly scoped outside Thrust Q electronic active-space claims).*

- **Architecture:** Pairs a Numba/LLVM Compressed Sparse Row (CSR) simulated/concave annealer (`np.triu` consolidation + disjoint block-wise one-hot constraints) with 3D cavity accessibility (Group SASA) and CPU thread pinning.
- **Audited Benchmarks (`2026-12-11` cycle):**
  - **Real Crystal Structure (`PDB 1OG5`, CYP2C9 + S-Warfarin):** **56.36 ms E2E** — recovers the anchored C7 Site of Metabolism where pure 3D SASA heuristics fail.
  - **Baseline Comparison:** **`-0.4000 dE`** lower QUBO energy vs. D-Wave Ocean `SimulatedAnnealingSampler` (C++ CPU) under identical inputs.
  - **Dense Throughput Stress Test (`N=500`, ~24.4 qubits, 100% density):** **10.21 ms QUBO E2E** (**97.4 mol/s**), `500/500` one-hot constraint feasibility.
  - **Preliminary Sanity Checks:** `13/13` Top-2 SoM recall (`N=13` PoC panel) and `0.322 kcal/mol` HLM MAE (`N=5` canonical literature substrates; blinded `N=30–50+` validation scheduled next).
- **Zero-Trust Verification:** Run `verify_empirically.py` locally (including exhaustive `2^20` brute-force optimality checks) against the [live Q4Bio Render sandbox](https://mea-q4bio-69vr.onrender.com), backed by an immutable SHA256 audit bundle (`AUDIT_REPORT.md`).

<p align="center">
  <img src="https://raw.githubusercontent.com/Ahavahdev1/quantum-inspired-metabolism-audit/main/fig5_hybrid_steric_insight.png" width="49%" alt="Hybrid Steric Cavity Insight on CYP2C9 1OG5" />
  <img src="https://raw.githubusercontent.com/Ahavahdev1/quantum-inspired-metabolism-audit/main/fig6_controlled_ablation_ood.png" width="49%" alt="Controlled Ablation and OOD Matrix" />
</p>

<p align="center">
  <sub>
    <b>Left:</b> 3D Cavity vs. Group SASA on human CYP2C9 (PDB <code>1OG5</code> + S-Warfarin, <code>56.36 ms</code> E2E). &nbsp;|&nbsp;
    <b>Right:</b> Controlled ablation &amp; OOD matrix (<code>N=13</code> PoC panel, <code>100%</code> Top-2 SoM recall).
  </sub>
</p>

---

### 2. 🛡️ [MEA.GUARD — Deterministic L7 API Security & Post-Quantum Envelope](https://mea-web-sec-2-0.onrender.com/index.html)
*Application-layer (L7) inspection middleware and In-VPC sidecar protecting JSON APIs against payload evasion, financial tampering, and Harvest-Now-Decrypt-Later threats.*

- **Live Showcase:** [mea-web-sec-2-0.onrender.com](https://mea-web-sec-2-0.onrender.com/index.html) *(Closed-source commercial engine / architecture demo)*
- **Sub-Millisecond Deterministic Engine (`~0.25 ms` CPU core / `~1 ms` In-VPC sidecar):**
  - **Recursive L7 Deobfuscation:** Unwraps multi-layer URL, Hex, overlong UTF-8, HTML entities, NFKC, SQL comments, and shell escapes prior to route execution—mitigating SQLi, XSS, RCE, SSRF (octal/hex/decimal/IPv6-mapped), SSTI, and NoSQLi.
  - **Contract Integrity & Anti-Tampering:** Enforces strict typing on checkout/payment payloads—blocking negative/zero amounts, `NaN`/`Infinity`, numeric overflow (`> 1e15`), duplicate JSON keys, JSON bombs (depth `> 30`), HTTP Request Smuggling, and HPP.
  - **Post-Quantum Double Envelope (E2E):** Combines **CRYSTALS-Kyber (`ML-KEM`)** lattice key encapsulation with **AES-256-GCM** (`/api/v1/pqc/handshake` & `/api/v1/inspect-pqc`) inside TLS 1.3 for backend-to-backend secrecy.
  - **Availability & Privacy by Design:** Enforces an asynchronous **`250 ms` Fail-Open Watchdog** (zero checkout interruption on transport glitches) plus local LGPD field masking (`password`, `cvv`, `token`) before SaaS inspection—or zero data egress in Docker In-VPC sidecar mode.

> **⚠️ Infrastructure Notice (Render Free-Tier Cold Start):**  
> Both live demos ([`mea-web-sec-2-0.onrender.com`](https://mea-web-sec-2-0.onrender.com/index.html) and [`mea-q4bio-69vr.onrender.com`](https://mea-q4bio-69vr.onrender.com)) are hosted on Render free-tier containers without persistent keep-alive. After 15 minutes of inactivity, **the initial page load / first request may take ~30–50 seconds** to wake up the container before returning normal sub-millisecond/millisecond responses.

---

## Selected Repositories & Engineering Tracks

### 1. Combinatorial Solvers, QIO & Computational Bio
| Repository | Scope & Technical Focus | Stack |
| :--- | :--- | :--- |
| [**quantum-inspired-metabolism-audit**](https://github.com/Ahavahdev1/quantum-inspired-metabolism-audit) | CYP450 SoM QUBO + 3D steric pipeline with live verifier, benchmarks, and ablation studies. | `Python` `Numba/LLVM` `CSR` |
| [**1M-qubits**](https://github.com/Ahavahdev1/1M-qubits) | Large-scale QUBO/Ising solver architectures and sparse-matrix heuristic scaling experiments. | `Python` `QIO` |
| [**hybrid-peptidomimetics-alzheimer**](https://github.com/Ahavahdev1/hybrid-peptidomimetics-alzheimer) | Computational modeling of hybrid peptidomimetic candidates targeting Alzheimer's pathways. | `Python` `CompBio` |
| [**eon-quantum-grid-challenge**](https://github.com/Ahavahdev1/eon-quantum-grid-challenge) | Quantum-inspired optimization protocols applied to power-grid routing matrices. | `Python` `Graph Theory` |

### 2. Autonomous Agents, Verification & Critical Systems
| Repository | Scope & Technical Focus | Stack |
| :--- | :--- | :--- |
| [**MEA-Modular-Evolution-Agent-**](https://github.com/Ahavahdev1/MEA-Modular-Evolution-Agent-) | Core autonomous agent runtime featuring JIT-accelerated adaptation and inference modules. | `Python` `Numba` `JIT` |
| [**mea-enterprise-kernel**](https://github.com/Ahavahdev1/mea-enterprise-kernel) | Enterprise orchestration kernel for IPC, sub-agent governance, and fault resilience. | `Python` `AsyncIO` `IPC` |
| [**Zero-Hallucination-UI**](https://github.com/Ahavahdev1/Zero-Hallucination-UI) | Constrained decoding and semantic grounding layer for deterministic LLM output control. | `Python` `HTML` `NLP` |
| [**mea-verification-suite**](https://github.com/Ahavahdev1/mea-verification-suite) | Mathematical assertion pipeline and invariant checks for critical kernel operations. | `Python` `Formal Methods` |
| [**mea-quixbugs-benchmark**](https://github.com/Ahavahdev1/mea-quixbugs-benchmark) | Algorithmic benchmark suite evaluating automated program repair (APR) semantic correctness. | `Python` `Benchmarks` |
| [**mea-repair-eval**](https://github.com/Ahavahdev1/mea-repair-eval) | Evaluation harness for patch validation, APR metrics, and regression testing. | `Python` `CI/CD` |
| [**cobol-banking-system**](https://github.com/Ahavahdev1/cobol-banking-system) | Legacy banking modernization experiments using **Spec+Test** autonomous agent workflows. | `COBOL` `Python` `QA` |
| [**Autonomous-Industrial-Infraestruture**](https://github.com/Ahavahdev1/Autonomous-Industrial-Infraestruture) | Process control and orchestration experiments for industrial/pharmaceutical workflows. | `Python` `Systems` |
| [**mea-can-ids**](https://github.com/Ahavahdev1/mea-can-ids) | Sub-microsecond multivariate Intrusion Detection System (IDS) for Controller Area Networks (CAN). | `C/C++` `Embedded` `Security` |

---

## Research Explorations (Theoretical & Heuristic Tracks)

<details>
<summary><strong>Expand R&D Tracks: Extremal Graphs, Energy-Based Retrieval & Statistical Physics</strong></summary>

1. **Extremal Graph Optimization (`R(5,5)` / `K₄₃`)**
   - Asymmetric bi-circulant Möbius ring constructions (`N₁ = 21`, `N₂ = 22`) exploring cyclic symmetry breaking over `962,598` potential 5-cliques.
   - Glassy-space Parallel Tempering heuristics targeting conflict minimization (`400` remaining conflicts / `99.958%` conflict-free clique rate in heuristic runs) and stochastic incidence mapping.
2. **Energy-Based Associative Memory & Q-RAG**
   - Unifying scaled Log-Sum-Exp attention with modern dense Hopfield attractors ([`MEA-Holographic-Memory`](https://github.com/Ahavahdev1/MEA-Holographic-Memory)).
   - Exploring spectral attractor stabilization under high-noise query corruption and adiabatic quenching phase diagrams.
3. **Computational Statistical Physics & Protocellular Automata**
   - Lattice gauge simulations (1D Schwinger model under Dirichlet boundary conditions).
   - Numerical modeling of non-linear dissipative adaptation in forced polymers and 2D cellular automata for autocatalytic (RAF) networks with lipid boundary formation.

</details>

---

## Engineering Stack

- **Core Systems & Performance:** Python (Numba/LLVM JIT, C-Extensions, CSR sparse kernels), C/C++, COBOL, Bash, SQL
- **Security & Cryptography:** L7 Recursive Payload Inspection, Financial Anti-Tampering, CRYSTALS-Kyber (`ML-KEM`) + AES-256-GCM, Fail-Open Middleware, Embedded CAN IDS
- **Optimization & Algorithms:** QUBO/Ising Annealing, Parallel Tempering, 2-Opt Quench, Micro-GA, Block-Wise Constraint Formulations
- **Verification & AI Reliability:** Formal Assertion Pipelines, Spec+Test APR Harnesses, Constrained Decoding, Dense Hopfield Networks
- **Infrastructure & Profiling:** Linux Core, Docker In-VPC Sidecars, CPU Thread Pinning / L3 Cache Optimization, AsyncIO/IPC, Git

---

## Collaborate & Verify

- **Test the live Q4Bio solver locally:** Clone [`quantum-inspired-metabolism-audit`](https://github.com/Ahavahdev1/quantum-inspired-metabolism-audit) and run `python verify_empirically.py --brute-force` to audit QUBO energies against D-Wave Ocean CPU SA and exact `2^20` enumeration.
- **Inspect the MEA.GUARD L7 & PQC architecture:** Explore the live interactive showcase at [`mea-web-sec-2-0.onrender.com`](https://mea-web-sec-2-0.onrender.com/index.html) *(allow ~30–50s on initial cold start)*.
- **Benchmark challenges & discussions:** Open an Issue or PR to compare exact MIP solvers (HiGHS/Gurobi), test OOD substrates, or discuss L7 security / Spec+Test verification workflows.
- If you find these benchmarks or verification harnesses useful, consider **starring** the repositories you explore.

---

<div align="center">

*1,570+ GitHub contributions over the past year across optimization solvers, L7 security architecture, and formal verification harnesses.*

</div>
