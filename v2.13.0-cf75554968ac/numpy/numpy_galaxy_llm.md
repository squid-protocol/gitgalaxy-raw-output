# ARCHITECTURAL_BRIEF: numpy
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
- **Scope:** 5415 analyzed artifact(s), 956209 LOC.
- **Load-bearing artifact:** `numpy-2.4.4/numpy/__init__.py` -- 488 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `numpy-2.4.4/numpy/_core/src/multiarray/multiarraymodule.c` -- pulls in 60 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `numpy-2.4.4/numpy/linalg/lapack_lite/f2c_d_lapack.c` at magnitude 47239.74 (structural weight, not risk).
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
| Total Artifacts | 8107 |
| Analyzed Artifacts (Scanned) | 5415 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 2692 |
| Total LOC | 956209 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 66.8% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.7991 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1627 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 7.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.686 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 236 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 1493 | 283202 | 27.6% |
| PYTHON | 1426 | 295005 | 26.3% |
| CPP | 617 | 94359 | 11.4% |
| JSON | 402 | 4613 | 7.4% |
| PLAINTEXT | 307 | 0 | 5.7% |
| MARKDOWN | 209 | 0 | 3.9% |
| FORTRAN | 166 | 2110 | 3.1% |
| YAML | 163 | 10068 | 3.0% |
| JAVASCRIPT | 151 | 30190 | 2.8% |
| ASSEMBLY | 137 | 232524 | 2.5% |
| RUST | 81 | 488 | 1.5% |
| M4 | 45 | 188 | 0.8% |
| SHELL | 36 | 836 | 0.7% |
| XML | 33 | 4 | 0.6% |
| MAKEFILE | 27 | 321 | 0.5% |
| SWIFT | 25 | 76 | 0.5% |
| JAVA | 21 | 168 | 0.4% |
| OBJECTIVE-C | 19 | 140 | 0.4% |
| HTML | 12 | 360 | 0.2% |
| BATCH | 10 | 154 | 0.2% |
| CSHARP | 8 | 62 | 0.1% |
| TYPESCRIPT | 6 | 72 | 0.1% |
| YACC | 5 | 30 | 0.1% |
| CSS | 4 | 482 | 0.1% |
| BMS | 4 | 25 | 0.1% |
| PROTO | 4 | 20 | 0.1% |
| CSV | 2 | 629 | 0.0% |
| POWERSHELL | 2 | 83 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 2 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 5412 |
| cp1252 | cp1252-fallback | 2 |
| utf-8 | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 48%, Declarative / Non-Code 12%, Parameter Forwarders Files 8%, Large Core Modules (3) 6%, Interface Declarations Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 4863 | 89.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 517 | 9.5% |
| Static: Minified & Vendor Opaque Mass | 35 | 0.6% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 2692*

**Composition by Extension & Reason:**
- `.build`: 1437x Excluded (Unsupported Extension: '.build'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rst`: 400x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 55x Unsupported Format (.undeterminable), 44x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 95x Excluded (Explicitly Denied Extension: '.png')
- `.js`: 14x Excluded (Saturation: Line 25 exceeds 500 chars), 8x Excluded (Saturation: Line 34 exceeds 500 chars), 7x Excluded (Saturation: Line 28 exceeds 500 chars)
- `.dat`: 54x Excluded (Unsupported Extension: '.dat')
- `.vala`: 48x Excluded (Unsupported Extension: '.vala')
- `.wrap`: 42x Excluded (Unsupported Extension: '.wrap')
- `.src`: 38x Excluded (Unsupported Extension: '.src')
- `.d`: 29x Excluded (Unsupported Extension: '.d'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.csv`: 14x Excluded (Static Asset Blob without Intent: 1430 LOC), 10x Excluded (Static Asset Blob without Intent: 1002 LOC), 2x Excluded (Static Asset Blob without Intent: 1630 LOC)
- `.cu`: 22x Excluded (Unsupported Extension: '.cu')
- `.ini`: 19x Excluded (Unsupported Extension: '.ini'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.pyf`: 18x Excluded (Unsupported Extension: '.pyf')
- `.options`: 15x Excluded (Unsupported Extension: '.options')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 13.7 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.9 | 26.7 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 16.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 10.5 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 11.2 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 22.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 99.8 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 49.6 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 57.4 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 15892 | 1011 | 3 | `numpy-2.4.4/numpy/_core/src/highway/hwy/ops/x86_512-inl.h` |
| cleanup | 3790 | 569 | 1 | `numpy-2.4.4/numpy/_core/tests/test_multiarray.py` |
| guards | 48526 | 1757 | 13 | `numpy-2.4.4/numpy/_core/src/highway/hwy/ops/x86_128-inl.h` |
| danger | 15354 | 1202 | 5 | `numpy-2.4.4/numpy/__init__.pyi` |
| concurrency | 1348 | 213 | 0 | `numpy-2.4.4/numpy/random/tests/test_generator_mt19937.py` |
| connectivity | 34246 | 2897 | 11 | `numpy-2.4.4/numpy/_core/tests/test_multiarray.py` |
| io | 2999 | 495 | 0 | `numpy-2.4.4/vendored-meson/meson/unittests/allplatformstests.py` |
| crypto | 18 | 17 | 0 | `numpy-2.4.4/vendored-meson/meson/mesonbuild/wrap/wrap.py` |
| ipc | 783 | 168 | 0 | `numpy-2.4.4/vendored-meson/meson/unittests/allplatformstests.py` |
| time | 164 | 34 | 0 | `numpy-2.4.4/numpy/_core/tests/test_datetime.py` |
| serialization | 274 | 80 | 0 | `numpy-2.4.4/numpy/_core/tests/test_multiarray.py` |
| regex | 1449 | 200 | 0 | `numpy-2.4.4/numpy/f2py/crackfortran.py` |
| events | 260 | 47 | 0 | `numpy-2.4.4/numpy/distutils/command/build_src.py` |
| tests | 13523 | 297 | 0 | `numpy-2.4.4/numpy/_core/tests/test_multiarray.py` |
| docs | 5893 | 798 | 2 | `numpy-2.4.4/numpy/ma/core.py` |
| debt | 5217 | 1097 | 2 | `numpy-2.4.4/numpy/__init__.pyi` |
| mutation | 294134 | 2311 | 84 | `numpy-2.4.4/numpy/linalg/lapack_lite/f2c_d_lapack.c` |
| dead_code | 10652 | 2000 | 2 | `numpy-2.4.4/numpy/_core/tests/test_multiarray.py` |
| credential | 21 | 13 | 0 | `numpy-2.4.4/vendored-meson/meson/ci/intel-scripts/cache_exclude_windows.sh` |
| threat | 95 | 21 | 0 | `numpy-2.4.4/numpy/_core/tests/test_multiarray.py` |
| ml_ai | 4635 | 869 | 2 | `numpy-2.4.4/numpy/_core/tests/test_einsum.py` |
| ui | 112 | 45 | 0 | `numpy-2.4.4/doc/source/_static/scipy-mathjax/MathJax.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `numpy-2.4.4/vendored-meson/meson/unittests/allplatformstests.py` (Hits: 158)
- `numpy-2.4.4/numpy/lib/tests/test_io.py` (Hits: 111)
- `numpy-2.4.4/vendored-meson/meson/mesonbuild/backend/ninjabackend.py` (Hits: 55)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`numpy-2.4.4/numpy/__init__.py`) — 488 inbound connections
2. **records.py** (`numpy-2.4.4/numpy/_core/records.py`) — 200 inbound connections
3. **core.py** (`numpy-2.4.4/numpy/ma/core.py`) — 200 inbound connections
4. **base.h** (`numpy-2.4.4/numpy/_core/src/highway/hwy/base.h`) — 183 inbound connections
5. **mesonlib.py** (`numpy-2.4.4/vendored-meson/meson/mesonbuild/mesonlib.py`) — 177 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **multiarraymodule.c** (`numpy-2.4.4/numpy/_core/src/multiarray/multiarraymodule.c`) — 60 outbound dependencies
2. **__init__.pyi** (`numpy-2.4.4/numpy/__init__.pyi`) — 54 outbound dependencies
3. **interpreter.py** (`numpy-2.4.4/vendored-meson/meson/mesonbuild/interpreter/interpreter.py`) — 49 outbound dependencies
4. **allplatformstests.py** (`numpy-2.4.4/vendored-meson/meson/unittests/allplatformstests.py`) — 47 outbound dependencies
5. **__init__.py** (`numpy-2.4.4/numpy/__init__.py`) — 46 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `ilaenv_` **(Many-Argument Workhorses)** (@ `numpy-2.4.4/numpy/linalg/lapack_lite/f2c_lapack.c`) -> Impact: **961.1** | LOC: 628
  * *Intent:* } /* iladlr_ */
- `genfromtxt` **(Many-Argument Workhorses)** (@ `numpy-2.4.4/numpy/lib/_npyio_impl.py`) -> Impact: **955.2** | LOC: 748
  * *Intent:* #####-------------------------------------------------------------------------- #---- --- ASCII functions --- #####-----------------------------------...
- `cgesdd_` **(Many-Argument Workhorses)** (@ `numpy-2.4.4/numpy/linalg/lapack_lite/f2c_c_lapack.c`) -> Impact: **774.5** | LOC: 2496
  * *Intent:* /* End of CGEQRF */ } /* cgeqrf_ */
- `zgesdd_` **(Many-Argument Workhorses)** (@ `numpy-2.4.4/numpy/linalg/lapack_lite/f2c_z_lapack.c`) -> Impact: **774.5** | LOC: 2508
  * *Intent:* /* End of ZGEQRF */ } /* zgeqrf_ */
