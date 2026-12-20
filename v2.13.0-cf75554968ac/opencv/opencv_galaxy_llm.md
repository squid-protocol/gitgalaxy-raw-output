# ARCHITECTURAL_BRIEF: opencv
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/opencv/opencv.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 4352 analyzed artifact(s), 1007473 LOC.
- **Load-bearing artifact:** `modules/core/src/system.cpp` -- 979 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `modules/ts/src/ts_gtest.cpp` -- pulls in 63 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `modules/features2d/src/agast.cpp` at magnitude 11746.16 (structural weight, not risk).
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
| Total Artifacts | 7688 |
| Analyzed Artifacts (Scanned) | 4352 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 3336 |
| Total LOC | 1007473 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 56.6% |
| Dominant Lang | CPP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4958 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0076 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 15.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 7.2406 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 152 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CPP | 2871 | 880690 | 66.0% |
| PYTHON | 372 | 41060 | 8.5% |
| PLAINTEXT | 322 | 6 | 7.4% |
| JAVA | 204 | 25910 | 4.7% |
| OBJECTIVE-C | 124 | 11132 | 2.8% |
| C | 112 | 23861 | 2.6% |
| XML | 80 | 0 | 1.8% |
| MARKDOWN | 35 | 0 | 0.8% |
| JAVASCRIPT | 35 | 5661 | 0.8% |
| SWIFT | 32 | 6125 | 0.7% |
| JSON | 31 | 2696 | 0.7% |
| SHELL | 26 | 956 | 0.6% |
| HTML | 21 | 1521 | 0.5% |
| GROOVY | 19 | 672 | 0.4% |
| CSHARP | 12 | 592 | 0.3% |
| PROTO | 10 | 1165 | 0.2% |
| BATCH | 9 | 550 | 0.2% |
| YAML | 8 | 426 | 0.2% |
| GLSL | 6 | 701 | 0.1% |
| SCALA | 5 | 95 | 0.1% |
| MAKEFILE | 4 | 105 | 0.1% |
| M4 | 4 | 71 | 0.1% |
| KOTLIN | 3 | 145 | 0.1% |
| PERL | 2 | 496 | 0.0% |
| CSS | 2 | 181 | 0.0% |
| DOCKERFILE | 1 | 11 | 0.0% |
| POWERSHELL | 1 | 277 | 0.0% |
| PBTXT | 1 | 2368 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 4267 |
| utf-8 | bom | 79 |
| unknown | unknown | 6 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 20%, Data / Markup / Trivial 16%, Declarative / Non-Code 14%, Many-Argument Workhorses Files 11%, Parameter Forwarders Files 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 3995 | 91.8% |
| Unknown | 6 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 351 | 8.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 3336*

**Composition by Extension & Reason:**
- `.jpg`: 579x Excluded (Explicitly Denied Extension: '.jpg'), 1x Excluded (Explicitly Denied Extension: '.JPG')
- `.h`: 547x Excluded (ignored directory: 3rdparty), 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 635 LOC)
- `.c`: 529x Excluded (ignored directory: 3rdparty)
- `.png`: 443x Excluded (Explicitly Denied Extension: '.png')
- `.markdown`: 300x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cpp`: 121x Excluded (ignored directory: 3rdparty), 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 20 exceeds 500 chars)
- `.asm`: 91x Excluded (ignored directory: 3rdparty)
- `.html`: 84x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 24x Excluded (ignored directory: 3rdparty), 23x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 16x Unsupported Format (.undeterminable)
- `.cc`: 41x Excluded (ignored directory: 3rdparty), 1x Excluded (Machine-Generated Source Code Signature: 34121 LOC), 1x Excluded (Machine-Generated Source Code Signature: 5847 LOC)
- `.patch`: 41x Excluded (Unsupported Extension: '.patch'), 5x Excluded (ignored directory: 3rdparty)
- `.xml`: 3x Excluded (Massive Static Asset Blob: 24351 LOC), 3x Excluded (Static Asset Blob without Intent: 1506 LOC), 1x Excluded (Massive Static Asset Blob: 12214 LOC)
- `.txt`: 31x Excluded (ignored directory: 3rdparty), 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cu`: 30x Unsupported Format (.cu), 2x Excluded (Unsupported Extension: '.cu')
- `.in`: 24x Excluded (ignored directory: 3rdparty), 3x Unsupported Format (.undeterminable), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 29.3 | 16.2 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 95.5 | 45.3 | 54.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 24.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 22.4 | 2.4 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 8.5 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 45.4 | 16.9 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 99.9 | 1.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.3 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 1.6 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 71.8 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 48760 | 2235 | 28 | `modules/calib3d/src/dls.cpp` |
| cleanup | 1518 | 389 | 0 | `apps/pattern-tools/svgfig.py` |
| guards | 89612 | 2826 | 47 | `modules/ts/include/opencv2/ts/ts_gtest.h` |
| danger | 7683 | 1194 | 4 | `modules/core/src/opencl/runtime/autogenerated/opencl_core_impl.hpp` |
| concurrency | 1595 | 250 | 0 | `modules/gapi/test/streaming/gapi_streaming_utils_test.cpp` |
| connectivity | 14262 | 1867 | 8 | `modules/ts/include/opencv2/ts/ts_gtest.h` |
| io | 1427 | 316 | 0 | `modules/objc/generator/gen_objc.py` |
| crypto | 3 | 3 | 0 | `modules/python/test/tests_common.py` |
| ipc | 118 | 44 | 0 | `modules/gapi/test/streaming/gapi_streaming_tests.cpp` |
| time | 74 | 34 | 0 | `hal/openvx/hal/openvx_hal.cpp` |
| serialization | 30 | 19 | 0 | `samples/dnn/mobilenet_ssd_accuracy.py` |
| regex | 384 | 86 | 0 | `modules/objc/generator/gen_objc.py` |
| events | 1196 | 191 | 0 | `modules/gapi/src/api/kernels_core.cpp` |
| tests | 16590 | 552 | 3 | `modules/core/test/test_mat.cpp` |
| docs | 9011 | 795 | 2 | `modules/ml/include/opencv2/ml.hpp` |
| debt | 8177 | 1362 | 4 | `hal/riscv-rvv/src/imgproc/color.cpp` |
| mutation | 350335 | 3201 | 206 | `modules/imgproc/src/color_lab.cpp` |
| dead_code | 18698 | 2110 | 11 | `modules/ts/src/ts_gtest.cpp` |
| credential | 25 | 13 | 0 | `samples/dnn/models.yml` |
| threat | 25 | 16 | 0 | `modules/gapi/test/render/gapi_render_tests_ocv.cpp` |
| ml_ai | 2309 | 407 | 0 | `modules/core/misc/objc/test/CoreTest.swift` |
| ui | 464 | 82 | 0 | `modules/highgui/src/window_QT.h` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **2.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `modules/objc/generator/gen_objc.py` (Hits: 67)
- `modules/java/generator/gen_java.py` (Hits: 48)
- `modules/ts/misc/table_formatter.py` (Hits: 37)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **system.cpp** (`modules/core/src/system.cpp`) — 979 inbound connections
2. **mat.inl.hpp** (`modules/core/include/opencv2/core/mat.inl.hpp`) — 858 inbound connections
3. **matrix.cpp** (`modules/core/src/matrix.cpp`) — 701 inbound connections
4. **mat.hpp** (`modules/gapi/include/opencv2/gapi/own/mat.hpp`) — 510 inbound connections
5. **utility.hpp** (`modules/core/include/opencv2/core/utility.hpp`) — 492 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **ts_gtest.cpp** (`modules/ts/src/ts_gtest.cpp`) — 63 outbound dependencies
2. **system.cpp** (`modules/core/src/system.cpp`) — 46 outbound dependencies
3. **ts_gtest.h** (`modules/ts/include/opencv2/ts/ts_gtest.h`) — 44 outbound dependencies
4. **parallel.cpp** (`modules/core/src/parallel.cpp`) — 36 outbound dependencies
5. **gapi_streaming_vpp_preproc_test.cpp** (`modules/gapi/test/streaming/gapi_streaming_vpp_preproc_test.cpp`) — 36 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `OAST_9_16` **(Many-Argument Workhorses)** (@ `modules/features2d/src/agast.cpp`) -> Impact: **3921.1** | LOC: 2102
- `AGAST_7_12d` **(Many-Argument Workhorses)** (@ `modules/features2d/src/agast.cpp`) -> Impact: **3276.2** | LOC: 2443
- `AGAST_7_12s` **(Many-Argument Workhorses)** (@ `modules/features2d/src/agast.cpp`) -> Impact: **2774.0** | LOC: 2080
- `operator()` **(Many-Argument Workhorses)** (@ `modules/imgproc/src/connectedcomponents.cpp`) -> Impact: **1140.2** | LOC: 1338
- `AGAST_5_8` **(Many-Argument Workhorses)** (@ `modules/features2d/src/agast.cpp`) -> Impact: **952.1** | LOC: 762
- `packInputData` **(Many-Argument Workhorses)** (@ `modules/dnn/src/layers/cpu_kernels/convolution.cpp`) -> Impact: **782.2** | LOC: 498
- `operator()` **(Many-Argument Workhorses)** (@ `modules/imgproc/src/connectedcomponents.cpp`) -> Impact: **635.1** | LOC: 1048
- `stereoCalibrateImpl` **(Many-Argument Workhorses)** (@ `modules/calib3d/src/calibration.cpp`) -> Impact: **593.2** | LOC: 531
  * *Intent:* //////////////////////////////// Stereo Calibration ///////////////////////////////////
