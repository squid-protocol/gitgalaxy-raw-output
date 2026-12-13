# ARCHITECTURAL_BRIEF: scipy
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
- **Scope:** 3928 analyzed artifact(s), 908257 LOC.
- **Load-bearing artifact:** `scipy-1.17.1/subprojects/xsf/include/xsf/config.h` -- 241 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `scipy-1.17.1/subprojects/boost_math/math/include/boost/math/tools/rational.hpp` -- pulls in 119 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `scipy-1.17.1/subprojects/xsf/include/xsf/specfun/specfun.h` at magnitude 11728.3 (structural weight, not risk).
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
| Total Artifacts | 4973 |
| Analyzed Artifacts (Scanned) | 3928 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1045 |
| Total LOC | 908257 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 79.0% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.8303 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1642 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 17.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 5.5631 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 228 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 1316 | 332030 | 33.5% |
| CPP | 1305 | 365870 | 33.2% |
| C | 649 | 155724 | 16.5% |
| PLAINTEXT | 219 | 82 | 5.6% |
| JAVASCRIPT | 144 | 30119 | 3.7% |
| FORTRAN | 93 | 20031 | 2.4% |
| MARKDOWN | 76 | 0 | 1.9% |
| JSON | 45 | 519 | 1.1% |
| YAML | 32 | 1703 | 0.8% |
| SHELL | 17 | 448 | 0.4% |
| MAKEFILE | 7 | 262 | 0.2% |
| XML | 7 | 0 | 0.2% |
| M4 | 4 | 252 | 0.1% |
| MATLAB | 4 | 76 | 0.1% |
| CSS | 2 | 89 | 0.1% |
| HTML | 2 | 23 | 0.1% |
| BATCH | 2 | 39 | 0.1% |
| BMS | 1 | 1 | 0.0% |
| OBJECTIVE-C | 1 | 18 | 0.0% |
| NIX | 1 | 62 | 0.0% |
| CSHARP | 1 | 909 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 3927 |
| utf-8 | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Many-Argument Workhorses Files 20%, Declarative / Non-Code 17%, Data / Markup / Trivial 15%, Large Core Modules (3) 13%, Parameter Forwarders Files 12%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 3602 | 91.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 273 | 7.0% |
| Static: Minified & Vendor Opaque Mass | 53 | 1.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1045*

**Composition by Extension & Reason:**
- `.rst`: 347x Excluded (Unsupported Extension: '.rst')
- `.npz`: 141x Excluded (Unsupported Extension: '.npz')
- `.mat`: 113x Excluded (Unsupported Extension: '.mat')
- `.build`: 101x Excluded (Unsupported Extension: '.build')
- `.js`: 14x Excluded (Saturation: Line 25 exceeds 500 chars), 8x Excluded (Saturation: Line 34 exceeds 500 chars), 7x Excluded (Saturation: Line 28 exceeds 500 chars)
- `.sav`: 47x Excluded (Unsupported Extension: '.sav')
- `no_extension`: 31x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 7x Unsupported Format (.undeterminable), 1x Excluded (Machine-Generated Source Code Signature: 4 LOC)
- `.dat`: 26x Excluded (Unsupported Extension: '.dat')
- `.txt`: 2x Excluded (Lexical Monotony: High structural repetition detected in 6631 LOC), 2x Excluded (Lexical Monotony: High structural repetition detected in 2305 LOC), 1x Excluded (Machine-Generated Source Code Signature: 7 LOC)
- `.wav`: 22x Excluded (Explicitly Denied Extension: '.wav')
- `.src`: 18x Excluded (Unsupported Extension: '.src')
- `.arff`: 16x Excluded (Unsupported Extension: '.arff')
- `.png`: 15x Excluded (Explicitly Denied Extension: '.png')
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 125 LOC), 1x Excluded (Saturation: Line 75 exceeds 500 chars), 1x Excluded (Saturation: Line 41 exceeds 500 chars)
- `.toml`: 11x Excluded (Unsupported Extension: '.toml')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 33.8 | 33.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.5 | 52.2 | 60.2 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 13.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 25.0 | 2.3 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 15.1 | 6.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 52.2 | 69.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 1.9 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 49.6 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 66.1 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 29095 | 1466 | 14 | `scipy-1.17.1/subprojects/boost_math/math/include/boost/math/special_functions/lanczos.hpp` |
| cleanup | 5300 | 726 | 2 | `scipy-1.17.1/scipy/stats/tests/test_stats.py` |
| guards | 66477 | 2440 | 44 | `scipy-1.17.1/subprojects/highs/extern/catch.hpp` |
| danger | 10740 | 1149 | 6 | `scipy-1.17.1/subprojects/highs/highs/highspy/highs.py` |
| concurrency | 871 | 182 | 0 | `scipy-1.17.1/scipy/_lib/pocketfft/pocketfft_hdronly.h` |
| connectivity | 33259 | 2474 | 19 | `scipy-1.17.1/scipy/stats/tests/test_distributions.py` |
| io | 1378 | 153 | 0 | `scipy-1.17.1/scipy/odr/odrpack/d_odr.f` |
| crypto | 2 | 1 | 0 | `scipy-1.17.1/tools/write_release_and_log.py` |
| ipc | 103 | 34 | 0 | `scipy-1.17.1/tools/lint.py` |
| time | 129 | 38 | 0 | `scipy-1.17.1/benchmarks/benchmarks/optimize.py` |
| serialization | 274 | 35 | 0 | `scipy-1.17.1/scipy/odr/odrpack/d_odr.f` |
| regex | 663 | 81 | 0 | `scipy-1.17.1/doc/source/_static/scipy-mathjax/extensions/TeX/mhchem3/mhchem.js` |
| events | 252 | 44 | 0 | `scipy-1.17.1/scipy/io/_fast_matrix_market/fast_matrix_market/include/fast_matrix_market/read_body.hpp` |
| tests | 19298 | 389 | 0 | `scipy-1.17.1/scipy/stats/tests/test_distributions.py` |
| docs | 8277 | 1365 | 5 | `scipy-1.17.1/scipy/special/cython_special.pyx` |
| debt | 5286 | 794 | 2 | `scipy-1.17.1/subprojects/highs/highs/highspy/_core/__init__.pyi` |
| mutation | 461456 | 2978 | 281 | `scipy-1.17.1/scipy/integrate/_lebedev.py` |
| dead_code | 17282 | 1525 | 8 | `scipy-1.17.1/scipy/stats/tests/test_distributions.py` |
| credential | 103 | 1 | 0 | `scipy-1.17.1/tools/wheels/upload_wheels.sh` |
| threat | 63 | 11 | 0 | `scipy-1.17.1/scipy/io/tests/test_netcdf.py` |
| ml_ai | 9075 | 1397 | 5 | `scipy-1.17.1/subprojects/xsf/include/xsf/amos/amos.h` |
| ui | 57 | 19 | 0 | `scipy-1.17.1/doc/source/_static/scipy-mathjax/MathJax.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `scipy-1.17.1/scipy/odr/odrpack/d_odr.f` (Hits: 372)
- `scipy-1.17.1/scipy/odr/odrpack/d_test.f` (Hits: 81)
- `scipy-1.17.1/scipy/io/_netcdf.py` (Hits: 35)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **config.h** (`scipy-1.17.1/subprojects/xsf/include/xsf/config.h`) — 241 inbound connections
2. **config.hpp** (`scipy-1.17.1/subprojects/boost_math/math/include/boost/math/tools/config.hpp`) — 180 inbound connections
3. **_array_api.py** (`scipy-1.17.1/scipy/_lib/_array_api.py`) — 178 inbound connections
4. **error.c** (`scipy-1.17.1/scipy/_lib/unuran/unuran/src/utils/error.c`) — 151 inbound connections
5. **unur_source.h** (`scipy-1.17.1/scipy/_lib/unuran/unuran/src/unur_source.h`) — 145 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **rational.hpp** (`scipy-1.17.1/subprojects/boost_math/math/include/boost/math/tools/rational.hpp`) — 119 outbound dependencies
2. **special_functions.hpp** (`scipy-1.17.1/subprojects/boost_math/math/include/boost/math/special_functions.hpp`) — 66 outbound dependencies
3. **catch.hpp** (`scipy-1.17.1/subprojects/highs/extern/catch.hpp`) — 54 outbound dependencies
4. **stringparser.c** (`scipy-1.17.1/scipy/_lib/unuran/unuran/src/parser/stringparser.c`) — 53 outbound dependencies
5. **xsf_wrappers.cpp** (`scipy-1.17.1/scipy/special/xsf_wrappers.cpp`) — 49 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_unur_str_par_set` **(Many-Argument Workhorses)** (@ `scipy-1.17.1/scipy/_lib/unuran/unuran/src/parser/stringparser_lists.h`) -> Impact: **1306.5** | LOC: 1087
  * *Intent:* } /* end of _unur_str_par_new() */ /*---------------------------------------------------------------------------*/