- `dgesdd_` **(Many-Argument Workhorses)** (@ `numpy-2.4.4/numpy/linalg/lapack_lite/f2c_d_lapack.c`) -> Impact: **616.8** | LOC: 1730
  * *Intent:* /* End of DGEQRF */ } /* dgeqrf_ */
- `sgesdd_` **(Many-Argument Workhorses)** (@ `numpy-2.4.4/numpy/linalg/lapack_lite/f2c_s_lapack.c`) -> Impact: **616.8** | LOC: 1732
  * *Intent:* /* End of SGEQRF */ } /* sgeqrf_ */
- `dtrevc_` **(Many-Argument Workhorses)** (@ `numpy-2.4.4/numpy/linalg/lapack_lite/f2c_d_lapack.c`) -> Impact: **615.1** | LOC: 1225
  * *Intent:* /* End of DSYTRD */ } /* dsytrd_ */
- `strevc_` **(Many-Argument Workhorses)** (@ `numpy-2.4.4/numpy/linalg/lapack_lite/f2c_s_lapack.c`) -> Impact: **614.8** | LOC: 1220
  * *Intent:* /* End of SSYTRD */ } /* ssytrd_ */
- `zlatrs_` **(Many-Argument Workhorses)** (@ `numpy-2.4.4/numpy/linalg/lapack_lite/f2c_z_lapack.c`) -> Impact: **588.2** | LOC: 1164
  * *Intent:* /* End of ZLATRD */ } /* zlatrd_ */
- `clatrs_` **(Many-Argument Workhorses)** (@ `numpy-2.4.4/numpy/linalg/lapack_lite/f2c_c_lapack.c`) -> Impact: **588.1** | LOC: 1161
  * *Intent:* /* End of CLATRD */ } /* clatrd_ */

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `numpy-2.4.4/numpy/linalg/lapack_lite` | 15 | 206392.04 | 51.64% | 15.93% |
| `numpy-2.4.4/numpy/_core/src/multiarray` | 110 | 58627.12 | 35.49% | 16.32% |
| `numpy-2.4.4/numpy/_core/tests` | 68 | 40280.88 | 28.89% | 0.0% |
| `numpy-2.4.4/numpy/_core/src/highway/hwy/ops` | 18 | 27242.06 | 35.67% | 8.77% |
| `numpy-2.4.4/vendored-meson/meson/mesonbuild` | 31 | 20829.78 | 62.98% | 16.19% |
| `numpy-2.4.4/numpy/lib` | 64 | 19124.58 | 16.76% | 5.97% |
| `numpy-2.4.4/numpy/_core/src/umath` | 35 | 18204.24 | 43.33% | 13.71% |
| `numpy-2.4.4/numpy/_core` | 65 | 14447.08 | 18.96% | 6.28% |
| `numpy-2.4.4/numpy/f2py` | 35 | 14118.38 | 27.32% | 5.3% |
| `numpy-2.4.4/vendored-meson/meson/mesonbuild/backend` | 12 | 13639.3 | 68.72% | 10.07% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `numpy-2.4.4/numpy/_core/src/highway/.github/workflows/meson_build_test.yml` -> **100.0%** Exposure
- `numpy-2.4.4/numpy/_core/src/npysort/x86-simd-sort/.github/workflows/build-numpy.yml` -> **100.0%** Exposure
- `numpy-2.4.4/numpy/_core/src/npysort/x86-simd-sort/.github/workflows/c-cpp.yml` -> **100.0%** Exposure
- `numpy-2.4.4/benchmarks/benchmarks/bench_array_coercion.py` -> **100.0%** Exposure
- `numpy-2.4.4/benchmarks/benchmarks/bench_core.py` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `numpy-2.4.4/benchmarks/benchmarks/__init__.py` -> **100.0%** Exposure
- `numpy-2.4.4/benchmarks/benchmarks/bench_app.py` -> **100.0%** Exposure
- `numpy-2.4.4/benchmarks/benchmarks/bench_indexing.py` -> **100.0%** Exposure
- `numpy-2.4.4/benchmarks/benchmarks/bench_io.py` -> **100.0%** Exposure
- `numpy-2.4.4/benchmarks/benchmarks/bench_itemselection.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `numpy-2.4.4/numpy/_core/tests/test_multiarray.py` -> **595** Orphaned Functions | **10** Duplicates
- `numpy-2.4.4/numpy/ma/tests/test_core.py` -> **315** Orphaned Functions | **6** Duplicates
- `numpy-2.4.4/numpy/_core/tests/test_regression.py` -> **277** Orphaned Functions | **0** Duplicates
- `numpy-2.4.4/numpy/lib/tests/test_function_base.py` -> **238** Orphaned Functions | **9** Duplicates
- `numpy-2.4.4/numpy/_core/tests/test_numeric.py` -> **243** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `21` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `11034` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `numpy-2.4.4/numpy/linalg/lapack_lite/f2c_d_lapack.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 22.941)
- **Top Global Matches:** file_cluster_3: 22.941, file_cluster_1: 26.313, file_cluster_8: 44.435
- **Magnitude:** 47239.74 | **LOC:** 41865 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 0.106; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (93.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.4%)
- **Documentation Coverage:** 68.2% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dgesdd_` **(Many-Argument Workhorses)** (Impact: 616.8)
    * *Intent:* /* End of DGEQRF */ } /* dgeqrf_ */
  * `dtrevc_` **(Many-Argument Workhorses)** (Impact: 615.1)
    * *Intent:* /* End of DSYTRD */ } /* dsytrd_ */
  * `dbdsqr_` **(Many-Argument Workhorses)** (Impact: 533.5)
    * *Intent:* /* End of DBDSDC */ } /* dbdsdc_ */
  * `dlaqr5_` **(Many-Argument Workhorses)** (Impact: 515.9)
    * *Intent:* } /* dlaqr4_ */
  * `dlasd4_` **(Many-Argument Workhorses)** (Impact: 477.3)
    * *Intent:* /* End of DLASD3 */ } /* dlasd3_ */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8908 instances
* *State Mutation (weighted view):* 28416
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3844`, Structural Keywords (return/def/void/export) `structural_boundaries: 391`, Calls & Signatures With Arguments `args: 486`, Function Declarations `func_start: 124`
* *Risk/State:* State Mutation `state_mutation: 10600`, Commented-Out Code `dead_code: 8`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 369`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.106
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000184
  * `Imports (Out-Degree: 6):` config.h, f2c.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `numpy-2.4.4/numpy/linalg/lapack_lite/f2c_s_lapack.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 22.942)
- **Top Global Matches:** file_cluster_3: 22.942, file_cluster_1: 26.314, file_cluster_8: 44.435
- **Magnitude:** 47207.28 | **LOC:** 41692 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 0.106; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (94.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.5%)
- **Documentation Coverage:** 68.2% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sgesdd_` **(Many-Argument Workhorses)** (Impact: 616.8)
    * *Intent:* /* End of SGEQRF */ } /* sgeqrf_ */
  * `strevc_` **(Many-Argument Workhorses)** (Impact: 614.8)
    * *Intent:* /* End of SSYTRD */ } /* ssytrd_ */
  * `sbdsqr_` **(Many-Argument Workhorses)** (Impact: 533.5)
    * *Intent:* /* End of SBDSDC */ } /* sbdsdc_ */
  * `slaqr5_` **(Many-Argument Workhorses)** (Impact: 515.9)
    * *Intent:* } /* slaqr4_ */
  * `slasd4_` **(Many-Argument Workhorses)** (Impact: 477.2)
    * *Intent:* /* End of SLASD3 */ } /* slasd3_ */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8886 instances
* *State Mutation (weighted view):* 28354
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3845`, Structural Keywords (return/def/void/export) `structural_boundaries: 392`, Calls & Signatures With Arguments `args: 516`, Function Declarations `func_start: 124`
* *Risk/State:* State Mutation `state_mutation: 10582`, Commented-Out Code `dead_code: 8`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 407`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.106
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000184
  * `Imports (Out-Degree: 6):` config.h, f2c.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `numpy-2.4.4/numpy/linalg/lapack_lite/f2c_blas.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.364)
- **Top Global Matches:** file_cluster_3: 6.364, file_cluster_8: 23.204, file_cluster_6: 36.16
- **Magnitude:** 37142.98 | **LOC:** 21604 | **CtrlFlow:** 26.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **2**; blast radius 0.147; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (97.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.7%)
- **Documentation Coverage:** 68.2% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `zgemm_` **(Many-Argument Workhorses)** (Impact: 516.1)
    * *Intent:* } /* zdscal_ */
  * `cgemm_` **(Many-Argument Workhorses)** (Impact: 516.0)
    * *Intent:* } /* cdotu_ */
  * `ctrsm_` **(Many-Argument Workhorses)** (Impact: 470.0)
    * *Intent:* /* End of CTRMV . */ } /* ctrmv_ */
  * `ztrsm_` **(Many-Argument Workhorses)** (Impact: 470.0)
    * *Intent:* /* End of ZTRMV . */ } /* ztrmv_ */
  * `ctrmm_` **(Many-Argument Workhorses)** (Impact: 421.0)
    * *Intent:* } /* cswap_ */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7712 instances
* *State Mutation (weighted view):* 24234
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2953`, Structural Keywords (return/def/void/export) `structural_boundaries: 284`, Calls & Signatures With Arguments `args: 175`, Function Declarations `func_start: 84`
* *Risk/State:* State Mutation `state_mutation: 8810`, Unreferenced Definitions `unreferenced_by_name: 82`
* *Architecture:* Public / Exported Surface `api: 103`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000738
  * `Imports (Out-Degree: 4):` config.h, f2c.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `numpy-2.4.4/numpy/linalg/lapack_lite/f2c_z_lapack.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 23.261)
