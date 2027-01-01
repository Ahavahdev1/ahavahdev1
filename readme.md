<div align="center">

# Bruno Loureiro Desidera (`Ahavahdev1`)

**Computational Systems Architect — Applied Optimization, Security & Legacy Modernization**  
`Numba/LLVM, Go & C/C++ High-Throughput Solvers` • `L7 API Security & PQC` • `Fail-Closed AI Grounding` • `Deterministic COBOL→Go`

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/bruno-loureiro-69747728/)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:brunodesidera@hotmail.com)
[![Harvard CS50](https://img.shields.io/badge/Harvard-CS50%20Certified-A51C30?style=flat-square)](https://cs50.harvard.edu/certificates/c50dface-93d3-4b70-82d3-e349ab43fb99.pdf)

> *"The complexity of nature is not an obstacle to computation; it is its specification."*

</div>

---

## Overview

I design deterministic verification harnesses, low-latency combinatorial solvers, legacy-to-modern compilers, and fault-resilient security and AI architectures under the **MEA (Modular Evolution Agent)** ecosystem.

My engineering work focuses on four core pillars:
1. **High-Throughput Numerical Optimization:** Numba/LLVM JIT, Compressed Sparse Row (CSR) QUBO/Ising heuristics, and L3 cache-aware thread pinning.
2. **Deterministic Legacy Modernization (COBOL / IMS → Go):** Zero-LLM AST transpilation, exact fixed-point decimal arithmetic (`*big.Rat`), integer JDN calendars, and hierarchical DL/I (`CBLTDLI`) PCB cursor runtimes.
3. **Deterministic L7 API Security & PQC:** Recursive payload deobfuscation, strict contract anti-tampering, and lattice-based post-quantum envelopes (`Kyber / ML-KEM + AES-256-GCM`).
4. **Fail-Closed AI Grounding:** Pre-inference `OWASP LLM01` guardrails, Dense Hopfield / Spectral Q-RAG memory attractors, and resonance-gated constrained decoding.

---

## Architecture Overview

```mermaid
flowchart LR
    A["Inputs: Graphs, COBOL/IMS, JSON & LLM Queries"] --> B
    subgraph B["Core Engines (Numba/LLVM, Go & C/C++)"]
        B1["CSR QUBO / Ising Annealer"]
        B2["Deterministic COBOL/IMS AST Transpiler"]
        B3["L7 Lexical & Kyber PQC Engine"]
        B4["Dense Hopfield & Spectral Q-RAG"]
    end
    B --> C
    subgraph C["Verification & Resilience Layer"]
        C1["Brute-Force & Baseline Audits"]
        C2["Execution Traces & PCB Cursor Tests"]
        C3["Fail-Open 250ms & Fail-Closed Gate"]
    end
    C --> D["Live & Applied Systems"]
    D --> D1["CYP450 Q4Bio Thrust D"]
    D --> D2["COBOL + IMS DL/I -> Go PoC"]
    D --> D3["MEA.GUARD (L7 WAF + PQC)"]
    D --> D4["MEA Zero-Hallucination Gateway"]
    D --> D5["QOBLIB 07-MIS (PR #141)"]
```

---

## Featured Systems & Benchmarks (Live & Reproducible)

### 1. 🔬 [CYP450 Site-of-Metabolism QUBO & Steric Pipeline (Thrust D PoC)](https://github.com/Ahavahdev1/quantum-inspired-metabolism-audit)
*Classical conformational/kinetic integration targeting Wellcome Leap Q4Bio 2.0 Thrust D (explicitly scoped as a classical quantum-inspired solver, outside Thrust Q electronic active-space claims).*

- **Architecture:** Pairs a Numba/LLVM Compressed Sparse Row (CSR) simulated/concave annealer (`np.triu` consolidation + disjoint block-wise one-hot constraints) with 3D cavity accessibility (Group SASA) and CPU thread pinning.
- **Audited Benchmarks (`2026-12-11` cycle):**
  - **Real Crystal Structure (`PDB 1OG5`, CYP2C9 + S-Warfarin):** **56.36 ms E2E** — recovers the anchored C7 Site of Metabolism where pure 3D SASA heuristics fail.
  - **Baseline Comparison:** **`-0.4000 dE`** lower QUBO energy vs. D-Wave Ocean `SimulatedAnnealingSampler` (C++ CPU) under identical inputs.
  - **Dense Throughput Stress Test (`N=500`, 100% density):** **10.21 ms QUBO E2E** (**97.4 mol/s**), `500/500` one-hot constraint feasibility.
  - **Preliminary Checks:** `13/13` Top-2 SoM recall (`N=13` PoC panel) and `0.322 kcal/mol` HLM MAE (`N=5` canonical literature substrates; blinded `N=30–50+` validation scheduled next).
- **Reproducible Verification:** Run `verify_empirically.py` locally (including exhaustive `2^20` brute-force optimality checks) against the [live Q4Bio sandbox](https://mea-q4bio-69vr.onrender.com), backed by an immutable SHA-256 audit bundle (`AUDIT_REPORT.md`).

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

### 2. 🏛️ [COBOL + IMS DL/I (`CBLTDLI`) → Go PoC & PCB Post-`GE` Traces](https://github.com/Ahavahdev1/_public_ims_dli_poc)
*Minimal, zero-dependency Go proof of concept from a deterministic, zero-LLM COBOL→Go transpiler (`MEA v9`), published with execution traces and explicit scope boundaries.*

- **Reproduce in < 1 second:** Clone [`_public_ims_dli_poc`](https://github.com/Ahavahdev1/_public_ims_dli_poc) and run `cd ims_dli_poc && go test -v -run TestIMS008 && go run .`
- **Verified Benchmarks:**
  - **Hierarchical Suite (`IMS-001`..`IMS-007`):** **`7/7 PASS`** on `CUSTSEG → ACCTSEG → TXNSEG` (`ISRT`, `GU`, parent-scoped `GNP`, preorder `GN`, `REPL`, grandchild `DLET`), audited with `[TRACE DLI]` call logs and post-run tree dump.
  - **Test #8 — PCB Positioning After `GE` (`6/6 PASS`):** Inspired by technical review from **OliviaDB**. Separating `cursor` (last returned segment for `REPL`/`DLET`) from `pendingNext` (inclusive forward position after `GE`) and `atEnd` fixed stale parentage (`GP`), `GN` rewind (`GB`), gap positioning (`101/103 → 103`), and post-`GE` `REPL` protection (`DJ`).
  - **AWS CardDemo IMS Batch Compile Check:** Direct transpilation (no external preprocessor) after fixing IBM fixed-format auto-detection (`cols 7–72`), multi-line `CALL 'CBLTDLI'` SSA continuation, and `MOVE struct → string`:
    - `PAUDBLOD.CBL` → **`977 Go LOC`**, `0 TODOs`, `3/3` `CBLTDLI` calls keeping their 4th SSA arg (`PASS`).
    - `PAUDBUNL.CBL` → **`913 Go LOC`**, `0 TODOs`, `2/2` `CBLTDLI` calls keeping their 4th SSA arg (`PASS`).
    - `WIREXFR0.cob` (free-format `VAULT-CBS` regression) → **`1129 Go LOC`**, `0 TODOs` (`PASS`).
- **Explicit Current Scope:** Single in-memory PCB runtime. Compile verification is complete for CardDemo batch programs; execution parity on CardDemo data files (sequential flat-file I/O, binary `COMP-3` SSA keys, `PcbKeyFb`/dynamic levels, `GHU/GHN/GHNP`, `PROCOPT`) and integration with persistent hierarchical storage are next.

---

### 3. 🛡️ [MEA.GUARD — Deterministic L7 API Security & Post-Quantum Envelope](https://mea-web-sec-2-0.onrender.com/index.html)
*Application-layer (L7) inspection middleware and In-VPC sidecar protecting JSON APIs against payload evasion, contract tampering, and Harvest-Now-Decrypt-Later threats.*

- **Live Demo:** [mea-web-sec-2-0.onrender.com](https://mea-web-sec-2-0.onrender.com/index.html)
- **Sub-Millisecond Deterministic Engine (`~0.25 ms` CPU core / `~1 ms` In-VPC sidecar):**
  - **Recursive L7 Deobfuscation:** Unwraps multi-layer URL, Hex, overlong UTF-8, HTML entities, NFKC, SQL comments, and shell escapes prior to route execution — neutralizing SQLi, XSS, RCE, SSRF (octal/hex/decimal/IPv6-mapped), SSTI, and NoSQLi.
  - **Contract Integrity & Anti-Tampering:** Enforces strict typing on transactional payloads — blocking negative/zero amounts, `NaN`/`Infinity`, numeric overflow (`> 1e15`), duplicate JSON keys, JSON bombs (depth `> 30`), HTTP Request Smuggling, and HPP.
  - **Post-Quantum Double Envelope (E2E):** Combines **CRYSTALS-Kyber (`ML-KEM`)** lattice key encapsulation with **AES-256-GCM** (`/api/v1/pqc/handshake` & `/api/v1/inspect-pqc`) inside TLS 1.3.
  - **Availability & Privacy by Design:** Asynchronous **`250 ms` Fail-Open Watchdog** (zero request blocking on transport glitches) plus local LGPD field masking (`password`, `cvv`, `token`) or zero payload egress in Docker In-VPC sidecar mode.

---

### 4. 🧠 [MEA Zero-Hallucination — Fail-Closed AI Gateway & Spectral Q-RAG](https://ahavahdev1.github.io/Zero-Hallucination-UI/)
*OpenAI-SDK-compatible reverse proxy that intercepts prompt injections and enforces deterministic vault-grounding before returning LLM responses (`~15 ms` warm validation overhead).*

- **Live Playground:** [ahavahdev1.github.io/Zero-Hallucination-UI](https://ahavahdev1.github.io/Zero-Hallucination-UI/) • **Frontend Repo:** [`Zero-Hallucination-UI`](https://github.com/Ahavahdev1/Zero-Hallucination-UI)
- **3-Layer Deterministic Pipeline:**
  1. **`OWASP LLM01` Pre-Inference Containment:** Detects prompt injection, system hijacking, and context-override jailbreaks before invoking the upstream model.
  2. **Dense Hopfield & Spectral Q-RAG Retrieval:** Maps queries against anchored sources using Log-Sum-Exp energy attractors and spectral filtering under noisy inputs.
  3. **Fail-Closed Constrained Decoding (`quantum_resonance_score`):** Measures response grounding against anchored sources; below the policy threshold (e.g., `≥ 58%`), generation is aborted with an auditable safe refusal (`HTTP 200 Safe Refusal`) instead of fabricating facts.
- **Interoperability:** Drop-in replacement via `base_url` for OpenAI SDK clients:

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://zero-allucination-render.onrender.com/v1",
    api_key="<SANDBOX_API_KEY>"
)
```

> **Note on live demo latency:** The live demo backends ([`mea-q4bio-69vr.onrender.com`](https://mea-q4bio-69vr.onrender.com), [`mea-web-sec-2-0.onrender.com`](https://mea-web-sec-2-0.onrender.com/index.html), and [`zero-allucination-render.onrender.com`](https://zero-allucination-render.onrender.com/v1)) spin down after 15 minutes of inactivity. **The initial request / page load may take ~30–50 seconds** to wake up the container before returning normal latency.

---

### 5. ⚡ [QOBLIB `07-independentset` — MEA Annealer v15.1 CPU-Only Submission (`PR #141`)](https://github.com/ZIB-AOPT/QOBLIB/pull/141)
*Full 50-instance CPU-only submission to ZIB-AOPT's Quantum Optimization Benchmarking Library (`07-independentset/submissions/20261231_MEA_Desidera`) using `MEA Annealer Engine v15.1` (LLVM-compiled Python 3.11 + Numba parallel CPU).*

- **PR & Fork:** [`ZIB-AOPT/QOBLIB#141`](https://github.com/ZIB-AOPT/QOBLIB/pull/141) (Open, `2/2` CI checks passed ✅) • **Fork:** [`Ahavahdev1/QOBLIB`](https://github.com/Ahavahdev1/QOBLIB)
- **Solver Method:** Edge-penalized Ising formulation (`P = 1.15`), hybrid cosine-exponential cooling (`T0 = 1.2`), greedy feasibility repair, `(1,2)`-swap, and reservoir-sampled dynamic local search.
- **Hardware & Runtime:** AMD Ryzen laptop CPU (16 logical threads, 24 GB DDR4-3200, Windows 11) — **3 independent multi-threaded CPU seeds per instance** with **`~0.02 s` to `~1.22 s`** mean runtime per run.
- **Validated Results:**
  - **`50/50` Feasible Solutions:** Verified locally via `check_stableset` & `misc/ci/check_submission.py` (`Overall: OK`) and upstream QOBLIB CI (`✅ All checks passed`).
  - **`38/50` Official BKV Matches:** Matches best-known values on challenging instances including `keller6 = 59`, `sorrell4 = 24`, `p_hat1500-3 = 94`, `hamming10-4 = 40`, `socfb-haverford76 = 282`, and `R_500_005_1 = 91`.

---

## Selected Repositories & Engineering Tracks

### 1. Combinatorial Solvers, QIO & Computational Bio
| Repository | Scope & Technical Focus | Stack |
| :--- | :--- | :--- |
| [**QOBLIB**](https://github.com/Ahavahdev1/QOBLIB) | Fork & upstream [`PR #141`](https://github.com/ZIB-AOPT/QOBLIB/pull/141): `MEA Annealer v15.1` CPU-only submission on `07-independentset` (`50/50` feasible, `38/50` BKV). | `Python` `Numba/LLVM` `Ising/MIS` |
| [**quantum-inspired-metabolism-audit**](https://github.com/Ahavahdev1/quantum-inspired-metabolism-audit) | CYP450 SoM QUBO + 3D steric pipeline with live verifier, benchmarks, and ablation studies. | `Python` `Numba/LLVM` `CSR` |
| [**1M-qubits**](https://github.com/Ahavahdev1/1M-qubits) | Large-scale classical QUBO/Ising solver architectures and sparse-matrix heuristic scaling experiments. | `Python` `QIO` |
| [**hybrid-peptidomimetics-alzheimer**](https://github.com/Ahavahdev1/hybrid-peptidomimetics-alzheimer) | Computational modeling of hybrid peptidomimetic candidates targeting Alzheimer's pathways. | `Python` `CompBio` |
| [**eon-quantum-grid-challenge**](https://github.com/Ahavahdev1/eon-quantum-grid-challenge) | Quantum-inspired optimization protocols applied to power-grid routing matrices. | `Python` `Graph Theory` |

### 2. Legacy Modernization, Verification & Critical Systems
| Repository | Scope & Technical Focus | Stack |
| :--- | :--- | :--- |
| [**_public_ims_dli_poc**](https://github.com/Ahavahdev1/_public_ims_dli_poc) | Reproducible COBOL + IMS DL/I (`CBLTDLI`) → Go PoC with `TestIMS008` post-`GE` traces and CardDemo compile report. | `Go` `COBOL` `IMS DL/I` |
| [**cobol-banking-system**](https://github.com/Ahavahdev1/cobol-banking-system) | Legacy banking modernization experiments using deterministic **Spec+Test** workflows. | `COBOL` `Go` `Python` `QA` |
| [**Zero-Hallucination-UI**](https://github.com/Ahavahdev1/Zero-Hallucination-UI) | Interactive playground and client UI for the Fail-Closed Q-RAG & Hopfield AI Gateway. | `HTML` `JavaScript` `OpenAI SDK` |
| [**MEA-Modular-Evolution-Agent-**](https://github.com/Ahavahdev1/MEA-Modular-Evolution-Agent-) | Core agent runtime featuring JIT-accelerated adaptation and inference modules. | `Python` `Numba` `JIT` |
| [**mea-enterprise-kernel**](https://github.com/Ahavahdev1/mea-enterprise-kernel) | Orchestration kernel for IPC, sub-agent governance, and fault resilience. | `Python` `AsyncIO` `IPC` |
| [**mea-verification-suite**](https://github.com/Ahavahdev1/mea-verification-suite) | Assertion pipeline and invariant checks for critical kernel operations. | `Python` `Verification` |
| [**mea-quixbugs-benchmark**](https://github.com/Ahavahdev1/mea-quixbugs-benchmark) | Algorithmic benchmark suite evaluating automated program repair (APR) semantic correctness. | `Python` `Benchmarks` |
| [**mea-repair-eval**](https://github.com/Ahavahdev1/mea-repair-eval) | Evaluation harness for patch validation, APR metrics, and regression testing. | `Python` `CI/CD` |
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
   - Unifying scaled Log-Sum-Exp attention with modern dense Hopfield attractors ([`MEA-Holographic-Memory`](https://github.com/Ahavahdev1/MEA-Holographic-Memory)), powering the retrieval layer of [`Zero-Hallucination-UI`](https://ahavahdev1.github.io/Zero-Hallucination-UI/).
   - Exploring spectral attractor stabilization under high-noise query corruption and adiabatic quenching phase diagrams.
3. **Computational Statistical Physics & Protocellular Automata**
   - Lattice gauge simulations (1D Schwinger model under Dirichlet boundary conditions).
   - Numerical modeling of non-linear dissipative adaptation in forced polymers and 2D cellular automata for autocatalytic (RAF) networks with lipid boundary formation.

</details>

---

## Engineering Stack

- **Core Systems & Performance:** Python (Numba/LLVM JIT, C-Extensions, CSR sparse kernels), Go, C/C++, COBOL, Bash, SQL
- **Legacy Modernization & Mainframe:** AST Transpilation, Exact Fixed-Point (`*big.Rat`), Integer JDN Calendars, IMS DL/I (`CBLTDLI`), ISAM Emulation, IBM Fixed/Free-Format Parsing
- **Security & Cryptography:** L7 Recursive Payload Inspection, Transactional Anti-Tampering, CRYSTALS-Kyber (`ML-KEM`) + AES-256-GCM, Fail-Open Middleware, Embedded CAN IDS
- **AI Reliability & Grounding:** OWASP LLM01 Guardrails, Dense Hopfield Networks, Spectral Q-RAG, Constrained Decoding
- **Optimization & Verification:** QUBO/Ising Annealing, Parallel Tempering, 2-Opt Quench, Assertion Pipelines, Spec+Test APR Harnesses
- **Infrastructure & Profiling:** Linux Core, Docker In-VPC Sidecars, CPU Thread Pinning / L3 Cache Optimization, AsyncIO/IPC, Git

---

## Collaborate & Verify

- **Inspect the QOBLIB `07-independentset` submission:** Review [`ZIB-AOPT/QOBLIB#141`](https://github.com/ZIB-AOPT/QOBLIB/pull/141) or validate `07-independentset/submissions/20261231_MEA_Desidera` from [`Ahavahdev1/QOBLIB`](https://github.com/Ahavahdev1/QOBLIB) using `misc/ci/check_submission.py`.
- **Reproduce the IMS DL/I Go PoC (< 1s):** Clone [`_public_ims_dli_poc`](https://github.com/Ahavahdev1/_public_ims_dli_poc) and run `cd ims_dli_poc && go test -v -run TestIMS008 && go run .`.
- **Audit the Q4Bio solver locally:** Clone [`quantum-inspired-metabolism-audit`](https://github.com/Ahavahdev1/quantum-inspired-metabolism-audit) and run `python verify_empirically.py --brute-force` to audit QUBO energies against D-Wave Ocean CPU SA and exact `2^20` enumeration.
- **Try the live demos:** Test prompt-injection & hallucination blocking in [`Zero-Hallucination-UI`](https://ahavahdev1.github.io/Zero-Hallucination-UI/) or inspect the L7 + Kyber PQC showcase at [`mea-web-sec-2-0.onrender.com`](https://mea-web-sec-2-0.onrender.com/index.html) *(allow ~30–50s on initial wake-up)*.
- **Benchmark challenges & discussions:** Open an Issue or PR to compare exact MIP solvers (HiGHS/Gurobi), test OOD substrates, explore COBOL/IMS parity cases, or discuss L7 security / Spec+Test verification workflows.
- If you find these benchmarks, demos, or verification harnesses useful, consider **starring** the repositories you explore.

---

<div align="center">

*1,570+ GitHub contributions over the past year across optimization solvers, legacy modernization, L7/PQC security, and fail-closed AI verification systems.*

</div>
