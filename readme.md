# Bruno Loureiro Desidera (Ahavahdev1)

**Computational Systems Architect — Applied Optimization, Security & Legacy Modernization**  
*Numba/LLVM, Go & C/C++ High-Throughput Solvers • L7 API Security & PQC • Fail-Closed AI Grounding • Deterministic COBOL→Go Transpilation*

<!-- Mantenha aqui seus badges originais: LinkedIn | Email | Harvard CS50 -->

> "The complexity of nature is not an obstacle to computation; it is its specification."

---

## Overview

I design deterministic verification harnesses, low-latency combinatorial solvers, legacy-to-modern compilers, and fault-resilient security and AI architectures under the **MEA (Modular Evolution Agent)** ecosystem.

My engineering work focuses on four core pillars:

- **High-Throughput Numerical Optimization:** Numba/LLVM JIT, Compressed Sparse Row (CSR) QUBO/Ising heuristics, and L3 cache-aware thread pinning.
- **Deterministic Legacy Modernization (COBOL / IMS → Go):** Zero-LLM AST transpilation, exact fixed-point decimal arithmetic (`*big.Rat`), integer JDN calendars, and hierarchical DL/I (`CBLTDLI`) PCB cursor runtimes.
- **Deterministic L7 API Security & PQC:** Recursive payload deobfuscation, strict contract anti-tampering, and lattice-based post-quantum envelopes (Kyber / ML-KEM + AES-256-GCM).
- **Fail-Closed AI Grounding:** Pre-inference OWASP LLM01 guardrails, Dense Hopfield / Spectral Q-RAG retrieval, and resonance-gated constrained decoding.

<!-- Mantenha aqui sua imagem: Architecture Overview -->

---

## Featured Systems (Live & Reproducible)

### 1. 🔬 CYP450 Site-of-Metabolism QUBO & Steric Pipeline (Thrust D PoC)
Classical conformational/kinetic integration targeting **Wellcome Leap Q4Bio 2.0 Thrust D** (explicitly scoped as a classical quantum-inspired solver, outside Thrust Q electronic active-space claims).

- **Architecture:** Pairs a Numba/LLVM CSR simulated/concave annealer (`np.triu` consolidation + disjoint block-wise one-hot constraints) with 3D cavity accessibility (Group SASA) and CPU thread pinning.
- **Audited Benchmarks (2026-12-11 cycle):**
  - **Real Crystal Structure (PDB `1OG5`, CYP2C9 + S-Warfarin):** `56.36 ms` E2E — recovers the anchored C7 Site of Metabolism where pure 3D SASA heuristics fail.
  - **Baseline Comparison:** `-0.4000 dE` lower QUBO energy vs. D-Wave Ocean `SimulatedAnnealingSampler` (C++ CPU) under identical inputs.
  - **Dense Throughput Stress Test (`N=500`, 100% density):** `10.21 ms` QUBO E2E (`97.4 mol/s`), `500/500` one-hot constraint feasibility.
  - **Preliminary Checks:** `13/13` Top-2 SoM recall (`N=13` PoC panel) and `0.322 kcal/mol` HLM MAE (`N=5` canonical literature substrates; blinded `N=30–50+` validation scheduled next).
- **Reproducible Verification:** Run `verify_empirically.py` locally (including exhaustive `2^20` brute-force optimality checks) against the live sandbox, backed by an immutable SHA-256 audit bundle (`AUDIT_REPORT.md`).

<!-- Mantenha aqui suas imagens e legendas do CYP2C9 1OG5 -->

---

### 2. 🏛️ COBOL + IMS DL/I (`CBLTDLI`) → Go PoC & PCB Post-`GE` Traces
Minimal, zero-dependency Go proof of concept from a deterministic, zero-LLM COBOL→Go transpiler (`MEA v9`), built with execution traces and explicit scope boundaries.