- **Top Global Matches:** file_cluster_1: 23.261, file_cluster_3: 26.089, file_cluster_8: 47.642
- **Magnitude:** 34522.18 | **LOC:** 29997 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.094; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (94.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.2%)
- **Documentation Coverage:** 68.2% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `zgesdd_` **(Many-Argument Workhorses)** (Impact: 774.5)
    * *Intent:* /* End of ZGEQRF */ } /* zgeqrf_ */
  * `zlatrs_` **(Many-Argument Workhorses)** (Impact: 588.2)
    * *Intent:* /* End of ZLATRD */ } /* zlatrd_ */
  * `zlaqr5_` **(Many-Argument Workhorses)** (Impact: 536.0)
    * *Intent:* } /* zlaqr4_ */
  * `zlals0_` **(Many-Argument Workhorses)** (Impact: 381.9)
    * *Intent:* /* End of ZLAHR2 */ } /* zlahr2_ */
  * `zlalsd_` **(Many-Argument Workhorses)** (Impact: 339.1)
    * *Intent:* /* End of ZLALSA */ } /* zlalsa_ */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6527 instances
* *State Mutation (weighted view):* 21912
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2480`, Structural Keywords (return/def/void/export) `structural_boundaries: 263`, Calls & Signatures With Arguments `args: 352`, Function Declarations `func_start: 84`
* *Risk/State:* State Mutation `state_mutation: 8858`, Commented-Out Code `dead_code: 6`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 294`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.094
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` config.h, f2c.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `numpy-2.4.4/numpy/linalg/lapack_lite/f2c_c_lapack.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 23.26)
- **Top Global Matches:** file_cluster_1: 23.26, file_cluster_3: 26.088, file_cluster_8: 47.641
- **Magnitude:** 34518.7 | **LOC:** 29862 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.094; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (94.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.4%)
- **Documentation Coverage:** 68.2% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cgesdd_` **(Many-Argument Workhorses)** (Impact: 774.5)
    * *Intent:* /* End of CGEQRF */ } /* cgeqrf_ */
  * `clatrs_` **(Many-Argument Workhorses)** (Impact: 588.1)
    * *Intent:* /* End of CLATRD */ } /* clatrd_ */
  * `claqr5_` **(Many-Argument Workhorses)** (Impact: 536.0)
    * *Intent:* } /* claqr4_ */
  * `clals0_` **(Many-Argument Workhorses)** (Impact: 381.6)
    * *Intent:* /* End of CLAHR2 */ } /* clahr2_ */
  * `clasr_` **(Many-Argument Workhorses)** (Impact: 339.0)
    * *Intent:* /* End of CLASET */ } /* claset_ */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6522 instances
* *State Mutation (weighted view):* 21899
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2480`, Structural Keywords (return/def/void/export) `structural_boundaries: 263`, Calls & Signatures With Arguments `args: 368`, Function Declarations `func_start: 84`
* *Risk/State:* State Mutation `state_mutation: 8855`, Commented-Out Code `dead_code: 6`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 311`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.094
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` config.h, f2c.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `numpy-2.4.4/numpy/_core/tests/test_multiarray.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.7)
- **Top Global Matches:** file_cluster_15: 9.7, file_cluster_12: 10.71, file_cluster_16: 10.854
- **Magnitude:** 7741.46 | **LOC:** 11032 | **CtrlFlow:** 6.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **40**; blast radius 0.094; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (65.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.8%), Connectivity (formerly Api Exposure) (14.1%)
- **Documentation Coverage:** 98.8095% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check` **(Many-Argument Workhorses)** (Impact: 73.0)
  * `test_ufunc_binop_interaction` **(Compute Cores)** (Impact: 55.7)
    * *Intent:* # ndarray.__rop__ always calls ufunc # ndarray.__iop__ always calls ufunc # ndarray.__op__, __rop__:...
  * `test_order_mismatch` **(Many-Argument Workhorses)** (Impact: 40.3)
    * *Intent:* # The order is the main (python side) reason that can cause # a never-copy to fail. # Prepare C-orde...
  * `test_np_argmin_argmax_keepdims` **(Many-Argument Workhorses)** (Impact: 34.9)
  * `test_argsort` **(I/O & Config Routines)** (Impact: 33.9)
    * *Intent:* # all c scalar argsorts use the same code with different types # so it suffices to run a quick check...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 10 instances