- `CvCaptureCAM_XIMEA::setProperty` **(Many-Argument Workhorses)** (@ `modules/videoio/src/cap_ximea.cpp`) -> Impact: **580.9** | LOC: 706
  * *Intent:* /**********************************************************************************/
- `calibrateCameraInternal` **(Many-Argument Workhorses)** (@ `modules/calib3d/src/calibration.cpp`) -> Impact: **545.7** | LOC: 457

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `modules/imgproc/src` | 104 | 94319.62 | 55.41% | 22.53% |
| `modules/core/src` | 110 | 80344.14 | 55.66% | 33.17% |
| `modules/calib3d/src` | 48 | 31166.38 | 49.7% | 22.67% |
| `modules/videoio/src` | 63 | 27085.86 | 40.58% | 47.36% |
| `hal/carotene/src` | 57 | 26832.14 | 49.28% | 9.74% |
| `modules/features2d/src` | 28 | 22160.44 | 51.82% | 46.73% |
| `modules/dnn/src/layers` | 57 | 20806.38 | 52.62% | 64.5% |
| `modules/imgproc/test` | 46 | 18732.36 | 26.27% | 0.0% |
| `modules/imgcodecs/src` | 55 | 17096.0 | 37.06% | 31.21% |
| `modules/core/test` | 39 | 16329.18 | 17.86% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `apps/traincascade/features.cpp` -> **100.0%** Exposure
- `hal/riscv-rvv/src/core/sqrt.cpp` -> **100.0%** Exposure
- `modules/core/include/opencv2/core/cuda/border_interpolate.hpp` -> **100.0%** Exposure
- `modules/dnn/src/cuda/block_stride_range.hpp` -> **100.0%** Exposure
- `modules/dnn/src/cuda/functors.hpp` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `apps/annotation/opencv_annotation.cpp` -> **100.0%** Exposure
- `apps/createsamples/createsamples.cpp` -> **100.0%** Exposure
- `apps/createsamples/utility.cpp` -> **100.0%** Exposure
- `apps/interactive-calibration/calibController.cpp` -> **100.0%** Exposure
- `apps/interactive-calibration/frameProcessor.cpp` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `modules/ts/src/ts_gtest.cpp` -> **262** Orphaned Functions | **10** Duplicates
- `modules/dnn/test/test_onnx_importer.cpp` -> **263** Orphaned Functions | **0** Duplicates
- `modules/highgui/src/window_QT.cpp` -> **197** Orphaned Functions | **0** Duplicates
- `modules/core/src/ocl.cpp` -> **190** Orphaned Functions | **2** Duplicates
- `modules/imgproc/misc/java/test/ImgprocTest.java` -> **172** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `45` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `14698` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `modules/features2d/src/agast.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.515)
- **Top Global Matches:** file_cluster_8: 10.515, file_cluster_6: 10.52, file_cluster_4: 17.731
- **Magnitude:** 11746.16 | **LOC:** 8200 | **CtrlFlow:** 66.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **2**; blast radius 0.084; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (59.9%), Guard Balance (formerly Safety Score) (52.3%), Mutation Surface (formerly State Flux) (33.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `OAST_9_16` **(Many-Argument Workhorses)** (Impact: 3921.1)
  * `AGAST_7_12d` **(Many-Argument Workhorses)** (Impact: 3276.2)
  * `AGAST_7_12s` **(Many-Argument Workhorses)** (Impact: 2774.0)
  * `AGAST_5_8` **(Many-Argument Workhorses)** (Impact: 952.1)
  * `AGAST` **(Many-Argument Workhorses)** (Impact: 125.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 117 instances
* *State Mutation (weighted view):* 372
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5365`, Structural Keywords (return/def/void/export) `structural_boundaries: 1710`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 138`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 46`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.084
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.001032
  * `Imports (Out-Degree: 13):` agast_score.hpp, precomp.hpp
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `modules/imgproc/src/connectedcomponents.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.223)
- **Top Global Matches:** file_cluster_6: 7.223, file_cluster_4: 11.627, file_cluster_8: 14.976
- **Magnitude:** 5566.54 | **LOC:** 5800 | **CtrlFlow:** 31.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 0.082; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (98.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `operator()` **(Many-Argument Workhorses)** (Impact: 1140.2)
  * `operator()` **(Many-Argument Workhorses)** (Impact: 635.1)
  * `operator()` **(Many-Argument Workhorses)** (Impact: 224.6)
  * `operator()` **(Many-Argument Workhorses)** (Impact: 224.6)
  * `connectedComponents_sub1` **(Many-Argument Workhorses)** (Impact: 139.8)
    * *Intent:* //L's type must have an appropriate depth for the number of pixels in I
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 787 instances
* *State Mutation (weighted view):* 2417
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1417`, Structural Keywords (return/def/void/export) `structural_boundaries: 208`, Calls & Signatures With Arguments `args: 359`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* State Mutation `state_mutation: 843`, Commented-Out Code `dead_code: 13`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 10`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 420`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.082
  * `Betweenness (structural):` 7e-06 | `Closeness (structural):` 0.001124
  * `Imports (Out-Degree: 13):` ccl_bolelli_forest.inc.hpp, ccl_bolelli_forest_firstline.inc.hpp, ccl_bolelli_forest_lastline.inc.hpp, ccl_bolelli_forest_singleline.inc.hpp, precomp.hpp, vector
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `modules/ts/src/ts_func.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.9)
- **Top Global Matches:** file_cluster_8: 6.9, file_cluster_6: 17.322, file_cluster_3: 20.027
- **Magnitude:** 5551.14 | **LOC:** 3322 | **CtrlFlow:** 36.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 0.075; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.9%), Complexity Load (formerly Cognitive Load) (81.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `threshold` **(Many-Argument Workhorses)** (Impact: 190.8)
  * `cmpEps` **(Many-Argument Workhorses)** (Impact: 160.4)
    * *Intent:* // compares two arrays. max_diff is the maximum actual difference, // success_err_level is maximum a...
  * `muldiv` **(Many-Argument Workhorses)** (Impact: 96.2)
  * `copyMakeBorder` **(Many-Argument Workhorses)** (Impact: 80.0)
  * `transform` **(Many-Argument Workhorses)** (Impact: 77.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 845 instances
* *State Mutation (weighted view):* 2551
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 954`, Structural Keywords (return/def/void/export) `structural_boundaries: 172`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 861`, Commented-Out Code `dead_code: 3`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 406`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 3.4e-05 | `Closeness (structural):` 0.001615
  * `Imports (Out-Degree: 25):` float.h, limits.h, types_c.h, precomp.hpp
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `apps/traincascade/old_ml_tree.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.946)
- **Top Global Matches:** file_cluster_8: 7.946, file_cluster_6: 10.602, file_cluster_4: 18.712
- **Magnitude:** 5549.02 | **LOC:** 4154 | **CtrlFlow:** 25.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 0.075; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.0%), Guard Balance (formerly Safety Score) (88.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CvDTreeTrainData::set_data` **(Many-Argument Workhorses)** (Impact: 477.4)
  * `CvDTree::predict` **(Many-Argument Workhorses)** (Impact: 113.7)
  * `CvDTree::find_split_cat_class` **(Many-Argument Workhorses)** (Impact: 107.3)
  * `CvDTreeTrainData::get_vectors` **(Many-Argument Workhorses)** (Impact: 82.4)
  * `CvDTree::split_node_data` **(Many-Argument Workhorses)** (Impact: 82.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1104 instances
* *State Mutation (weighted view):* 3447
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 699`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 115`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 1239`, Commented-Out Code `dead_code: 9`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 60`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Immutability (const/readonly/final) `immutability_locks: 165`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.000734
  * `Imports (Out-Degree: 22):` ctype.h, old_ml_precomp.hpp
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `modules/imgproc/src/histogram.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.495)
- **Top Global Matches:** file_cluster_8: 6.495, file_cluster_6: 16.328, file_cluster_3: 21.064
- **Magnitude:** 5190.44 | **LOC:** 3658 | **CtrlFlow:** 26.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **5**; blast radius 0.168; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `calcHist_` **(Many-Argument Workhorses)** (Impact: 335.7)
    * *Intent:* ////////////////////////////////// C A L C U L A T E H I S T O G R A M /////////////////////////////...
  * `calcHist_8u` **(Many-Argument Workhorses)** (Impact: 170.3)
  * `calcBackProj_` **(Many-Argument Workhorses)** (Impact: 157.0)
  * `cv::calcHist` **(Many-Argument Workhorses)** (Impact: 139.4)
  * `calcBackProj_8u` **(Many-Argument Workhorses)** (Impact: 100.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 852 instances
* *State Mutation (weighted view):* 2664
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 671`, Structural Keywords (return/def/void/export) `structural_boundaries: 121`, Calls & Signatures With Arguments `args: 83`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 960`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Locks & Synchronization `sync_locks: 5`, Immutability (const/readonly/final) `immutability_locks: 239`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.168
  * `Betweenness (structural):` 0.007182 | `Closeness (structural):` 0.088243
  * `Imports (Out-Degree: 38):` opencl_kernels_imgproc.hpp, intrin.hpp, ovx_defs.hpp, tls.hpp, precomp.hpp
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `modules/core/src/dxt.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.535)
- **Top Global Matches:** file_cluster_6: 6.535, file_cluster_4: 8.362, file_cluster_15: 16.295
- **Magnitude:** 5126.4 | **LOC:** 4722 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **5**; blast radius 0.093; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.4%), Guard Balance (formerly Safety Score) (80.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DFT` **(Many-Argument Workhorses)** (Impact: 144.2)
    * *Intent:* // mixed-radix complex discrete Fourier transform: double-precision version
  * `DFTInit` **(Many-Argument Workhorses)** (Impact: 128.7)
  * `init` **(Many-Argument Workhorses)** (Impact: 119.5)
  * `init` **(Many-Argument Workhorses)** (Impact: 99.4)
  * `colDft` **(Many-Argument Workhorses)** (Impact: 77.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 810 instances
* *State Mutation (weighted view):* 2774
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 621`, Structural Keywords (return/def/void/export) `structural_boundaries: 365`, Calls & Signatures With Arguments `args: 171`, Function Declarations `func_start: 132`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 1154`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 282`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.093
  * `Betweenness (structural):` 1.1e-05 | `Closeness (structural):` 0.001335
  * `Imports (Out-Degree: 16):` map, opencl_kernels_core.hpp, opencl_clfft.hpp, opencl_core.hpp, precomp.hpp
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `samples/winrt/FaceDetection/FaceDetection/FaceDetection_TemporaryKey.pfx` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.067
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `samples/winrt/ImageManipulations/MediaCapture_TemporaryKey.pfx` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.067
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `samples/winrt/JavaScript/MediaCaptureJavaScript_TemporaryKey.pfx` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.067
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `samples/winrt/OcvImageProcessing/OcvImageProcessing/OcvImageProcessing_TemporaryKey.pfx` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.067
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `samples/winrt_universal/VideoCaptureXAML/video_capture_xaml/video_capture_xaml.Windows/video_capture_xaml.Windows_TemporaryKey.pfx` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.067
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `samples/winrt_universal/VideoCaptureXAML/video_capture_xaml/video_capture_xaml.WindowsPhone/video_capture_xaml.WindowsPhone_TemporaryKey.pfx` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.067
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `modules/imgproc/src/color_lab.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.686)
- **Top Global Matches:** file_cluster_8: 8.686, file_cluster_6: 9.031, file_cluster_4: 17.035
- **Magnitude:** 4963.4 | **LOC:** 4854 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.149; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cvtBGRtoLab` **(Many-Argument Workhorses)** (Impact: 160.6)
    * *Intent:* // 8u, 32f
  * `cvtLabtoBGR` **(Many-Argument Workhorses)** (Impact: 153.7)
    * *Intent:* // 8u, 32f
  * `cvtBGRtoXYZ` **(Many-Argument Workhorses)** (Impact: 81.5)
  * `cvtXYZtoBGR` **(Many-Argument Workhorses)** (Impact: 78.3)
  * `operator()` **(Many-Argument Workhorses)** (Impact: 71.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 815 instances
* *State Mutation (weighted view):* 2963
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 519`, Structural Keywords (return/def/void/export) `structural_boundaries: 182`, Calls & Signatures With Arguments `args: 285`, Function Declarations `func_start: 87`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* State Mutation `state_mutation: 1333`, Commented-Out Code `dead_code: 51`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 11`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 278`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.149
  * `Betweenness (structural):` 0.000322 | `Closeness (structural):` 0.077299
  * `Imports (Out-Degree: 26):` color.hpp, opencl_kernels_imgproc.hpp, intrin.hpp, softfloat.hpp, precomp.hpp
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `modules/core/src/ocl.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.409)
- **Top Global Matches:** file_cluster_4: 8.409, file_cluster_12: 8.664, file_cluster_15: 9.419
- **Magnitude:** 4698.78 | **LOC:** 7665 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **173** in-repo importer(s); it depends on **27**; blast radius 4.507; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Debt Markers (formerly Tech Debt) (89.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.6%)
- **Documentation Coverage:** 99.5546% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `selectOpenCLDevice` **(Many-Argument Workhorses)** (Impact: 148.3)
  * `copy` **(Many-Argument Workhorses)** (Impact: 139.2)
  * `upload` **(Many-Argument Workhorses)** (Impact: 84.0)
  * `Kernel::Impl::run` **(Many-Argument Workhorses)** (Impact: 73.4)
  * `convertFromImage` **(Many-Argument Workhorses)** (Impact: 67.7)
    * *Intent:* /* // Convert OpenCL image2d_t memory to UMat */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 472 instances
* *State Mutation (weighted view):* 1688
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 899`, Structural Keywords (return/def/void/export) `structural_boundaries: 697`, Calls & Signatures With Arguments `args: 507`, Function Declarations `func_start: 445`, Class / Struct Declarations `class_start: 31`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 86`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 744`, Commented-Out Code `dead_code: 8`, TODO / Stub Markers `planned_debt: 11`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 190`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 15`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Documentation Blocks `doc: 2`, Locks & Synchronization `sync_locks: 26`, Immutability (const/readonly/final) `immutability_locks: 485`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.507
  * `Betweenness (structural):` 0.00835 | `Closeness (structural):` 0.232633
  * `Imports (Out-Degree: 38):` deque, fstream, inttypes.h, list, map, ocl_disabled.impl.hpp, opencl_kernels_core.hpp, bufferpool.hpp...
  * `Imported By (In-Degree: 173):` (Excluded from Brief to save tokens)

### `modules/imgproc/src/resize.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.138)
- **Top Global Matches:** file_cluster_4: 6.138, file_cluster_6: 10.409, file_cluster_15: 12.005
- **Magnitude:** 4671.28 | **LOC:** 4261 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **45** in-repo importer(s); it depends on **9**; blast radius 0.218; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.6%), Guard Balance (formerly Safety Score) (81.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resize` **(Many-Argument Workhorses)** (Impact: 288.9)
  * `ocl_resize` **(Many-Argument Workhorses)** (Impact: 127.1)
  * `ipp_resize` **(Many-Argument Workhorses)** (Impact: 113.1)
  * `operator()` **(Many-Argument Workhorses)** (Impact: 90.7)
  * `resize_bitExact` **(Many-Argument Workhorses)** (Impact: 67.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 851 instances
* *State Mutation (weighted view):* 2782
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 513`, Structural Keywords (return/def/void/export) `structural_boundaries: 490`, Calls & Signatures With Arguments `args: 384`, Function Declarations `func_start: 109`, Class / Struct Declarations `class_start: 63`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 1080`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Immutability (const/readonly/final) `immutability_locks: 327`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.218
  * `Betweenness (structural):` 0.001091 | `Closeness (structural):` 0.054225
  * `Imports (Out-Degree: 31):` fixedpoint.inl.hpp, hal_replacement.hpp, opencl_kernels_imgproc.hpp, intrin.hpp, ovx_defs.hpp, softfloat.hpp, buffer_area.private.hpp, precomp.hpp...
  * `Imported By (In-Degree: 45):` (Excluded from Brief to save tokens)

### `modules/objdetect/src/qrcode.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.458)
- **Top Global Matches:** file_cluster_6: 6.458, file_cluster_4: 9.855, file_cluster_8: 15.988
- **Magnitude:** 4404.72 | **LOC:** 4744 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 0.079; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.5%), Complexity Load (formerly Cognitive Load) (69.4%)
- **Documentation Coverage:** 97.8261% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `QRDetect::getQuadrilateral` **(Many-Argument Workhorses)** (Impact: 98.5)
  * `QRDetectMulti::findNumberLocalizationPoints` **(Compute Cores)** (Impact: 80.1)
  * `ImplContour::decodeMulti` **(Many-Argument Workhorses)** (Impact: 61.0)
  * `QRDecode::findTempPatternsAddingPoints` **(Compute Cores)** (Impact: 51.5)
  * `QRDetectMulti::ParallelSearch::operator()` **(Compute Cores)** (Impact: 45.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 819 instances
* *State Mutation (weighted view):* 2602
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 793`, Structural Keywords (return/def/void/export) `structural_boundaries: 312`, Calls & Signatures With Arguments `args: 142`, Function Declarations `func_start: 138`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 964`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 78`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 294`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.079
  * `Betweenness (structural):` 0.000102 | `Closeness (structural):` 0.000918
  * `Imports (Out-Degree: 41):` array, cmath, graphical_code_detector_impl.hpp, limits, map, calib3d.hpp, logger.hpp, objdetect.hpp...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `apps/pattern-tools/svgfig.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.682)
- **Top Global Matches:** file_cluster_4: 8.682, file_cluster_12: 9.676, file_cluster_15: 11.824
- **Magnitude:** 4313.62 | **LOC:** 3692 | **CtrlFlow:** 32.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 0.14; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (63.4%)
- **Documentation Coverage:** 33.7079% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SVG` **(Many-Argument Workhorses)** (Impact: 214.1)
    * *Intent:* """Apply the transformation "trans" and return an SVG object."""
  * `Path` **(Many-Argument Workhorses)** (Impact: 122.8)
    * *Intent:* """Apply the transformation "trans" and return a Path object in global coordinates. If local=True, r...
  * `window` **(Many-Argument Workhorses)** (Impact: 66.9)
  * `parse` **(Many-Argument Workhorses)** (Impact: 66.5)
    * *Intent:* """Parses text-commands, converting them into a list of tuples. Called by the constructor."""
  * `compute_ticks` **(Many-Argument Workhorses)** (Impact: 64.5)
    * *Intent:* """Return less than -N or exactly N optimal linear ticks. Normally only used internally. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 687 instances
* *State Mutation (weighted view):* 2396
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 529`, Structural Keywords (return/def/void/export) `structural_boundaries: 412`, Calls & Signatures With Arguments `args: 191`, Function Declarations `func_start: 161`, Class / Struct Declarations `class_start: 31`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 58`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 1022`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 5`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 128`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 76`, Documentation Blocks `doc: 113`, Resource Cleanup (close/free/dispose) `cleanup: 55`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.14
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000306
  * `Imports (Out-Degree: 0):` _winreg, cmath, codecs, copy, gzip, itertools, math, os...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `modules/ts/src/ts_gtest.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.65)
- **Top Global Matches:** file_cluster_15: 7.65, file_cluster_11: 9.009, file_cluster_16: 9.329
- **Magnitude:** 4043.76 | **LOC:** 11449 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **251** in-repo importer(s); it depends on **63**; blast radius 2.531; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (98.7%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (62.0%), Guard Balance (formerly Safety Score) (57.9%)
- **Documentation Coverage:** 99.8374% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `IsValidUTF8` **(Compute Cores)** (Impact: 55.4)
  * `PrintAsCharLiteralTo` **(Compute Cores)** (Impact: 45.7)
    * *Intent:* // Prints a wide or narrow char c as a character literal without the // quotes, escaping it when nec...
  * `CreateUnifiedDiff` **(Many-Argument Workhorses)** (Impact: 45.0)
    * *Intent:* // Create a list of diff hunks in Unified diff format. // Each hunk has a header generated by PrintH...
  * `XmlUnitTestResultPrinter::EscapeXml` **(Compute Cores)** (Impact: 41.9)
    * *Intent:* // Returns an XML-escaped copy of the input string str. If is_attribute // is true, the text is mean...
  * `DefaultDeathTestFactory::Create` **(Many-Argument Workhorses)** (Impact: 37.2)
    * *Intent:* // Creates a concrete DeathTest-derived class that depends on the // --gtest_death_test_style flag, ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 320 instances
* *Manual Memory Allocation (weighted view):* 41
* *State Mutation (weighted view):* 1067
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 832`, Structural Keywords (return/def/void/export) `structural_boundaries: 1084`, Calls & Signatures With Arguments `args: 670`, Function Declarations `func_start: 619`, Class / Struct Declarations `class_start: 49`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 427`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 25`, Duplicated Logic `duplicate_logic: 10`, Unreferenced Definitions `unreferenced_by_name: 262`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 36`, Imports & Includes `import: 104`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Test Assertions `test: 5`, Locks & Synchronization `sync_locks: 30`, Immutability (const/readonly/final) `immutability_locks: 1100`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.531
  * `Betweenness (structural):` 0.002082 | `Closeness (structural):` 0.181184
  * `Imports (Out-Degree: 6):` failure_signal_handler.h, stacktrace.h, symbolize.h, str_cat.h, algorithm, inet.h, cctype, climits...
  * `Imported By (In-Degree: 251):` (Excluded from Brief to save tokens)

### `modules/core/src/matmul.simd.hpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.741)
- **Top Global Matches:** file_cluster_6: 6.741, file_cluster_4: 8.885, file_cluster_15: 16.604
- **Magnitude:** 3969.56 | **LOC:** 2630 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **1**; blast radius 0.14; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `gemmImpl` **(Many-Argument Workhorses)** (Impact: 417.6)
  * `GEMMSingleMul` **(Many-Argument Workhorses)** (Impact: 217.5)
  * `MulTransposedR` **(Many-Argument Workhorses)** (Impact: 88.6)
    * *Intent:* /****************************************************************************************\ * MulTran...
  * `getMulTransposedFunc` **(Many-Argument Workhorses)** (Impact: 76.5)
  * `perspectiveTransform_` **(Many-Argument Workhorses)** (Impact: 73.0)
    * *Intent:* /****************************************************************************************\ * Perspec...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 741 instances
* *State Mutation (weighted view):* 2353
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 398`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 86`, Function Declarations `func_start: 61`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 871`, Commented-Out Code `dead_code: 1`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 229`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.14
  * `Betweenness (structural):` 3.6e-05 | `Closeness (structural):` 0.118999
  * `Imports (Out-Degree: 15):` precomp.hpp
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `modules/core/src/softfloat.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.226)
- **Top Global Matches:** file_cluster_4: 6.226, file_cluster_6: 8.071, file_cluster_15: 12.959
- **Magnitude:** 3905.78 | **LOC:** 4298 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **34** in-repo importer(s); it depends on **2**; blast radius 0.422; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.6%), Guard Balance (formerly Safety Score) (80.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 99.2754% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `softfloat_mulAddF64` **(Many-Argument Workhorses)** (Impact: 103.7)
  * `softfloat_mulAddF32` **(Many-Argument Workhorses)** (Impact: 87.1)
  * `f32_roundToInt` **(Many-Argument Workhorses)** (Impact: 61.2)
  * `f64_roundToInt` **(Many-Argument Workhorses)** (Impact: 61.2)
  * `f64_rem` **(Many-Argument Workhorses)** (Impact: 57.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 704 instances
* *State Mutation (weighted view):* 2273
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 572`, Structural Keywords (return/def/void/export) `structural_boundaries: 429`, Calls & Signatures With Arguments `args: 172`, Function Declarations `func_start: 138`, Class / Struct Declarations `class_start: 33`
* *Risk/State:* State Mutation `state_mutation: 865`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 122`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.422
  * `Betweenness (structural):` 0.000166 | `Closeness (structural):` 0.074994
  * `Imports (Out-Degree: 2):` softfloat.hpp, precomp.hpp
  * `Imported By (In-Degree: 34):` (Excluded from Brief to save tokens)

### `modules/imgproc/src/filter.simd.hpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.808)
- **Top Global Matches:** file_cluster_6: 6.808, file_cluster_4: 9.366, file_cluster_8: 16.693
- **Magnitude:** 3659.46 | **LOC:** 3258 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 0.101; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `operator()` **(Many-Argument Workhorses)** (Impact: 171.1)
  * `getLinearColumnFilter` **(Many-Argument Workhorses)** (Impact: 149.0)
  * `getLinearFilter` **(Many-Argument Workhorses)** (Impact: 91.1)
  * `operator()` **(Many-Argument Workhorses)** (Impact: 90.7)
  * `FilterEngine__proceed` **(Many-Argument Workhorses)** (Impact: 79.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 604 instances
* *State Mutation (weighted view):* 2090
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 417`, Structural Keywords (return/def/void/export) `structural_boundaries: 193`, Calls & Signatures With Arguments `args: 258`, Function Declarations `func_start: 85`, Class / Struct Declarations `class_start: 29`
* *Risk/State:* State Mutation `state_mutation: 882`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 236`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.101
  * `Betweenness (structural):` 0.000198 | `Closeness (structural):` 0.057348
  * `Imports (Out-Degree: 19):` cstddef, filter.hpp, intrin.hpp, precomp.hpp
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `modules/imgproc/src/smooth.simd.hpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.249)
- **Top Global Matches:** file_cluster_8: 7.249, file_cluster_6: 17.397, file_cluster_3: 20.258
- **Magnitude:** 3620.56 | **LOC:** 2736 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 0.109; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (60.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fixedSmoothInvoker` **(Many-Argument Workhorses)** (Impact: 275.4)
  * `hlineSmooth5N14641` **(Many-Argument Workhorses)** (Impact: 89.3)
  * `hlineSmooth5Nabcba` **(Many-Argument Workhorses)** (Impact: 83.2)
  * `hlineSmooth5N` **(Many-Argument Workhorses)** (Impact: 83.1)
  * `operator()` **(Compute Cores)** (Impact: 73.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 763 instances
* *State Mutation (weighted view):* 2493
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 528`, Structural Keywords (return/def/void/export) `structural_boundaries: 196`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 967`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 6`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 250`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.109
  * `Betweenness (structural):` 0.000345 | `Closeness (structural):` 0.066621
  * `Imports (Out-Degree: 13):` filter.hpp, fixedpoint.inl.hpp, intrin.hpp, softfloat.hpp, precomp.hpp, vector
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `modules/imgproc/src/imgwarp.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.439)
- **Top Global Matches:** file_cluster_8: 7.439, file_cluster_6: 10.289, file_cluster_4: 18.618
- **Magnitude:** 3606.58 | **LOC:** 3324 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **7**; blast radius 0.12; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `remapBilinear` **(Many-Argument Workhorses)** (Impact: 314.5)
  * `cv::convertMaps` **(Many-Argument Workhorses)** (Impact: 216.3)
  * `remapLanczos4` **(Many-Argument Workhorses)** (Impact: 125.5)
  * `ocl_warpTransform` **(Many-Argument Workhorses)** (Impact: 122.2)
  * `cv::remap` **(Many-Argument Workhorses)** (Impact: 115.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 478 instances
* *State Mutation (weighted view):* 1673
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 429`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 211`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 717`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 9`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 259`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.12
  * `Betweenness (structural):` 0.000113 | `Closeness (structural):` 0.006304
  * `Imports (Out-Degree: 39):` hal_replacement.hpp, imgwarp.hpp, opencl_kernels_imgproc.hpp, intrin.hpp, softfloat.hpp, configuration.private.hpp, precomp.hpp
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `hal/riscv-rvv/src/imgproc/color.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.644)
- **Top Global Matches:** file_cluster_15: 7.644, file_cluster_16: 9.121, file_cluster_11: 9.203
- **Magnitude:** 3570.34 | **LOC:** 3160 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.067; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Complexity Load (formerly Cognitive Load) (87.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cvtBGRtoLab_f` **(Many-Argument Workhorses)** (Impact: 51.4)
  * `cvtBGRtoMultiPlaneYUV` **(Many-Argument Workhorses)** (Impact: 51.0)
    * *Intent:* // the algorithm is copied from imgproc/src/color_yuv.simd.cpp, // in the functor struct RGB8toYUV42...
  * `cvtBGRtoLab` **(Many-Argument Workhorses)** (Impact: 49.6)
  * `cvtMultiPlaneYUVtoBGR` **(Many-Argument Workhorses)** (Impact: 45.7)
    * *Intent:* // the algorithm is copied from imgproc/src/color_yuv.simd.cpp, // in the functor struct YUV420sp2RG...
  * `Tab` **(I/O & Config Routines)** (Impact: 39.2)
    * *Intent:* // the algorithm is copied from imgproc/src/color_lab.cpp, // in the function static bool createLabT...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 521 instances
* *State Mutation (weighted view):* 1888
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 345`, Structural Keywords (return/def/void/export) `structural_boundaries: 940`, Calls & Signatures With Arguments `args: 265`, Function Declarations `func_start: 236`, Class / Struct Declarations `class_start: 35`
* *Risk/State:* State Mutation `state_mutation: 846`, Duplicated Logic `duplicate_logic: 148`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 226`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.067
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` limits, rvv_hal.hpp
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `modules/core/test/test_math.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.09)
- **Top Global Matches:** file_cluster_4: 7.09, file_cluster_15: 9.28, file_cluster_16: 10.587
- **Magnitude:** 3559.24 | **LOC:** 4234 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.067; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (73.0%), Complexity Load (formerly Cognitive Load) (43.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (38.2%), Dead Code Surface (formerly Dead Code) (8.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Core_PowTest::prepare_to_validation` **(Compute Cores)** (Impact: 107.4)
  * `cvTsPerspectiveTransform` **(Many-Argument Workhorses)** (Impact: 72.9)
  * `cvTsLU` **(Many-Argument Workhorses)** (Impact: 62.3)
    * *Intent:* // LU method that chooses the optimal in a column pivot element
  * `Core_SolvePolyTest::run` **(Compute Cores)** (Impact: 59.2)
  * `Core_SVDTest::get_test_array_types_and_sizes` **(Many-Argument Workhorses)** (Impact: 47.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 625 instances
* *State Mutation (weighted view):* 2024
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 522`, Structural Keywords (return/def/void/export) `structural_boundaries: 228`, Calls & Signatures With Arguments `args: 320`, Function Declarations `func_start: 179`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 774`, Commented-Out Code `dead_code: 12`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 121`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 7`, Test Assertions `test: 300`, Immutability (const/readonly/final) `immutability_locks: 79`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.067
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 33):` float.h, math.h, softfloat.hpp, test_precomp.hpp
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `modules/dnn/src/cuda/array.hpp` (CPP) | Magnitude: 34.92 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 50), Space Indentation (indent_spaces: 41), Function Declarations (func_start: 23), Defensive Checks (assert/try/guards) (safety: 16)
- `modules/ts/include/opencv2/ts/ts_gtest.h` (CPP) | Magnitude: 3480.8 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11012), Structural Keywords (return/def/void/export) (structural_boundaries: 9354), Immutability (const/readonly/final) (immutability_locks: 3247), Explicit Casts & Conversions (explicit_casts: 1451)
- `modules/core/misc/objc/common/CvType.h` (OBJECTIVE-C) | Magnitude: 18.16 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Explicit Casts & Conversions (explicit_casts: 15), Documentation Blocks (doc: 8), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 7)
- `modules/dnn/misc/java/test/DnnForwardAndRetrieve.java` (JAVA) | Magnitude: 9.46 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Imports & Includes (import: 10), Variable Declarations (core_var_decl: 10)
- `modules/core/misc/objc/common/Mat.mm` (OBJECTIVE-C) | Magnitude: 820.26 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 556), Explicit Casts & Conversions (explicit_casts: 296), Pointers & Addressing (pointers: 175), Variable Declarations (core_var_decl: 141)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `modules/features2d/test/test_blobdetector.cpp` (CPP) | Magnitude: 14.74 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), State Mutation (state_mutation: 7), Test Assertions (test: 6), Variable Declarations (core_var_decl: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `modules/imgproc/misc/java/src/java/imgproc+Moments.java` (JAVA) | Magnitude: 307.78 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 211), State Mutation (state_mutation: 89), Public / Exported Surface (api: 79), Calls & Signatures With Arguments (args: 54)
- `modules/core/include/opencv2/core/utils/trace.hpp` (CPP) | Magnitude: 19.9 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Preprocessor Directives & Macros (macros: 64), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 46), Calls & Signatures With Arguments (args: 21)
- `modules/gapi/test/gapi_compile_args_tests.cpp` (CPP) | Magnitude: 14.22 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Function Declarations (func_start: 7), Test Assertions (test: 6)
- `modules/video/src/tracking/detail/tracker_feature_set.cpp` (CPP) | Magnitude: 24.16 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Function Declarations (func_start: 7), Unreferenced Definitions (unreferenced_by_name: 7)
- `modules/core/misc/java/test/SizeTest.java` (JAVA) | Magnitude: 38.92 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 65), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Test Assertions (test: 21), Variable Declarations (core_var_decl: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `modules/core/src/buffer_area.cpp` (CPP) | Magnitude: 97.5 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 107), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Pointers & Addressing (pointers: 26), Function Declarations (func_start: 16)
- `modules/core/src/persistence.hpp` (CPP) | Magnitude: 56.22 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 95), Space Indentation (indent_spaces: 79), Calls & Signatures With Arguments (args: 45), Immutability (const/readonly/final) (immutability_locks: 30)
- `hal/carotene/src/common.hpp` (CPP) | Magnitude: 10.3 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Pointers & Addressing (pointers: 15), Preprocessor Directives & Macros (macros: 10), Explicit Casts & Conversions (explicit_casts: 8)
- `modules/core/misc/objc/common/Double2.mm` (OBJECTIVE-C) | Magnitude: 64.72 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Explicit Casts & Conversions (explicit_casts: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Function Declarations (func_start: 11)
- `modules/core/include/opencv2/core/async.hpp` (CPP) | Magnitude: 19.78 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Immutability (const/readonly/final) (immutability_locks: 11), Calls & Signatures With Arguments (args: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `modules/ml/test/test_kmeans.cpp` (CPP) | Magnitude: 9.38 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Test Assertions (test: 7), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 5)
- `modules/ml/test/test_bayes.cpp` (CPP) | Magnitude: 16.22 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Calls & Signatures With Arguments (args: 13), Test Assertions (test: 5), Variable Declarations (core_var_decl: 5)
- `modules/ml/test/test_lr.cpp` (CPP) | Magnitude: 13.12 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Pointers & Addressing (pointers: 22), Test Assertions (test: 13), Variable Declarations (core_var_decl: 13)
- `modules/features2d/test/test_detectors_regression.cpp` (CPP) | Magnitude: 23.42 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Calls & Signatures With Arguments (args: 12), Function Declarations (func_start: 11), Test Assertions (test: 11)
- `modules/stitching/test/test_blenders.cpp` (CPP) | Magnitude: 3.76 | Delta: **0.159** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Calls & Signatures With Arguments (args: 6), Test Assertions (test: 4), Variable Declarations (core_var_decl: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `platforms/android/gradle-wrapper/gradlew` (SHELL) | Magnitude: 168.16 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 73), State Mutation (state_mutation: 40), Variable Declarations (core_var_decl: 40)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `modules/stitching/include/opencv2/stitching/detail/motion_estimators.hpp` (CPP) | Magnitude: 49.32 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 101), Structural Keywords (return/def/void/export) (structural_boundaries: 55), Pointers & Addressing (pointers: 47), Calls & Signatures With Arguments (args: 41)
- `modules/dnn/src/cuda4dnn/primitives/depth_space_ops.hpp` (CPP) | Magnitude: 23.0 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Pointers & Addressing (pointers: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 12)
- `modules/photo/perf/opencl/perf_denoising.cpp` (CPP) | Magnitude: 27.54 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 10), Calls & Signatures With Arguments (args: 4)
- `modules/gapi/test/internal/gapi_transactions_test.cpp` (CPP) | Magnitude: 82.9 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 175), Test Assertions (test: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Explicit Casts & Conversions (explicit_casts: 36)
- `modules/core/src/ovx.cpp` (CPP) | Magnitude: 34.52 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Variable Declarations (core_var_decl: 9), Function Declarations (func_start: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `samples/java/tutorial_code/ImgTrans/canny_detector/CannyDetectorDemo.java` (JAVA) | Magnitude: 47.3 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Imports & Includes (import: 19), Variable Declarations (core_var_decl: 19)
- `samples/java/tutorial_code/TrackingMotion/generic_corner_detector/CornerDetectorDemo.java` (JAVA) | Magnitude: 91.88 | Delta: **0.156** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 124), Structural Keywords (return/def/void/export) (structural_boundaries: 61), Variable Declarations (core_var_decl: 44), State Mutation (state_mutation: 37)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `modules/gapi/src/streaming/onevpl/data_provider_interface_exception.cpp` (CPP) | Magnitude: 11.56 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Calls & Signatures With Arguments (args: 6), Function Declarations (func_start: 6), Immutability (const/readonly/final) (immutability_locks: 6)
- `modules/imgproc/perf/opencl/perf_pyramid.cpp` (CPP) | Magnitude: 23.38 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Immutability (const/readonly/final) (immutability_locks: 14), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 10)
- `modules/gapi/src/api/kernels_ot.cpp` (CPP) | Magnitude: 6.28 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Immutability (const/readonly/final) (immutability_locks: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Imports & Includes (import: 3)
- `modules/core/test/test_lpsolver.cpp` (CPP) | Magnitude: 37.44 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Variable Declarations (core_var_decl: 26), Calls & Signatures With Arguments (args: 24), Explicit Casts & Conversions (explicit_casts: 22)
- `hal/openvx/include/ivx_lib_debug.hpp` (CPP) | Magnitude: 4.78 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Preprocessor Directives & Macros (macros: 3), Function Declarations (func_start: 2), Immutability (const/readonly/final) (immutability_locks: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `modules/imgproc/test/test_fitellipse_ams.cpp` (CPP) | Magnitude: 284.18 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 288), Calls & Signatures With Arguments (args: 246), State Mutation (state_mutation: 235), Variable Declarations (core_var_decl: 29)
- `modules/imgproc/test/test_fitellipse_direct.cpp` (CPP) | Magnitude: 284.18 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 288), Calls & Signatures With Arguments (args: 246), State Mutation (state_mutation: 235), Variable Declarations (core_var_decl: 29)
- `samples/winrt/ImageManipulations/pch.h` (CPP) | Magnitude: 13.64 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Imports & Includes (import: 6), Preprocessor Directives & Macros (macros: 1)
- `modules/core/include/opencv2/core/cuda/color.hpp` (CPP) | Magnitude: 19.08 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 197), Preprocessor Directives & Macros (macros: 23), Calls & Signatures With Arguments (args: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `modules/gapi/perf/common/gapi_imgproc_perf_tests.hpp` (CPP) | Magnitude: 16.84 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 55), Class / Struct Declarations (class_start: 52), Space Indentation (indent_spaces: 32), Imports & Includes (import: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `samples/cpp/tutorial_code/calib3d/real_time_pose_estimation/src/Utils.cpp` (CPP) | Magnitude: 234.18 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 219), Variable Declarations (core_var_decl: 99), snake_case Names (design_snake_case: 90), State Mutation (state_mutation: 50)
- `modules/imgproc/src/min_enclosing_convex_polygon.cpp` (CPP) | Magnitude: 632.72 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 551), State Mutation (state_mutation: 129), Variable Declarations (core_var_decl: 129), snake_case Names (design_snake_case: 128)
- `modules/core/src/trace.cpp` (CPP) | Magnitude: 626.52 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 739), Pointers & Addressing (pointers: 159), Branches & Conditionals (branch: 147), Variable Declarations (core_var_decl: 107)
- `modules/videoio/src/cap_mfx_common.hpp` (CPP) | Magnitude: 135.9 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 179), Structural Keywords (return/def/void/export) (structural_boundaries: 83), Branches & Conditionals (branch: 37), Calls & Signatures With Arguments (args: 36)
- `modules/dnn/src/net_impl.cpp` (CPP) | Magnitude: 1874.42 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1751), Branches & Conditionals (branch: 484), Variable Declarations (core_var_decl: 408), State Mutation (state_mutation: 296)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `samples/android/tutorial-3-cameracontrol/src/org/opencv/samples/tutorial3/Tutorial3View.java` (JAVA) | Magnitude: 51.62 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Imports & Includes (import: 19), Public / Exported Surface (api: 12)
- `samples/android/tutorial-3-cameracontrol/src/org/opencv/samples/tutorial3/Tutorial3Activity.java` (JAVA) | Magnitude: 102.94 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 136), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Imports & Includes (import: 28), Variable Declarations (core_var_decl: 24)
- `modules/core/misc/objc/common/DMatch.h` (OBJECTIVE-C) | Magnitude: 27.78 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Explicit Casts & Conversions (explicit_casts: 18), Public / Exported Surface (api: 14), Documentation Blocks (doc: 10), Function Declarations (func_start: 9)
- `modules/core/misc/java/src/java/core+MatOfByte.java` (JAVA) | Magnitude: 74.42 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 76), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Branches & Conditionals (branch: 13), Public / Exported Surface (api: 13)
- `modules/core/src/precomp.hpp` (CPP) | Magnitude: 105.54 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 166), Space Indentation (indent_spaces: 114), Immutability (const/readonly/final) (immutability_locks: 55), Preprocessor Directives & Macros (macros: 41)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `modules/dnn/src/int8layers/convolution_layer.cpp` (CPP) | Magnitude: 1497.74 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1274), Variable Declarations (core_var_decl: 412), State Mutation (state_mutation: 392), snake_case Names (design_snake_case: 328)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `samples/android/video-recorder/src/org/opencv/samples/recorder/RecorderActivity.java` (JAVA) | Magnitude: 211.44 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 257), Structural Keywords (return/def/void/export) (structural_boundaries: 73), State Mutation (state_mutation: 49), Variable Declarations (core_var_decl: 44)
- `modules/videoio/src/cap_mfx_reader.hpp` (CPP) | Magnitude: 16.64 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Pointers & Addressing (pointers: 8), Class / Struct Declarations (class_start: 7)
- `modules/java/generator/android-21/java/org/opencv/android/Camera2Renderer.java` (JAVA) | Magnitude: 152.98 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 252), Structural Keywords (return/def/void/export) (structural_boundaries: 59), Variable Declarations (core_var_decl: 36), camelCase Names (design_camel_case: 24)
- `modules/videoio/src/plugin_writer_api.hpp` (CPP) | Magnitude: 16.28 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 19), Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Documentation Blocks (doc: 14)
- `platforms/android/build_aar.sh` (SHELL) | Magnitude: 19.36 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 20), Print / Console Output (debug_prints: 11), Variable Declarations (core_var_decl: 9), UPPER_CASE Names (design_upper_case: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_8
- `modules/features2d/src/agast.cpp` (CPP) | Magnitude: 11746.16 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8007), Branches & Conditionals (branch: 5365), Structural Keywords (return/def/void/export) (structural_boundaries: 1710), Variable Declarations (core_var_decl: 168)
- `modules/core/src/matrix_transform.cpp` (CPP) | Magnitude: 1184.62 | Delta: **0.159** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 756), State Mutation (state_mutation: 248), Variable Declarations (core_var_decl: 222), snake_case Names (design_snake_case: 210)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `samples/cpp/convexhull.cpp` (CPP) | Magnitude: 47.3 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), State Mutation (state_mutation: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Branches & Conditionals (branch: 6)
- `modules/video/misc/python/test/test_lk_homography.py` (PYTHON) | Magnitude: 109.82 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), State Mutation (state_mutation: 40), Variable Declarations (core_var_decl: 31), snake_case Names (design_snake_case: 20)
- `samples/cpp/tutorial_code/ml/non_linear_svms/non_linear_svms.cpp` (CPP) | Magnitude: 55.18 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Variable Declarations (core_var_decl: 30), snake_case Names (design_snake_case: 21), State Mutation (state_mutation: 18)
- `platforms/android/build_static_aar.py` (PYTHON) | Magnitude: 214.72 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 166), Variable Declarations (core_var_decl: 55), State Mutation (state_mutation: 51), snake_case Names (design_snake_case: 46)
- `samples/cpp/tutorial_code/features2D/feature_homography/SURF_FLANN_matching_homography_Demo.cpp` (CPP) | Magnitude: 34.24 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Explicit Casts & Conversions (explicit_casts: 15), Variable Declarations (core_var_decl: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `modules/dnn/src/onnx/onnx_importer.cpp` -> Churn: **99.59%** | Cog Load: 68.5215% | Debt: 17.2283%
- `hal/ipp/src/warp_ipp.cpp` -> Churn: **79.25%** | Cog Load: 54.0247% | Debt: 19.4283%
- `modules/objdetect/src/aruco/aruco_detector.cpp` -> Churn: **74.31%** | Cog Load: 64.3202% | Debt: 65.1355%
- `modules/objdetect/src/aruco/charuco_detector.cpp` -> Churn: **62.73%** | Cog Load: 66.1206% | Debt: 56.4657%
- `modules/gapi/include/opencv2/gapi/infer/ov.hpp` -> Churn: **59.65%** | Cog Load: 2.8489% | Debt: 89.9121%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `modules/imgproc/src/smooth.simd.hpp` -> **Madan mohan Manokar** (100.0% isolated ownership) | Magnitude: 3620.56
- `modules/imgproc/src/hough.cpp` -> **AdwaithBatchu** (100.0% isolated ownership) | Magnitude: 2751.48
- `modules/calib3d/src/usac/ransac_solvers.cpp` -> **Vincent Rabaud** (100.0% isolated ownership) | Magnitude: 2444.14
- `modules/java/generator/gen_java.py` -> **Alexander Smorkalov** (100.0% isolated ownership) | Magnitude: 2394.4
- `modules/videoio/src/cap_dshow.cpp` -> **satyam yadav** (100.0% isolated ownership) | Magnitude: 2250.9

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `modules/core/include/opencv2/core/utility.hpp` -> **Severity: 2.676** (Bridge: 0.0269 * Flux: 99.4814%)
- `samples/dnn/object_detection.cpp` -> **Severity: 2.016** (Bridge: 0.0202 * Flux: 99.9712%)
- `modules/gapi/src/api/gcomputation.cpp` -> **Severity: 1.867** (Bridge: 0.027 * Flux: 69.1279%)
- `modules/calib3d/src/usac/ransac_solvers.cpp` -> **Severity: 1.843** (Bridge: 0.0184 * Flux: 100.0%)
- `modules/core/src/system.cpp` -> **Severity: 1.575** (Bridge: 0.0158 * Flux: 99.9494%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `modules/core/src/system.cpp` -> **Severity: 21.174** (Embedded: 0.3192 * Error Risk: 66.3452%)
- `modules/core/src/matrix.cpp` -> **Severity: 19.7** (Embedded: 0.2545 * Error Risk: 77.4021%)
- `modules/core/src/persistence.cpp` -> **Severity: 18.885** (Embedded: 0.2457 * Error Risk: 76.8613%)
- `modules/core/include/opencv2/core/matx.inl.hpp` -> **Severity: 18.404** (Embedded: 0.2362 * Error Risk: 77.9102%)
- `modules/core/include/opencv2/core/utility.hpp` -> **Severity: 18.341** (Embedded: 0.2764 * Error Risk: 66.3538%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `modules/core/include/opencv2/core/cvdef.h` -> **Severity: 3002.8** (Blast Radius: 37.535 * Doc Risk: 80.0%)
- `modules/core/src/system.cpp` -> **Severity: 2999.808** (Blast Radius: 30.351 * Doc Risk: 98.8372%)
- `modules/photo/src/fast_nlmeans_denoising_invoker_commons.hpp` -> **Severity: 1512.3** (Blast Radius: 15.123 * Doc Risk: 100.0%)
- `modules/python/package/cv2/__init__.py` -> **Severity: 1329.7** (Blast Radius: 13.297 * Doc Risk: 100.0%)
- `modules/core/include/opencv2/core/base.hpp` -> **Severity: 1238.305** (Blast Radius: 13.071 * Doc Risk: 94.7368%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 3187 literal sites + 27 sites through wrappers = 3214
- **`memory_alloc`:** 2148 literal sites + 413 sites through wrappers = 2561
- **`panics_and_aborts`:** 1897 literal sites + 2 sites through wrappers = 1899

- `CV_OCL_RUN` (macro, memory_alloc, via CV_OCL_RUN_): 75 call sites in 52 files -- `modules/core/include/opencv2/core/opencl/ocl_defs.hpp`
- `getWindowMutex` (function, memory_alloc, primitive): 46 call sites in 3 files -- `modules/highgui/src/window.cpp`
- `CV_IMPL_ADD` (macro, memory_alloc, via useCollection): 45 call sites in 15 files -- `modules/core/include/opencv2/core/utils/instrumentation.hpp`
- `CV_LOCK_MUTEX` (macro, memory_alloc, via getWindowMutex): 24 call sites in 1 files -- `modules/highgui/src/window_gtk.cpp`
- `setIppErrorStatus` (macro, memory_alloc, via setIppStatus): 24 call sites in 7 files -- `modules/core/include/opencv2/core/private.hpp`
- `CHK` (macro, memory_alloc, primitive): 22 call sites in 3 files -- `modules/videoio/src/cap_winrt/MFIncludes.hpp`
- `cvGetWindow` (function, memory_alloc, primitive): 22 call sites in 1 files -- `modules/highgui/src/window_cocoa.mm`
- `_VerifyNotShutdown` (function, memory_alloc, via CHK): 18 call sites in 1 files -- `modules/videoio/src/cap_winrt/MediaSink.hpp`
- `getImplData` (function, memory_alloc, primitive): 18 call sites in 1 files -- `modules/core/src/system.cpp`
- `getIPPSingleton` (function, memory_alloc, primitive): 16 call sites in 1 files -- `modules/core/src/system.cpp`
- `getCoreTlsData` (function, memory_alloc, via getCoreTlsDataTLS): 8 call sites in 3 files -- `modules/core/src/system.cpp`
- `CV_OCL_RUN_` (macro, memory_alloc, via CV_IMPL_ADD): 7 call sites in 5 files -- `modules/core/include/opencv2/core/opencl/ocl_defs.hpp`
*(+66 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 232366 call pairs -- scoped 31.5%, unique 2.5%, ambiguous 21.9%, external 44.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| cpp | 199139 | 33.1% | 2.6% | 23.3% | 41.0% |
| python | 14235 | 17.2% | 0.0% | 9.6% | 73.2% |
| java | 9940 | 33.7% | 0.4% | 21.9% | 44.0% |
| swift | 2887 | 5.2% | 10.3% | 6.5% | 78.0% |
| objective-c | 2657 | 28.9% | 4.1% | 21.2% | 45.8% |
| c | 1910 | 4.8% | 8.5% | 5.8% | 80.9% |
| javascript | 1146 | 23.4% | 0.0% | 0.0% | 76.6% |
| shell | 138 | 18.1% | 0.0% | 0.0% | 81.9% |
| kotlin | 101 | 7.9% | 8.9% | 33.7% | 49.5% |
| html | 82 | 9.8% | 0.0% | 0.0% | 90.2% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 2393 source files by call graph, 1148 headers by include count, 811 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `modules/imgcodecs/src/loadsave.cpp` | 288 (+1 possible) | 579 | 665 |
| `modules/ts/src/ts_gtest.cpp` | 260 (+10 possible) | 1496 | 1972 |
| `modules/core/src/matrix_wrap.cpp` | 239 (+20 possible) | 559 | 1284 |
| `modules/core/src/system.cpp` | 154 (+825 possible) | 397 | 783 |
| `modules/core/misc/java/src/java/core+Mat.java` | 142 (+7 possible) | 742 | 901 |

| Header | Files that include it |
|---|---|
| `modules/core/include/opencv2/core.hpp` | 341 |
| `modules/imgproc/include/opencv2/imgproc.hpp` | 300 |
| `modules/highgui/include/opencv2/highgui.hpp` | 289 |
| `modules/dnn/src/precomp.hpp` | 148 |
| `modules/imgcodecs/include/opencv2/imgcodecs.hpp` | 132 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| numpy | 221 | 224 | 0 |
| android.util | 31 | 39 | 0 |
| android.view | 20 | 65 | 0 |
| android.os | 19 | 27 | 0 |
| android.content | 18 | 26 | 0 |
| benchmark | 16 | 16 | 0 |
| android.widget | 13 | 17 | 0 |
| Eigen | 12 | 17 | 0 |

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