- `trlib_krylov_min_internal` **(Many-Argument Workhorses)** (@ `scipy-1.17.1/scipy/optimize/_trlib/trlib_krylov.c`) -> Impact: **1198.1** | LOC: 656
- `lsoda` **(Many-Argument Workhorses)** (@ `scipy-1.17.1/scipy/integrate/src/lsoda.c`) -> Impact: **933.6** | LOC: 714
  * *Intent:* * @param itol Tolerance type indicator (1-4). * @param rtol Relative tolerance array. * @param atol Absolute tolerance array. * @param itask Task indi...
- `writeGlpsolSolution` **(Many-Argument Workhorses)** (@ `scipy-1.17.1/subprojects/highs/highs/lp_data/HighsModelUtils.cpp`) -> Impact: **669.0** | LOC: 661
- `trlib_tri_factor_min` **(Many-Argument Workhorses)** (@ `scipy-1.17.1/scipy/optimize/_trlib/trlib_tri_factor.c`) -> Impact: **660.6** | LOC: 390
- `zvode` **(Many-Argument Workhorses)** (@ `scipy-1.17.1/scipy/integrate/src/zvode.c`) -> Impact: **648.4** | LOC: 691
  * *Intent:* * @param itask Task indicator (1-5) * @param istate State flag (input/output) * @param iopt Optional input flag * @param zwork Complex work array * @p...
- `preproc` **(Many-Argument Workhorses)** (@ `scipy-1.17.1/scipy/_lib/pyprima/pyprima/src/pyprima/common/preproc.py`) -> Impact: **605.7** | LOC: 258
- `fppola` **(Many-Argument Workhorses)** (@ `scipy-1.17.1/scipy/interpolate/fitpack/fppola.f`) -> Impact: **602.5** | LOC: 840
- `writeMps` **(Many-Argument Workhorses)** (@ `scipy-1.17.1/subprojects/highs/highs/io/HMPSIO.cpp`) -> Impact: **600.4** | LOC: 407
- `dvode` **(Many-Argument Workhorses)** (@ `scipy-1.17.1/scipy/integrate/src/vode.c`) -> Impact: **600.3** | LOC: 641
  * *Intent:* * @param rtol Relative tolerance * @param atol Absolute tolerance * @param itask Task indicator (1-5) * @param istate State flag (input/output) * @par...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `scipy-1.17.1/scipy/sparse/linalg/_dsolve/SuperLU/SRC` | 195 | 63534.66 | 57.15% | 23.24% |