* *Amplified Cascading Flux:* 692 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 12
* *State Mutation (weighted view):* 4083
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 488`, Structural Keywords (return/def/void/export) `structural_boundaries: 1661`, Calls & Signatures With Arguments `args: 842`, Function Declarations `func_start: 820`, Class / Struct Declarations `class_start: 147`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, Process Exit, Eval & Shell Execution `high_risk_execution: 22`, State Mutation `state_mutation: 2699`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 7`, Duplicated Logic `duplicate_logic: 10`, Unreferenced Definitions `unreferenced_by_name: 595`
* *Architecture:* File & Network I/O `io: 46`, Public / Exported Surface `api: 864`, Imports & Includes `import: 53`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 284`, Documentation Blocks `doc: 18`, Test Assertions `test: 969`, Resource Cleanup (close/free/dispose) `cleanup: 206`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.094
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 26):` _testbuffer, builtins, collections.abc, contextlib, ctypes, datetime, decimal, fractions...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `numpy-2.4.4/numpy/f2py/crackfortran.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.612)
- **Top Global Matches:** file_cluster_6: 9.612, file_cluster_8: 14.368, file_cluster_4: 15.175
- **Magnitude:** 5664.1 | **LOC:** 3726 | **CtrlFlow:** 36.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **13**; blast radius 0.379; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (92.0%), Complexity Load (formerly Cognitive Load) (89.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 76.1538% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `analyzeline` **(Many-Argument Workhorses)** (Impact: 410.3)
    * *Intent:* """ Reads each line in the input file in sequence and updates global vars. Effectively reads and col...
  * `analyzevars` **(Many-Argument Workhorses)** (Impact: 233.0)
    * *Intent:* """ Sets correct dimension information for each variable/parameter """
  * `updatevars` **(Many-Argument Workhorses)** (Impact: 191.7)
    * *Intent:* """ Returns last_name, the variable name without special chars, parenthesis or dimension specifiers....
  * `vars2fortran` **(Many-Argument Workhorses)** (Impact: 158.0)
  * `readfortrancode` **(Many-Argument Workhorses)** (Impact: 157.2)
    * *Intent:* # Read fortran (77,90) code """ Read fortran codes from files and 1) Get rid of comments, line conti...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 8 instances
* *Amplified Cascading Flux:* 1030 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 3290
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 952`, Structural Keywords (return/def/void/export) `structural_boundaries: 391`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 71`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 156`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 1230`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 9`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 59`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 62`, Documentation Blocks `doc: 19`, Resource Cleanup (close/free/dispose) `cleanup: 44`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.379
  * `Betweenness (structural):` 3.2e-05 | `Closeness (structural):` 0.034069
  * `Imports (Out-Degree: 3):` .__version__, .auxfuncs, .symbolic, charset_normalizer, codecs, copy, fileinput, os...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `numpy-2.4.4/numpy/_core/src/umath/ufunc_object.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.967)
- **Top Global Matches:** file_cluster_8: 6.967, file_cluster_6: 10.943, file_cluster_4: 19.492
- **Magnitude:** 5493.32 | **LOC:** 6807 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **34**; blast radius 0.191; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.1%)
- **Documentation Coverage:** 96.9349% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PyUFunc_GeneralizedFunctionInternal` **(Many-Argument Workhorses)** (Impact: 245.0)
  * `PyUFunc_GenericReduction` **(Many-Argument Workhorses)** (Impact: 192.8)
    * *Intent:* /* * This code handles reduce, reduceat, and accumulate * (accumulate and reduce are special cases o...
  * `ufunc_generic_fastcall` **(Many-Argument Workhorses)** (Impact: 163.9)
    * *Intent:* /* * Main ufunc call implementation. * * This implementation makes use of the "fastcall" way of pass...
  * `PyUFunc_Reduceat` **(Many-Argument Workhorses)** (Impact: 162.9)
    * *Intent:* * * if indices[i+1] <= indices[i]+1 * then the result is array[indices[i]] for that value * * op.acc...
  * `PyUFunc_Accumulate` **(Many-Argument Workhorses)** (Impact: 156.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 757 instances
* *State Mutation (weighted view):* 2365
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 878`, Structural Keywords (return/def/void/export) `structural_boundaries: 329`, Calls & Signatures With Arguments `args: 208`, Function Declarations `func_start: 86`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 79`, State Mutation `state_mutation: 851`, TODO / Stub Markers `planned_debt: 17`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 57`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.191
  * `Betweenness (structural):` 9.2e-05 | `Closeness (structural):` 0.005825
  * `Imports (Out-Degree: 63):` Python.h, abstractdtypes.h, alloc.h, arrayobject.h, arraywrap.h, common.h, conversion_utils.h, convert_datatype.h...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `numpy-2.4.4/numpy/ma/core.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.939)
- **Top Global Matches:** file_cluster_12: 7.939, file_cluster_4: 8.24, file_cluster_15: 9.332
- **Magnitude:** 5383.26 | **LOC:** 8930 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **200** in-repo importer(s); it depends on **14**; blast radius 6.635; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.7%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (64.2%)
- **Documentation Coverage:** 16.954% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__new__` **(Many-Argument Workhorses)** (Impact: 173.0)
  * `var` **(Many-Argument Workhorses)** (Impact: 54.6)
  * `__getitem__` **(Many-Argument Workhorses)** (Impact: 47.8)
    * *Intent:* """ x.__getitem__(y) <==> x[y] Return the item described by i, as a masked array. """
  * `__setitem__` **(Stateful Encapsulated Methods)** (Impact: 47.4)
    * *Intent:* # setitem may put NaNs into integer arrays or occasionally overflow a # float. But this may happen i...
  * `__setmask__` **(Many-Argument Workhorses)** (Impact: 43.5)
    * *Intent:* """ Set the mask. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 828 instances
* *State Mutation (weighted view):* 2723
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 660`, Structural Keywords (return/def/void/export) `structural_boundaries: 773`, Calls & Signatures With Arguments `args: 268`, Function Declarations `func_start: 267`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 43`, State Mutation `state_mutation: 1067`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* Public / Exported Surface `api: 186`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 140`, Documentation Blocks `doc: 200`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.635
  * `Betweenness (structural):` 0.000306 | `Closeness (structural):` 0.066371
  * `Imports (Out-Degree: 16):` builtins, copy, functools, inspect, numpy, numpy._core, numpy._core.numeric, numpy._core.numerictypes...
  * `Imported By (In-Degree: 200):` (Excluded from Brief to save tokens)

### `numpy-2.4.4/vendored-meson/meson/mesonbuild/backend/ninjabackend.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.536)
- **Top Global Matches:** file_cluster_4: 8.536, file_cluster_12: 11.718, file_cluster_5: 11.798
- **Magnitude:** 5363.72 | **LOC:** 4107 | **CtrlFlow:** 28.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **33**; blast radius 0.255; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.1%)
- **Documentation Coverage:** 93.1373% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generate_single_compile` **(Many-Argument Workhorses)** (Impact: 154.8)
  * `generate_target` **(Many-Argument Workhorses)** (Impact: 112.0)
  * `generate_link` **(Many-Argument Workhorses)** (Impact: 103.6)
  * `get_rust_compiler_deps_and_args` **(Many-Argument Workhorses)** (Impact: 89.9)
  * `generate_swift_target` **(Many-Argument Workhorses)** (Impact: 59.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 877 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 2917
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 771`, Structural Keywords (return/def/void/export) `structural_boundaries: 481`, Calls & Signatures With Arguments `args: 164`, Function Declarations `func_start: 161`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 102`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 1163`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 14`
* *Architecture:* File & Network I/O `io: 55`, Public / Exported Surface `api: 154`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 119`, Documentation Blocks `doc: 18`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.255
  * `Betweenness (structural):` 3.3e-05 | `Closeness (structural):` 0.027016
  * `Imports (Out-Degree: 22):` .._typing, ..arglist, ..build, ..compilers, ..compilers.c, ..compilers.cs, ..compilers.fortran, ..compilers.rust...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `numpy-2.4.4/numpy/fft/pocketfft/pocketfft_hdronly.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.506)
- **Top Global Matches:** file_cluster_4: 7.506, file_cluster_15: 9.544, file_cluster_12: 9.978
- **Magnitude:** 4044.18 | **LOC:** 3636 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **16**; blast radius 0.188; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.5%), Guard Balance (formerly Safety Score) (78.7%)
- **Documentation Coverage:** 49.7664% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `radbg` **(Many-Argument Workhorses)** (Impact: 105.7)
  * `radfg` **(Many-Argument Workhorses)** (Impact: 100.4)
  * `passg` **(Many-Argument Workhorses)** (Impact: 81.8)
  * `exec` **(Many-Argument Workhorses)** (Impact: 56.5)
  * `general_c2r` **(Many-Argument Workhorses)** (Impact: 51.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 687 instances
* *Async & Concurrency (weighted view):* 69
* *State Mutation (weighted view):* 2141
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 584`, Structural Keywords (return/def/void/export) `structural_boundaries: 774`, Calls & Signatures With Arguments `args: 278`, Function Declarations `func_start: 195`, Class / Struct Declarations `class_start: 47`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 767`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 9`
* *Architecture:* Public / Exported Surface `api: 35`, Async & Concurrency `concurrency: 19`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 36`, Immutability (const/readonly/final) `immutability_locks: 311`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.188
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000369
  * `Imports (Out-Degree: 0):` algorithm, array, atomic, cmath, complex, condition_variable, cstdlib, functional...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `numpy-2.4.4/numpy/_core/tests/test_umath.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.39)
- **Top Global Matches:** file_cluster_12: 7.39, file_cluster_15: 7.957, file_cluster_16: 9.399
- **Magnitude:** 3974.72 | **LOC:** 4976 | **CtrlFlow:** 8.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 0.094; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (70.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.8%), Connectivity (formerly Api Exposure) (13.5%)
- **Documentation Coverage:** 96.6565% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__array_ufunc__` **(Many-Argument Workhorses)** (Impact: 55.4)
  * `test_ufunc_override_with_super` **(Compute Cores)** (Impact: 41.1)
    * *Intent:* # NOTE: this class is used in doc/source/user/basics.subclassing.rst # if you make any changes here,...
  * `test_out_wrap_subok` **(Defensive Guards)** (Impact: 32.0)
  * `test_division_int_boundary` **(Many-Argument Workhorses)** (Impact: 30.9)
  * `test_unary_spurious_fpexception` **(Many-Argument Workhorses)** (Impact: 25.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 541 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 2212
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 303`, Structural Keywords (return/def/void/export) `structural_boundaries: 804`, Calls & Signatures With Arguments `args: 380`, Function Declarations `func_start: 345`, Class / Struct Declarations `class_start: 97`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 1130`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 10`, Duplicated Logic `duplicate_logic: 14`, Unreferenced Definitions `unreferenced_by_name: 227`
* *Architecture:* Public / Exported Surface `api: 364`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 115`, Documentation Blocks `doc: 12`, Test Assertions `test: 414`, Resource Cleanup (close/free/dispose) `cleanup: 136`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.094
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 19):` cmath, collections, decimal, fnmatch, fractions, functools, inspect, itertools...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `numpy-2.4.4/doc/source/_static/scipy-mathjax/jax/output/CommonHTML/jax.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.565)
- **Top Global Matches:** file_cluster_4: 6.565, file_cluster_6: 9.256, file_cluster_15: 12.777
- **Magnitude:** 3911.9 | **LOC:** 2741 | **CtrlFlow:** 34.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.3%), Guard Balance (formerly Safety Score) (89.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `toCommonHTML` **(Compute Cores)** (Impact: 72.5)
  * `getCharList` **(Compute Cores)** (Impact: 54.3)
    * *Intent:* // // Get the list of actions for a given character in a given variant // (processing remaps, multi-...
  * `extendDelimiterH` **(Many-Argument Workhorses)** (Impact: 49.1)
  * `preTranslate` **(Compute Cores)** (Impact: 43.2)
    * *Intent:* /********************************************/
  * `extendDelimiterV` **(Many-Argument Workhorses)** (Impact: 41.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 727 instances
* *State Mutation (weighted view):* 2295
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 569`, Structural Keywords (return/def/void/export) `structural_boundaries: 407`, Calls & Signatures With Arguments `args: 144`, Function Declarations `func_start: 133`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 841`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Async & Concurrency `concurrency: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.094
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `numpy-2.4.4/vendored-meson/meson/mesonbuild/interpreter/interpreter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.184)
- **Top Global Matches:** file_cluster_4: 8.184, file_cluster_5: 10.977, file_cluster_12: 11.12
- **Magnitude:** 3851.74 | **LOC:** 3612 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **29** in-repo importer(s); it depends on **49**; blast radius 1.253; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (97.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.5%)
- **Documentation Coverage:** 96.8198% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_target` **(Many-Argument Workhorses)** (Impact: 106.7)
  * `func_configure_file` **(Many-Argument Workhorses)** (Impact: 97.1)
  * `func_custom_target` **(Many-Argument Workhorses)** (Impact: 78.4)
  * `func_project` **(Many-Argument Workhorses)** (Impact: 77.4)
  * `do_subproject` **(Many-Argument Workhorses)** (Impact: 68.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 478 instances
* *State Mutation (weighted view):* 1592
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 639`, Structural Keywords (return/def/void/export) `structural_boundaries: 453`, Calls & Signatures With Arguments `args: 155`, Function Declarations `func_start: 150`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 55`, State Mutation `state_mutation: 636`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 135`, Imports & Includes `import: 62`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 171`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.253
  * `Betweenness (structural):` 0.000895 | `Closeness (structural):` 0.032643
  * `Imports (Out-Degree: 48):` ..ast, ..backend, ..backend.backends, ..build, ..cargo, ..cmake, ..compilers, ..coredata...
  * `Imported By (In-Degree: 29):` (Excluded from Brief to save tokens)

### `numpy-2.4.4/numpy/_core/src/highway/hwy/ops/x86_128-inl.h` (C | Tier 4)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 13.019)
- **Top Global Matches:** file_cluster_0: 13.019, file_cluster_15: 14.058, file_cluster_16: 14.556
- **Magnitude:** 3741.5 | **LOC:** 14090 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **8**; blast radius 0.252; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (57.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `IsConstantRawX86Vec` **(Compute Cores)** (Impact: 56.4)
  * `InsertLane` **(Compute Cores)** (Impact: 40.1)
  * `SlideUpLanes` **(Compute Cores)** (Impact: 35.2)
  * `SlideDownLanes` **(Compute Cores)** (Impact: 35.2)
  * `ExtractLane` **(Compute Cores)** (Impact: 35.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 104
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 279`, Structural Keywords (return/def/void/export) `structural_boundaries: 4572`, Calls & Signatures With Arguments `args: 2888`, Function Declarations `func_start: 1296`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* State Mutation `state_mutation: 48`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 10`, Duplicated Logic `duplicate_logic: 10`
* *Architecture:* Public / Exported Surface `api: 72`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 58`, Documentation Blocks `doc: 128`, Immutability (const/readonly/final) `immutability_locks: 2036`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.252
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.012574
  * `Imports (Out-Degree: 4):` emmintrin.h, base.h, inside-inl.h, shared-inl.h, smmintrin.h, stdio.h, tmmintrin.h, wmmintrin.h
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `numpy-2.4.4/numpy/_core/src/multiarray/datetime.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.857)
- **Top Global Matches:** file_cluster_8: 5.857, file_cluster_6: 10.078, file_cluster_4: 18.915
- **Magnitude:** 3716.6 | **LOC:** 4376 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **16**; blast radius 0.181; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `convert_pyobject_to_timedelta` **(Many-Argument Workhorses)** (Impact: 174.2)
    * *Intent:* * Converts a PyObject * into a timedelta, in any of the forms supported * * If the units metadata is...
  * `datetime_arange` **(Many-Argument Workhorses)** (Impact: 121.6)
  * `NpyDatetime_ConvertPyDateTimeToDatetimeStruct` **(Many-Argument Workhorses)** (Impact: 110.9)
    * *Intent:* * While the C API has PyDate_* and PyDateTime_* functions, the following * implementation just asks ...
  * `convert_pyobject_to_datetime` **(Many-Argument Workhorses)** (Impact: 109.6)
    * *Intent:* * Converts a PyObject * into a datetime, in any of the forms supported. * * If the units metadata is...
  * `compute_datetime_metadata_greatest_common_divisor` **(Many-Argument Workhorses)** (Impact: 93.2)
    * *Intent:* /* * Computes the GCD of the two date-time metadata values. Raises * an exception if there is no rea...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 527 instances
* *State Mutation (weighted view):* 1627
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 657`, Structural Keywords (return/def/void/export) `structural_boundaries: 377`, Calls & Signatures With Arguments `args: 126`, Function Declarations `func_start: 68`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 573`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Public / Exported Surface `api: 51`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Immutability (const/readonly/final) `immutability_locks: 28`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.181
  * `Betweenness (structural):` 7.4e-05 | `Closeness (structural):` 0.007461
  * `Imports (Out-Degree: 24):` Python.h, _datetime.h, array_method.h, common.h, convert_datatype.h, datetime.h, datetime_strings.h, dtype_transfer.h...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `numpy-2.4.4/numpy/__init__.pyi` (PYTHON | Tier 0)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.785)
- **Top Global Matches:** file_cluster_5: 7.785, file_cluster_7: 8.998, file_cluster_12: 10.933
- **Magnitude:** 3609.92 | **LOC:** 6203 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **66** in-repo importer(s); it depends on **54**; blast radius 4.759; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Generic / Templated Code)** (Impact: 4.0)
  * `__init__` **(Generic / Templated Code)** (Impact: 4.0)
  * `std` **(Many-Argument Workhorses)** (Impact: 3.8)
  * `std` **(Many-Argument Workhorses)** (Impact: 3.8)
  * `std` **(Many-Argument Workhorses)** (Impact: 3.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 1822`, Calls & Signatures With Arguments `args: 1598`, Function Declarations `func_start: 1598`, Class / Struct Declarations `class_start: 46`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 573`, State Mutation `state_mutation: 97`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 212`