- **Repository (reproduces in < 1s):** [`_public_ims_dli_poc`](https://github.com/Ahavahdev1/_public_ims_dli_poc) — run `cd ims_dli_poc && go test -v -run TestIMS008 && go run .`
- **Verified Benchmarks:**
  - **Hierarchical Suite (`IMS-001`..`IMS-007`):** `7/7 PASS` on `CUSTSEG → ACCTSEG → TXNSEG` (`ISRT`, `GU`, parent-scoped `GNP`, preorder `GN`, `REPL`, grandchild `DLET`), with `[TRACE DLI]` logs and post-run tree dump.
  - **Test #8 — PCB Positioning After `GE` (`6/6 PASS`):** Inspired by technical review from **OliviaDB**. Separating `cursor` (last returned segment for `REPL`/`DLET`) from `pendingNext` (inclusive forward position after `GE`) and `atEnd` fixed stale parentage (`GP`), `GN` rewind (`GB`), gap positioning (`101/103 → 103`), and post-`GE` `REPL` protection (`DJ`).
  - **AWS CardDemo IMS Batch Compile Check:** Direct transpilation (no external preprocessor) after fixing IBM fixed-format auto-detection (`cols 7–72`), multi-line `CALL 'CBLTDLI'` SSA continuation, and `MOVE struct → string`:
    - `PAUDBLOD.CBL` → `977 Go LOC`, `0 TODOs`, `3/3` `CBLTDLI` calls keeping their 4th SSA arg (`PASS`).
    - `PAUDBUNL.CBL` → `913 Go LOC`, `0 TODOs`, `2/2` `CBLTDLI` calls keeping their 4th SSA arg (`PASS`).
    - `WIREXFR0.cob` (free-format `VAULT-CBS` regression) → `1129 Go LOC`, `0 TODOs` (`PASS`).
- **Explicit Current Scope:** In-memory single-PCB runtime; compile verification is complete for CardDemo batch programs, while full CardDemo execution parity (sequential flat-file I/O, binary `COMP-3` SSA keys, `PcbKeyFb`/dynamic levels, `GHU/GHN/GHNP`, `PROCOPT`) and integration tests against persistent hierarchical storage are next.

---

### 3. 🛡️ MEA.GUARD — Deterministic L7 API Security & Post-Quantum Envelope
Application-layer (L7) inspection middleware and In-VPC sidecar protecting JSON APIs against payload evasion, contract tampering, and Harvest-Now-Decrypt-Later threats.

- **Live Demo:** `mea-web-sec-2-0.onrender.com`
- **Sub-Millisecond Deterministic Engine (`~0.25 ms` CPU core / `~1 ms` In-VPC sidecar):**
  - **Recursive L7 Deobfuscation:** Unwraps multi-layer URL, Hex, overlong UTF-8, HTML entities, NFKC, SQL comments, and shell escapes prior to route execution — neutralizing SQLi, XSS, RCE, SSRF (octal/hex/decimal/IPv6-mapped), SSTI, and NoSQLi.
  - **Contract Integrity & Anti-Tampering:** Enforces strict typing on transactional payloads — blocking negative/zero amounts, `NaN`/`Infinity`, numeric overflow (`> 1e15`), duplicate JSON keys, JSON bombs (`depth > 30`), HTTP Request Smuggling, and HPP.
  - **Post-Quantum Double Envelope (E2E):** Combines CRYSTALS-Kyber (ML-KEM) lattice key encapsulation with AES-256-GCM (`/api/v1/pqc/handshake` & `/api/v1/inspect-pqc`) inside TLS 1.3.
  - **Availability & Privacy by Design:** Asynchronous `250 ms` Fail-Open Watchdog plus local LGPD field masking (`password`, `cvv`, `token`) or zero payload egress in Docker In-VPC sidecar mode.

---

### 4. 🧠 MEA Zero-Hallucination — Fail-Closed AI Gateway & Spectral Q-RAG
OpenAI-SDK-compatible reverse proxy that intercepts prompt injections and enforces deterministic vault-grounding before returning LLM responses (`~15 ms` warm validation overhead).

- **Live Playground:** `ahavahdev1.github.io/Zero-Hallucination-UI` • **Frontend Repo:** `Zero-Hallucination-UI`
- **3-Layer Deterministic Pipeline:**
  - **OWASP LLM01 Pre-Inference Containment:** Detects prompt injection, system hijacking, and context-override jailbreaks before invoking the upstream model.
  - **Dense Hopfield & Spectral Q-RAG Retrieval:** Maps queries against anchored sources using Log-Sum-Exp energy attractors and spectral filtering under noisy inputs.
  - **Fail-Closed Constrained Decoding:** Measures response grounding against anchored sources; below the configured resonance threshold (e.g., `≥ 58%`), generation is aborted with an auditable safe refusal (`HTTP 200 Safe Refusal`) instead of fabricating facts.
- **Interoperability:** Drop-in replacement via `base_url` for OpenAI SDK clients:

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://zero-allucination-render.onrender.com/v1",
    api_key="<SANDBOX_API_KEY>"
)
```

> **Note on live demo latency:** The live demo backends (`mea-q4bio-69vr.onrender.com`, `mea-web-sec-2-0.onrender.com`, and `zero-allucination-render.onrender.com`) spin down after 15 minutes of inactivity. The initial request may take ~30–50s to wake the container before returning normal latency.

---

## Selected Repositories & Engineering Tracks

### 1. Combinatorial Solvers, QIO & Computational Bio
| Repository | Scope & Technical Focus | Stack |
| :--- | :--- | :--- |
| `quantum-inspired-metabolism-audit` | CYP450 SoM QUBO + 3D steric pipeline with live verifier, benchmarks, and ablation studies. | Python • Numba/LLVM • CSR |
| `1M-qubits` | Large-scale classical QUBO/Ising solver architectures and sparse-matrix heuristic scaling experiments. | Python • QIO |
| `hybrid-peptidomimetics-alzheimer` | Computational modeling of hybrid peptidomimetic candidates targeting Alzheimer's pathways. | Python • CompBio |
| `eon-quantum-grid-challenge` | Quantum-inspired optimization protocols applied to power-grid routing matrices. | Python • Graph Theory |

### 2. Legacy Modernization, Verification & Critical Systems
| Repository | Scope & Technical Focus | Stack |
| :--- | :--- | :--- |
| `_public_ims_dli_poc` | Reproducible COBOL + IMS DL/I (`CBLTDLI`) → Go PoC with `TestIMS008` post-`GE` traces and CardDemo compile report. | Go • COBOL • IMS DL/I |
| `cobol-banking-system` | Legacy banking modernization experiments using deterministic Spec+Test workflows. | COBOL • Go • Python • QA |
| `Zero-Hallucination-UI` | Interactive playground and client UI for the Fail-Closed Q-RAG & Hopfield AI Gateway. | HTML • JavaScript • OpenAI SDK |
| `MEA-Modular-Evolution-Agent-` | Core agent runtime featuring JIT-accelerated adaptation and inference modules. | Python • Numba JIT |
| `mea-enterprise-kernel` | Orchestration kernel for IPC, sub-agent governance, and fault resilience. | Python • AsyncIO • IPC |
| `mea-verification-suite` | Assertion pipeline and invariant checks for critical kernel operations. | Python • Verification |
| `mea-quixbugs-benchmark` | Algorithmic benchmark suite evaluating automated program repair (APR) semantic correctness. | Python • Benchmarks |
| `mea-repair-eval` | Evaluation harness for patch validation, APR metrics, and regression testing. | Python • CI/CD |
| `Autonomous-Industrial-Infraestruture` | Process control and orchestration experiments for industrial/pharmaceutical workflows. | Python • Systems |
| `mea-can-ids` | Sub-microsecond multivariate Intrusion Detection System (IDS) for Controller Area Networks (CAN). | C/C++ • Embedded Security |

<!-- Mantenha aqui seu bloco <details> de Research Explorations -->

---

## Engineering Stack

- **Core Systems & Performance:** Python (Numba/LLVM JIT, C-Extensions, CSR sparse kernels), Go, C/C++, COBOL, Bash, SQL
- **Legacy Modernization & Mainframe:** AST Transpilation, Exact Fixed-Point (`*big.Rat`), Integer JDN Calendars, IMS DL/I (`CBLTDLI`), ISAM Emulation, IBM Fixed/Free-Format Parsing
- **Security & Cryptography:** L7 Recursive Payload Inspection, Transactional Anti-Tampering, CRYSTALS-Kyber (ML-KEM) + AES-256-GCM, Fail-Open Middleware, Embedded CAN IDS
- **AI Reliability & Grounding:** OWASP LLM01 Guardrails, Dense Hopfield Networks, Spectral Q-RAG, Constrained Decoding
- **Optimization & Verification:** QUBO/Ising Annealing, Parallel Tempering, 2-Opt Quench, Assertion Pipelines, Spec+Test APR Harnesses
- **Infrastructure & Profiling:** Linux Core, Docker In-VPC Sidecars, CPU Thread Pinning / L3 Cache Optimization, AsyncIO/IPC, Git

---

## Collaborate & Verify

- **Reproduce the IMS DL/I Go PoC (< 1s):** Clone [`_public_ims_dli_poc`](https://github.com/Ahavahdev1/_public_ims_dli_poc) and run `cd ims_dli_poc && go test -v -run TestIMS008 && go run .`.
- **Audit the Q4Bio solver locally:** Clone `quantum-inspired-metabolism-audit` and run `python verify_empirically.py --brute-force` to compare QUBO energies against D-Wave Ocean CPU SA and exact `2^20` enumeration.
- **Test the live demos:** Try prompt-injection and hallucination blocking in `Zero-Hallucination-UI` or inspect the L7 + Kyber PQC showcase at `mea-web-sec-2-0.onrender.com` (allow ~30–50s on initial wake-up).
- **Benchmark challenges & discussions:** Open an Issue or PR to compare exact MIP solvers (HiGHS/Gurobi), test OOD substrates, explore COBOL/IMS parity cases, or discuss L7 security / verification workflows.

*1,570+ GitHub contributions over the past year across optimization solvers, legacy modernization, L7/PQC security, and fail-closed AI verification systems.*