| `scipy-1.17.1/scipy/stats` | 72 | 48389.04 | 39.93% | 10.6% |
| `scipy-1.17.1/scipy/optimize` | 74 | 37723.06 | 42.46% | 7.15% |
| `scipy-1.17.1/scipy/stats/tests` | 41 | 32479.88 | 30.95% | 0.0% |
| `scipy-1.17.1/scipy/interpolate/fitpack` | 87 | 29688.02 | 67.65% | 25.61% |
| `scipy-1.17.1/scipy/_lib/unuran/unuran/src/methods` | 156 | 29438.46 | 23.1% | 7.56% |
| `scipy-1.17.1/subprojects/qhull_r/libqhull_r` | 30 | 27078.06 | 37.18% | 18.24% |
| `scipy-1.17.1/subprojects/highs/highs/mip` | 56 | 22481.52 | 47.17% | 24.33% |
| `scipy-1.17.1/scipy/integrate` | 20 | 22189.08 | 47.07% | 7.61% |
| `scipy-1.17.1/subprojects/highs/highs/lp_data` | 36 | 20839.8 | 33.6% | 21.3% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `scipy-1.17.1/benchmarks/benchmarks/ndimage_interpolation.py` -> **100.0%** Exposure
- `scipy-1.17.1/scipy/spatial/_qhull.pyi` -> **100.0%** Exposure
- `scipy-1.17.1/scipy/special/cython_special.pxd` -> **100.0%** Exposure
- `scipy-1.17.1/scipy/stats/_unuran/unuran_wrapper.pyi` -> **100.0%** Exposure
- `scipy-1.17.1/subprojects/highs/highs/highspy/_core/__init__.pyi` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `scipy-1.17.1/benchmarks/benchmarks/cluster.py` -> **100.0%** Exposure
- `scipy-1.17.1/benchmarks/benchmarks/cluster_hierarchy_disjoint_set.py` -> **100.0%** Exposure
- `scipy-1.17.1/benchmarks/benchmarks/common.py` -> **100.0%** Exposure
- `scipy-1.17.1/benchmarks/benchmarks/cutest/calfun.py` -> **100.0%** Exposure
- `scipy-1.17.1/benchmarks/benchmarks/cutest/dfovec.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `scipy-1.17.1/subprojects/highs/extern/catch.hpp` -> **501** Orphaned Functions | **26** Duplicates
- `scipy-1.17.1/scipy/stats/tests/test_stats.py` -> **466** Orphaned Functions | **4** Duplicates
- `scipy-1.17.1/scipy/stats/tests/test_distributions.py` -> **412** Orphaned Functions | **7** Duplicates
- `scipy-1.17.1/scipy/special/tests/test_basic.py` -> **341** Orphaned Functions | **0** Duplicates
- `scipy-1.17.1/scipy/special/xsf_wrappers.cpp` -> **259** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `scipy-1.17.1/tools/wheels/upload_wheels.sh` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `24` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `13357` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `scipy-1.17.1/subprojects/xsf/include/xsf/specfun/specfun.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.681)
- **Top Global Matches:** file_cluster_3: 6.681, file_cluster_8: 19.114, file_cluster_6: 32.029
- **Magnitude:** 11728.3 | **LOC:** 6197 | **CtrlFlow:** 29.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **2**; blast radius 0.215; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (96.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cv0` **(Many-Argument Workhorses)** (Impact: 268.9)
  * `hygfz` **(Many-Argument Workhorses)** (Impact: 265.1)
  * `mtu12` **(Many-Argument Workhorses)** (Impact: 199.4)
  * `fcoef` **(Many-Argument Workhorses)** (Impact: 198.4)
  * `rmn2sp` **(Many-Argument Workhorses)** (Impact: 118.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2578 instances
* *State Mutation (weighted view):* 7861
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1169`, Structural Keywords (return/def/void/export) `structural_boundaries: 345`, Calls & Signatures With Arguments `args: 187`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2705`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Immutability (const/readonly/final) `immutability_locks: 57`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.215
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00234
  * `Imports (Out-Degree: 1):` config.h, memory
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `scipy-1.17.1/subprojects/xsf/include/xsf/amos/amos.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 20.931)
- **Top Global Matches:** file_cluster_3: 20.931, file_cluster_1: 27.774, file_cluster_8: 42.545
- **Magnitude:** 9154.56 | **LOC:** 6595 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 0.184; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (94.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (54.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unk2` **(Many-Argument Workhorses)** (Impact: 289.5)
  * `unk1` **(Many-Argument Workhorses)** (Impact: 231.0)
  * `bknu` **(Many-Argument Workhorses)** (Impact: 228.5)
  * `unhj` **(Many-Argument Workhorses)** (Impact: 195.4)
  * `besh` **(Many-Argument Workhorses)** (Impact: 165.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1988 instances
* *State Mutation (weighted view):* 6237
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 754`, Structural Keywords (return/def/void/export) `structural_boundaries: 293`, Calls & Signatures With Arguments `args: 98`, Function Declarations `func_start: 29`
* *Risk/State:* State Mutation `state_mutation: 2261`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 20`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.184
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001875
  * `Imports (Out-Degree: 0):` complex, math.h, memory, stdlib.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `scipy-1.17.1/scipy/integrate/__quadpack.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 11.857)
- **Top Global Matches:** file_cluster_3: 11.857, file_cluster_8: 14.005, file_cluster_6: 26.424
- **Magnitude:** 7347.18 | **LOC:** 6857 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 0.167; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (94.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dqawoe` **(Many-Argument Workhorses)** (Impact: 403.5)
  * `dqagpe` **(Many-Argument Workhorses)** (Impact: 402.6)
  * `dqagie` **(Many-Argument Workhorses)** (Impact: 285.5)
    * *Intent:* // Constants static const double uflow = 2.2250738585072014e-308; /* np.finfo(np.float64).tiny */ st...
  * `dqagse` **(Many-Argument Workhorses)** (Impact: 273.2)
  * `dqawfe` **(Many-Argument Workhorses)** (Impact: 189.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1391 instances
* *State Mutation (weighted view):* 4533
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 436`, Structural Keywords (return/def/void/export) `structural_boundaries: 139`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 26`
* *Risk/State:* State Mutation `state_mutation: 1751`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 232`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.167
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000255
  * `Imports (Out-Degree: 2):` __quadpack.h, math.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `scipy-1.17.1/scipy/stats/_continuous_distns.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 10.81)
- **Top Global Matches:** file_cluster_16: 10.81, file_cluster_15: 12.026, file_cluster_12: 12.777
- **Magnitude:** 7277.0 | **LOC:** 12544 | **CtrlFlow:** 9.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **25**; blast radius 0.234; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.8%), Complexity Load (formerly Cognitive Load) (81.4%), Guard Balance (formerly Safety Score) (75.4%)
- **Documentation Coverage:** 96.3997% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fit` **(Many-Argument Workhorses)** (Impact: 122.8)
  * `fit` **(Many-Argument Workhorses)** (Impact: 90.5)
    * *Intent:* # Summary of the strategy: # # 1) If the scale and location are fixed, return the shape according # ...
  * `_rvs_scalar` **(Many-Argument Workhorses)** (Impact: 71.3)
    * *Intent:* # following [2], the quasi-pdf is used instead of the pdf for the # generation of rvs invert_res = F...
  * `fit` **(Many-Argument Workhorses)** (Impact: 65.5)
  * `fit` **(Many-Argument Workhorses)** (Impact: 55.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 705 instances
* *State Mutation (weighted view):* 3100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 432`, Structural Keywords (return/def/void/export) `structural_boundaries: 2633`, Calls & Signatures With Arguments `args: 1275`, Function Declarations `func_start: 1180`, Class / Struct Declarations `class_start: 111`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 1690`, Commented-Out Code `dead_code: 7`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 126`
* *Architecture:* Public / Exported Surface `api: 276`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 41`, Resource Cleanup (close/free/dispose) `cleanup: 25`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.234
  * `Betweenness (structural):` 0.000137 | `Closeness (structural):` 0.017024
  * `Imports (Out-Degree: 28):` ._censored_data, ._constants, ._distn_infrastructure, ._ksstats, ._stats, ._tukeylambda_stats, collections.abc, ctypes...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `scipy-1.17.1/scipy/special/cdflib.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.418)
- **Top Global Matches:** file_cluster_8: 5.418, file_cluster_6: 15.979, file_cluster_3: 20.676
- **Magnitude:** 6731.06 | **LOC:** 5785 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.096; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bratio` **(Many-Argument Workhorses)** (Impact: 232.0)
  * `gratio` **(Many-Argument Workhorses)** (Impact: 215.0)
  * `gaminv` **(Many-Argument Workhorses)** (Impact: 202.1)
  * `dinvr` **(Many-Argument Workhorses)** (Impact: 120.1)
  * `dzror` **(Compute Cores)** (Impact: 73.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1426 instances
* *State Mutation (weighted view):* 4402
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 800`, Structural Keywords (return/def/void/export) `structural_boundaries: 605`, Calls & Signatures With Arguments `args: 128`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 66`
* *Risk/State:* State Mutation `state_mutation: 1550`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 62`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.096
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` cdflib.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scipy-1.17.1/subprojects/highs/extern/catch.hpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 10.55)
- **Top Global Matches:** file_cluster_15: 10.55, file_cluster_11: 11.448, file_cluster_0: 11.663
- **Magnitude:** 6205.48 | **LOC:** 18862 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **54**; blast radius 1.173; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (96.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ConsoleAssertionPrinter` **(Many-Argument Workhorses)** (Impact: 67.4)
  * `makeCommandLineParser` **(Compute Cores)** (Impact: 65.9)
  * `XmlEncode::encodeTo` **(Compute Cores)** (Impact: 65.6)
  * `Capturer::Capturer` **(Many-Argument Workhorses)** (Impact: 58.9)
  * `XmlReporter::assertionEnded` **(Compute Cores)** (Impact: 40.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 476 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Manual Memory Allocation (weighted view):* 33
* *State Mutation (weighted view):* 1807
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1124`, Structural Keywords (return/def/void/export) `structural_boundaries: 4449`, Calls & Signatures With Arguments `args: 2086`, Function Declarations `func_start: 1295`, Class / Struct Declarations `class_start: 444`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 855`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 6`, Duplicated Logic `duplicate_logic: 26`, Unreferenced Definitions `unreferenced_by_name: 501`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 124`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 293`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 536`, Documentation Blocks `doc: 10`, Test Assertions `test: 315`, Immutability (const/readonly/final) `immutability_locks: 2105`, Resource Cleanup (close/free/dispose) `cleanup: 32`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.173
  * `Betweenness (structural):` 0.000739 | `Closeness (structural):` 0.020615
  * `Imports (Out-Degree: 4):` AfxWin.h, TargetConditionals.h, algorithm, log.h, atomic, cassert, cctype, cerrno...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `scipy-1.17.1/subprojects/highs/highs/presolve/HPresolve.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.22)
- **Top Global Matches:** file_cluster_6: 7.22, file_cluster_8: 10.597, file_cluster_4: 14.665
- **Magnitude:** 6044.32 | **LOC:** 7482 | **CtrlFlow:** 32.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **26**; blast radius 0.12; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `HPresolve::rowPresolve` **(Many-Argument Workhorses)** (Impact: 390.9)
  * `HPresolve::detectParallelRowsAndCols` **(Many-Argument Workhorses)** (Impact: 347.3)
  * `HPresolve::computeColBounds` **(Many-Argument Workhorses)** (Impact: 184.0)
  * `HPresolve::dominatedColumns` **(Compute Cores)** (Impact: 158.4)
  * `HPresolve::sparsify` **(Compute Cores)** (Impact: 138.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 790 instances
* *State Mutation (weighted view):* 2486
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1408`, Structural Keywords (return/def/void/export) `structural_boundaries: 490`, Calls & Signatures With Arguments `args: 321`, Function Declarations `func_start: 120`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 906`, Commented-Out Code `dead_code: 72`, TODO / Stub Markers `planned_debt: 10`, Unreferenced Definitions `unreferenced_by_name: 112`
* *Architecture:* Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 143`, Immutability (const/readonly/final) `immutability_locks: 183`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.12
  * `Betweenness (structural):` 0.000155 | `Closeness (structural):` 0.011971
  * `Imports (Out-Degree: 50):` pdqsort.h, Highs.h, algorithm, atomic, cmath, HighsIO.h, limits, HConst.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `scipy-1.17.1/scipy/odr/odrpack/d_odr.f` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.767)
- **Top Global Matches:** file_cluster_3: 6.767, file_cluster_8: 21.75, file_cluster_6: 34.606
- **Magnitude:** 5968.22 | **LOC:** 10986 | **CtrlFlow:** 22.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.137; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.6%), Complexity Load (formerly Cognitive Load) (71.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DODMN` **(I/O & Config Routines)** (Impact: 183.3)
    * *Intent:* *DODMN
  * `DODPC1` **(I/O & Config Routines)** (Impact: 163.1)
    * *Intent:* *DODPC1
  * `DODPC3` **(I/O & Config Routines)** (Impact: 123.2)
    * *Intent:* *DODPC3
  * `DODCHK` **(I/O & Config Routines)** (Impact: 103.1)
    * *Intent:* *DODCHK
  * `DSOLVE` **(Many-Argument Workhorses)** (Impact: 89.1)
    * *Intent:* *DSOLVE
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1179 instances
* *State Mutation (weighted view):* 3753
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1244`, Structural Keywords (return/def/void/export) `structural_boundaries: 464`, Calls & Signatures With Arguments `args: 98`, Function Declarations `func_start: 53`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 1395`
* *Architecture:* File & Network I/O `io: 372`, Public / Exported Surface `api: 50`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.137
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000255
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `scipy-1.17.1/scipy/stats/tests/test_stats.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.858)
- **Top Global Matches:** file_cluster_15: 8.858, file_cluster_13: 9.698, file_cluster_12: 9.9
- **Magnitude:** 5941.3 | **LOC:** 9490 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **26**; blast radius 0.096; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (65.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (40.1%), Connectivity (formerly Api Exposure) (14.0%)
- **Documentation Coverage:** 98.2843% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wkq` **(Compute Cores)** (Impact: 32.6)
    * *Intent:* # Trivial quadratic implementation, all parameters mandatory
  * `check_power_divergence` **(Many-Argument Workhorses)** (Impact: 22.6)
  * `test_kendalltau` **(I/O & Config Routines)** (Impact: 21.0)
    * *Intent:* # W.II.E. Tabulate X against X, using BIG as a case weight. The values # should appear on the diagon...
  * `test_weightedtau_vs_quadratic` **(Compute Cores)** (Impact: 18.9)
    * *Intent:* # Trivial quadratic implementation, all parameters mandatory def wkq(x, y, rank, weigher, add): tot ...
  * `check_equal_xmean` **(Many-Argument Workhorses)** (Impact: 17.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 366 instances
* *State Mutation (weighted view):* 3297
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 181`, Structural Keywords (return/def/void/export) `structural_boundaries: 1081`, Calls & Signatures With Arguments `args: 612`, Function Declarations `func_start: 609`, Class / Struct Declarations `class_start: 64`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 2565`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 466`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 662`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 97`, Documentation Blocks `doc: 27`, Test Assertions `test: 977`, Resource Cleanup (close/free/dispose) `cleanup: 239`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.096
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 20):` .common_tests, collections, contextlib, hypothesis, hypothesis.extra.numpy, itertools, math, numpy...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scipy-1.17.1/scipy/stats/_stats_py.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.785)
- **Top Global Matches:** file_cluster_4: 5.785, file_cluster_16: 8.879, file_cluster_15: 9.548
- **Magnitude:** 5683.28 | **LOC:** 10841 | **CtrlFlow:** 22.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **40** in-repo importer(s); it depends on **24**; blast radius 0.713; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.2%), Complexity Load (formerly Cognitive Load) (56.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 62.6984% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_xp_mean` **(Many-Argument Workhorses)** (Impact: 89.3)
  * `pearsonr` **(Many-Argument Workhorses)** (Impact: 74.4)
    * *Intent:* # Missing special.betainc on torch
  * `spearmanr` **(Many-Argument Workhorses)** (Impact: 71.8)
  * `kendalltau` **(Many-Argument Workhorses)** (Impact: 71.2)
  * `ttest_ind` **(Many-Argument Workhorses)** (Impact: 62.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 979 instances
* *State Mutation (weighted view):* 3284
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 545`, Structural Keywords (return/def/void/export) `structural_boundaries: 465`, Calls & Signatures With Arguments `args: 187`, Function Declarations `func_start: 153`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 1326`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 101`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 60`, Resource Cleanup (close/free/dispose) `cleanup: 29`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.713
  * `Betweenness (structural):` 0.000785 | `Closeness (structural):` 0.020711
  * `Imports (Out-Degree: 27):` ._axis_nan_policy, ._binomtest, ._mstats_basic, ._resampling, ._stats, ._stats_mstats_common, ._stats_pythran, .distributions...
  * `Imported By (In-Degree: 40):` (Excluded from Brief to save tokens)

### `scipy-1.17.1/scipy/integrate/_lebedev.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.748)
- **Top Global Matches:** file_cluster_8: 7.748, file_cluster_6: 17.89, file_cluster_3: 20.116
- **Magnitude:** 5670.32 | **LOC:** 5454 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 0.178; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (50.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_lebedev_sphere` **(Many-Argument Workhorses)** (Impact: 69.0)
    * *Intent:* # getLebedevSphere # @author Rob Parrish, The Sherrill Group, CCMST Georgia Tech # @email robparrish...
  * `get_lebedev_recurrence_points` **(Many-Argument Workhorses)** (Impact: 32.3)
  * `lebedev_rule` **(I/O & Config Routines)** (Impact: 5.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 217 instances
* *State Mutation (weighted view):* 5457
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 5023`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.178
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.020373
  * `Imports (Out-Degree: 1):` numpy, scipy._lib._array_api
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `scipy-1.17.1/scipy/optimize/__minpack.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 14.006)
- **Top Global Matches:** file_cluster_3: 14.006, file_cluster_8: 35.102, file_cluster_1: 35.478
- **Magnitude:** 5633.66 | **LOC:** 4379 | **CtrlFlow:** 30.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 0.167; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (96.2%), Complexity Load (formerly Cognitive Load) (84.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LMSTR` **(Many-Argument Workhorses)** (Impact: 418.9)
  * `LMDIF` **(Many-Argument Workhorses)** (Impact: 393.5)
  * `LMDER` **(Many-Argument Workhorses)** (Impact: 392.9)
  * `HYBRD` **(Many-Argument Workhorses)** (Impact: 368.1)
  * `HYBRJ` **(Many-Argument Workhorses)** (Impact: 339.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 978 instances
* *State Mutation (weighted view):* 2966
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 468`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 17`
* *Risk/State:* State Mutation `state_mutation: 1010`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 166`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.167
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000255
  * `Imports (Out-Degree: 2):` __minpack.h, math.h, stdlib.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `scipy-1.17.1/scipy/stats/tests/test_distributions.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.564)
- **Top Global Matches:** file_cluster_15: 8.564, file_cluster_13: 9.48, file_cluster_11: 9.676
- **Magnitude:** 5524.46 | **LOC:** 10484 | **CtrlFlow:** 2.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **26**; blast radius 0.096; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (59.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (39.8%), Connectivity (formerly Api Exposure) (14.0%)
- **Documentation Coverage:** 97.1793% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_fit` **(Many-Argument Workhorses)** (Impact: 25.6)
  * `test_fit_mm` **(Many-Argument Workhorses)** (Impact: 24.0)
  * `_assert_less_or_close_loglike` **(Stateful Encapsulated Methods)** (Impact: 16.3)
  * `test_pdf_nolan_samples` **(Many-Argument Workhorses)** (Impact: 15.8)
  * `test_fit_MLE_comp_optimizer` **(Many-Argument Workhorses)** (Impact: 13.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 251 instances
* *State Mutation (weighted view):* 2677
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 156`, Structural Keywords (return/def/void/export) `structural_boundaries: 1180`, Calls & Signatures With Arguments `args: 797`, Function Declarations `func_start: 748`, Class / Struct Declarations `class_start: 126`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 2175`, Commented-Out Code `dead_code: 115`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 7`, Unreferenced Definitions `unreferenced_by_name: 412`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 843`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 183`, Documentation Blocks `doc: 29`, Test Assertions `test: 981`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 53`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.096
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 23):` .test_discrete_basic, itertools, json, numpy, numpy.lib.recfunctions, numpy.testing, os, pathlib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scipy-1.17.1/scipy/stats/_distribution_infrastructure.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.833)
- **Top Global Matches:** file_cluster_16: 7.833, file_cluster_12: 8.179, file_cluster_15: 9.076
- **Magnitude:** 4910.94 | **LOC:** 5819 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **31** in-repo importer(s); it depends on **18**; blast radius 0.599; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.0%), Guard Balance (formerly Safety Score) (84.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 98.308% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `plot` **(Many-Argument Workhorses)** (Impact: 97.7)
    * *Intent:* ### Convenience
  * `filtered` **(Many-Argument Workhorses)** (Impact: 80.1)
  * `_set_invalid_nan` **(Compute Cores)** (Impact: 54.6)
    * *Intent:* # Wrapper for input / output validation and standardization of distribution # functions that accept ...
  * `_moment_central_dispatch` **(Stateful Encapsulated Methods)** (Impact: 39.6)
  * `_make_distribution_rv_generic` **(Stateful Encapsulated Methods)** (Impact: 39.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 687 instances
* *State Mutation (weighted view):* 2465
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 453`, Structural Keywords (return/def/void/export) `structural_boundaries: 954`, Calls & Signatures With Arguments `args: 450`, Function Declarations `func_start: 433`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 1091`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 12`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 9`
* *Architecture:* Public / Exported Surface `api: 126`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.599
  * `Betweenness (structural):` 0.000489 | `Closeness (structural):` 0.022292
  * `Imports (Out-Degree: 16):` abc, functools, inspect, math, matplotlib.pyplot, numpy, scipy, scipy._lib._array_api...
  * `Imported By (In-Degree: 31):` (Excluded from Brief to save tokens)

### `scipy-1.17.1/subprojects/qhull_r/libqhull_r/merge_r.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.157)
- **Top Global Matches:** file_cluster_6: 6.157, file_cluster_8: 12.084, file_cluster_4: 13.102
- **Magnitude:** 4471.9 | **LOC:** 5591 | **CtrlFlow:** 26.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 0.155; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.0%), Complexity Load (formerly Cognitive Load) (75.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `qh_test_nonsimplicial_merge` **(Many-Argument Workhorses)** (Impact: 178.5)
    * *Intent:* */
  * `qh_mergefacet` **(Many-Argument Workhorses)** (Impact: 163.5)
    * *Intent:* */
  * `qh_all_merges` **(Many-Argument Workhorses)** (Impact: 105.5)
    * *Intent:* */
  * `qh_renamevertex` **(Many-Argument Workhorses)** (Impact: 83.2)
    * *Intent:* */
  * `qh_appendmergeset` **(Many-Argument Workhorses)** (Impact: 80.7)
    * *Intent:* */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 627 instances
* *State Mutation (weighted view):* 1982
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 722`, Structural Keywords (return/def/void/export) `structural_boundaries: 191`, Calls & Signatures With Arguments `args: 234`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 728`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 92`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 22`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.155
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001721
  * `Imports (Out-Degree: 12):` qhull_ra.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `scipy-1.17.1/scipy/sparse/tests/test_base.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.904)
- **Top Global Matches:** file_cluster_15: 6.904, file_cluster_16: 8.128, file_cluster_12: 8.568
- **Magnitude:** 4467.34 | **LOC:** 5909 | **CtrlFlow:** 8.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **19**; blast radius 0.123; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (70.4%), Guard Balance (formerly Safety Score) (69.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.5%)
- **Documentation Coverage:** 98.3494% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `with_64bit_maxval_limit` **(Many-Argument Workhorses)** (Impact: 60.7)
  * `test_slicing_3` **(Compute Cores)** (Impact: 32.9)
  * `test_minmax_axis` **(I/O & Config Routines)** (Impact: 29.1)
  * `test_argmax` **(Compute Cores)** (Impact: 24.0)
  * `sparse_test_class` **(Many-Argument Workhorses)** (Impact: 24.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 452 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 2478
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 360`, Structural Keywords (return/def/void/export) `structural_boundaries: 779`, Calls & Signatures With Arguments `args: 360`, Function Declarations `func_start: 358`, Class / Struct Declarations `class_start: 46`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 1574`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 23`
* *Architecture:* Public / Exported Surface `api: 353`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 177`, Documentation Blocks `doc: 14`, Test Assertions `test: 306`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 105`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.123
  * `Betweenness (structural):` 7e-06 | `Closeness (structural):` 0.000255
  * `Imports (Out-Degree: 14):` contextlib, functools, itertools, numpy, numpy.exceptions, numpy.testing, operator, pickle...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `scipy-1.17.1/subprojects/qhull_r/libqhull_r/io_r.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.86)
- **Top Global Matches:** file_cluster_6: 6.86, file_cluster_8: 10.954, file_cluster_4: 14.385
- **Magnitude:** 4434.7 | **LOC:** 4129 | **CtrlFlow:** 33.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **1**; blast radius 0.188; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `qh_printbegin` **(Many-Argument Workhorses)** (Impact: 338.3)
    * *Intent:* */
  * `qh_readpoints` **(Many-Argument Workhorses)** (Impact: 307.9)
    * *Intent:* */
  * `qh_printafacet` **(Many-Argument Workhorses)** (Impact: 170.4)
    * *Intent:* */
  * `qh_printfacetheader` **(Many-Argument Workhorses)** (Impact: 140.8)
    * *Intent:* */
  * `qh_printfacets` **(Many-Argument Workhorses)** (Impact: 106.8)
    * *Intent:* */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 550 instances
* *State Mutation (weighted view):* 1700
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 786`, Structural Keywords (return/def/void/export) `structural_boundaries: 186`, Calls & Signatures With Arguments `args: 110`, Function Declarations `func_start: 72`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 600`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 72`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Immutability (const/readonly/final) `immutability_locks: 25`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.188
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002152
  * `Imports (Out-Degree: 13):` qhull_ra.h
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `scipy-1.17.1/scipy/optimize/__lbfgsb.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.93)
- **Top Global Matches:** file_cluster_3: 7.93, file_cluster_8: 18.11, file_cluster_6: 30.937
- **Magnitude:** 4212.38 | **LOC:** 3768 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 0.279; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (93.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cauchy` **(Many-Argument Workhorses)** (Impact: 329.0)
  * `mainlb` **(Many-Argument Workhorses)** (Impact: 267.4)
  * `subsm` **(Many-Argument Workhorses)** (Impact: 224.1)
  * `lnsrlb` **(Many-Argument Workhorses)** (Impact: 202.3)
  * `dcsrch` **(Many-Argument Workhorses)** (Impact: 186.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 722 instances
* *State Mutation (weighted view):* 2307
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 316`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 863`, Commented-Out Code `dead_code: 21`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.279
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000255
  * `Imports (Out-Degree: 2):` __lbfgsb.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `scipy-1.17.1/scipy/_lib/pocketfft/pocketfft_hdronly.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.506)
- **Top Global Matches:** file_cluster_4: 7.506, file_cluster_15: 9.544, file_cluster_12: 9.978
- **Magnitude:** 4044.18 | **LOC:** 3636 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **16**; blast radius 0.198; role: Pure Producer (Foundation)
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
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.198
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000509
  * `Imports (Out-Degree: 0):` algorithm, array, atomic, cmath, complex, condition_variable, cstdlib, functional...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `scipy-1.17.1/subprojects/highs/highs/simplex/HEkk.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.219)
- **Top Global Matches:** file_cluster_4: 7.219, file_cluster_6: 8.115, file_cluster_15: 14.078
- **Magnitude:** 3991.84 | **LOC:** 4369 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **11**; blast radius 0.277; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.5%), Debt Markers (formerly Tech Debt) (94.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `HEkk::proofOfPrimalInfeasibility` **(Many-Argument Workhorses)** (Impact: 105.7)
  * `HEkk::initialiseBound` **(Many-Argument Workhorses)** (Impact: 82.3)
  * `HEkk::initialiseCost` **(Many-Argument Workhorses)** (Impact: 66.4)
  * `HEkk::returnFromSolve` **(Defensive Guards)** (Impact: 60.8)
  * `HEkk::updateDualSteepestEdgeWeights` **(Many-Argument Workhorses)** (Impact: 60.2)
    * *Intent:* // Update the DSE weights
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 683 instances
* *State Mutation (weighted view):* 2427
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 686`, Structural Keywords (return/def/void/export) `structural_boundaries: 174`, Calls & Signatures With Arguments `args: 124`, Function Declarations `func_start: 130`
* *Risk/State:* State Mutation `state_mutation: 1061`, Commented-Out Code `dead_code: 38`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 121`
* *Architecture:* Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 97`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 272`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.277
  * `Betweenness (structural):` 0.000989 | `Closeness (structural):` 0.015243
  * `Imports (Out-Degree: 30):` HighsLpSolverObject.h, HighsLpUtils.h, HighsModelUtils.h, HighsSolutionDebug.h, HighsParallel.h, HEkk.h, HEkkDual.h, HEkkPrimal.h...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `scipy-1.17.1/subprojects/highs/highs/lp_data/HighsLpUtils.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.181)
- **Top Global Matches:** file_cluster_6: 6.181, file_cluster_4: 9.768, file_cluster_8: 15.943
- **Magnitude:** 3990.6 | **LOC:** 3770 | **CtrlFlow:** 23.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **13**; blast radius 0.184; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.7%), Guard Balance (formerly Safety Score) (73.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readSolutionFile` **(Many-Argument Workhorses)** (Impact: 222.6)
  * `getSubVectorsTranspose` **(Many-Argument Workhorses)** (Impact: 138.5)
  * `lpDimensionsOk` **(Many-Argument Workhorses)** (Impact: 100.1)
  * `assessLpPrimalSolution` **(Many-Argument Workhorses)** (Impact: 95.0)
    * *Intent:* // Determine validity, primal feasibility and (when relevant) integer // feasibility of a solution
  * `assessSemiVariables` **(Many-Argument Workhorses)** (Impact: 89.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 574 instances
* *State Mutation (weighted view):* 1849
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 659`, Structural Keywords (return/def/void/export) `structural_boundaries: 207`, Calls & Signatures With Arguments `args: 111`, Function Declarations `func_start: 77`
* *Risk/State:* State Mutation `state_mutation: 701`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 39`
* *Architecture:* File & Network I/O `io: 11`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 97`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 338`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.184
  * `Betweenness (structural):` 4.9e-05 | `Closeness (structural):` 0.014729
  * `Imports (Out-Degree: 21):` HConfig.h, algorithm, cassert, Filereader.h, HMPSIO.h, HighsIO.h, HighsLpUtils.h, HighsModelUtils.h...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `scipy-1.17.1/scipy/linalg/_matfuncs_expm.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.311)
- **Top Global Matches:** file_cluster_8: 11.311, file_cluster_3: 13.472, file_cluster_6: 23.729
- **Magnitude:** 3913.18 | **LOC:** 2384 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 0.198; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (96.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pick_pade_structure_z` **(Many-Argument Workhorses)** (Impact: 123.3)
  * `pick_pade_structure_c` **(Many-Argument Workhorses)** (Impact: 123.2)
  * `pick_pade_structure_s` **(Many-Argument Workhorses)** (Impact: 122.8)
    * *Intent:* /******************************************************************************* *******************...
  * `pick_pade_structure_d` **(Many-Argument Workhorses)** (Impact: 122.8)
  * `pade_UV_calc_c` **(Many-Argument Workhorses)** (Impact: 106.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 880 instances
* *State Mutation (weighted view):* 2830
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 378`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 133`, Function Declarations `func_start: 20`
* *Risk/State:* State Mutation `state_mutation: 1070`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 40`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.198
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.000255
  * `Imports (Out-Degree: 7):` _matfuncs_expm.h, complex.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `scipy-1.17.1/doc/source/_static/scipy-mathjax/jax/output/CommonHTML/jax.js` (JAVASCRIPT | Tier 2)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.096
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scipy-1.17.1/scipy/stats/_multivariate.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.89)
- **Top Global Matches:** file_cluster_16: 6.89, file_cluster_15: 7.501, file_cluster_12: 8.86
- **Magnitude:** 3889.98 | **LOC:** 8050 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **19**; blast radius 0.287; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (92.2%), Guard Balance (formerly Safety Score) (82.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 51.1156% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_process_parameters` **(Many-Argument Workhorses)** (Impact: 65.5)
    * *Intent:* """ Infer dimensionality from mean or covariance matrices. Handle defaults. Ensure conformality. Par...
  * `_process_parameters` **(Many-Argument Workhorses)** (Impact: 52.4)
    * *Intent:* """ Infer dimensionality from mean or covariance matrices. Handle defaults. Ensure compatible dimens...
  * `_process_parameters_psd` **(Many-Argument Workhorses)** (Impact: 51.9)
    * *Intent:* # Try to infer dimensionality if dim is None: if mean is None: if cov is None: dim = 1 else: cov = n...
  * `_process_parameters` **(Many-Argument Workhorses)** (Impact: 49.9)
    * *Intent:* """ Infer dimensionality from location array and shape matrix, handle defaults, and ensure compatibl...
  * `_process_quantiles` **(Stateful Encapsulated Methods)** (Impact: 23.8)
    * *Intent:* """ Adjust quantiles array so that last axis labels the components of each data point. """
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 475 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 1976
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 325`, Structural Keywords (return/def/void/export) `structural_boundaries: 668`, Calls & Signatures With Arguments `args: 309`, Function Declarations `func_start: 309`, Class / Struct Declarations `class_start: 39`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 1026`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 33`
* *Architecture:* Public / Exported Surface `api: 205`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 163`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.287
  * `Betweenness (structural):` 0.000207 | `Closeness (structural):` 0.020002
  * `Imports (Out-Degree: 18):` ._continuous_distns, ._covariance, ._discrete_distns, ._morestats, ._qmvnt, ._rcont, math, numpy...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `scipy-1.17.1/scipy/optimize/_optimize.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.326)
- **Top Global Matches:** file_cluster_6: 5.326, file_cluster_4: 7.865, file_cluster_16: 16.071
- **Magnitude:** 3829.14 | **LOC:** 4170 | **CtrlFlow:** 24.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **58** in-repo importer(s); it depends on **13**; blast radius 2.034; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.8%), Complexity Load (formerly Cognitive Load) (74.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 78.7611% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_minimize_neldermead` **(Many-Argument Workhorses)** (Impact: 249.7)
  * `_minimize_powell` **(Many-Argument Workhorses)** (Impact: 169.1)
  * `_minimize_newtoncg` **(Many-Argument Workhorses)** (Impact: 120.9)
  * `_minimize_bfgs` **(Many-Argument Workhorses)** (Impact: 113.7)
  * `_minimize_scalar_bounded` **(Many-Argument Workhorses)** (Impact: 106.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 637 instances
* *State Mutation (weighted view):* 2035
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 371`, Structural Keywords (return/def/void/export) `structural_boundaries: 239`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 761`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 46`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 35`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.034
  * `Betweenness (structural):` 0.001026 | `Closeness (structural):` 0.0313
  * `Imports (Out-Degree: 12):` ._linesearch, ._numdiff, math, numpy, scipy._lib, scipy._lib._array_api, scipy._lib._util, scipy.linalg...
  * `Imported By (In-Degree: 58):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `scipy-1.17.1/subprojects/boost_math/math/include/boost/math/tools/detail/rational_horner3_7.hpp` (CPP) | Magnitude: 0.16 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 128), State Mutation (state_mutation: 84), Structural Keywords (return/def/void/export) (structural_boundaries: 55), Immutability (const/readonly/final) (immutability_locks: 32)
- `scipy-1.17.1/subprojects/boost_math/math/include/boost/math/tools/test_value.hpp` (CPP) | Magnitude: 0.01 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Preprocessor Directives & Macros (macros: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Immutability (const/readonly/final) (immutability_locks: 11)
- `scipy-1.17.1/subprojects/boost_math/math/include/boost/math/ccmath/fmax.hpp` (CPP) | Magnitude: 30.4 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Branches & Conditionals (branch: 9), Immutability (const/readonly/final) (immutability_locks: 7)
- `scipy-1.17.1/subprojects/boost_math/math/include/boost/math/ccmath/fmin.hpp` (CPP) | Magnitude: 30.4 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Branches & Conditionals (branch: 9), Immutability (const/readonly/final) (immutability_locks: 7)
- `scipy-1.17.1/subprojects/boost_math/math/include/boost/math/ccmath/ilogb.hpp` (CPP) | Magnitude: 17.08 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Space Indentation (indent_spaces: 15), Branches & Conditionals (branch: 5), Imports & Includes (import: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `scipy-1.17.1/subprojects/highs/highs/mip/HighsGFkSolve.cpp` (CPP) | Magnitude: 118.28 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), State Mutation (state_mutation: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Calls & Signatures With Arguments (args: 16)
- `scipy-1.17.1/scipy/_lib/array_api_compat/tests/test_copies_or_views.py` (PYTHON) | Magnitude: 27.52 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), State Mutation (state_mutation: 15), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `scipy-1.17.1/subprojects/highs/highs/mip/HighsSearch.h` (CPP) | Magnitude: 53.32 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 138), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Immutability (const/readonly/final) (immutability_locks: 30), Calls & Signatures With Arguments (args: 26)
- `scipy-1.17.1/scipy/linalg/tests/test_cythonized_array_utils.py` (PYTHON) | Magnitude: 118.9 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Variable Declarations (core_var_decl: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 36), State Mutation (state_mutation: 36)
- `scipy-1.17.1/scipy/_lib/tests/test_doccer.py` (PYTHON) | Magnitude: 53.84 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Variable Declarations (core_var_decl: 22), snake_case Names (design_snake_case: 21)
- `scipy-1.17.1/scipy/stats/tests/test_kdeoth.py` (PYTHON) | Magnitude: 403.24 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 412), Variable Declarations (core_var_decl: 315), snake_case Names (design_snake_case: 315), State Mutation (state_mutation: 250)
- `scipy-1.17.1/scipy/_lib/array_api_extra/tests/test_version.py` (PYTHON) | Magnitude: 2.18 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Imports & Includes (import: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `scipy-1.17.1/scipy/special/_precompute/lambertw.py` (PYTHON) | Magnitude: 62.36 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Variable Declarations (core_var_decl: 26), snake_case Names (design_snake_case: 26), State Mutation (state_mutation: 25)
- `scipy-1.17.1/scipy/optimize/tests/test_linesearch.py` (PYTHON) | Magnitude: 364.72 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 233), State Mutation (state_mutation: 84), Structural Keywords (return/def/void/export) (structural_boundaries: 83), Variable Declarations (core_var_decl: 75)
- `scipy-1.17.1/scipy/_lib/array_api_extra/tests/conftest.py` (PYTHON) | Magnitude: 146.08 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 108), Structural Keywords (return/def/void/export) (structural_boundaries: 65), Variable Declarations (core_var_decl: 28), Branches & Conditionals (branch: 26)
- `scipy-1.17.1/subprojects/qhull_r/libqhull_r/mem_r.h` (C) | Magnitude: 48.14 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Pointers & Addressing (pointers: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Preprocessor Directives & Macros (macros: 29)
- `scipy-1.17.1/scipy/_lib/array_api_compat/array_api_compat/cupy/_info.py` (PYTHON) | Magnitude: 56.84 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 109), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Branches & Conditionals (branch: 11), Documentation Blocks (doc: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `scipy-1.17.1/scipy/_lib/array_api_compat/tests/test_no_dependencies.py` (PYTHON) | Magnitude: 21.48 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Defensive Checks (assert/try/guards) (safety: 9), Variable Declarations (core_var_decl: 7)
- `scipy-1.17.1/scipy/stats/tests/test_fast_gen_inversion.py` (PYTHON) | Magnitude: 254.76 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 266), Variable Declarations (core_var_decl: 131), State Mutation (state_mutation: 129), snake_case Names (design_snake_case: 128)
- `scipy-1.17.1/scipy/spatial/transform/tests/test_rigid_transform.py` (PYTHON) | Magnitude: 1116.9 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 967), Variable Declarations (core_var_decl: 685), snake_case Names (design_snake_case: 685), State Mutation (state_mutation: 536)
- `scipy-1.17.1/scipy/ndimage/tests/test_interpolation.py` (PYTHON) | Magnitude: 1082.06 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1179), Variable Declarations (core_var_decl: 491), snake_case Names (design_snake_case: 491), State Mutation (state_mutation: 366)
- `scipy-1.17.1/scipy/special/tests/test_gammainc.py` (PYTHON) | Magnitude: 113.12 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 107), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Test Assertions (test: 28), Variable Declarations (core_var_decl: 28)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `scipy-1.17.1/scipy/_lib/array_api_compat/array_api_compat/torch/__init__.py` (PYTHON) | Magnitude: 6.42 | Delta: **0.153** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 7), Space Indentation (indent_spaces: 4), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 3)
- `scipy-1.17.1/scipy/optimize/__init__.py` (PYTHON) | Magnitude: 22.7 | Delta: **0.232** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 55), Imports & Includes (import: 27), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 8), Space Indentation (indent_spaces: 4)
- `scipy-1.17.1/scipy/stats/__init__.py` (PYTHON) | Magnitude: 22.82 | Delta: **0.467** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 65), Imports & Includes (import: 32), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 11), Space Indentation (indent_spaces: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `scipy-1.17.1/scipy/_lib/unuran/unuran/src/distributions/vc_multistudent.c` (C) | Magnitude: 273.54 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 132), State Mutation (state_mutation: 69), Pointers & Addressing (pointers: 54), Branches & Conditionals (branch: 22)
- `scipy-1.17.1/scipy/special/_lambertw.py` (PYTHON) | Magnitude: 7.12 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Space Indentation (indent_spaces: 3), Imports & Includes (import: 2), Variable Declarations (core_var_decl: 2)
- `scipy-1.17.1/subprojects/boost_math/math/include/boost/math/ccmath/scalbln.hpp` (CPP) | Magnitude: 19.9 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Space Indentation (indent_spaces: 15), Imports & Includes (import: 6), Branches & Conditionals (branch: 5)
- `scipy-1.17.1/scipy/special/tests/test_gamma.py` (PYTHON) | Magnitude: 7.26 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 5), Public / Exported Surface (api: 3), Calls & Signatures With Arguments (args: 2)
- `scipy-1.17.1/scipy/sparse/csgraph/tests/test_shortest_path.py` (PYTHON) | Magnitude: 276.96 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 334), Variable Declarations (core_var_decl: 167), snake_case Names (design_snake_case: 120), State Mutation (state_mutation: 84)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `scipy-1.17.1/scipy/stats/_survival.py` (PYTHON) | Magnitude: 248.68 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 169), State Mutation (state_mutation: 102), Variable Declarations (core_var_decl: 98), snake_case Names (design_snake_case: 98)
- `scipy-1.17.1/scipy/integrate/src/lsoda.h` (C) | Magnitude: 11.56 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Pointers & Addressing (pointers: 10), Immutability (const/readonly/final) (immutability_locks: 7)
- `scipy-1.17.1/scipy/signal/_short_time_fft.py` (PYTHON) | Magnitude: 1021.3 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 556), Variable Declarations (core_var_decl: 183), State Mutation (state_mutation: 163), snake_case Names (design_snake_case: 137)
- `scipy-1.17.1/scipy/integrate/src/vode.h` (C) | Magnitude: 11.58 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Pointers & Addressing (pointers: 10), Public / Exported Surface (api: 6)
- `scipy-1.17.1/scipy/_lib/cobyqa/cobyqa/framework.py` (PYTHON) | Magnitude: 557.76 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 666), State Mutation (state_mutation: 153), Variable Declarations (core_var_decl: 122), snake_case Names (design_snake_case: 120)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `scipy-1.17.1/subprojects/boost_math/math/include/boost/math/special_functions/detail/hypergeometric_rational.hpp` (CPP) | Magnitude: 125.58 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 111), Variable Declarations (core_var_decl: 64), snake_case Names (design_snake_case: 64), State Mutation (state_mutation: 54)
- `scipy-1.17.1/subprojects/highs/highs/util/HighsHash.cpp` (CPP) | Magnitude: 11.04 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Imports & Includes (import: 1), Immutability (const/readonly/final) (immutability_locks: 1)
- `scipy-1.17.1/scipy/io/_fast_matrix_market/src/_fmm_core_read_coo.cpp` (CPP) | Magnitude: 13.26 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Pointers & Addressing (pointers: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Math & Scientific Calls (scientific: 6)
- `scipy-1.17.1/subprojects/highs/extern/filereaderlp/model.hpp` (CPP) | Magnitude: 3.7 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Defensive Checks (assert/try/guards) (safety: 12), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 12)
- `scipy-1.17.1/scipy/stats/_result_classes.py` (PYTHON) | Magnitude: 16.24 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Imports & Includes (import: 8), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `scipy-1.17.1/subprojects/boost_math/math/include/boost/math/tools/detail/rational_horner3_11.hpp` (CPP) | Magnitude: 0.46 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 404), State Mutation (state_mutation: 308), Explicit Casts & Conversions (explicit_casts: 118), Structural Keywords (return/def/void/export) (structural_boundaries: 83)
- `scipy-1.17.1/scipy/special/_ndtri_exp.pxd` (PYTHON) | Magnitude: 36.24 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Branches & Conditionals (branch: 8), State Mutation (state_mutation: 6)
- `scipy-1.17.1/scipy/optimize/tests/test__linprog_clean_inputs.py` (PYTHON) | Magnitude: 96.48 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 223), Variable Declarations (core_var_decl: 101), snake_case Names (design_snake_case: 80), State Mutation (state_mutation: 54)
- `scipy-1.17.1/subprojects/boost_math/math/include/boost/math/tools/color_maps.hpp` (CPP) | Magnitude: 0.08 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1839), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Variable Declarations (core_var_decl: 23), Generics & Type Parameters (generics: 16)
- `scipy-1.17.1/scipy/sparse/linalg/_dsolve/SuperLU/SRC/mark_relax.c` (C) | Magnitude: 41.08 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 11), State Mutation (state_mutation: 8), Space Indentation (indent_spaces: 7), Pointers & Addressing (pointers: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `scipy-1.17.1/scipy/_lib/_util.py` (PYTHON) | Magnitude: 1116.78 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 526), Variable Declarations (core_var_decl: 177), State Mutation (state_mutation: 176), Structural Keywords (return/def/void/export) (structural_boundaries: 173)
- `scipy-1.17.1/subprojects/highs/highs/ipm/ipx/sparse_matrix.cc` (CPP) | Magnitude: 501.88 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 282), State Mutation (state_mutation: 97), Variable Declarations (core_var_decl: 87), snake_case Names (design_snake_case: 80)
- `scipy-1.17.1/doc/source/_static/scipy-mathjax/extensions/tex2jax.js` (JAVASCRIPT) | Magnitude: 386.48 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 230), State Mutation (state_mutation: 78), Branches & Conditionals (branch: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 33)
- `scipy-1.17.1/scipy/_lib/unuran/unuran/src/parser/functparser_parser.h` (CPP) | Magnitude: 707.92 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 468), Pointers & Addressing (pointers: 260), State Mutation (state_mutation: 123), Structural Keywords (return/def/void/export) (structural_boundaries: 121)
- `scipy-1.17.1/scipy/stats/_binned_statistic.py` (PYTHON) | Magnitude: 485.74 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 226), State Mutation (state_mutation: 104), Variable Declarations (core_var_decl: 99), snake_case Names (design_snake_case: 85)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `scipy-1.17.1/scipy/_lib/array_api_compat/array_api_compat/dask/array/__init__.py` (PYTHON) | Magnitude: 6.44 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 7), Space Indentation (indent_spaces: 4), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 3)
- `scipy-1.17.1/scipy/_lib/array_api_extra/src/array_api_extra/_lib/_utils/_typing.pyi` (PYTHON) | Magnitude: 141.9 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 63), Space Indentation (indent_spaces: 63), Public / Exported Surface (api: 54), Calls & Signatures With Arguments (args: 50)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `scipy-1.17.1/scipy/sparse/csgraph/_flow.pyx` (PYTHON) | Magnitude: 394.76 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 248), State Mutation (state_mutation: 91), Variable Declarations (core_var_decl: 86), snake_case Names (design_snake_case: 85)
- `scipy-1.17.1/scipy/stats/_binomtest.py` (PYTHON) | Magnitude: 299.82 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 141), State Mutation (state_mutation: 59), Variable Declarations (core_var_decl: 57), snake_case Names (design_snake_case: 57)
- `scipy-1.17.1/subprojects/highs/extern/pdqsort/pdqsort.h` (CPP) | Magnitude: 567.4 | Delta: **0.164** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 311), State Mutation (state_mutation: 138), Structural Keywords (return/def/void/export) (structural_boundaries: 117), Branches & Conditionals (branch: 82)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `scipy-1.17.1/scipy/integrate/_dopmodule.c` (C) | Magnitude: 212.82 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 189), Pointers & Addressing (pointers: 85), State Mutation (state_mutation: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 35)
- `scipy-1.17.1/scipy/sparse/linalg/_eigen/__init__.py` (PYTHON) | Magnitude: 18.22 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 5), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 2), State Mutation (state_mutation: 2)
- `scipy-1.17.1/scipy/sparse/linalg/_dsolve/SuperLU/SRC/cutil.c` (C) | Magnitude: 641.68 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 243), Space Indentation (indent_spaces: 242), State Mutation (state_mutation: 177), Variable Declarations (core_var_decl: 57)
- `scipy-1.17.1/scipy/sparse/linalg/_dsolve/SuperLU/SRC/zutil.c` (C) | Magnitude: 641.68 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 243), Space Indentation (indent_spaces: 242), State Mutation (state_mutation: 177), Variable Declarations (core_var_decl: 57)
- `scipy-1.17.1/subprojects/highs/highs/pdlp/CupdlpWrapper.h` (CPP) | Magnitude: 17.2 | Delta: **0.151** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Immutability (const/readonly/final) (immutability_locks: 17), Calls & Signatures With Arguments (args: 13), Preprocessor Directives & Macros (macros: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_8
- `scipy-1.17.1/scipy/sparse/linalg/_dsolve/SuperLU/SRC/colamd.c` (C) | Magnitude: 1993.62 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 721), Tab Indentation (indent_tabs: 554), State Mutation (state_mutation: 381), Branches & Conditionals (branch: 206)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `scipy-1.17.1/scipy/stats/_stats_mstats_common.py` (PYTHON) | Magnitude: 151.88 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 81), Variable Declarations (core_var_decl: 50), snake_case Names (design_snake_case: 46), State Mutation (state_mutation: 38)
- `scipy-1.17.1/subprojects/boost_math/math/include/boost/math/ccmath/fdim.hpp` (CPP) | Magnitude: 35.88 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Branches & Conditionals (branch: 11), Immutability (const/readonly/final) (immutability_locks: 7)
- `scipy-1.17.1/subprojects/boost_math/math/include/boost/math/distributions/detail/generic_mode.hpp` (CPP) | Magnitude: 102.24 | Delta: **0.124** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 88), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Variable Declarations (core_var_decl: 19), snake_case Names (design_snake_case: 19)
- `scipy-1.17.1/tools/wheels/upload_wheels.sh` (SHELL) | Magnitude: 0.02 | Delta: **0.138** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Security: Hard-Coded Secrets (sec_hardcoded_secrets: 102), Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Print / Console Output (debug_prints: 11)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `scipy-1.17.1/subprojects/highs/highs/lp_data/Highs.cpp` -> **Severity: 0.719** (Bridge: 0.0072 * Flux: 99.9945%)
- `scipy-1.17.1/subprojects/highs/highs/lp_data/HighsCallback.cpp` -> **Severity: 0.657** (Bridge: 0.0066 * Flux: 100.0%)
- `scipy-1.17.1/scipy/optimize/__init__.py` -> **Severity: 0.285** (Bridge: 0.0031 * Flux: 91.6827%)
- `scipy-1.17.1/scipy/integrate/__init__.py` -> **Severity: 0.263** (Bridge: 0.0029 * Flux: 91.6827%)
- `scipy-1.17.1/subprojects/highs/highs/presolve/ICrashX.cpp` -> **Severity: 0.258** (Bridge: 0.0026 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `scipy-1.17.1/scipy/_lib/_testutils.py` -> **Severity: 7.489** (Embedded: 0.0937 * Error Risk: 79.9157%)
- `scipy-1.17.1/scipy/_lib/_util.py` -> **Severity: 6.956** (Embedded: 0.0858 * Error Risk: 81.0408%)
- `scipy-1.17.1/scipy/_lib/_docscrape.py` -> **Severity: 6.777** (Embedded: 0.0805 * Error Risk: 84.1883%)
- `scipy-1.17.1/scipy/_lib/_array_api.py` -> **Severity: 6.462** (Embedded: 0.0863 * Error Risk: 74.8859%)
- `scipy-1.17.1/scipy/_lib/deprecation.py` -> **Severity: 6.01** (Embedded: 0.0746 * Error Risk: 80.5357%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `scipy-1.17.1/scipy/_lib/_docscrape.py` -> **Severity: 2064.275** (Blast Radius: 22.563 * Doc Risk: 91.4894%)
- `scipy-1.17.1/subprojects/boost_math/math/include/boost/math/tools/config.hpp` -> **Severity: 1741.1** (Blast Radius: 17.411 * Doc Risk: 100.0%)
- `scipy-1.17.1/scipy/_lib/deprecation.py` -> **Severity: 1618.26** (Blast Radius: 19.265 * Doc Risk: 84.0%)
- `scipy-1.17.1/subprojects/xsf/include/xsf/config.h` -> **Severity: 1067.0** (Blast Radius: 10.67 * Doc Risk: 100.0%)
- `scipy-1.17.1/scipy/_lib/_testutils.py` -> **Severity: 905.794** (Blast Radius: 11.845 * Doc Risk: 76.4706%)

- **Mainframe skeleton completeness:** n/a (no channel has facts) (mean channel ratio; channel table in the audit report, section 7). Top missing inputs: none.

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 2811 literal sites + 8 sites through wrappers = 2819
- **`memory_alloc`:** 716 literal sites + 191 sites through wrappers = 907
- **`panics_and_aborts`:** 5162 literal sites + 74 sites through wrappers = 5236

- `raises` (function, panics_and_aborts, primitive): 40 call sites in 4 files -- `scipy-1.17.1/scipy/_lib/array_api_extra/tests/test_lazy.py`
- `cupdlp_init_zero_vec_double` (macro, memory_alloc, primitive): 34 call sites in 2 files -- `scipy-1.17.1/subprojects/highs/highs/pdlp/cupdlp/glbopts.h`
- `qh_malloc` (function, memory_alloc, primitive): 15 call sites in 5 files -- `scipy-1.17.1/subprojects/qhull_r/libqhull_r/usermem_r.c`
- `CUPDLP_INIT_CUPDLP_VEC` (macro, memory_alloc, primitive): 13 call sites in 1 files -- `scipy-1.17.1/subprojects/highs/highs/pdlp/cupdlp/glbopts.h`
- `_unur_distr_clone` (macro, memory_alloc, via clone): 13 call sites in 6 files -- `scipy-1.17.1/scipy/_lib/unuran/unuran/src/distr/distr_source.h`
- `vec_Alloc` (function, memory_alloc, via cupdlp_init_zero_vec_double): 13 call sites in 1 files -- `scipy-1.17.1/subprojects/highs/highs/pdlp/cupdlp/cupdlp_utils.c`
- `assert_fp_equal` (function, panics_and_aborts, primitive): 11 call sites in 1 files -- `scipy-1.17.1/scipy/optimize/tests/test_linesearch.py`
- `qh_exit` (function, panics_and_aborts, primitive): 11 call sites in 5 files -- `scipy-1.17.1/subprojects/qhull_r/libqhull_r/usermem_r.c`
- `CASE_VALUEINDICES_MAKEHISTOGRAM` (macro, memory_alloc, primitive): 10 call sites in 1 files -- `scipy-1.17.1/scipy/ndimage/src/nd_image.c`
- `cupdlp_init_zero_vec_int` (macro, memory_alloc, primitive): 8 call sites in 1 files -- `scipy-1.17.1/subprojects/highs/highs/pdlp/cupdlp/glbopts.h`
- `CUPDLP_INIT_DOUBLE` (macro, memory_alloc, primitive): 7 call sites in 2 files -- `scipy-1.17.1/subprojects/highs/highs/pdlp/cupdlp/glbopts.h`
- `CUPDLP_INIT_ZERO_DOUBLE` (macro, memory_alloc, primitive): 6 call sites in 1 files -- `scipy-1.17.1/subprojects/highs/highs/pdlp/cupdlp/glbopts.h`
*(+49 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 180450 call pairs -- scoped 30.5%, unique 2.5%, ambiguous 17.8%, external 49.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 109838 | 29.0% | 0.0% | 20.2% | 50.7% |
| cpp | 45841 | 40.1% | 1.8% | 19.8% | 38.3% |
| c | 18464 | 24.6% | 19.4% | 4.1% | 51.9% |
| javascript | 5693 | 0.8% | 0.0% | 0.1% | 99.1% |
| fortran | 325 | 26.5% | 55.7% | 0.0% | 17.8% |
| shell | 134 | 7.5% | 0.0% | 0.0% | 92.5% |
| csharp | 96 | 78.1% | 0.0% | 1.0% | 20.8% |
| matlab | 34 | 0.0% | 11.8% | 0.0% | 88.2% |
| embedded_python | 25 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 2008 source files by call graph, 1245 headers by include count, 675 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `scipy-1.17.1/scipy/optimize/_nonlin.py` | 259 (+14 possible) | 491 | 1332 |
| `scipy-1.17.1/scipy/stats/_distribution_infrastructure.py` | 210 (+41 possible) | 621 | 1228 |
| `scipy-1.17.1/scipy/_lib/_util.py` | 192 (+7 possible) | 412 | 938 |
| `scipy-1.17.1/scipy/_lib/unuran/unuran/src/utils/error.c` | 151 | 879 | 533 |
| `scipy-1.17.1/scipy/_lib/_array_api.py` | 138 (+21 possible) | 434 | 851 |

| Header | Files that include it |
|---|---|
| `scipy-1.17.1/subprojects/boost_math/math/include/boost/math/tools/config.hpp` | 180 |
| `scipy-1.17.1/scipy/_lib/unuran/unuran/src/unur_source.h` | 145 |
| `scipy-1.17.1/scipy/_lib/unuran/unuran/src/distr/distr_source.h` | 100 |
| `scipy-1.17.1/subprojects/boost_math/math/include/boost/math/policies/error_handling.hpp` | 97 |
| `scipy-1.17.1/subprojects/xsf/include/xsf/config.h` | 87 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 315 | 315 | 0 |
| matplotlib | 51 | 63 | 0 |
| mpmath | 20 | 20 | 0 |
| coretext | 11 | 11 | 3 |
| typing_extensions | 10 | 10 | 0 |
| hypothesis | 7 | 14 | 0 |
| sphinx | 6 | 11 | 0 |
| sympy | 6 | 7 | 0 |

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