* *Architecture:* Public / Exported Surface `api: 381`, Imports & Includes `import: 59`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.759
  * `Betweenness (structural):` 0.000662 | `Closeness (structural):` 0.052103
  * `Imports (Out-Degree: 27):` ._expired_attrs_2_0, ._globals, _typeshed, abc, array, builtins, collections.abc, ctypes...
  * `Imported By (In-Degree: 66):` (Excluded from Brief to save tokens)

### `numpy-2.4.4/vendored-meson/meson/unittests/allplatformstests.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.227)
- **Top Global Matches:** file_cluster_15: 8.227, file_cluster_12: 8.543, file_cluster_4: 9.378
- **Magnitude:** 3513.94 | **LOC:** 5458 | **CtrlFlow:** 11.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **47**; blast radius 0.108; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (76.2%), Connectivity (formerly Api Exposure) (69.9%), Guard Balance (formerly Safety Score) (62.5%)
- **Documentation Coverage:** 81.9355% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_compiler_detection` **(Defensive Guards)** (Impact: 63.1)
    * *Intent:* ''' Test that automatic compiler detection and setting from the environment both work just fine. Thi...
  * `test_introspect_json_dump` **(Compute Cores)** (Impact: 60.0)
  * `test_always_prefer_c_compiler_for_asm` **(Compute Cores)** (Impact: 37.2)
  * `test_install_tag` **(Compute Cores)** (Impact: 34.7)
    * *Intent:* ## And one that doesn't #with mock.patch.object(cc_type, 'INVOKES_LINKER', False): # env.coredata.ge...
  * `test_long_output` **(Compute Cores)** (Impact: 25.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 429 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 23
* *State Mutation (weighted view):* 1816
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 461`, Structural Keywords (return/def/void/export) `structural_boundaries: 598`, Calls & Signatures With Arguments `args: 247`, Function Declarations `func_start: 236`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, Process Exit, Eval & Shell Execution `high_risk_execution: 27`, State Mutation `state_mutation: 958`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* File & Network I/O `io: 158`, Public / Exported Surface `api: 230`, Imports & Includes `import: 46`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Documentation Blocks `doc: 43`, Test Assertions `test: 831`, Resource Cleanup (close/free/dispose) `cleanup: 163`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.108
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000184
  * `Imports (Out-Degree: 30):` .baseplatformtests, .helpers, contextlib, glob, json, lxml.etree, mesonbuild, mesonbuild.build...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `numpy-2.4.4/doc/source/_static/scipy-mathjax/MathJax.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.35)
- **Top Global Matches:** file_cluster_4: 8.35, file_cluster_15: 8.656, file_cluster_10: 9.407
- **Magnitude:** 3500.3 | **LOC:** 3314 | **CtrlFlow:** 36.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (80.0%)
- **Documentation Coverage:** 95.512% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processString` **(Many-Argument Workhorses)** (Impact: 61.5)
  * `Set` **(Many-Argument Workhorses)** (Impact: 49.8)
  * `USING` **(Compute Cores)** (Impact: 48.3)
    * *Intent:* // // Create a callback from various types of data //
  * `Firefox` **(Compute Cores)** (Impact: 40.7)
  * `Clear` **(Compute Cores)** (Impact: 36.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 522 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *Async & Concurrency (weighted view):* 53
* *State Mutation (weighted view):* 1679
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 673`, Structural Keywords (return/def/void/export) `structural_boundaries: 533`, Calls & Signatures With Arguments `args: 252`, Function Declarations `func_start: 227`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 635`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* File & Network I/O `io: 2`, Async & Concurrency `concurrency: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.094
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `numpy-2.4.4/doc/source/_static/scipy-mathjax/jax/output/SVG/jax.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.855)
- **Top Global Matches:** file_cluster_4: 6.855, file_cluster_6: 9.065, file_cluster_15: 13.281
- **Magnitude:** 3472.16 | **LOC:** 2268 | **CtrlFlow:** 37.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.4%), Guard Balance (formerly Safety Score) (88.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Add` **(Many-Argument Workhorses)** (Impact: 113.3)
  * `HandleVariant` **(Many-Argument Workhorses)** (Impact: 106.0)
  * `toSVG` **(Compute Cores)** (Impact: 75.1)
  * `toSVG` **(Compute Cores)** (Impact: 56.8)
  * `SVGhandleColor` **(Compute Cores)** (Impact: 52.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 603 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 1926
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 546`, Structural Keywords (return/def/void/export) `structural_boundaries: 375`, Calls & Signatures With Arguments `args: 116`, Function Declarations `func_start: 110`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 720`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 6`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Async & Concurrency `concurrency: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.094
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `numpy-2.4.4/numpy/_core/src/multiarray/multiarraymodule.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.603)
- **Top Global Matches:** file_cluster_6: 6.603, file_cluster_4: 10.173, file_cluster_8: 16.326
- **Magnitude:** 3431.84 | **LOC:** 5304 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **38** in-repo importer(s); it depends on **60**; blast radius 0.353; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.0%), Guard Balance (formerly Safety Score) (69.2%)
- **Documentation Coverage:** 98.4% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_array_fromobject_generic` **(Many-Argument Workhorses)** (Impact: 112.2)
  * `PyArray_Where` **(Many-Argument Workhorses)** (Impact: 102.7)
    * *Intent:* /*NUMPY_API * Where */
  * `_multiarray_umath_exec` **(Compute Cores)** (Impact: 96.0)
  * `PyArray_MatrixProduct2` **(Many-Argument Workhorses)** (Impact: 76.2)
    * *Intent:* /*NUMPY_API * Numeric.matrixproduct2(a,v,out) * just like inner product but does the swapaxes stuff ...
  * `array_shares_memory_impl` **(Many-Argument Workhorses)** (Impact: 66.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 454 instances
* *State Mutation (weighted view):* 1419
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 655`, Structural Keywords (return/def/void/export) `structural_boundaries: 382`, Calls & Signatures With Arguments `args: 290`, Function Declarations `func_start: 90`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 112`, State Mutation `state_mutation: 511`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 61`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 40`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.353
  * `Betweenness (structural):` 0.000544 | `Closeness (structural):` 0.007362
  * `Imports (Out-Degree: 97):` Python.h, __multiarray_api.c, __ufunc_api.c, _datetime.h, abstractdtypes.h, alloc.h, array_assign.h, array_coercion.h...
  * `Imported By (In-Degree: 38):` (Excluded from Brief to save tokens)

### `numpy-2.4.4/numpy/_core/src/npysort/timsort.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.809)
- **Top Global Matches:** file_cluster_12: 8.809, file_cluster_4: 9.85, file_cluster_5: 10.206
- **Magnitude:** 3365.16 | **LOC:** 2927 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.099; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `npy_atry_collapse` **(Many-Argument Workhorses)** (Impact: 51.0)
  * `npy_try_collapse` **(Many-Argument Workhorses)** (Impact: 48.2)
  * `npy_acount_run` **(Many-Argument Workhorses)** (Impact: 48.2)
    * *Intent:* /* argsort */
  * `npy_count_run` **(Many-Argument Workhorses)** (Impact: 48.0)
  * `atry_collapse_` **(Many-Argument Workhorses)** (Impact: 45.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 581 instances
* *State Mutation (weighted view):* 1766
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 404`, Structural Keywords (return/def/void/export) `structural_boundaries: 441`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 105`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 98`, State Mutation `state_mutation: 604`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 46`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 54`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.099
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000184
  * `Imports (Out-Degree: 5):` cstdlib, npy_sort.h, npysort_common.h, numpy_tag.h, utility
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `numpy-2.4.4/numpy/ma/tests/test_core.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.751)
- **Top Global Matches:** file_cluster_15: 6.751, file_cluster_12: 7.964, file_cluster_11: 8.26
- **Magnitude:** 3354.86 | **LOC:** 6016 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 0.094; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (65.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.1%), Connectivity (formerly Api Exposure) (13.0%)
- **Documentation Coverage:** 99.4318% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_pickling` **(Compute Cores)** (Impact: 9.5)
    * *Intent:* # Tests pickling for dtype in (int, float, str, object): a = arange(10).astype(dtype) a.fill_value =...
  * `test_inplace_division_array_type` **(Defensive Guards)** (Impact: 9.1)
    * *Intent:* # Test of inplace division othertypes, uint8data = self._create_otherdata() with warnings.catch_warn...
  * `test_inplace_division_scalar_type` **(Defensive Guards)** (Impact: 8.9)
    * *Intent:* # Test of inplace division othertypes, uint8data = self._create_otherdata() with warnings.catch_warn...
  * `test_eq_ne_structured_extra` **(I/O & Config Routines)** (Impact: 8.7)
    * *Intent:* # ensure simple examples are symmetric and make sense. # from https://github.com/numpy/numpy/pull/85...
  * `test_ndarrayfuncs` **(Compute Cores)** (Impact: 8.0)
    * *Intent:* # test axis arg behaves the same as ndarray (including multiple axes) d = np.arange(24.0).reshape((2...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 174 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 5
* *State Mutation (weighted view):* 2026
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 546`, Calls & Signatures With Arguments `args: 361`, Function Declarations `func_start: 354`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 1678`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 315`
* *Architecture:* Public / Exported Surface `api: 355`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 118`, Documentation Blocks `doc: 3`, Test Assertions `test: 381`, Resource Cleanup (close/free/dispose) `cleanup: 31`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.094
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 16):` copy, datetime, functools, inspect, io, itertools, numpy, numpy._core.fromnumeric...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `numpy-2.4.4/vendored-meson/meson/mesonbuild/build.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.264)
- **Top Global Matches:** file_cluster_5: 8.264, file_cluster_12: 9.54, file_cluster_0: 10.579
- **Magnitude:** 3353.2 | **LOC:** 3364 | **CtrlFlow:** 25.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **71** in-repo importer(s); it depends on **31**; blast radius 1.927; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (95.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 88.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_kwargs` **(Defensive Guards)** (Impact: 91.5)
  * `post_init` **(Compute Cores)** (Impact: 64.3)
  * `process_compilers` **(Compute Cores)** (Impact: 47.0)
    * *Intent:* ''' Populate self.compilers, which is the list of compilers that this target will use for compiling ...
  * `determine_filenames` **(Compute Cores)** (Impact: 39.3)
    * *Intent:* """ See https://github.com/mesonbuild/meson/pull/417 for details. First we determine the filename te...
  * `process_files` **(Many-Argument Workhorses)** (Impact: 38.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 394 instances
* *State Mutation (weighted view):* 1350
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 517`, Structural Keywords (return/def/void/export) `structural_boundaries: 684`, Calls & Signatures With Arguments `args: 293`, Function Declarations `func_start: 291`, Class / Struct Declarations `class_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 61`, State Mutation `state_mutation: 562`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 7`, Duplicated Logic `duplicate_logic: 30`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 285`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 142`, Documentation Blocks `doc: 44`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.927
  * `Betweenness (structural):` 0.001996 | `Closeness (structural):` 0.039399
  * `Imports (Out-Degree: 21):` ._typing, .backend.backends, .compilers, .coredata, .dependencies, .environment, .interpreter.interpreter, .interpreter.interpreterobjects...
  * `Imported By (In-Degree: 71):` (Excluded from Brief to save tokens)

### `numpy-2.4.4/numpy/lib/_function_base_impl.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.856)
- **Top Global Matches:** file_cluster_4: 5.856, file_cluster_6: 9.206, file_cluster_16: 11.793
- **Magnitude:** 3247.48 | **LOC:** 5761 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **45** in-repo importer(s); it depends on **16**; blast radius 1.542; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.0%)
- **Documentation Coverage:** 50.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cov` **(Many-Argument Workhorses)** (Impact: 118.8)
  * `_quantile` **(Many-Argument Workhorses)** (Impact: 108.5)
  * `gradient` **(Many-Argument Workhorses)** (Impact: 93.4)
    * *Intent:* """ Return the gradient of an N-dimensional array. The gradient is computed using second order accur...
  * `delete` **(Many-Argument Workhorses)** (Impact: 66.8)
    * *Intent:* """ Return a new array with sub-arrays along an axis deleted. For a one dimensional array, this retu...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 50.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 554 instances
* *State Mutation (weighted view):* 1745
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 394`, Structural Keywords (return/def/void/export) `structural_boundaries: 284`, Calls & Signatures With Arguments `args: 122`, Function Declarations `func_start: 99`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 637`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 51`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.542
  * `Betweenness (structural):` 3.7e-05 | `Closeness (structural):` 0.054814
  * `Imports (Out-Degree: 21):` builtins, collections.abc, functools, numpy, numpy._core, numpy._core._multiarray_umath, numpy._core.fromnumeric, numpy._core.multiarray...
  * `Imported By (In-Degree: 45):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `numpy-2.4.4/numpy/_core/src/highway/hwy/contrib/algo/transform-inl.h` (CPP) | Magnitude: 1.26 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 108), Variable Declarations (core_var_decl: 52), Immutability (const/readonly/final) (immutability_locks: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 44)
- `numpy-2.4.4/numpy/_core/src/highway/hwy/tests/cast_test.cc` (CPP) | Magnitude: 38.48 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 156), Calls & Signatures With Arguments (args: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Preprocessor Directives & Macros (macros: 42)
- `numpy-2.4.4/numpy/_core/src/highway/hwy/tests/shift_test.cc` (CPP) | Magnitude: 296.2 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 500), Structural Keywords (return/def/void/export) (structural_boundaries: 178), Variable Declarations (core_var_decl: 176), snake_case Names (design_snake_case: 141)
- `numpy-2.4.4/vendored-meson/meson/test cases/common/138 C and CPP link/foo.cpp` (CPP) | Magnitude: 3.58 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 3), Space Indentation (indent_spaces: 3), Immutability (const/readonly/final) (immutability_locks: 2)
- `numpy-2.4.4/numpy/_core/src/highway/hwy/tests/reverse_test.cc` (CPP) | Magnitude: 146.08 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 179), Structural Keywords (return/def/void/export) (structural_boundaries: 86), Variable Declarations (core_var_decl: 58), Calls & Signatures With Arguments (args: 53)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `numpy-2.4.4/numpy/_core/src/highway/hwy/tests/minmax128_test.cc` (CPP) | Magnitude: 104.46 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 111), Variable Declarations (core_var_decl: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 30), snake_case Names (design_snake_case: 28)
- `numpy-2.4.4/numpy/_core/tests/test_arrayobject.py` (PYTHON) | Magnitude: 46.94 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Variable Declarations (core_var_decl: 23), snake_case Names (design_snake_case: 21)
- `numpy-2.4.4/numpy/_core/src/highway/hwy/tests/swizzle_block_test.cc` (CPP) | Magnitude: 119.92 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 186), Structural Keywords (return/def/void/export) (structural_boundaries: 83), Variable Declarations (core_var_decl: 62), Pointers & Addressing (pointers: 55)
- `numpy-2.4.4/numpy/polynomial/tests/test_symbol.py` (PYTHON) | Magnitude: 138.74 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 125), Structural Keywords (return/def/void/export) (structural_boundaries: 47), State Mutation (state_mutation: 42), Variable Declarations (core_var_decl: 42)
- `numpy-2.4.4/numpy/_core/src/highway/hwy/stats.h` (CPP) | Magnitude: 106.36 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 114), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Immutability (const/readonly/final) (immutability_locks: 30), Variable Declarations (core_var_decl: 30)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `numpy-2.4.4/numpy/_core/src/common/npy_hashtable.h` (CPP) | Magnitude: 15.68 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 12), Preprocessor Directives & Macros (macros: 7), Space Indentation (indent_spaces: 6), Calls & Signatures With Arguments (args: 5)
- `numpy-2.4.4/numpy/_typing/__init__.py` (PYTHON) | Magnitude: 23.98 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 160), Space Indentation (indent_spaces: 130), Imports & Includes (import: 15), Branches & Conditionals (branch: 2)
- `numpy-2.4.4/vendored-meson/meson/mesonbuild/envconfig.py` (PYTHON) | Magnitude: 302.86 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 316), Structural Keywords (return/def/void/export) (structural_boundaries: 136), Public / Exported Surface (api: 46), Calls & Signatures With Arguments (args: 44)
- `numpy-2.4.4/vendored-meson/meson/unittests/linuxcrosstests.py` (PYTHON) | Magnitude: 78.32 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 95), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Test Assertions (test: 28), Variable Declarations (core_var_decl: 28)
- `numpy-2.4.4/numpy/_core/src/multiarray/abstractdtypes.c` (C) | Magnitude: 213.82 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 294), Pointers & Addressing (pointers: 88), Branches & Conditionals (branch: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 46)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `numpy-2.4.4/numpy/tests/test_reloading.py` (PYTHON) | Magnitude: 15.68 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Imports & Includes (import: 11), Variable Declarations (core_var_decl: 11)
- `numpy-2.4.4/numpy/lib/tests/test_loadtxt.py` (PYTHON) | Magnitude: 594.52 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 631), Variable Declarations (core_var_decl: 328), snake_case Names (design_snake_case: 328), Structural Keywords (return/def/void/export) (structural_boundaries: 204)
- `numpy-2.4.4/numpy/_core/tests/test_scalar_ctors.py` (PYTHON) | Magnitude: 123.1 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 129), Structural Keywords (return/def/void/export) (structural_boundaries: 78), Variable Declarations (core_var_decl: 46), snake_case Names (design_snake_case: 46)
- `numpy-2.4.4/numpy/lib/_ufunclike_impl.py` (PYTHON) | Magnitude: 30.9 | Delta: **0.146** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `numpy-2.4.4/numpy/typing/tests/data/reveal/index_tricks.pyi` (PYTHON) | Magnitude: 0.02 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Generics & Type Parameters (generics: 28), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `numpy-2.4.4/doc/source/f2py/code/add-improved.f` (FORTRAN) | Magnitude: 12.38 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 4), State Mutation (state_mutation: 2), Branches & Conditionals (branch: 1)
- `numpy-2.4.4/numpy/f2py/tests/src/regression/lower_f2py_fortran.f90` (FORTRAN) | Magnitude: 2.78 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `numpy-2.4.4/numpy/_utils/_convertions.py` (PYTHON) | Magnitude: 12.18 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Space Indentation (indent_spaces: 6), Public / Exported Surface (api: 3), Branches & Conditionals (branch: 2)
- `numpy-2.4.4/numpy/_core/src/npysort/x86-simd-sort/tests/test-objqsort.cpp` (CPP) | Magnitude: 33.84 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Pointers & Addressing (pointers: 9), State Mutation (state_mutation: 7)
- `numpy-2.4.4/numpy/_core/src/umath/svml/linux/avx512/svml_z0_expm1_h_la.s` (ASSEMBLY) | Magnitude: 19.1 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Tab Indentation (indent_tabs: 15), Calls & Signatures With Arguments (args: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `numpy-2.4.4/vendored-meson/meson/test cases/java/9 jni/src/com/mesonbuild/JniTest.java` (JAVA) | Magnitude: 6.44 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)
- `numpy-2.4.4/numpy/_core/_add_newdocs_scalars.py` (PYTHON) | Magnitude: 68.78 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Variable Declarations (core_var_decl: 17), snake_case Names (design_snake_case: 16), State Mutation (state_mutation: 15)
- `numpy-2.4.4/numpy/_core/tests/test_simd.py` (PYTHON) | Magnitude: 1704.68 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 977), State Mutation (state_mutation: 468), Variable Declarations (core_var_decl: 441), snake_case Names (design_snake_case: 441)
- `numpy-2.4.4/numpy/_core/src/common/npy_import.h` (C) | Magnitude: 24.12 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Pointers & Addressing (pointers: 41), Preprocessor Directives & Macros (macros: 13), Documentation Blocks (doc: 8)
- `numpy-2.4.4/numpy/_core/_exceptions.py` (PYTHON) | Magnitude: 101.72 | Delta: **0.087** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 38), State Mutation (state_mutation: 27), Calls & Signatures With Arguments (args: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `numpy-2.4.4/numpy/_core/src/common/simd/neon/math.h` (C) | Magnitude: 73.92 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 227), Preprocessor Directives & Macros (macros: 110), Variable Declarations (core_var_decl: 86), snake_case Names (design_snake_case: 86)
- `numpy-2.4.4/numpy/_core/src/multiarray/conversion_utils.h` (C) | Magnitude: 30.3 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 38), Public / Exported Surface (api: 27), Calls & Signatures With Arguments (args: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 9)
- `numpy-2.4.4/vendored-meson/meson/test cases/unit/88 multiple envvars/prog.cpp` (CPP) | Magnitude: 2.18 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 6), Space Indentation (indent_spaces: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1)
- `numpy-2.4.4/vendored-meson/meson/test cases/native/9 override with exe/subprojects/sub/foobar.c` (C) | Magnitude: 3.44 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Defensive Checks (assert/try/guards) (safety: 4), Calls & Signatures With Arguments (args: 2), File & Network I/O (io: 2)
- `numpy-2.4.4/numpy/_core/src/highway/hwy/contrib/thread_pool/topology.h` (CPP) | Magnitude: 0.04 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Variable Declarations (core_var_decl: 21), snake_case Names (design_snake_case: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `numpy-2.4.4/numpy/_core/src/multiarray/calculation.h` (C) | Magnitude: 36.96 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 21), Public / Exported Surface (api: 21), Pointers & Addressing (pointers: 9), Space Indentation (indent_spaces: 3)
- `numpy-2.4.4/vendored-meson/meson/test cases/rust/28 mixed/main.cc` (CPP) | Magnitude: 1.16 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Imports & Includes (import: 1)
- `numpy-2.4.4/numpy/random/src/pcg64/pcg64.orig.c` (C) | Magnitude: 19.68 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 5), Public / Exported Surface (api: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Pointers & Addressing (pointers: 3)
- `numpy-2.4.4/numpy/_core/feature_detection_misc.h` (C) | Magnitude: 13.56 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Public / Exported Surface (api: 2), Imports & Includes (import: 1)
- `numpy-2.4.4/numpy/_core/src/common/npy_cpu_features.h` (C) | Magnitude: 22.92 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Variable Declarations (core_var_decl: 69), UPPER_CASE Names (design_upper_case: 69), Long Names (design_long_vars: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `numpy-2.4.4/vendored-meson/meson/mesonbuild/rewriter.py` (PYTHON) | Magnitude: 1346.36 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 869), Structural Keywords (return/def/void/export) (structural_boundaries: 249), Branches & Conditionals (branch: 228), State Mutation (state_mutation: 225)
- `numpy-2.4.4/doc/source/_static/scipy-mathjax/extensions/tex2jax.js` (JAVASCRIPT) | Magnitude: 386.48 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 230), State Mutation (state_mutation: 78), Branches & Conditionals (branch: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 33)
- `numpy-2.4.4/vendored-meson/meson/mesonbuild/dependencies/qt.py` (PYTHON) | Magnitude: 542.9 | Delta: **0.122** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 299), Structural Keywords (return/def/void/export) (structural_boundaries: 127), State Mutation (state_mutation: 99), Branches & Conditionals (branch: 70)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `numpy-2.4.4/vendored-meson/meson/mesonbuild/scripts/depscan.py` (PYTHON) | Magnitude: 178.84 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 147), State Mutation (state_mutation: 55), Variable Declarations (core_var_decl: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 34)
- `numpy-2.4.4/numpy/typing/tests/data/pass/shape.py` (PYTHON) | Magnitude: 0.0 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 3), Variable Declarations (core_var_decl: 3), snake_case Names (design_snake_case: 3)
- `numpy-2.4.4/numpy/_core/src/npysort/x86-simd-sort/src/avx2-emu-funcs.hpp` (CPP) | Magnitude: 185.58 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 256), Structural Keywords (return/def/void/export) (structural_boundaries: 143), Variable Declarations (core_var_decl: 72), snake_case Names (design_snake_case: 63)
- `numpy-2.4.4/numpy/dtypes.pyi` (PYTHON) | Magnitude: 308.7 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 429), Structural Keywords (return/def/void/export) (structural_boundaries: 149), Decorators, Annotations & Attributes (decorators: 139), Public / Exported Surface (api: 124)
- `numpy-2.4.4/vendored-meson/meson/mesonbuild/dependencies/platform.py` (PYTHON) | Magnitude: 55.78 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 20), State Mutation (state_mutation: 11), Branches & Conditionals (branch: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `numpy-2.4.4/vendored-meson/meson/mesonbuild/modules/rust.py` (PYTHON) | Magnitude: 407.54 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 333), State Mutation (state_mutation: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 80), Variable Declarations (core_var_decl: 68)
- `numpy-2.4.4/vendored-meson/meson/mesonbuild/cmake/fileapi.py` (PYTHON) | Magnitude: 420.54 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 233), State Mutation (state_mutation: 90), Variable Declarations (core_var_decl: 56), snake_case Names (design_snake_case: 55)
- `numpy-2.4.4/numpy/f2py/src/fortranobject.c` (C) | Magnitude: 1240.66 | Delta: **0.138** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 989), Branches & Conditionals (branch: 231), Pointers & Addressing (pointers: 231), State Mutation (state_mutation: 187)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `numpy-2.4.4/doc/Makefile` (MAKEFILE) | Magnitude: 46.58 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 99), Print / Console Output (debug_prints: 37), Function Declarations (func_start: 24), File & Network I/O (io: 19)
- `numpy-2.4.4/numpy/random/_mt19937.pyi` (PYTHON) | Magnitude: 17.14 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Space Indentation (indent_spaces: 11), Public / Exported Surface (api: 7), Calls & Signatures With Arguments (args: 5)
- `numpy-2.4.4/numpy/_core/src/umath/_struct_ufunc_tests.c` (C) | Magnitude: 66.32 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 103), State Mutation (state_mutation: 25), Pointers & Addressing (pointers: 23), Variable Declarations (core_var_decl: 16)
- `numpy-2.4.4/numpy/f2py/use_rules.py` (PYTHON) | Magnitude: 71.96 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Branches & Conditionals (branch: 15), State Mutation (state_mutation: 15), Variable Declarations (core_var_decl: 12)
- `numpy-2.4.4/vendored-meson/meson/ci/ciimage/opensuse/install.sh` (SHELL) | Magnitude: 0.57 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 8), File & Network I/O (io: 6), FIXME / HACK Markers (fragile_debt: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `numpy-2.4.4/vendored-meson/meson/mesonbuild/modules/wayland.py` (PYTHON) | Magnitude: 124.56 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 102), Structural Keywords (return/def/void/export) (structural_boundaries: 39), State Mutation (state_mutation: 24), Variable Declarations (core_var_decl: 23)
- `numpy-2.4.4/numpy/_core/src/highway/hwy/contrib/math/math_tan_test.cc` (CPP) | Magnitude: 2.42 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 337), Variable Declarations (core_var_decl: 113), snake_case Names (design_snake_case: 102), Immutability (const/readonly/final) (immutability_locks: 87)
- `numpy-2.4.4/vendored-meson/meson/mesonbuild/backend/vs2012backend.py` (PYTHON) | Magnitude: 35.7 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 15), State Mutation (state_mutation: 8), Branches & Conditionals (branch: 7)
- `numpy-2.4.4/vendored-meson/meson/mesonbuild/backend/vs2013backend.py` (PYTHON) | Magnitude: 35.7 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 15), State Mutation (state_mutation: 8), Branches & Conditionals (branch: 7)
- `numpy-2.4.4/vendored-meson/meson/mesonbuild/backend/vs2015backend.py` (PYTHON) | Magnitude: 35.7 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 15), State Mutation (state_mutation: 8), Branches & Conditionals (branch: 7)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `numpy-2.4.4/numpy/__init__.py` -> **Severity: 0.445** (Bridge: 0.0059 * Flux: 75.0509%)
- `numpy-2.4.4/numpy/distutils/fcompiler/__init__.py` -> **Severity: 0.312** (Bridge: 0.0031 * Flux: 100.0%)
- `numpy-2.4.4/vendored-meson/meson/mesonbuild/compilers/c.py` -> **Severity: 0.305** (Bridge: 0.003 * Flux: 100.0%)
- `numpy-2.4.4/vendored-meson/meson/mesonbuild/build.py` -> **Severity: 0.2** (Bridge: 0.002 * Flux: 100.0%)
- `numpy-2.4.4/vendored-meson/meson/mesonbuild/utils/universal.py` -> **Severity: 0.157** (Bridge: 0.0016 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `numpy-2.4.4/numpy/ma/core.py` -> **Severity: 5.622** (Embedded: 0.0664 * Error Risk: 84.7091%)
- `numpy-2.4.4/numpy/_core/records.py` -> **Severity: 5.306** (Embedded: 0.0663 * Error Risk: 80.0172%)
- `numpy-2.4.4/numpy/_core/numeric.py` -> **Severity: 5.189** (Embedded: 0.0649 * Error Risk: 80.0001%)
- `numpy-2.4.4/numpy/_core/function_base.py` -> **Severity: 5.019** (Embedded: 0.061 * Error Risk: 82.2435%)
- `numpy-2.4.4/numpy/lib/_npyio_impl.py` -> **Severity: 4.886** (Embedded: 0.0597 * Error Risk: 81.8671%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `numpy-2.4.4/numpy/__init__.py` -> **Severity: 1544.429** (Blast Radius: 21.622 * Doc Risk: 71.4286%)
- `numpy-2.4.4/numpy/_utils/_convertions.py` -> **Severity: 1040.7** (Blast Radius: 10.407 * Doc Risk: 100.0%)
- `numpy-2.4.4/vendored-meson/meson/mesonbuild/mlog.py` -> **Severity: 842.478** (Blast Radius: 8.723 * Doc Risk: 96.5812%)
- `numpy-2.4.4/numpy/_core/src/highway/hwy/base.h` -> **Severity: 737.2** (Blast Radius: 7.372 * Doc Risk: 100.0%)
- `numpy-2.4.4/numpy/_utils/__init__.py` -> **Severity: 708.12** (Blast Radius: 11.802 * Doc Risk: 60.0%)

- **Mainframe skeleton completeness:** n/a (no channel has facts) (mean channel ratio; channel table in the audit report, section 7). Top missing inputs: none.

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 2180 literal sites + 34 sites through wrappers = 2214
- **`memory_alloc`:** 138 literal sites + 3 sites through wrappers = 141
- **`panics_and_aborts`:** 3344 literal sites + 105 sites through wrappers = 3449

- `assert_poly_almost_equal` (function, panics_and_aborts, primitive): 72 call sites in 1 files -- `numpy-2.4.4/numpy/polynomial/tests/test_classes.py`
- `verbose_git` (function, panics_and_aborts, primitive): 15 call sites in 1 files -- `numpy-2.4.4/vendored-meson/meson/mesonbuild/wrap/wrap.py`
- `f1` (function, debug_prints, primitive): 4 call sites in 2 files -- `numpy-2.4.4/doc/source/f2py/code/extcallback.f`
- `func2` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `numpy-2.4.4/numpy/_core/tests/test_errstate.py`
- `subprocess_call` (function, debug_prints, primitive): 4 call sites in 1 files -- `numpy-2.4.4/vendored-meson/meson/run_tests.py`
- `__failed_to_detect_linker` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `numpy-2.4.4/vendored-meson/meson/mesonbuild/linkers/detect.py`
- `_kind_name` (function, panics_and_aborts, primitive): 3 call sites in 2 files -- `numpy-2.4.4/numpy/_core/_dtype.py`
- `_swap_direction` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `numpy-2.4.4/numpy/fft/_pocketfft.py`
- `alexandria_visit` (function, debug_prints, primitive): 3 call sites in 3 files -- `numpy-2.4.4/vendored-meson/meson/test cases/unit/17 prebuilt shared/alexandria.c`
- `PrintValue` (function, debug_prints, primitive): 2 call sites in 2 files -- `numpy-2.4.4/numpy/_core/src/highway/hwy/print.h`
- `aligned_alloc` (function, memory_alloc, primitive): 2 call sites in 1 files -- `numpy-2.4.4/numpy/fft/pocketfft/pocketfft_hdronly.h`
- `cmTestFunc` (function, debug_prints, primitive): 2 call sites in 2 files -- `numpy-2.4.4/vendored-meson/meson/test cases/cmake/28 include directories/subprojects/cmTest/src/cmTest.c`
*(+23 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 149708 call pairs -- scoped 38.5%, unique 1.7%, ambiguous 20.3%, external 39.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 81324 | 45.7% | 0.0% | 23.8% | 30.5% |
| cpp | 40919 | 35.1% | 0.9% | 26.7% | 37.3% |
| c | 21252 | 28.5% | 9.9% | 0.2% | 61.4% |
| javascript | 5717 | 0.8% | 0.0% | 0.1% | 99.1% |
| shell | 264 | 6.1% | 0.0% | 0.0% | 93.9% |
| rust | 120 | 22.5% | 0.0% | 4.2% | 73.3% |
| fortran | 51 | 23.5% | 2.0% | 23.5% | 51.0% |
| java | 28 | 32.1% | 0.0% | 14.3% | 53.6% |
| csharp | 12 | 16.7% | 16.7% | 0.0% | 66.7% |
| objective-c | 10 | 20.0% | 0.0% | 10.0% | 70.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 2830 source files by call graph, 629 headers by include count, 1956 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `numpy-2.4.4/vendored-meson/meson/mesonbuild/utils/universal.py` | 143 (+82 possible) | 447 | 593 |
| `numpy-2.4.4/vendored-meson/meson/mesonbuild/arglist.py` | 121 (+22 possible) | 253 | 153 |
| `numpy-2.4.4/numpy/__init__.pyi` | 94 (+175 possible) | 260 | 59 |
| `numpy-2.4.4/vendored-meson/meson/mesonbuild/options.py` | 93 (+60 possible) | 270 | 377 |
| `numpy-2.4.4/vendored-meson/meson/run_project_tests.py` | 75 (+10 possible) | 183 | 77 |

| Header | Files that include it |
|---|---|
| `numpy-2.4.4/vendored-meson/meson/test cases/common/149 dotinclude/stdio.h` | 236 |
| `numpy-2.4.4/numpy/_core/src/highway/hwy/foreach_target.h` | 106 |
| `numpy-2.4.4/numpy/_core/src/highway/hwy/highway.h` | 104 |
| `numpy-2.4.4/numpy/_core/src/highway/hwy/base.h` | 85 |
| `numpy-2.4.4/numpy/_core/include/numpy/arrayobject.h` | 72 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 163 | 163 | 0 |
| typing_extensions | 88 | 88 | 0 |
| glib | 45 | 164 | 36 |
| _typeshed | 32 | 32 | 0 |
| zlib | 18 | 19 | 1 |
| setuptools | 11 | 12 | 0 |
| hypothesis | 7 | 14 | 0 |
| QObject | 6 | 6 | 0 |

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
