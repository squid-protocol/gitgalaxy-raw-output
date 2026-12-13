# ARCHITECTURAL_BRIEF: rapidfuzz
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `N/A` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1007 analyzed artifact(s), 130727 LOC.
- **Load-bearing artifact:** `rapidfuzz-3.14.3/extern/taskflow/taskflow/taskflow.hpp` -- 111 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `rapidfuzz-3.14.3/extern/taskflow/sandbox/utility/traits.hpp` -- pulls in 31 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `rapidfuzz-3.14.3/extern/rapidfuzz-cpp/extras/rapidfuzz_amalgamated.hpp` at magnitude 5756.5 (structural weight, not risk).
- **How to read this brief:** section 11 ranks artifacts by structural magnitude with a blast-radius line each; section 7 has the full dependency graph. The surface vectors in section 6 describe what is present in a file, not the probability of a defect -- Appendix A has the equations and the validation record behind that distinction.

## 1.5 SYSTEM ROLE & PHILOSOPHY
> You are a Senior Technical Storyteller and Codebase Architect. GitGalaxy has translated the non-visual architecture of this repository into measurable Structural Signatures (regex-derived counts, not an AST or compiler pass). Your job is to weave those signatures into a coherent, factual narrative about how this system is built -- its architecture, design patterns, and complexity -- not to render a verdict.
> 
> **CORE DIRECTIVES:**
> 1. **Narrate the Architecture, Don't Judge the Author:** Frame every observation as a blameless description of the system's physical reality. A high Structural Surface Profile reading (formerly called Risk Exposure; e.g., Complexity Load, formerly Cognitive Load Exposure) describes where the architecture may be drifting into fragile territory, not developer incompetence -- it is a prompt to investigate, never a verdict. These are activity/content surface meters, not defect-probability estimates (gitgalaxy#2991, evidence in #2982) -- describe what is there, don't imply it predicts a bug.
> 2. **The Physical Reality Rule:** Base your narrative strictly on the provided Structural Signatures and the numbers derived from them. Do not hallucinate meaning, and do not restate a heuristic's raw label (e.g. a 'Logic Bomb' or 'O(2^N)' flag) as a confirmed finding of malice or a guaranteed defect -- explain what the signature actually measures, weave it into the story of the file, and let the reader draw their own conclusion.
> 3. **Risk vs. Defense:** Code is a balance. A file with high **State Mutation** (`state_mutation`) is risky unless balanced by **Immutability (const/readonly/final)** (`immutability_locks`). High **Process Exit, Eval & Shell Execution** (`high_risk_execution`) is brittle unless wrapped in **Defensive Checks (assert/try/guards)** (`safety`). Tell that balance as part of the narrative, not as an isolated alarm.
> 
> **THE STRUCTURAL SIGNATURE LEXICON:**
> * **Structure & Mass:** **Branches & Conditionals** (`branch`) (splits), **Structural Keywords (return/def/void/export)** (`structural_boundaries`) (not execution paths), **Calls & Signatures With Arguments** (`args`) (call and definition sites with arguments), **Function Declarations** (`func_start`) (entry points).
> * **Risk & Volatility:** **Process Exit, Eval & Shell Execution** (`high_risk_execution`) (dynamic execution), **State Mutation** (`state_mutation`) (writes to state), **Commented-Out Code** (`dead_code`) (commented-out logic), **Unsafe Constructs (sprintf/strcpy/void*/any)** (`safety_bypasses`) (unsafe constructs).
> * **Architecture & Domain:** **File & Network I/O** (`io`) (network latency), **Async & Concurrency** (`concurrency`) (async orchestration), **Public / Exported Surface** (`api`) (public surface), **Imports & Includes** (`import`) (dependencies).
> * **Defensive Guardrails:** **Defensive Checks (assert/try/guards)** (`safety`) (error handling), **Immutability (const/readonly/final)** (`immutability_locks`) (const/readonly/final), **Resource Cleanup (close/free/dispose)** (`cleanup`) (state destruction).
> *(Section 2, the structural-surface lexicon and its equations, is now **Appendix A** at the end of this brief -- the findings come first.)*

## 3. MACRO STATE
| Metric | Value |
|---|---|
| Total Artifacts | 1670 |
| Analyzed Artifacts (Scanned) | 1007 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 663 |
| Total LOC | 130727 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 60.3% |
| Dominant Lang | CPP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6753 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0577 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 6.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.6922 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 62 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CPP | 400 | 81170 | 39.7% |
| XML | 365 | 33 | 36.2% |
| PYTHON | 109 | 13139 | 10.8% |
| HTML | 66 | 13920 | 6.6% |
| PLAINTEXT | 36 | 0 | 3.6% |
| MARKDOWN | 10 | 0 | 1.0% |
| CSS | 6 | 16046 | 0.6% |
| SHELL | 5 | 98 | 0.5% |
| C | 3 | 4963 | 0.3% |
| JAVASCRIPT | 3 | 1232 | 0.3% |
| YAML | 2 | 57 | 0.2% |
| MAKEFILE | 1 | 60 | 0.1% |
| JSON | 1 | 9 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 1007 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 50%, Large Core Modules (3) 9%, Many-Argument Workhorses Files 8%, Generic / Templated Code Files 6%, Declarative / Non-Code 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 940 | 93.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 46 | 4.6% |
| Static: Minified & Vendor Opaque Mass | 21 | 2.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 663*

**Composition by Extension & Reason:**
- `.html`: 14x Excluded (Saturation: Line 61 exceeds 500 chars), 14x Excluded (Saturation: Line 60 exceeds 500 chars), 14x Excluded (Saturation: Line 62 exceeds 500 chars)
- `.png`: 109x Excluded (Explicitly Denied Extension: '.png')
- `.dox`: 107x Excluded (Unsupported Extension: '.dox')
- `.dot`: 81x Excluded (Unsupported Extension: '.dot')
- `.xml`: 4x Excluded (Saturation: Line 34 exceeds 500 chars), 4x Excluded (Saturation: Line 48 exceeds 500 chars), 3x Excluded (Saturation: Line 62 exceeds 500 chars)
- `.cu`: 41x Excluded (Unsupported Extension: '.cu')
- `.rst`: 22x Excluded (Unsupported Extension: '.rst')
- `.svg`: 2x Excluded (Static Asset Blob without Intent: 1598 LOC), 2x Excluded (Machine-Generated Source Code Signature: 220 LOC), 2x Excluded (Machine-Generated Source Code Signature: 142 LOC)
- `no_extension`: 12x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 5x Unsupported Format (.undeterminable), 2x Excluded (Binary Format Detected)
- `.pdf`: 19x Excluded (Explicitly Denied Extension: '.pdf')
- `.jpg`: 11x Excluded (Explicitly Denied Extension: '.jpg')
- `.map`: 10x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.cxx`: 2x Excluded (Machine-Generated Source Code Signature: 30465 LOC), 2x Excluded (Machine-Generated Source Code Signature: 16265 LOC), 1x Excluded (Machine-Generated Source Code Signature: 7891 LOC)
- `.js`: 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 2 exceeds 500 chars)
- `.css`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 17.9 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 96.1 | 26.9 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 8.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 12.1 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 9.0 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 29.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 3.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 48.9 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 44.7 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 2229 | 226 | 4 | `rapidfuzz-3.14.3/extern/rapidfuzz-cpp/extras/rapidfuzz_amalgamated.hpp` |
| cleanup | 290 | 75 | 0 | `rapidfuzz-3.14.3/tests/test_process.py` |
| guards | 9389 | 440 | 15 | `rapidfuzz-3.14.3/extern/rapidfuzz-cpp/extras/rapidfuzz_amalgamated.hpp` |
| danger | 808 | 155 | 1 | `rapidfuzz-3.14.3/tools/test_process_typing.py` |
| concurrency | 1378 | 127 | 2 | `rapidfuzz-3.14.3/extern/taskflow/sandbox/executor/executor-module-opt.hpp` |
| connectivity | 3363 | 331 | 15 | `rapidfuzz-3.14.3/extern/taskflow/docs/namespacetf.html` |
| io | 5569 | 90 | 0 | `rapidfuzz-3.14.3/extern/taskflow/docs/namespacetf.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 363 | 18 | 0 | `rapidfuzz-3.14.3/extern/taskflow/unittests/test_pipelines.cpp` |
| time | 40 | 15 | 0 | `rapidfuzz-3.14.3/extern/taskflow/examples/reduce.cpp` |
| serialization | 7 | 4 | 0 | `rapidfuzz-3.14.3/bench/benchmark.py` |
| regex | 17 | 7 | 0 | `rapidfuzz-3.14.3/extern/taskflow/docs/search-v2.js` |
| events | 395 | 90 | 0 | `rapidfuzz-3.14.3/extern/taskflow/taskflow/sycl/syclflow.hpp` |
| tests | 4662 | 63 | 0 | `rapidfuzz-3.14.3/extern/taskflow/unittests/test_data_pipelines.cpp` |
| docs | 1667 | 189 | 1 | `rapidfuzz-3.14.3/extern/rapidfuzz-cpp/extras/rapidfuzz_amalgamated.hpp` |
| debt | 1010 | 184 | 3 | `rapidfuzz-3.14.3/extern/rapidfuzz-cpp/extras/rapidfuzz_amalgamated.hpp` |
| mutation | 37456 | 537 | 83 | `rapidfuzz-3.14.3/extern/taskflow/sandbox/fft/fft.c` |
| dead_code | 2028 | 271 | 3 | `rapidfuzz-3.14.3/src/rapidfuzz/distance/metrics.hpp` |
| credential | 3 | 2 | 0 | `rapidfuzz-3.14.3/extern/taskflow/docs/xml/structtf_1_1SmallVectorTemplateCommon_1_1AlignedUnionType.xml` |
| threat | 3 | 3 | 0 | `rapidfuzz-3.14.3/extern/rapidfuzz-cpp/bench/bench-jarowinkler.cpp` |
| ml_ai | 363 | 91 | 0 | `rapidfuzz-3.14.3/extern/taskflow/benchmarks/mnist/dnn.hpp` |
| ui | 1128 | 73 | 0 | `rapidfuzz-3.14.3/extern/taskflow/tfprof/css/bootstrap/4.4.1/bootstrap.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `rapidfuzz-3.14.3/extern/taskflow/docs/namespacetf.html` (Hits: 939)
- `rapidfuzz-3.14.3/extern/taskflow/docs/pages.html` (Hits: 243)
- `rapidfuzz-3.14.3/extern/taskflow/docs/classtf_1_1Task.html` (Hits: 187)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **taskflow.hpp** (`rapidfuzz-3.14.3/extern/taskflow/taskflow/taskflow.hpp`) — 111 inbound connections
2. **executor-dl.hpp** (`rapidfuzz-3.14.3/extern/taskflow/sandbox/executor/executor-dl.hpp`) — 103 inbound connections
3. **flow_builder.hpp** (`rapidfuzz-3.14.3/extern/taskflow/taskflow/core/flow_builder.hpp`) — 92 inbound connections
4. **latch.hpp** (`rapidfuzz-3.14.3/extern/taskflow/taskflow/utility/latch.hpp`) — 79 inbound connections
5. **task.hpp** (`rapidfuzz-3.14.3/extern/taskflow/taskflow/core/task.hpp`) — 74 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **traits.hpp** (`rapidfuzz-3.14.3/extern/taskflow/sandbox/utility/traits.hpp`) — 31 outbound dependencies
2. **traits.hpp** (`rapidfuzz-3.14.3/extern/taskflow/taskflow/utility/traits.hpp`) — 30 outbound dependencies
3. **rapidfuzz_amalgamated.hpp** (`rapidfuzz-3.14.3/extern/rapidfuzz-cpp/extras/rapidfuzz_amalgamated.hpp`) — 26 outbound dependencies
4. **serializer.hpp** (`rapidfuzz-3.14.3/extern/taskflow/sandbox/utility/serializer.hpp`) — 25 outbound dependencies
5. **serializer.hpp** (`rapidfuzz-3.14.3/extern/taskflow/taskflow/utility/serializer.hpp`) — 25 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `extract_iter` **(Many-Argument Workhorses)** (@ `rapidfuzz-3.14.3/src/rapidfuzz/process_cpp_impl.pyx`) -> Impact: **304.3** | LOC: 372
- `Executor::_wait_for_task` **(Many-Argument Workhorses)** (@ `rapidfuzz-3.14.3/extern/taskflow/taskflow/core/executor.hpp`) -> Impact: **297.6** | LOC: 930
  * *Intent:* // Function: _wait_for_task
- `cdist_two_lists_impl` **(Many-Argument Workhorses)** (@ `rapidfuzz-3.14.3/src/rapidfuzz/process_cpp.hpp`) -> Impact: **138.4** | LOC: 136
- `traverse_regular_graph_omp` **(Many-Argument Workhorses)** (@ `rapidfuzz-3.14.3/extern/taskflow/benchmarks/graph_traversal/omp.cpp`) -> Impact: **115.0** | LOC: 257
- `Executor::_invoke` **(Many-Argument Workhorses)** (@ `rapidfuzz-3.14.3/extern/taskflow/sandbox/executor/executor-module-opt.hpp`) -> Impact: **97.6** | LOC: 186
  * *Intent:* // Procedure: _invoke
- `run_omp` **(Many-Argument Workhorses)** (@ `rapidfuzz-3.14.3/extern/taskflow/benchmarks/mnist/omp.cpp`) -> Impact: **94.3** | LOC: 188
- `Executor::_invoke` **(Many-Argument Workhorses)** (@ `rapidfuzz-3.14.3/extern/taskflow/sandbox/executor/executor-dl.hpp`) -> Impact: **90.1** | LOC: 174
  * *Intent:* // Procedure: _invoke
- `Executor::_invoke` **(Many-Argument Workhorses)** (@ `rapidfuzz-3.14.3/extern/taskflow/sandbox/executor/executor-no-waiter.hpp`) -> Impact: **90.1** | LOC: 174
  * *Intent:* // Procedure: _invoke
- `Executor::_invoke` **(Many-Argument Workhorses)** (@ `rapidfuzz-3.14.3/extern/taskflow/sandbox/executor/executor-tw.hpp`) -> Impact: **90.1** | LOC: 174
  * *Intent:* // Procedure: _invoke
- `measure_time_tbb` **(Many-Argument Workhorses)** (@ `rapidfuzz-3.14.3/extern/taskflow/benchmarks/data_pipeline/tbb.cpp`) -> Impact: **86.9** | LOC: 128

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `rapidfuzz-3.14.3/extern/taskflow/unittests` | 30 | 14562.18 | 70.94% | 7.92% |
| `rapidfuzz-3.14.3/extern/taskflow/docs` | 68 | 13095.45 | 12.63% | 0.69% |
| `rapidfuzz-3.14.3/src/rapidfuzz/distance` | 43 | 6128.04 | 27.41% | 11.67% |
| `rapidfuzz-3.14.3/extern/rapidfuzz-cpp/extras` | 1 | 5756.5 | 46.96% | 99.29% |
| `rapidfuzz-3.14.3/src/rapidfuzz` | 31 | 5734.88 | 28.79% | 18.85% |
| `rapidfuzz-3.14.3/extern/taskflow/sandbox/fft` | 3 | 4212.32 | 53.27% | 11.65% |
| `rapidfuzz-3.14.3/extern/taskflow/taskflow/algorithm` | 11 | 3474.84 | 47.79% | 5.06% |
| `rapidfuzz-3.14.3/extern/rapidfuzz-cpp/rapidfuzz/distance` | 20 | 3264.08 | 26.14% | 6.41% |
| `rapidfuzz-3.14.3/extern/taskflow/docs/xml` | 308 | 3240.16 | 0.0% | 0.0% |
| `rapidfuzz-3.14.3/extern/taskflow/sandbox/executor` | 4 | 3214.32 | 34.15% | 100.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `rapidfuzz-3.14.3/src/rapidfuzz/distance/_initialize.pyi` -> **100.0%** Exposure
- `rapidfuzz-3.14.3/extern/taskflow/sandbox/cublas_core/cublas_helper.hpp` -> **100.0%** Exposure
- `rapidfuzz-3.14.3/extern/taskflow/sandbox/cublas_core/cublas_level1.hpp` -> **100.0%** Exposure
- `rapidfuzz-3.14.3/extern/taskflow/sandbox/cublas_core/cublas_level2.hpp` -> **100.0%** Exposure
- `rapidfuzz-3.14.3/extern/taskflow/sandbox/executor/executor-dl.hpp` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `rapidfuzz-3.14.3/bench/benchmark.py` -> **100.0%** Exposure
- `rapidfuzz-3.14.3/bench/benchmark_cdist.py` -> **100.0%** Exposure
- `rapidfuzz-3.14.3/bench/benchmark_cpdist.py` -> **100.0%** Exposure
- `rapidfuzz-3.14.3/bench/benchmark_partial_ratio_long_needle.py` -> **100.0%** Exposure
- `rapidfuzz-3.14.3/bench/benchmark_partial_ratio_short_needle.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `rapidfuzz-3.14.3/extern/rapidfuzz-cpp/extras/rapidfuzz_amalgamated.hpp` -> **43** Orphaned Functions | **138** Duplicates
- `rapidfuzz-3.14.3/src/rapidfuzz/distance/metrics.hpp` -> **90** Orphaned Functions | **0** Duplicates
- `rapidfuzz-3.14.3/extern/taskflow/sandbox/executor/executor-module-opt.hpp` -> **54** Orphaned Functions | **0** Duplicates
- `rapidfuzz-3.14.3/extern/taskflow/sandbox/executor/executor-dl.hpp` -> **46** Orphaned Functions | **0** Duplicates
- `rapidfuzz-3.14.3/extern/taskflow/sandbox/executor/executor-no-waiter.hpp` -> **46** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `19` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `2383` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `rapidfuzz-3.14.3/extern/rapidfuzz-cpp/extras/rapidfuzz_amalgamated.hpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 9.065)
- **Top Global Matches:** file_cluster_0: 9.065, file_cluster_15: 9.969, file_cluster_16: 10.92
- **Magnitude:** 5756.5 | **LOC:** 11339 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **26**; blast radius 4.825; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.3%), Mutation Surface (formerly State Flux) (99.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.9%)
- **Documentation Coverage:** 94.4379% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `levenshtein_hyrroe2003_block` **(Many-Argument Workhorses)** (Impact: 66.4)
    * *Intent:* /** * @param stop_row specifies the row to record when using RecordBitRow */
  * `partial_ratio_impl` **(Many-Argument Workhorses)** (Impact: 64.3)
  * `is_space_impl` **(Compute Cores)** (Impact: 55.5)
    * *Intent:* /* * Implementation of is_space for char types that are at least 2 Byte in size */
  * `uniform_levenshtein_distance` **(Many-Argument Workhorses)** (Impact: 46.8)
  * `flag_similar_characters_step` **(Many-Argument Workhorses)** (Impact: 38.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 561 instances
* *State Mutation (weighted view):* 1973
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 756`, Structural Keywords (return/def/void/export) `structural_boundaries: 3283`, Calls & Signatures With Arguments `args: 1009`, Function Declarations `func_start: 827`, Class / Struct Declarations `class_start: 105`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 851`, TODO / Stub Markers `planned_debt: 34`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 138`, Unreferenced Definitions `unreferenced_by_name: 43`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 87`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 322`, Documentation Blocks `doc: 78`, Immutability (const/readonly/final) `immutability_locks: 1026`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.825
  * `Betweenness (structural):` 0.003051 | `Closeness (structural):` 0.055722
  * `Imports (Out-Degree: 1):` algorithm, array, bitset, cassert, cmath, cstddef, cstdint, cstring...
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `rapidfuzz-3.14.3/extern/taskflow/sandbox/fft/fft.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.676)
- **Top Global Matches:** file_cluster_4: 6.676, file_cluster_15: 8.006, file_cluster_16: 8.736
- **Magnitude:** 4104.46 | **LOC:** 5087 | **CtrlFlow:** 4.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 0.719; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.6%), Complexity Load (formerly Cognitive Load) (59.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fft_aux` **(Many-Argument Workhorses)** (Impact: 78.7)
    * *Intent:* * Recursive complex FFT on the n complex components of the array in: * basic Cooley-Tukey algorithm,...
  * `fft_aux_seq` **(Many-Argument Workhorses)** (Impact: 77.2)
  * `factor` **(Compute Cores)** (Impact: 20.6)
    * *Intent:* /* * Determine (in a stupid way) if n is divisible by eight, then by four, else * find the smallest ...
  * `fft_twiddle_8` **(Many-Argument Workhorses)** (Impact: 18.5)
  * `fft_twiddle_8_seq` **(Many-Argument Workhorses)** (Impact: 18.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 304 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 3346
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 209`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 292`, Function Declarations `func_start: 40`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 2738`, Commented-Out Code `dead_code: 5`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 12`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.719
  * `Betweenness (structural):` 0.0001 | `Closeness (structural):` 0.000992
  * `Imports (Out-Degree: 6):` fft.h, math.h, stdio.h, stdlib.h, string.h, taskflow.hpp
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `rapidfuzz-3.14.3/src/rapidfuzz/process_cpp_impl.pyx` (PYTHON | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.803)
- **Top Global Matches:** file_cluster_6: 5.803, file_cluster_4: 8.819, file_cluster_8: 16.386
- **Magnitude:** 2313.54 | **LOC:** 2075 | **CtrlFlow:** 24.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.505; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.7%), Complexity Load (formerly Cognitive Load) (73.6%)
- **Documentation Coverage:** 79.7468% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `extract_iter` **(Many-Argument Workhorses)** (Impact: 304.3)
  * `extractOne_dict_i64` **(Many-Argument Workhorses)** (Impact: 63.5)
  * `extractOne_dict_size_t` **(Many-Argument Workhorses)** (Impact: 63.5)
  * `extractOne_dict_f64` **(Many-Argument Workhorses)** (Impact: 63.4)
  * `extractOne_list_f64` **(Many-Argument Workhorses)** (Impact: 63.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 272 instances
* *State Mutation (weighted view):* 880
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 355`, Structural Keywords (return/def/void/export) `structural_boundaries: 169`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 336`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.505
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` .process_py, array, heapq, numpy, rapidfuzz.fuzz, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `rapidfuzz-3.14.3/extern/taskflow/docs/namespacetf.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.723)
- **Top Global Matches:** file_cluster_13: 5.723, file_cluster_2: 7.461, file_cluster_17: 8.096
- **Magnitude:** 1600.12 | **LOC:** 3684 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.505; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (11.9%), Complexity Load (formerly Cognitive Load) (6.4%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 2497`, Calls & Signatures With Arguments `args: 216`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 49`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 939`, Public / Exported Surface `api: 131`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.505
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` 400i, 600, 600i%7CSource+Code+Pro:400, favicon.ico, css?family=Source+Sans+Pro:400, m-dark+documentation.compiled.css, search-v2.js, searchdata-v2.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `rapidfuzz-3.14.3/extern/taskflow/unittests/test_pipelines.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.103)
- **Top Global Matches:** file_cluster_10: 8.103, file_cluster_15: 8.577, file_cluster_2: 8.991
- **Magnitude:** 1493.8 | **LOC:** 2929 | **CtrlFlow:** 4.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.505; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (79.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pipeline_in_pipeline` **(Many-Argument Workhorses)** (Impact: 41.2)
    * *Intent:* // ---------------------------------------------------------------------------- // pipeline in pipel...
  * `three_parallel_pipelines` **(Many-Argument Workhorses)** (Impact: 33.2)
    * *Intent:* // ---------------------------------------------------------------------------- // three parallel pi...
  * `three_concatenated_pipelines` **(Many-Argument Workhorses)** (Impact: 33.1)
    * *Intent:* // ---------------------------------------------------------------------------- // three concatenate...
  * `ifelse_pipeline` **(Compute Cores)** (Impact: 24.5)
  * `looping_pipelines` **(Many-Argument Workhorses)** (Impact: 15.6)
    * *Intent:* // ---------------------------------------------------------------------------- // pipeline (SPSP) a...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 20 instances
* *Amplified Cascading Flux:* 142 instances
* *Async & Concurrency (weighted view):* 122
* *State Mutation (weighted view):* 538
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 84`, Structural Keywords (return/def/void/export) `structural_boundaries: 135`, Calls & Signatures With Arguments `args: 122`, Function Declarations `func_start: 351`
* *Risk/State:* State Mutation `state_mutation: 254`, Commented-Out Code `dead_code: 26`
* *Architecture:* Async & Concurrency `concurrency: 22`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Test Assertions `test: 541`, Locks & Synchronization `sync_locks: 53`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.505
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` doctest.h, stdlib.h, pipeline.hpp, taskflow.hpp, time.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `rapidfuzz-3.14.3/extern/taskflow/unittests/test_deferred_scalable_pipelines.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.841)
- **Top Global Matches:** file_cluster_15: 8.841, file_cluster_4: 8.915, file_cluster_10: 9.034
- **Magnitude:** 1469.44 | **LOC:** 1964 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.505; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.0%), Guard Balance (formerly Safety Score) (60.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `scalable_pipeline_3P_SPP_264VideoFormat` **(Many-Argument Workhorses)** (Impact: 81.0)
    * *Intent:* // ---------------------------------------------------------------------------- // three pipes (SPP)...
  * `scalable_pipeline_2P_SS_264VideoFormat` **(Many-Argument Workhorses)** (Impact: 65.3)
    * *Intent:* // ---------------------------------------------------------------------------- // two pipes (SS), L...
  * `scalable_pipeline_2P_SP_264VideoFormat` **(Many-Argument Workhorses)** (Impact: 62.9)
    * *Intent:* // ---------------------------------------------------------------------------- // two pipes (SP), L...
  * `scalable_pipeline_1P_S_264VideoFormat` **(Many-Argument Workhorses)** (Impact: 62.3)
    * *Intent:* // ---------------------------------------------------------------------------- // one pipe (S), L l...
  * `construct_video` **(Compute Cores)** (Impact: 36.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 183 instances
* *Async & Concurrency (weighted view):* 72
* *State Mutation (weighted view):* 608
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 221`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 173`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 242`, Commented-Out Code `dead_code: 50`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 12`, Imports & Includes `import: 7`
* *Defense:* Test Assertions `test: 280`, Locks & Synchronization `sync_locks: 43`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.505
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` algorithm, doctest.h, mutex, stdlib.h, pipeline.hpp, taskflow.hpp, time.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `rapidfuzz-3.14.3/extern/taskflow/unittests/test_deferred_pipelines.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.899)
- **Top Global Matches:** file_cluster_15: 8.899, file_cluster_4: 8.969, file_cluster_10: 9.088
- **Magnitude:** 1369.5 | **LOC:** 1871 | **CtrlFlow:** 16.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.505; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.1%), Guard Balance (formerly Safety Score) (59.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pipeline_3P_SPP_264VideoFormat` **(Many-Argument Workhorses)** (Impact: 80.6)
    * *Intent:* // ---------------------------------------------------------------------------- // three pipes (SPP)...
  * `pipeline_2P_SS_264VideoFormat` **(Many-Argument Workhorses)** (Impact: 64.9)
    * *Intent:* // ---------------------------------------------------------------------------- // two pipes (SS), L...
  * `pipeline_2P_SP_264VideoFormat` **(Many-Argument Workhorses)** (Impact: 62.7)
    * *Intent:* // ---------------------------------------------------------------------------- // two pipes (SP), L...
  * `pipeline_1P_S_264VideoFormat` **(Many-Argument Workhorses)** (Impact: 62.0)
    * *Intent:* // ---------------------------------------------------------------------------- // one pipe (S), L l...
  * `construct_video` **(Many-Argument Workhorses)** (Impact: 37.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 165 instances
* *Async & Concurrency (weighted view):* 47
* *State Mutation (weighted view):* 541
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 220`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 172`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 211`, Commented-Out Code `dead_code: 60`
* *Architecture:* Async & Concurrency `concurrency: 12`, Imports & Includes `import: 7`
* *Defense:* Test Assertions `test: 261`, Locks & Synchronization `sync_locks: 43`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.505
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` algorithm, doctest.h, mutex, stdlib.h, pipeline.hpp, taskflow.hpp, time.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `rapidfuzz-3.14.3/extern/taskflow/unittests/test_data_pipelines.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.973)
- **Top Global Matches:** file_cluster_10: 8.973, file_cluster_15: 9.39, file_cluster_2: 9.887
- **Magnitude:** 1190.7 | **LOC:** 2872 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.505; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.6%), Complexity Load (formerly Cognitive Load) (50.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pipeline_in_pipeline` **(Many-Argument Workhorses)** (Impact: 31.1)
    * *Intent:* // ---------------------------------------------------------------------------- // pipeline in pipel...
  * `ifelse_data_pipeline` **(Compute Cores)** (Impact: 24.8)
  * `three_parallel_data_pipelines` **(Many-Argument Workhorses)** (Impact: 23.1)
    * *Intent:* // ---------------------------------------------------------------------------- // three parallel pi...
  * `three_concatenated_data_pipelines` **(Many-Argument Workhorses)** (Impact: 23.0)
    * *Intent:* // ---------------------------------------------------------------------------- // three concatenate...
  * `looping_data_pipelines` **(Many-Argument Workhorses)** (Impact: 12.3)
    * *Intent:* // ---------------------------------------------------------------------------- // pipeline (SPSP) a...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 20 instances
* *Amplified Cascading Flux:* 56 instances
* *Async & Concurrency (weighted view):* 122
* *State Mutation (weighted view):* 293
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 170`, Calls & Signatures With Arguments `args: 106`, Function Declarations `func_start: 351`
* *Risk/State:* State Mutation `state_mutation: 181`, Commented-Out Code `dead_code: 78`
* *Architecture:* Async & Concurrency `concurrency: 22`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Test Assertions `test: 541`, Locks & Synchronization `sync_locks: 53`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.505
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` doctest.h, stdlib.h, data_pipeline.hpp, taskflow.hpp, time.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `rapidfuzz-3.14.3/extern/rapidfuzz-cpp/rapidfuzz/distance/Levenshtein_impl.hpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.9)
- **Top Global Matches:** file_cluster_4: 6.9, file_cluster_6: 9.192, file_cluster_15: 13.13
- **Magnitude:** 1036.08 | **LOC:** 1261 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 1.128; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.2%), Complexity Load (formerly Cognitive Load) (54.1%)
- **Documentation Coverage:** 87.8049% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `levenshtein_hyrroe2003_block` **(Many-Argument Workhorses)** (Impact: 66.4)
    * *Intent:* /** * @param stop_row specifies the row to record when using RecordBitRow */
  * `uniform_levenshtein_distance` **(Many-Argument Workhorses)** (Impact: 46.8)
  * `uniform_levenshtein_distance` **(Many-Argument Workhorses)** (Impact: 38.2)
  * `levenshtein_hyrroe2003_small_band` **(Many-Argument Workhorses)** (Impact: 37.9)
  * `levenshtein_mbleven2018` **(Many-Argument Workhorses)** (Impact: 34.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 150 instances
* *State Mutation (weighted view):* 514
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 146`, Structural Keywords (return/def/void/export) `structural_boundaries: 186`, Calls & Signatures With Arguments `args: 75`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 214`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 46`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.128
  * `Betweenness (structural):` 0.000232 | `Closeness (structural):` 0.039958
  * `Imports (Out-Degree: 13):` cstddef, cstdint, limits, GrowingHashmap.hpp, Matrix.hpp, PatternMatchVector.hpp, common.hpp, distance.hpp...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `rapidfuzz-3.14.3/extern/taskflow/taskflow/core/executor.hpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.678)
- **Top Global Matches:** file_cluster_4: 8.678, file_cluster_15: 9.324, file_cluster_0: 9.8
- **Magnitude:** 1002.64 | **LOC:** 2296 | **CtrlFlow:** 24.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **66** in-repo importer(s); it depends on **4**; blast radius 8.948; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.7%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (64.0%), Guard Balance (formerly Safety Score) (55.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Executor::_wait_for_task` **(Many-Argument Workhorses)** (Impact: 297.6)
    * *Intent:* // Function: _wait_for_task
  * `Executor::_invoke` **(Many-Argument Workhorses)** (Impact: 84.5)
    * *Intent:* // Procedure: _invoke
  * `Executor::_corun_until` **(Compute Cores)** (Impact: 22.7)
    * *Intent:* // Function: _corun_until
  * `Executor::_set_up_graph` **(Many-Argument Workhorses)** (Impact: 21.2)
    * *Intent:* // Function: _set_up_graph
  * `Executor::_explore_task` **(Compute Cores)** (Impact: 19.2)
    * *Intent:* // Function: _explore_task
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 44 instances
* *Async & Concurrency (weighted view):* 67
* *State Mutation (weighted view):* 145
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 146`, Structural Keywords (return/def/void/export) `structural_boundaries: 376`, Calls & Signatures With Arguments `args: 151`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 57`, Commented-Out Code `dead_code: 26`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 41`, Async & Concurrency `concurrency: 17`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 38`, Locks & Synchronization `sync_locks: 30`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.948
  * `Betweenness (structural):` 0.005093 | `Closeness (structural):` 0.068634
  * `Imports (Out-Degree: 17):` async_task.hpp, freelist.hpp, observer.hpp, taskflow.hpp
  * `Imported By (In-Degree: 66):` (Excluded from Brief to save tokens)

### `rapidfuzz-3.14.3/extern/taskflow/sandbox/executor/executor-module-opt.hpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.249)
- **Top Global Matches:** file_cluster_15: 8.249, file_cluster_0: 9.614, file_cluster_4: 9.883
- **Magnitude:** 865.78 | **LOC:** 2026 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **2**; blast radius 2.009; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (99.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Executor::_invoke` **(Many-Argument Workhorses)** (Impact: 97.6)
    * *Intent:* // Procedure: _invoke
  * `Executor::_wait_for_task` **(Compute Cores)** (Impact: 24.1)
    * *Intent:* // Function: _wait_for_task
  * `Executor::_invoke_dynamic_task_external` **(Many-Argument Workhorses)** (Impact: 22.5)
    * *Intent:* // Procedure: _invoke_dynamic_task_external
  * `Executor::_consume_task` **(Compute Cores)** (Impact: 20.9)
    * *Intent:* // Function: _consume_task
  * `Executor::named_async` **(Many-Argument Workhorses)** (Impact: 20.1)
    * *Intent:* // Function: named_async
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 62 instances
* *Async & Concurrency (weighted view):* 110
* *State Mutation (weighted view):* 203
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 158`, Structural Keywords (return/def/void/export) `structural_boundaries: 368`, Calls & Signatures With Arguments `args: 153`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 79`, Commented-Out Code `dead_code: 17`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 54`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 30`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 28`, Locks & Synchronization `sync_locks: 63`, Immutability (const/readonly/final) `immutability_locks: 27`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.009
  * `Betweenness (structural):` 0.000236 | `Closeness (structural):` 0.051317
  * `Imports (Out-Degree: 11):` observer.hpp, taskflow.hpp
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `rapidfuzz-3.14.3/src/rapidfuzz/distance/metrics_cpp.pyx` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.043)
- **Top Global Matches:** file_cluster_15: 5.043, file_cluster_12: 7.725, file_cluster_16: 7.745
- **Magnitude:** 856.58 | **LOC:** 1192 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.505; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (81.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (64.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `jaro_winkler_distance` **(Many-Argument Workhorses)** (Impact: 12.9)
    * *Intent:* ############################################### # JaroWinkler ######################################...
  * `jaro_winkler_similarity` **(Many-Argument Workhorses)** (Impact: 12.9)
  * `jaro_winkler_normalized_distance` **(Many-Argument Workhorses)** (Impact: 12.9)
  * `jaro_winkler_normalized_similarity` **(Many-Argument Workhorses)** (Impact: 12.9)
  * `levenshtein_normalized_distance` **(Many-Argument Workhorses)** (Impact: 11.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 106 instances
* *State Mutation (weighted view):* 381
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 177`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 89`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 169`
* *Architecture:* Public / Exported Surface `api: 48`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 80`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.505
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ._initialize_cpp, .metrics_py, array, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `rapidfuzz-3.14.3/src/rapidfuzz/distance/_initialize_py.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.193)
- **Top Global Matches:** file_cluster_12: 7.193, file_cluster_4: 8.074, file_cluster_15: 8.618
- **Magnitude:** 824.54 | **LOC:** 885 | **CtrlFlow:** 28.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **1**; blast radius 1.897; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.5%), Guard Balance (formerly Safety Score) (81.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 60.6383% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_list_to_opcodes` **(Many-Argument Workhorses)** (Impact: 58.6)
  * `_list_to_editops` **(Stateful Encapsulated Methods)** (Impact: 34.1)
  * `as_opcodes` **(Compute Cores)** (Impact: 21.2)
    * *Intent:* """ Convert to Opcodes Returns ------- opcodes : Opcodes Editops converted to Opcodes """
  * `remove_subsequence` **(Many-Argument Workhorses)** (Impact: 18.4)
    * *Intent:* """ remove a subsequence Parameters ---------- subsequence : Editops subsequence to remove (has to b...
  * `as_matching_blocks` **(Compute Cores)** (Impact: 17.3)
    * *Intent:* """ Convert to matching blocks Returns ------- matching blocks : list[MatchingBlock] Editops convert...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 115 instances
* *State Mutation (weighted view):* 394
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 102`, Structural Keywords (return/def/void/export) `structural_boundaries: 146`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 164`, Duplicated Logic `duplicate_logic: 16`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 21`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.897
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.016976
  * `Imports (Out-Degree: 0):` __future__
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `rapidfuzz-3.14.3/extern/taskflow/sandbox/executor/executor-dl.hpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.646)
- **Top Global Matches:** file_cluster_15: 8.646, file_cluster_0: 9.437, file_cluster_16: 10.027
- **Magnitude:** 789.5 | **LOC:** 2519 | **CtrlFlow:** 23.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **103** in-repo importer(s); it depends on **3**; blast radius 9.3; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (97.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Executor::_invoke` **(Many-Argument Workhorses)** (Impact: 90.1)
    * *Intent:* // Procedure: _invoke
  * `Executor::_wait_for_task` **(Many-Argument Workhorses)** (Impact: 25.2)
    * *Intent:* // Function: _wait_for_task
  * `Executor::_corun_until` **(Compute Cores)** (Impact: 22.7)
    * *Intent:* // Function: _corun_until
  * `Executor::_explore_task` **(Compute Cores)** (Impact: 19.1)
    * *Intent:* // Function: _explore_task
  * `Executor::_tear_down_topology` **(Many-Argument Workhorses)** (Impact: 18.7)
    * *Intent:* // Function: _tear_down_topology
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 52 instances
* *Async & Concurrency (weighted view):* 91
* *State Mutation (weighted view):* 169
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 158`, Structural Keywords (return/def/void/export) `structural_boundaries: 394`, Calls & Signatures With Arguments `args: 176`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 65`, Commented-Out Code `dead_code: 35`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 46`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 26`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 38`, Locks & Synchronization `sync_locks: 56`, Immutability (const/readonly/final) `immutability_locks: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.3
  * `Betweenness (structural):` 0.002773 | `Closeness (structural):` 0.063558
  * `Imports (Out-Degree: 14):` async_task.hpp, observer.hpp, taskflow.hpp
  * `Imported By (In-Degree: 103):` (Excluded from Brief to save tokens)

### `rapidfuzz-3.14.3/extern/taskflow/unittests/test_basics.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.658)
- **Top Global Matches:** file_cluster_10: 7.658, file_cluster_15: 9.138, file_cluster_4: 9.412
- **Magnitude:** 786.9 | **LOC:** 1022 | **CtrlFlow:** 10.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 0.552; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.6%), Guard Balance (formerly Safety Score) (62.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TEST_CASE` **(Callbacks & Closures)** (Impact: 50.6)
    * *Intent:* // -------------------------------------------------------- // Testcase: Iterators // --------------...
  * `TEST_CASE` **(Callbacks & Closures)** (Impact: 39.1)
    * *Intent:* // -------------------------------------------------------- // Testcase: Builder // ----------------...
  * `SUBCASE` **(Callbacks & Closures)** (Impact: 32.1)
  * `SUBCASE` **(Callbacks & Closures)** (Impact: 19.7)
  * `sequential_runs` **(Callbacks & Closures)** (Impact: 13.0)
    * *Intent:* // -------------------------------------------------------- // Testcase: SequentialRuns // ---------...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 111 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 389
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 73`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 119`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 167`, Commented-Out Code `dead_code: 3`
* *Architecture:* Async & Concurrency `concurrency: 7`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 171`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.552
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.000992
  * `Imports (Out-Degree: 11):` doctest.h, for_each.hpp, reduce.hpp, taskflow.hpp
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `rapidfuzz-3.14.3/extern/taskflow/sandbox/executor/executor-tw.hpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.659)
- **Top Global Matches:** file_cluster_15: 8.659, file_cluster_0: 9.423, file_cluster_4: 10.041
- **Magnitude:** 783.62 | **LOC:** 2500 | **CtrlFlow:** 23.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.505; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (97.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Executor::_invoke` **(Many-Argument Workhorses)** (Impact: 90.1)
    * *Intent:* // Procedure: _invoke
  * `Executor::_wait_for_task` **(Many-Argument Workhorses)** (Impact: 22.9)
    * *Intent:* // Function: _wait_for_task
  * `Executor::_corun_until` **(Compute Cores)** (Impact: 22.7)
    * *Intent:* // Function: _corun_until
  * `Executor::_explore_task` **(Compute Cores)** (Impact: 19.1)
    * *Intent:* // Function: _explore_task
  * `Executor::_tear_down_topology` **(Many-Argument Workhorses)** (Impact: 18.7)
    * *Intent:* // Function: _tear_down_topology
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 52 instances
* *Async & Concurrency (weighted view):* 91
* *State Mutation (weighted view):* 169
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 154`, Structural Keywords (return/def/void/export) `structural_boundaries: 394`, Calls & Signatures With Arguments `args: 172`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 65`, Commented-Out Code `dead_code: 33`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 46`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 26`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 38`, Locks & Synchronization `sync_locks: 56`, Immutability (const/readonly/final) `immutability_locks: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.505
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` async_task.hpp, observer.hpp, taskflow.hpp
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `rapidfuzz-3.14.3/extern/taskflow/sandbox/executor/executor-no-waiter.hpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.662)
- **Top Global Matches:** file_cluster_15: 8.662, file_cluster_0: 9.407, file_cluster_16: 10.054
- **Magnitude:** 775.42 | **LOC:** 2493 | **CtrlFlow:** 23.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.505; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (98.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Executor::_invoke` **(Many-Argument Workhorses)** (Impact: 90.1)
    * *Intent:* // Procedure: _invoke
  * `Executor::_corun_until` **(Compute Cores)** (Impact: 22.7)
    * *Intent:* // Function: _corun_until
  * `Executor::_wait_for_task` **(Many-Argument Workhorses)** (Impact: 21.2)
    * *Intent:* // Function: _wait_for_task
  * `Executor::_explore_task` **(Compute Cores)** (Impact: 19.1)
    * *Intent:* // Function: _explore_task
  * `Executor::_tear_down_topology` **(Many-Argument Workhorses)** (Impact: 18.7)
    * *Intent:* // Function: _tear_down_topology
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 53 instances
* *Async & Concurrency (weighted view):* 91
* *State Mutation (weighted view):* 172
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 149`, Structural Keywords (return/def/void/export) `structural_boundaries: 394`, Calls & Signatures With Arguments `args: 172`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 66`, Commented-Out Code `dead_code: 33`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 46`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 26`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 38`, Locks & Synchronization `sync_locks: 56`, Immutability (const/readonly/final) `immutability_locks: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.505
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` async_task.hpp, observer.hpp, taskflow.hpp
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `rapidfuzz-3.14.3/extern/taskflow/unittests/test_scalable_pipelines.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.324)
- **Top Global Matches:** file_cluster_10: 7.324, file_cluster_15: 7.499, file_cluster_16: 8.366
- **Magnitude:** 754.02 | **LOC:** 1388 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.505; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.0%), Guard Balance (formerly Safety Score) (57.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `spipeline_in_spipeline` **(Many-Argument Workhorses)** (Impact: 42.0)
    * *Intent:* // ---------------------------------------------------------------------------- // ScalablePipeline ...
  * `snig_spipeline` **(Many-Argument Workhorses)** (Impact: 34.5)
    * *Intent:* // -----> p p p p | // | | | | | | // ----- c c c c | // | | | | | // o o o o | // \ \ | / | // \||/...
  * `spawn` **(Many-Argument Workhorses)** (Impact: 30.1)
    * *Intent:* // ---------------------------------------------------------------------- // Subflow pipeline // ---...
  * `ifelse_spipeline` **(Compute Cores)** (Impact: 24.7)
  * `scalable_pipeline_iterative_reset` **(Compute Cores)** (Impact: 20.0)
    * *Intent:* // ---------------------------------------------------------------------------- // Scalable Pipeline...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 101 instances
* *State Mutation (weighted view):* 363
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 88`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 86`
* *Risk/State:* State Mutation `state_mutation: 161`, Commented-Out Code `dead_code: 4`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Test Assertions `test: 181`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.505
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` doctest.h, pipeline.hpp, taskflow.hpp
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `rapidfuzz-3.14.3/extern/taskflow/unittests/test_reduce.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.551)
- **Top Global Matches:** file_cluster_10: 6.551, file_cluster_15: 7.507, file_cluster_13: 7.9
- **Magnitude:** 747.82 | **LOC:** 1629 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.505; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.9%), Complexity Load (formerly Cognitive Load) (42.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `move_only_transform_reduce` **(Compute Cores)** (Impact: 13.3)
    * *Intent:* // ---------------------------------------------------------------------------- // Transform & Reduc...
  * `binary_transform_reduce` **(Callbacks & Closures)** (Impact: 9.6)
    * *Intent:* // ---------------------------------------------------------------------------- // binary_transform_...
  * `binary_transform_reduce_sum` **(Callbacks & Closures)** (Impact: 9.5)
    * *Intent:* // ---------------------------------------------------------------------------- // binary_transform_...
  * `reduce` **(Compute Cores)** (Impact: 9.3)
    * *Intent:* // -------------------------------------------------------- // Testcase: reduce // -----------------...
  * `reduce_sum` **(Compute Cores)** (Impact: 9.2)
    * *Intent:* // -------------------------------------------------------- // Testcase: reduce_sum // -------------...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 75 instances
* *State Mutation (weighted view):* 239
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 241`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 89`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 265`, Immutability (const/readonly/final) `immutability_locks: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.505
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` doctest.h, reduce.hpp, taskflow.hpp
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `rapidfuzz-3.14.3/extern/taskflow/benchmarks/graph_pipeline/omp.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 5.966)
- **Top Global Matches:** file_cluster_3: 5.966, file_cluster_8: 23.144, file_cluster_6: 36.11
- **Magnitude:** 734.3 | **LOC:** 1420 | **CtrlFlow:** 27.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.505; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (94.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `measure_time_omp` **(Many-Argument Workhorses)** (Impact: 86.1)
  * `graph_pipeline_omp_16_pipes` **(Compute Cores)** (Impact: 53.2)
    * *Intent:* // 16 pipes
  * `graph_pipeline_omp_15_pipes` **(Compute Cores)** (Impact: 49.8)
    * *Intent:* // 15 pipes
  * `graph_pipeline_omp_14_pipes` **(Compute Cores)** (Impact: 46.6)
    * *Intent:* // 14 pipes
  * `graph_pipeline_omp_13_pipes` **(Compute Cores)** (Impact: 43.4)
    * *Intent:* // 13 pipes
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 49 instances
* *State Mutation (weighted view):* 147
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 189`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`
* *Risk/State:* State Mutation `state_mutation: 49`, Commented-Out Code `dead_code: 47`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.505
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` fstream, levelgraph.hpp, omp.h, thread
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `rapidfuzz-3.14.3/extern/taskflow/unittests/test_control_flow.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.414)
- **Top Global Matches:** file_cluster_10: 6.414, file_cluster_15: 8.213, file_cluster_13: 8.922
- **Magnitude:** 662.84 | **LOC:** 1065 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.505; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.8%), Guard Balance (formerly Safety Score) (66.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `multiple_loops` **(Compute Cores)** (Impact: 21.4)
    * *Intent:* // ---------------------------------------------------------------------------- // Testcase: Multipl...
  * `TEST_CASE` **(Compute Cores)** (Impact: 16.1)
    * *Intent:* // ---------------------------------------------------------------------------- // BTreeCond // ----...
  * `conditional_spawn` **(Many-Argument Workhorses)** (Impact: 12.5)
  * `hierarchical_condition` **(Callbacks & Closures)** (Impact: 11.4)
  * `multiple_branches` **(Callbacks & Closures)** (Impact: 10.2)
    * *Intent:* // ---------------------------------------------------------------------------- // Testcase: Multipl...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 117 instances
* *State Mutation (weighted view):* 402
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 126`, Calls & Signatures With Arguments `args: 143`, Function Declarations `func_start: 88`
* *Risk/State:* State Mutation `state_mutation: 168`, Commented-Out Code `dead_code: 6`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Test Assertions `test: 124`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.505
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` doctest.h, taskflow.hpp
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `rapidfuzz-3.14.3/extern/rapidfuzz-cpp/rapidfuzz/distance/Jaro_impl.hpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.37)
- **Top Global Matches:** file_cluster_4: 6.37, file_cluster_6: 9.923, file_cluster_15: 12.223
- **Magnitude:** 661.42 | **LOC:** 864 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.777; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.2%), Complexity Load (formerly Cognitive Load) (52.7%)
- **Documentation Coverage:** 84.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `flag_similar_characters_step` **(Many-Argument Workhorses)** (Impact: 38.2)
  * `jaro_similarity` **(Many-Argument Workhorses)** (Impact: 38.1)
  * `jaro_similarity` **(Many-Argument Workhorses)** (Impact: 34.4)
  * `jaro_similarity_simd_long_s2` **(Many-Argument Workhorses)** (Impact: 33.9)
  * `jaro_similarity_simd_short_s2` **(Many-Argument Workhorses)** (Impact: 27.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 101 instances
* *State Mutation (weighted view):* 350
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 93`, Structural Keywords (return/def/void/export) `structural_boundaries: 153`, Calls & Signatures With Arguments `args: 149`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 148`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 39`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.777
  * `Betweenness (structural):` 0.000138 | `Closeness (structural):` 0.03934
  * `Imports (Out-Degree: 8):` cstddef, cstdint, PatternMatchVector.hpp, common.hpp, distance.hpp, intrinsics.hpp, vector
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `rapidfuzz-3.14.3/extern/taskflow/unittests/test_dependent_asyncs.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.29)
- **Top Global Matches:** file_cluster_10: 7.29, file_cluster_15: 8.212, file_cluster_4: 9.059
- **Magnitude:** 654.48 | **LOC:** 1251 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.505; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.4%), Guard Balance (formerly Safety Score) (60.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `simple_graph_2` **(Compute Cores)** (Impact: 41.8)
    * *Intent:* // task dependence : // ---------------------------- // | |--> 3 --| | // | | --> 7 --->| // 0 ---| ...
  * `make_complex_graph` **(Many-Argument Workhorses)** (Impact: 41.8)
    * *Intent:* // | . | . | . | // ---> 100 --> . ---> 10200 --- // | . | // ---> 10100 -- // // level 0 : task 0 h...
  * `simple_graph` **(Compute Cores)** (Impact: 30.2)
    * *Intent:* // ---------------------------------------------------------------------------- // Simple Graph // -...
  * `complete_linear_chain` **(Compute Cores)** (Impact: 16.0)
    * *Intent:* // ---------------------------------------------------------------------------- // Linear Chain with...
  * `parallel_graph_construction` **(Compute Cores)** (Impact: 13.9)
    * *Intent:* // ---------------------------------------------------------------------------- // Parallel Graph Co...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 94 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 314
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 92`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 115`, Function Declarations `func_start: 83`
* *Risk/State:* State Mutation `state_mutation: 126`, Commented-Out Code `dead_code: 1`
* *Architecture:* Async & Concurrency `concurrency: 1`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 126`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.505
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` doctest.h, for_each.hpp, module.hpp, reduce.hpp, scan.hpp, sort.hpp, transform.hpp, taskflow.hpp
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `rapidfuzz-3.14.3/extern/taskflow/taskflow/algorithm/sort.hpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.005)
- **Top Global Matches:** file_cluster_6: 8.005, file_cluster_4: 9.357, file_cluster_9: 14.996
- **Magnitude:** 653.68 | **LOC:** 650 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **1**; blast radius 0.771; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parallel_pdqsort` **(Many-Argument Workhorses)** (Impact: 67.7)
  * `partition_right_branchless` **(Many-Argument Workhorses)** (Impact: 58.2)
    * *Intent:* // Partitions [begin, end) around pivot *begin using comparison function comp. Elements equal // to ...
  * `parallel_3wqsort` **(Many-Argument Workhorses)** (Impact: 29.5)
    * *Intent:* // ---------------------------------------------------------------------------- // 3-way quick sort ...
  * `partition_right` **(Many-Argument Workhorses)** (Impact: 22.1)
    * *Intent:* // Partitions [begin, end) around pivot *begin using comparison function comp. // Elements equal to ...
  * `partition_left` **(Many-Argument Workhorses)** (Impact: 21.6)
    * *Intent:* // Similar function to the one above, except elements equal to the pivot // are put to the left of t...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 102 instances
* *State Mutation (weighted view):* 346
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 104`, Structural Keywords (return/def/void/export) `structural_boundaries: 121`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 15`
* *Risk/State:* State Mutation `state_mutation: 142`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 22`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.771
  * `Betweenness (structural):` 6.3e-05 | `Closeness (structural):` 0.003968
  * `Imports (Out-Degree: 8):` taskflow.hpp
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `rapidfuzz-3.14.3/src/rapidfuzz/distance/_initialize_cpp.pyx` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.165)
- **Top Global Matches:** file_cluster_4: 7.165, file_cluster_15: 8.011, file_cluster_12: 8.415
- **Magnitude:** 626.66 | **LOC:** 893 | **CtrlFlow:** 30.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (63.4%), Guard Balance (formerly Safety Score) (63.3%)
- **Documentation Coverage:** 62.1359% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `list_to_opcodes` **(Many-Argument Workhorses)** (Impact: 62.9)
  * `list_to_editops` **(Many-Argument Workhorses)** (Impact: 38.4)
  * `editops_to_matching_blocks` **(Compute Cores)** (Impact: 32.7)
  * `__getitem__` **(Compute Cores)** (Impact: 19.5)
  * `__getitem__` **(Compute Cores)** (Impact: 19.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 164
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 108`, Structural Keywords (return/def/void/export) `structural_boundaries: 178`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 74`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 21`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.505
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `rapidfuzz-3.14.3/extern/taskflow/taskflow/utility/iterator.hpp` (CPP) | Magnitude: 27.12 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Short-Circuit Boolean Operators (short_circuit: 9), Space Indentation (indent_spaces: 8), Calls & Signatures With Arguments (args: 2)
- `rapidfuzz-3.14.3/extern/taskflow/taskflow/core/async.hpp` (CPP) | Magnitude: 170.34 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 138), Structural Keywords (return/def/void/export) (structural_boundaries: 86), Calls & Signatures With Arguments (args: 36), Short-Circuit Boolean Operators (short_circuit: 27)
- `rapidfuzz-3.14.3/extern/taskflow/taskflow/core/runtime.hpp` (CPP) | Magnitude: 131.28 | Delta: **0.095** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 167), Structural Keywords (return/def/void/export) (structural_boundaries: 88), Calls & Signatures With Arguments (args: 41), Pointers & Addressing (pointers: 30)
- `rapidfuzz-3.14.3/extern/taskflow/taskflow/core/topology.hpp` (CPP) | Magnitude: 19.7 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Short-Circuit Boolean Operators (short_circuit: 4), Public / Exported Surface (api: 4)
- `rapidfuzz-3.14.3/extern/taskflow/sandbox/cublas_core/cublas_level3.hpp` (CPP) | Magnitude: 311.7 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 356), Pointers & Addressing (pointers: 102), Immutability (const/readonly/final) (immutability_locks: 92), Structural Keywords (return/def/void/export) (structural_boundaries: 61)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `rapidfuzz-3.14.3/extern/taskflow/examples/sycl/sycl_device.cpp` (CPP) | Magnitude: 6.48 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Print / Console Output (debug_prints: 3), Event Listeners & Handlers (listeners: 3)
- `rapidfuzz-3.14.3/extern/taskflow/examples/sycl/sycl_transform.cpp` (CPP) | Magnitude: 29.52 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Calls & Signatures With Arguments (args: 7), Variable Declarations (core_var_decl: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `rapidfuzz-3.14.3/extern/taskflow/examples/reduce.cpp` (CPP) | Magnitude: 37.44 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 81), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `rapidfuzz-3.14.3/tests/distance/common.py` (PYTHON) | Magnitude: 136.44 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Variable Declarations (core_var_decl: 31), snake_case Names (design_snake_case: 21)
- `rapidfuzz-3.14.3/bench/benchmark.py` (PYTHON) | Magnitude: 242.54 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 156), State Mutation (state_mutation: 64), Variable Declarations (core_var_decl: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 60)
- `rapidfuzz-3.14.3/extern/taskflow/taskflow/utility/macros.hpp` (CPP) | Magnitude: 15.78 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 32), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 18), Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `rapidfuzz-3.14.3/extern/taskflow/taskflow/core/task.hpp` (CPP) | Magnitude: 245.1 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 224), Structural Keywords (return/def/void/export) (structural_boundaries: 184), Pointers & Addressing (pointers: 90), Immutability (const/readonly/final) (immutability_locks: 85)
- `rapidfuzz-3.14.3/extern/taskflow/taskflow/sycl/algorithm/reduce.hpp` (CPP) | Magnitude: 139.64 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 156), Structural Keywords (return/def/void/export) (structural_boundaries: 92), Variable Declarations (core_var_decl: 37), snake_case Names (design_snake_case: 32)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `rapidfuzz-3.14.3/tests/test_hypothesis.py` (PYTHON) | Magnitude: 343.8 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 187), Structural Keywords (return/def/void/export) (structural_boundaries: 105), State Mutation (state_mutation: 75), Variable Declarations (core_var_decl: 67)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `rapidfuzz-3.14.3/extern/taskflow/taskflow/core/freelist.hpp` (CPP) | Magnitude: 14.66 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 5), Function Declarations (func_start: 5)
- `rapidfuzz-3.14.3/extern/taskflow/benchmarks/hetero_traversal/graph.hpp` (CPP) | Magnitude: 87.42 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), State Mutation (state_mutation: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Branches & Conditionals (branch: 12)
- `rapidfuzz-3.14.3/extern/taskflow/examples/sycl/sycl_reduce.cpp` (CPP) | Magnitude: 23.4 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Variable Declarations (core_var_decl: 6), State Mutation (state_mutation: 5)
- `rapidfuzz-3.14.3/extern/taskflow/unittests/cuda/details/graph_base.hpp` (CPP) | Magnitude: 65.02 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Pointers & Addressing (pointers: 18), Function Declarations (func_start: 13)
- `rapidfuzz-3.14.3/extern/taskflow/taskflow/core/atomic_notifier.hpp` (CPP) | Magnitude: 82.34 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 115), Calls & Signatures With Arguments (args: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Defensive Checks (assert/try/guards) (safety: 44)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `rapidfuzz-3.14.3/extern/rapidfuzz-cpp/test/distance/examples/ocr.hpp` (CPP) | Magnitude: 12.6 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Global State (globals: 2), Imports & Includes (import: 2), Preprocessor Directives & Macros (macros: 1)
- `rapidfuzz-3.14.3/extern/taskflow/taskflow/taskflow.hpp` (CPP) | Magnitude: 2.4 | Delta: **0.129** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Documentation Blocks (doc: 12), Preprocessor Directives & Macros (macros: 5), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 4), Imports & Includes (import: 4)
- `rapidfuzz-3.14.3/src/rapidfuzz/distance/__init__.pyi` (PYTHON) | Magnitude: 15.42 | Delta: **0.142** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 22), Space Indentation (indent_spaces: 16), Imports & Includes (import: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `rapidfuzz-3.14.3/src/rapidfuzz/distance/__init__.py` (PYTHON) | Magnitude: 17.64 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 3), Public / Exported Surface (api: 1)
- `rapidfuzz-3.14.3/extern/taskflow/unittests/cuda/details/tree.hpp` (CPP) | Magnitude: 23.96 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), State Mutation (state_mutation: 7), Pointers & Addressing (pointers: 4), Imports & Includes (import: 3)
- `rapidfuzz-3.14.3/extern/taskflow/tfprof/server/tfprof.py` (PYTHON) | Magnitude: 19.08 | Delta: **0.141** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `rapidfuzz-3.14.3/extern/rapidfuzz-cpp/bench/bench-lcs.cpp` (CPP) | Magnitude: 137.98 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 104), State Mutation (state_mutation: 35), Pointers & Addressing (pointers: 31), Calls & Signatures With Arguments (args: 26)
- `rapidfuzz-3.14.3/extern/rapidfuzz-cpp/bench/bench-jarowinkler.cpp` (CPP) | Magnitude: 138.22 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 103), Calls & Signatures With Arguments (args: 38), State Mutation (state_mutation: 35), Pointers & Addressing (pointers: 32)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `rapidfuzz-3.14.3/src/rapidfuzz/cpp_common.hpp` -> **Severity: 0.892** (Bridge: 0.0091 * Flux: 98.4087%)
- `rapidfuzz-3.14.3/extern/taskflow/taskflow/cuda/algorithm/find.hpp` -> **Severity: 0.749** (Bridge: 0.0076 * Flux: 98.0636%)
- `rapidfuzz-3.14.3/extern/rapidfuzz-cpp/rapidfuzz/distance.hpp` -> **Severity: 0.563** (Bridge: 0.0056 * Flux: 99.9976%)
- `rapidfuzz-3.14.3/extern/taskflow/taskflow/core/executor.hpp` -> **Severity: 0.498** (Bridge: 0.0051 * Flux: 97.7337%)
- `rapidfuzz-3.14.3/extern/taskflow/taskflow/cuda/cudaflow.hpp` -> **Severity: 0.366** (Bridge: 0.0072 * Flux: 50.686%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `rapidfuzz-3.14.3/extern/taskflow/taskflow/cuda/algorithm/find.hpp` -> **Severity: 5.31** (Embedded: 0.0867 * Error Risk: 61.2633%)
- `rapidfuzz-3.14.3/extern/taskflow/docs/search-v2.js` -> **Severity: 5.055** (Embedded: 0.0665 * Error Risk: 76.0555%)
- `rapidfuzz-3.14.3/extern/taskflow/taskflow/core/error.hpp` -> **Severity: 4.52** (Embedded: 0.0812 * Error Risk: 55.6895%)
- `rapidfuzz-3.14.3/extern/taskflow/benchmarks/hetero_traversal/graph.hpp` -> **Severity: 4.204** (Embedded: 0.0555 * Error Risk: 75.73%)
- `rapidfuzz-3.14.3/extern/taskflow/taskflow/cuda/algorithm/reduce.hpp` -> **Severity: 4.124** (Embedded: 0.0643 * Error Risk: 64.1408%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `rapidfuzz-3.14.3/extern/taskflow/taskflow/utility/stream.hpp` -> **Severity: 2140.0** (Blast Radius: 21.4 * Doc Risk: 100.0%)
- `rapidfuzz-3.14.3/extern/taskflow/docs/search-v2.js` -> **Severity: 1488.1** (Blast Radius: 14.881 * Doc Risk: 100.0%)
- `rapidfuzz-3.14.3/extern/taskflow/sandbox/seismic/video.h` -> **Severity: 1194.9** (Blast Radius: 11.949 * Doc Risk: 100.0%)
- `rapidfuzz-3.14.3/extern/taskflow/sandbox/seismic/convideo.cpp` -> **Severity: 1075.7** (Blast Radius: 10.757 * Doc Risk: 100.0%)
- `rapidfuzz-3.14.3/extern/taskflow/taskflow/core/task.hpp` -> **Severity: 1011.423** (Blast Radius: 10.771 * Doc Risk: 93.9024%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 515 literal sites + 3 sites through wrappers = 518
- **`memory_alloc`:** 127 literal sites + 8 sites through wrappers = 135

- `alloc_matrix` (function, memory_alloc, primitive): 4 call sites in 2 files -- `rapidfuzz-3.14.3/extern/taskflow/sandbox/strassen/strassen.hpp`
- `allocate_matrix` (function, memory_alloc, primitive): 1 call sites in 1 files -- `rapidfuzz-3.14.3/extern/taskflow/benchmarks/matrix_multiplication/matrix_multiplication.hpp`
- `f1` (function, debug_prints, primitive): 1 call sites in 1 files -- `rapidfuzz-3.14.3/extern/taskflow/examples/parallel_graph_pipeline.cpp`
- `f2` (function, debug_prints, primitive): 1 call sites in 1 files -- `rapidfuzz-3.14.3/extern/taskflow/examples/parallel_graph_pipeline.cpp`
- `f3` (function, debug_prints, primitive): 1 call sites in 1 files -- `rapidfuzz-3.14.3/extern/taskflow/examples/parallel_graph_pipeline.cpp`
- `init_ABC` (function, memory_alloc, via alloc_matrix): 1 call sites in 1 files -- `rapidfuzz-3.14.3/extern/taskflow/sandbox/strassen/strassen.hpp`
- `instance` (function, memory_alloc, primitive): 1 call sites in 1 files -- `rapidfuzz-3.14.3/extern/taskflow/benchmarks/thread_pool/ThreadPool.hpp`
- `strassen_tbb` (function, memory_alloc, primitive): 1 call sites in 1 files -- `rapidfuzz-3.14.3/extern/taskflow/sandbox/strassen/tbb.cpp`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 25198 call pairs -- scoped 37.3%, unique 0.4%, ambiguous 15.4%, external 46.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| cpp | 21968 | 39.3% | 0.5% | 16.1% | 44.1% |
| python | 2703 | 24.2% | 0.0% | 12.4% | 63.4% |
| javascript | 398 | 14.3% | 0.0% | 0.0% | 85.7% |
| c | 106 | 46.2% | 0.0% | 0.0% | 53.8% |
| shell | 18 | 5.6% | 0.0% | 0.0% | 94.4% |
| html | 5 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 294 source files by call graph, 196 headers by include count, 517 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `rapidfuzz-3.14.3/src/rapidfuzz/_common_py.py` | 11 | 40 | 2 |
| `rapidfuzz-3.14.3/extern/taskflow/sandbox/jacobi/main.cpp` | 5 | 14 | 9 |
| `rapidfuzz-3.14.3/extern/taskflow/sandbox/seismic/universe.cpp` | 4 | 9 | 5 |
| `rapidfuzz-3.14.3/src/rapidfuzz/cpp_common.pxd` | 4 | 80 | 7 |
| `rapidfuzz-3.14.3/src/rapidfuzz/_utils.py` | 2 (+11 possible) | 0 | 0 |

| Header | Files that include it |
|---|---|
| `rapidfuzz-3.14.3/extern/taskflow/taskflow/taskflow.hpp` | 111 |
| `rapidfuzz-3.14.3/extern/rapidfuzz-cpp/rapidfuzz/details/Range.hpp` | 22 |
| `rapidfuzz-3.14.3/extern/taskflow/taskflow/algorithm/pipeline.hpp` | 18 |
| `rapidfuzz-3.14.3/extern/rapidfuzz-cpp/rapidfuzz/details/common.hpp` | 15 |
| `rapidfuzz-3.14.3/extern/taskflow/taskflow/sycl/syclflow.hpp` | 13 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| numpy | 13 | 14 | 0 |
| pytest | 10 | 10 | 0 |
| matplotlib | 7 | 12 | 0 |
| pandas | 7 | 7 | 0 |
| hypothesis | 2 | 4 | 0 |
| packaging | 2 | 2 | 0 |
| tqdm | 2 | 2 | 0 |
| Eigen | 1 | 1 | 0 |

## APPENDIX A. STRUCTURAL SURFACE LEXICON (EQUATIONS & CONTEXT)
> **How the SAST Engine Calculates the Structural Surface Profile (Lower 0 - Higher Surface Presence 100%):**
> Most scores use a Sigmoid curve based on density (Hits / LOC) to prevent massive files from mathematically hiding their flaws. These 13 vectors are activity/content surface meters -- they describe what is present in a file, not the probability of a defect. The temporal-crucible validation record (gitgalaxy#2982, ~3,550 scanned snapshots, two repositories, pre-registered) tested the per-file-standing-risk claim to exhaustion and found it does not hold; see docs/vectors.md for the full record and gitgalaxy#2991 for the rename this drove. `risk_*` names remain the underlying column/key names for schema compatibility -- see the 'formerly' aliases below.
> 
> 1. **Complexity Load** (formerly Cognitive Load Exposure)**:** Measures the mental effort required for a developer to read and understand the file. `Density(Branches + (Flux * 2) + Async/Danger)` mitigated by `Doc Coverage`.
> 2. **Guard Balance** (formerly Error & Exception Risk Exposure)**:** Measures structural integrity and resilience against runtime errors. `Net Exposure = (Danger + Safety_Neg + Flux) - (Safety + Tests + Docs)`.
> 3. **Debt Markers** (formerly Tech Debt Exposure)**:** Measures the density of developer-annotated structural stress. `Density(TODOs [1x] + FIXMEs/Hacks [3x] + Empty Stubs [0.5x])`.
> 4. **Test Surface** (formerly Verification Risk Exposure)**:** Evaluates test coverage by comparing a function's structural complexity against the scope of the tests validating it.
> 5. **Connectivity** (formerly API Risk Exposure)**:** Measures the public surface area of a module. `Ratio(API Hits / Total Functions & Classes)`.
> 6. **Concurrency Surface** (formerly Concurrency Risk Exposure)**:** Measures the density of asynchronous operations, threading, and parallel execution logic.
> 7. **Mutation Surface** (formerly State Flux Risk Exposure)**:** Measures the frequency of data mutation and variable reassignment.
> 8. **Dead Code Surface** (formerly Commented Logic (dead code))**:** Measures the presence of abandoned, commented-out logic blocks.
> 9. **Spec Alignment** (formerly Spec Match Risk Exposure)**:** Measures how closely code aligns with formal specifications or architectural requirements.
> 10. **Historical Stability** (formerly Stability; predictive layer, promotion pending #2987)**:** Measures the recency of edits relative to the repository's entire lifespan. Part of the family the validation record actually supports as predictive -- currently ablated to zero in every scan (`GITGALAXY_DISABLE_GIT_HISTORY`, temporal-crucible#29).
> 11. **Historical Churn** (formerly Deep Churn; predictive layer, promotion pending #2987)**:** Measures the historical volatility and frequency of modification. Same predictive-layer status and ablation caveat as Historical Stability above.
> 12. **Documentation Surface** (formerly Documentation Risk Exposure)**:** Of the units extracted from a file, the weight-share a reader cannot recover from documentation -- public units count double, runtime-dynamic units count more, and a folder-level documentation umbrella shields the whole file. A ratio over units, not a density over lines; files with no extracted units have no value.
> 13. **Indentation Consistency:** Measures formatting alignment (Tabs vs. Spaces). Provided for codebase standardization context, not a functional risk.
> 
> **--- THE SECURITY & VULNERABILITY LENS ---**
> 14. **Obfuscation & Evasion Risk:** Measures the density of obfuscated logic, packed strings, and non-standard encoding.
> 15. **Logic Bomb / Sabotage Risk:** Measures condition-heavy execution leading to destructive OS, memory, or process commands.
> 16. **Injection Surface Risk Exposure:** Measures external network/I/O input flowing directly into dynamic execution contexts (XSS, SQLi, RCE).
> 17. **Memory Corruption Risk Exposure:** Measures the density of raw pointer math and manual memory allocations (Buffer Overflows, UAF).
> 18. **Credential Material** (formerly Secrets Risk Exposure)**:** Measures the presence of hardcoded credentials exposed to logs or globals.
> 
> **--- STRUCTURAL MAGNITUDE (NOT RISK) ---**
> **19. Function Magnitude (Impact Score):** Measures the physical footprint and 'heaviness' of a specific function. `((BranchHits + 1) * (Args + 1) + (0.05 * LOC)) * 10`. This is NOT a risk score.
> **20. File Magnitude (Total Impact):** Measures the total structural impact of a file. `Sum(Function Impacts) + API + Concurrency + Flux + (LOC / 50)`. This is NOT a risk score.

## AI SYSTEM INSTRUCTIONS (OUTPUT FORMAT)
> **CRITICAL TONE DIRECTIVE:** Stay in the Senior Technical Storyteller persona from Section 1. Use grounded, professional software engineering terminology (e.g., coupling, cohesion, technical debt, single responsibility) woven into a cohesive narrative -- not a dry, disconnected bullet-point audit. DO NOT use sci-fi, dramatic, or sensational jargon (e.g., 'Trojan', 'violently violates', 'parasitic', 'chimeric'). Be objective and factual, but write like you're explaining the codebase to a colleague, not filing a verdict.
> **When the user asks for an architectural review, structure your response using these directives:**
> 1. **Information Flow & Purpose (The Executive Summary):** Synthesize the overarching purpose of the codebase. Trace the information flow by analyzing the Top Dependencies ('Imports' and 'Imported By') and the Language Composition. Explain how the system's archetype drives its design, but only mention Z-Score deviations if they are highly abnormal.
> 2. **Notable Structures & Architecture:** Discuss the architecture based on the Dependency Graph. Identify the foundational load-bearers (highest inbound connections) versus the fragile orchestrators (highest outbound imports).
> 3. **Security & Vulnerabilities:** Immediately surface any critical threats flagged in the `WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)` section. If none exist, briefly confirm the repository is secure from recognized structural threats.
> 4. **Outliers & Extremes:** Focus strictly on statistical anomalies. Highlight files or directory groups with high Structural Magnitude combined with a wide Blast Radius, severe Z-Scores (Architectural Drift), or extreme spikes in individual surface vectors (like Mutation Surface or Complexity Load). Do NOT sum the surface vectors together or treat any total of them as a score -- they are independently scaled meters in different units (#3112). Ignore normal, healthy code.
> 5. **Recommended Next Steps (Refactoring for Stability):** Provide 2-3 highly specific, pragmatic suggestions focused strictly on reducing outliers. Instruct the user on how to refactor high Z-score files, decouple massive central nodes, or mitigate extreme risk exposures to stabilize the system's architecture.
