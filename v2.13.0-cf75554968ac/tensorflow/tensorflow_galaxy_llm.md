# ARCHITECTURAL_BRIEF: tensorflow
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/tensorflow/tensorflow.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 24380 analyzed artifact(s), 3588362 LOC.
- **Load-bearing artifact:** `tensorflow/core/framework/tensor.h` -- 1500 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `tensorflow/lite/testing/generate_examples_lib.py` -- pulls in 163 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `tensorflow/python/ops/image_ops_test.py` at magnitude 5297.18 (structural weight, not risk).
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
| Total Artifacts | 35746 |
| Analyzed Artifacts (Scanned) | 24380 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 11366 |
| Total LOC | 3588362 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 68.2% |
| Dominant Lang | CPP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6755 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.073 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 6.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | n/a (not computed) | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 468 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CPP | 10551 | 1844687 | 43.3% |
| PBTXT | 7606 | 803346 | 31.2% |
| PYTHON | 3203 | 748123 | 13.1% |
| MLIR | 941 | 77747 | 3.9% |
| MARKDOWN | 723 | 0 | 3.0% |
| SHELL | 211 | 9312 | 0.9% |
| PROTO | 201 | 7001 | 0.8% |
| JAVA | 180 | 20572 | 0.7% |
| PLAINTEXT | 126 | 0 | 0.5% |
| TD | 120 | 45563 | 0.5% |
| OBJECTIVE-C | 105 | 7016 | 0.4% |
| XML | 77 | 8 | 0.3% |
| HTML | 57 | 9876 | 0.2% |
| C | 47 | 1851 | 0.2% |
| GO | 40 | 5817 | 0.2% |
| DOCKERFILE | 34 | 1155 | 0.1% |
| JSON | 33 | 1848 | 0.1% |
| BINARY_THREAT | 33 | 33 | 0.1% |
| YAML | 27 | 1048 | 0.1% |
| SWIFT | 18 | 1348 | 0.1% |
| BATCH | 12 | 308 | 0.0% |
| GROOVY | 9 | 343 | 0.0% |
| MAKEFILE | 8 | 316 | 0.0% |
| RUBY | 6 | 219 | 0.0% |
| CSV | 3 | 230 | 0.0% |
| M4 | 2 | 63 | 0.0% |
| PERL | 2 | 152 | 0.0% |
| CSHARP | 2 | 272 | 0.0% |
| CSS | 2 | 72 | 0.0% |
| JAVASCRIPT | 1 | 36 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 3 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 24342 |
| unknown | unknown | 33 |
| latin-1 | latin-1-fallback | 3 |
| utf-8 | bom | 2 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 38%, Data / Markup / Trivial 16%, Large Core Modules (3) 10%, Parameter Forwarders Files 8%, Many-Argument Workhorses Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 23485 | 96.3% |
| Unknown | 33 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 854 | 3.5% |
| Static: Minified & Vendor Opaque Mass | 8 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 11366*

**Composition by Extension & Reason:**
- `.cc`: 3659x Excluded (ignored directory: third_party), 16x Excluded (ignored directory: debug), 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.h`: 2388x Excluded (ignored directory: third_party), 8x Excluded (ignored directory: debug), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 844x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 419x Excluded (ignored directory: third_party), 206x Excluded (Binary Format Detected)
- `.md`: 130x Excluded (Machine-Generated Source Code Signature: 39 LOC), 118x Excluded (ignored directory: third_party), 23x Excluded (Machine-Generated Source Code Signature: 96 LOC)
- `.mlir`: 422x Excluded (ignored directory: third_party), 7x Excluded (Saturation: Line 2 exceeds 500 chars), 4x Excluded (Saturation: Line 5 exceeds 500 chars)
- `.hlo`: 281x Excluded (ignored directory: third_party)
- `.pbtxt`: 204x Excluded: Neighborhood Micro-Mass Limit Exceeded, 12x Excluded (ignored directory: third_party), 6x Excluded (Saturation: Line 9 exceeds 500 chars)
- `.bzl`: 214x Excluded (ignored directory: third_party), 1x Excluded (Machine-Generated Source Code Signature: 175 LOC)
- `.html`: 7x Excluded (Machine-Generated Source Code Signature: 311 LOC), 7x Excluded (ignored directory: Classes), 4x Excluded (Saturation: Line 8 exceeds 500 chars)
- `.py`: 81x Excluded (ignored directory: third_party), 77x Excluded (ignored directory: debug), 1x Excluded (Machine-Generated Source Code Signature: 122 LOC)
- `.png`: 143x Excluded (Explicitly Denied Extension: '.png')
- `.build`: 130x Excluded (ignored directory: third_party), 5x Unsupported Format (.build), 2x Excluded (Unsupported Extension: '.BUILD')
- `.proto`: 130x Excluded (ignored directory: third_party), 3x Excluded (ignored directory: debug)
- `.tmpl`: 106x Excluded (Unsupported Extension: '.tmpl')
- `.bin`: 89x Excluded (Unsupported Extension: '.bin'), 12x Excluded (Binary Format Detected), 1x Unsupported Format (.bin)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 11.2 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 96.6 | 22.6 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 22.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 9.0 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 4.6 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.7 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 23.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.9 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 1.2 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 41.8 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 80274 | 6815 | 7 | `tensorflow/core/kernels/image/non_max_suppression_op_test.cc` |
| cleanup | 25473 | 2505 | 1 | `tensorflow/python/feature_column/feature_column_test.py` |
| guards | 231655 | 10864 | 24 | `tensorflow/lite/kernels/internal/optimized/optimized_ops.h` |
| danger | 27149 | 3101 | 1 | `tensorflow/python/framework/ops.py` |
| concurrency | 4227 | 1087 | 0 | `tensorflow/python/ops/parallel_for/control_flow_ops_test.py` |
| connectivity | 69528 | 7319 | 5 | `tensorflow/python/eager/polymorphic_function/polymorphic_function_test.py` |
| io | 5211 | 708 | 0 | `tensorflow/lite/g3doc/api_docs/c/group/c-api.html` |
| crypto | 15 | 14 | 0 | `tensorflow/python/pywrap_tensorflow.py` |
| ipc | 299 | 115 | 0 | `tensorflow/lite/tools/pip_package/Makefile` |
| time | 355 | 127 | 0 | `tensorflow/tools/gcs_test/python/gcs_smoke.py` |
| serialization | 1258 | 491 | 0 | `tensorflow/python/kernel_tests/io_ops/parsing_ops_test.py` |
| regex | 621 | 235 | 0 | `tensorflow/java/src/gen/perl/tftypes.pl` |
| events | 1501 | 337 | 0 | `tensorflow/python/distribute/coordinator/cluster_coordinator.py` |
| tests | 130244 | 3764 | 8 | `tensorflow/python/feature_column/feature_column_test.py` |
| docs | 28934 | 3642 | 1 | `tensorflow/c/experimental/filesystem/filesystem_interface.h` |
| debt | 15431 | 3849 | 1 | `tensorflow/python/saved_model/load_test.py` |
| mutation | 791839 | 11888 | 74 | `tensorflow/lite/kernels/internal/optimized/depthwiseconv_uint8_transitional.h` |
| dead_code | 64119 | 8264 | 7 | `tensorflow/compiler/tests/randomized_tests.cc` |
| credential | 95 | 30 | 0 | `tensorflow/core/grappler/mutable_graph_view_test.cc` |
| threat | 89 | 29 | 0 | `tensorflow/python/kernel_tests/strings_ops/unicode_decode_op_test.py` |
| ml_ai | 36531 | 3909 | 4 | `tensorflow/lite/testing/generate_examples_lib.py` |
| ui | 176 | 39 | 0 | `tensorflow/lite/g3doc/api_docs/swift/Enums/InterpreterError.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tensorflow/lite/g3doc/api_docs/c/group/c-api.html` (Hits: 452)
- `tensorflow/python/kernel_tests/data_structures/tensor_array_ops_test.py` (Hits: 195)
- `tensorflow/lite/g3doc/api_docs/cc/class/tflite/impl/interpreter.html` (Hits: 152)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **tensor.h** (`tensorflow/core/framework/tensor.h`) — 1500 inbound connections
2. **tensor_shape.h** (`tensorflow/core/framework/tensor_shape.h`) — 1411 inbound connections
3. **op_kernel.h** (`tensorflow/core/framework/op_kernel.h`) — 1327 inbound connections
4. **dstatus.h** (`tensorflow/dtensor/cc/dstatus.h`) — 1112 inbound connections
5. **test.py** (`tensorflow/python/platform/test.py`) — 1038 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **generate_examples_lib.py** (`tensorflow/lite/testing/generate_examples_lib.py`) — 163 outbound dependencies
2. **graph_to_tf_executor.cc** (`tensorflow/compiler/mlir/tf2xla/api/v2/graph_to_tf_executor.cc`) — 117 outbound dependencies
3. **flatbuffer_export.cc** (`tensorflow/compiler/mlir/lite/flatbuffer_export.cc`) — 116 outbound dependencies
4. **import_model.cc** (`tensorflow/compiler/mlir/tensorflow/translate/import_model.cc`) — 111 outbound dependencies
5. **graph_executor.cc** (`tensorflow/core/tfrt/graph_executor/graph_executor.cc`) — 104 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `NNAPIDelegateKernel::Validate` **(Many-Argument Workhorses)** (@ `tensorflow/lite/delegates/nnapi/nnapi_delegate.cc`) -> Impact: **955.9** | LOC: 1299
  * *Intent:* // Return a function that knows how to translate a node into its operands // when called. You can use this function to see if a node is supported // (...
- `NNAPIDelegateKernel::Map` **(Many-Argument Workhorses)** (@ `tensorflow/lite/delegates/nnapi/nnapi_delegate.cc`) -> Impact: **718.8** | LOC: 912
- `ParseOpDataTfLite` **(Many-Argument Workhorses)** (@ `tensorflow/lite/core/api/flatbuffer_conversions.cc`) -> Impact: **685.4** | LOC: 872
- `GetBuiltinOperatorVersion` **(Compute Cores)** (@ `tensorflow/compiler/mlir/lite/tools/versioning/op_version.cc`) -> Impact: **669.6** | LOC: 1089
- `ParseOpDataTfLite` **(Many-Argument Workhorses)** (@ `tensorflow/compiler/mlir/lite/core/api/flatbuffer_conversions.cc`) -> Impact: **628.5** | LOC: 854
- `DistributedTPURewritePass::BuildExecuteNodes` **(Many-Argument Workhorses)** (@ `tensorflow/core/tpu/graph_rewrite/distributed_tpu_rewrite_pass.cc`) -> Impact: **548.6** | LOC: 684
- `ConvGeneric::GuessBestParams` **(Many-Argument Workhorses)** (@ `tensorflow/lite/delegates/gpu/common/tasks/conv_generic.cc`) -> Impact: **529.9** | LOC: 397
- `NNAPIDelegateKernel::AddOpsAndTensors` **(Many-Argument Workhorses)** (@ `tensorflow/lite/delegates/nnapi/nnapi_delegate.cc`) -> Impact: **513.8** | LOC: 675
- `ConvGeneric::GenerateConv` **(Many-Argument Workhorses)** (@ `tensorflow/lite/delegates/gpu/common/tasks/conv_generic.cc`) -> Impact: **492.6** | LOC: 773
- `MakeIntList` **(Compute Cores)** (@ `tensorflow/python/eager/pywrap_tfe_src.cc`) -> Impact: **440.1** | LOC: 1476

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `tensorflow/core/kernels` | 1156 | 82564.34 | 13.18% | 19.53% |
| `tensorflow/python/ops` | 203 | 75119.28 | 35.55% | 50.83% |
| `tensorflow/lite/kernels` | 362 | 49055.48 | 20.0% | 47.14% |
| `tensorflow/python/framework` | 188 | 38041.76 | 24.01% | 53.01% |
| `tensorflow/python/distribute` | 102 | 34137.64 | 40.63% | 77.43% |
| `tensorflow/core/common_runtime` | 295 | 29231.42 | 15.69% | 41.38% |
| `tensorflow/core/framework` | 232 | 28711.02 | 14.31% | 38.72% |
| `tensorflow/core/grappler/optimizers` | 87 | 26989.76 | 18.73% | 35.94% |
| `tensorflow/core/ops/compat/ops_history_v2` | 1563 | 26543.62 | 0.0% | 0.0% |
| `tensorflow/lite/kernels/internal/optimized` | 30 | 23919.66 | 29.18% | 16.27% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `tensorflow/compiler/mlir/python/mlir_wrapper/mlir_wrapper.pyi` -> **100.0%** Exposure
- `tensorflow/compiler/mlir/tfr/python/tfr_gen_test.py` -> **100.0%** Exposure
- `tensorflow/core/function/capture/free_vars_detect_test.py` -> **100.0%** Exposure
- `tensorflow/core/function/integration_test/side_inputs_manual_api_test.py` -> **100.0%** Exposure
- `tensorflow/core/function/integration_test/side_inputs_test.py` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `ci/official/utilities/setup_docker.sh` -> **100.0%** Exposure
- `tensorflow/go/genop/generate.sh` -> **100.0%** Exposure
- `tensorflow/lite/delegates/gpu/cl/run_tests.sh` -> **100.0%** Exposure
- `tensorflow/lite/ios/hide_symbols_with_allowlist.sh` -> **100.0%** Exposure
- `tensorflow/lite/ios/hide_xcframework_symbols_with_allowlist.sh` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tensorflow/python/eager/polymorphic_function/polymorphic_function_test.py` -> **239** Orphaned Functions | **71** Duplicates
- `tensorflow/python/kernel_tests/control_flow/control_flow_ops_py_test.py` -> **242** Orphaned Functions | **34** Duplicates
- `tensorflow/python/ops/image_ops_test.py` -> **203** Orphaned Functions | **64** Duplicates
- `tensorflow/compiler/tests/randomized_tests.cc` -> **255** Orphaned Functions | **0** Duplicates
- `tensorflow/tools/ci_build/osx/arm64/tensorflow_metal_plugin_test.py` -> **216** Orphaned Functions | **8** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `tensorflow/core/platform/cloud/testdata/service_account_credentials.json` -> **99.9998%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `54` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `126663` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `tensorflow/python/ops/image_ops_test.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.273)
- **Top Global Matches:** file_cluster_15: 7.273, file_cluster_16: 7.803, file_cluster_12: 8.33
- **Magnitude:** 5297.18 | **LOC:** 6803 | **CtrlFlow:** 6.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 0.017; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Complexity Load (formerly Cognitive Load) (76.4%), Guard Balance (formerly Safety Score) (74.9%)
- **Documentation Coverage:** 91.9137% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testDecodeImageShapeInferenceInDataPipeline` **(I/O & Config Routines)** (Impact: 25.2)
    * *Intent:* """Test that decode_image sets proper shape inference in tf.data pipelines. This test verifies the f...
  * `testRandomFlipStatelessWithBatch` **(Compute Cores)** (Impact: 23.2)
  * `testReturnDtypeV2` **(Compute Cores)** (Impact: 18.7)
  * `testDataTypes` **(Compute Cores)** (Impact: 17.6)
    * *Intent:* # Test case for GitHub issue 20199. boxes_np = [[0, 0, 1, 1], [0, 0.1, 1, 1.1], [0, -0.1, 1, 0.9], [...
  * `testRandomFlipStateless` **(Compute Cores)** (Impact: 17.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 593 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 3224
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 316`, Structural Keywords (return/def/void/export) `structural_boundaries: 948`, Calls & Signatures With Arguments `args: 409`, Function Declarations `func_start: 408`, Class / Struct Declarations `class_start: 49`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 2038`, TODO / Stub Markers `planned_debt: 13`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 64`, Unreferenced Definitions `unreferenced_by_name: 203`
* *Architecture:* Public / Exported Surface `api: 383`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 41`, Test Assertions `test: 444`, Resource Cleanup (close/free/dispose) `cleanup: 340`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 21):` absl.testing, colorsys, contextlib, functools, itertools, math, numpy, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tensorflow/lite/delegates/nnapi/nnapi_delegate.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.261)
- **Top Global Matches:** file_cluster_4: 6.261, file_cluster_6: 10.203, file_cluster_15: 12.238
- **Magnitude:** 5281.54 | **LOC:** 7098 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **46**; blast radius 0.064; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (68.1%), Guard Balance (formerly Safety Score) (60.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `NNAPIDelegateKernel::Validate` **(Many-Argument Workhorses)** (Impact: 955.9)
    * *Intent:* // Return a function that knows how to translate a node into its operands // when called. You can us...
  * `NNAPIDelegateKernel::Map` **(Many-Argument Workhorses)** (Impact: 718.8)
  * `NNAPIDelegateKernel::AddOpsAndTensors` **(Many-Argument Workhorses)** (Impact: 513.8)
  * `NNAPIDelegateKernel::Invoke` **(Many-Argument Workhorses)** (Impact: 225.2)
  * `AddTensor` **(Many-Argument Workhorses)** (Impact: 142.9)
    * *Intent:* // Adds a new NN API tensor that shadows the TF Lite tensor `tensor_index`. // This returns the NN A...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 388 instances
* *State Mutation (weighted view):* 1276
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1205`, Structural Keywords (return/def/void/export) `structural_boundaries: 537`, Calls & Signatures With Arguments `args: 270`, Function Declarations `func_start: 145`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 500`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 37`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 4`, Imports & Includes `import: 46`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 32`, Immutability (const/readonly/final) `immutability_locks: 461`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.064
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 32):` Core, algorithm, cinttypes, cstdarg, cstddef, cstdint, cstdio, cstring...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `tensorflow/lite/kernels/internal/optimized/depthwiseconv_uint8_transitional.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.854)
- **Top Global Matches:** file_cluster_6: 6.854, file_cluster_4: 11.351, file_cluster_8: 14.818
- **Magnitude:** 5153.94 | **LOC:** 8130 | **CtrlFlow:** 6.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.018; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.7%), Complexity Load (formerly Cognitive Load) (70.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Run` **(Many-Argument Workhorses)** (Impact: 140.1)
  * `PackMacroBlockIntrinsics` **(Many-Argument Workhorses)** (Impact: 132.4)
    * *Intent:* /*max_padding=*/1> {
  * `PackMacroBlockIntrinsics` **(Many-Argument Workhorses)** (Impact: 118.6)
    * *Intent:* /*max_padding=*/1> {
  * `Run` **(Many-Argument Workhorses)** (Impact: 66.7)
  * `Run` **(Many-Argument Workhorses)** (Impact: 63.7)
    * *Intent:* /*max_padding=*/0> {
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 616 instances
* *State Mutation (weighted view):* 3558
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 395`, Structural Keywords (return/def/void/export) `structural_boundaries: 269`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 80`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* State Mutation `state_mutation: 2326`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 9`, Duplicated Logic `duplicate_logic: 43`
* *Architecture:* Imports & Includes `import: 7`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 698`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.018
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 7):` algorithm, compatibility.h, cpu_check.h, depthwiseconv_uint8.h, depthwiseconv_uint8_3x3_filter.h, depthwiseconv_uint8.h, types.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tensorflow/lite/kernels/internal/optimized/optimized_ops.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.415)
- **Top Global Matches:** file_cluster_15: 8.415, file_cluster_16: 9.424, file_cluster_4: 9.459
- **Magnitude:** 4771.22 | **LOC:** 8165 | **CtrlFlow:** 8.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **76** in-repo importer(s); it depends on **41**; blast radius 0.155; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (70.3%), Guard Balance (formerly Safety Score) (66.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ShuffledFullyConnectedWorkerImpl` **(Many-Argument Workhorses)** (Impact: 116.5)
    * *Intent:* // Internal function doing the actual arithmetic work for // ShuffledFullyConnected. // May be calle...
  * `HybridConvPerChannel` **(Many-Argument Workhorses)** (Impact: 63.6)
  * `Col2im` **(Many-Argument Workhorses)** (Impact: 63.2)
    * *Intent:* // Returns in 'im_data' (assumed to be zero-initialized) image patch in storage // order (planes, he...
  * `PadImpl` **(Many-Argument Workhorses)** (Impact: 51.6)
    * *Intent:* // This makes heavy use of Offset, along with conditional branches. There may be // opportunities fo...
  * `ShuffledFullyConnected` **(Many-Argument Workhorses)** (Impact: 51.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 564 instances
* *State Mutation (weighted view):* 2337
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 493`, Structural Keywords (return/def/void/export) `structural_boundaries: 749`, Calls & Signatures With Arguments `args: 221`, Function Declarations `func_start: 174`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1209`, Commented-Out Code `dead_code: 20`, TODO / Stub Markers `planned_debt: 36`, FIXME / HACK Markers `fragile_debt: 9`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Immutability (const/readonly/final) `immutability_locks: 1937`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.155
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 41):` Accelerate.h, Core, algorithm, assert.h, cmath, cstdint, cstring, fixedpoint.h...
  * `Imported By (In-Degree: 76):` (Excluded from Brief to save tokens)

### `tensorflow/python/ops/parallel_for/pfor.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.027)
- **Top Global Matches:** file_cluster_12: 9.027, file_cluster_16: 9.968, file_cluster_4: 11.266
- **Magnitude:** 4691.94 | **LOC:** 5227 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 0.022; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.9%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_convert_helper` **(Many-Argument Workhorses)** (Impact: 133.6)
  * `_process_body` **(Many-Argument Workhorses)** (Impact: 40.4)
  * `__call__` **(Compute Cores)** (Impact: 40.3)
    * *Intent:* """Converter for the V2 while_loop. The conversion of a while_loop is another while_loop. The argume...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 37.7)
  * `_process_cond_stacked` **(Many-Argument Workhorses)** (Impact: 32.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 742 instances
* *Async & Concurrency (weighted view):* 39
* *State Mutation (weighted view):* 2765
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 522`, Structural Keywords (return/def/void/export) `structural_boundaries: 797`, Calls & Signatures With Arguments `args: 280`, Function Declarations `func_start: 249`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 61`, State Mutation `state_mutation: 1281`, TODO / Stub Markers `planned_debt: 49`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 181`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 56`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 126`, Documentation Blocks `doc: 74`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.022
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 32):` collections, functools, string, sys, tensorflow.compiler.tf2xla.python, tensorflow.core.framework, tensorflow.python.eager, tensorflow.python.framework...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tensorflow/lite/delegates/xnnpack/xnnpack_delegate.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.891)
- **Top Global Matches:** file_cluster_6: 6.891, file_cluster_4: 8.316, file_cluster_15: 16.019
- **Magnitude:** 4427.08 | **LOC:** 7409 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **118** in-repo importer(s); it depends on **48**; blast radius 0.332; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (63.3%), Guard Balance (formerly Safety Score) (56.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (51.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `VisitUnaryNode` **(Many-Argument Workhorses)** (Impact: 316.4)
  * `VisitNode` **(Many-Argument Workhorses)** (Impact: 234.4)
  * `VisitBinaryNode` **(Many-Argument Workhorses)** (Impact: 177.5)
  * `Create` **(Many-Argument Workhorses)** (Impact: 176.2)
  * `Delegate::PrepareOpsToDelegate` **(Many-Argument Workhorses)** (Impact: 165.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 253 instances
* *State Mutation (weighted view):* 816
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 991`, Structural Keywords (return/def/void/export) `structural_boundaries: 587`, Calls & Signatures With Arguments `args: 413`, Function Declarations `func_start: 142`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 310`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 48`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Locks & Synchronization `sync_locks: 8`, Immutability (const/readonly/final) `immutability_locks: 670`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.332
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 35):` Core, algorithm, array, cassert, cinttypes, cmath, cstddef, cstdint...
  * `Imported By (In-Degree: 118):` (Excluded from Brief to save tokens)

### `tensorflow/python/keras/backend.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.39)
- **Top Global Matches:** file_cluster_12: 8.39, file_cluster_4: 9.551, file_cluster_16: 10.297
- **Magnitude:** 4380.82 | **LOC:** 6509 | **CtrlFlow:** 22.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **57** in-repo importer(s); it depends on **26**; blast radius 0.145; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (94.9%), Guard Balance (formerly Safety Score) (81.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 21.8666% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rnn` **(Many-Argument Workhorses)** (Impact: 221.8)
    * *Intent:* # CONTROL FLOW
  * `batch_dot` **(Many-Argument Workhorses)** (Impact: 75.2)
    * *Intent:* """Batchwise dot product. `batch_dot` is used to compute dot product of `x` and `y` when `x` and `y`...
  * `placeholder` **(Many-Argument Workhorses)** (Impact: 60.1)
  * `sparse_categorical_crossentropy` **(Many-Argument Workhorses)** (Impact: 53.6)
    * *Intent:* """Categorical crossentropy with integer targets. Args: target: An integer tensor. output: A tensor ...
  * `conv2d_transpose` **(Many-Argument Workhorses)** (Impact: 48.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 627 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 27
* *State Mutation (weighted view):* 2050
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 535`, Structural Keywords (return/def/void/export) `structural_boundaries: 704`, Calls & Signatures With Arguments `args: 226`, Function Declarations `func_start: 224`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 46`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 796`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 92`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 180`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 70`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 94`, Documentation Blocks `doc: 195`, Resource Cleanup (close/free/dispose) `cleanup: 30`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.145
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 49):` collections, itertools, json, numpy, os, sys, tensorflow.core.protobuf, tensorflow.python...
  * `Imported By (In-Degree: 57):` (Excluded from Brief to save tokens)

### `tensorflow/lite/python/lite_v2_test.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.818)
- **Top Global Matches:** file_cluster_15: 7.818, file_cluster_13: 8.391, file_cluster_16: 8.408
- **Magnitude:** 3339.18 | **LOC:** 5586 | **CtrlFlow:** 4.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 0.017; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (96.6%), Complexity Load (formerly Cognitive Load) (71.0%), Guard Balance (formerly Safety Score) (66.3%)
- **Documentation Coverage:** 78.4017% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testQATLowBitKerasModel` **(Many-Argument Workhorses)** (Impact: 43.6)
  * `testMlirDynamicRangeQuantization` **(Many-Argument Workhorses)** (Impact: 39.7)
  * `testMlirDynamicRangeQuantization` **(Many-Argument Workhorses)** (Impact: 39.6)
  * `testMultipleFunctionQuantizedModel` **(Many-Argument Workhorses)** (Impact: 32.4)
  * `testIntegerQuantizationWithUnsupportedOps` **(Many-Argument Workhorses)** (Impact: 22.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 238 instances
* *State Mutation (weighted view):* 1974
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 178`, Structural Keywords (return/def/void/export) `structural_boundaries: 534`, Calls & Signatures With Arguments `args: 257`, Function Declarations `func_start: 240`, Class / Struct Declarations `class_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 1498`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 21`, Unreferenced Definitions `unreferenced_by_name: 118`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 238`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 60`, Test Assertions `test: 464`, Resource Cleanup (close/free/dispose) `cleanup: 62`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 30):` absl.testing, ctypes, functools, itertools, jax, numpy, os, sys...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tensorflow/python/kernel_tests/control_flow/control_flow_ops_py_test.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.274)
- **Top Global Matches:** file_cluster_12: 9.274, file_cluster_10: 9.437, file_cluster_15: 10.198
- **Magnitude:** 3287.04 | **LOC:** 5175 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 0.017; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Complexity Load (formerly Cognitive Load) (85.3%), Guard Balance (formerly Safety Score) (65.5%)
- **Documentation Coverage:** 98.9899% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testNestedWhileLoopWithMaxItersFromOuterContextInXLAContext` **(Compute Cores)** (Impact: 21.2)
  * `_testWhileGrad_ColocateGradients` **(Stateful Encapsulated Methods)** (Impact: 19.0)
  * `testGuardedAssertDoesNotCopyWhenTrue` **(Compute Cores)** (Impact: 19.0)
  * `_runOneBenchmark` **(Many-Argument Workhorses)** (Impact: 17.7)
  * `_count_matching_switch_nodes_on_device` **(Stateful Encapsulated Methods)** (Impact: 14.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 82 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 11
* *Async & Concurrency (weighted view):* 72
* *State Mutation (weighted view):* 1586
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 1216`, Calls & Signatures With Arguments `args: 836`, Function Declarations `func_start: 476`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, Process Exit, Eval & Shell Execution `high_risk_execution: 15`, State Mutation `state_mutation: 1422`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 34`, Unreferenced Definitions `unreferenced_by_name: 242`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 421`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 70`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 8`, Test Assertions `test: 472`, Resource Cleanup (close/free/dispose) `cleanup: 294`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 51):` absl.testing, collections, math, numpy, re, sys, tensorflow.core.protobuf, tensorflow.python...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tensorflow/compiler/tf2tensorrt/convert/convert_nodes.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.609)
- **Top Global Matches:** file_cluster_6: 6.609, file_cluster_4: 7.747, file_cluster_15: 15.336
- **Magnitude:** 3254.08 | **LOC:** 6266 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **61**; blast radius 0.044; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.6%), Complexity Load (formerly Cognitive Load) (31.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ConvertGraphDefToEngine` **(Many-Argument Workhorses)** (Impact: 162.8)
  * `Converter::BuildCudaEngine` **(Many-Argument Workhorses)** (Impact: 132.1)
  * `ConvertConv2DHelper` **(Many-Argument Workhorses)** (Impact: 118.1)
  * `ConvertConv3DHelper` **(Many-Argument Workhorses)** (Impact: 77.4)
  * `ConvertSegmentToGraphDef` **(Many-Argument Workhorses)** (Impact: 69.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 284 instances
* *State Mutation (weighted view):* 916
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 745`, Structural Keywords (return/def/void/export) `structural_boundaries: 624`, Calls & Signatures With Arguments `args: 470`, Function Declarations `func_start: 131`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 348`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 39`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* Imports & Includes `import: 61`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 1`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 474`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.044
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 78):` container.h, flat_hash_set.h, memory.h, match.h, str_cat.h, str_format.h, string_view.h, algorithm...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `tensorflow/python/framework/ops.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.531)
- **Top Global Matches:** file_cluster_5: 7.531, file_cluster_12: 8.827, file_cluster_7: 9.705
- **Magnitude:** 3223.66 | **LOC:** 6233 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1015** in-repo importer(s); it depends on **27**; blast radius 4.123; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.1%), Complexity Load (formerly Cognitive Load) (46.1%)
- **Documentation Coverage:** 46.7327% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_node_def` **(Many-Argument Workhorses)** (Impact: 72.3)
  * `_as_graph_element_locked` **(Many-Argument Workhorses)** (Impact: 56.3)
  * `_as_graph_def` **(Many-Argument Workhorses)** (Impact: 43.1)
  * `enable_eager_execution_internal` **(Many-Argument Workhorses)** (Impact: 36.9)
  * `_create_op_helper` **(Many-Argument Workhorses)** (Impact: 32.3)
    * *Intent:* """Common logic for creating an op in this graph."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 358 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 1258
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 454`, Structural Keywords (return/def/void/export) `structural_boundaries: 834`, Calls & Signatures With Arguments `args: 301`, Function Declarations `func_start: 299`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 187`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 542`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 23`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* Public / Exported Surface `api: 198`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 64`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 172`, Documentation Blocks `doc: 203`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 64`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.123
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 31):` absl, collections, collections.abc, contextlib, copy, enum, google.protobuf, numpy...
  * `Imported By (In-Degree: 1015):` (Excluded from Brief to save tokens)

### `tensorflow/core/tpu/graph_rewrite/distributed_tpu_rewrite_pass.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.18)
- **Top Global Matches:** file_cluster_4: 6.18, file_cluster_15: 9.799, file_cluster_16: 10.921
- **Magnitude:** 3214.54 | **LOC:** 5137 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **94**; blast radius 0.019; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (87.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.1%), Complexity Load (formerly Cognitive Load) (41.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DistributedTPURewritePass::BuildExecuteNodes` **(Many-Argument Workhorses)** (Impact: 548.6)
  * `DistributedTPURewritePass::AssignArgsAndRetvalsToCores` **(Many-Argument Workhorses)** (Impact: 357.7)
  * `DistributedTPURewritePass::BuildCompileNode` **(Many-Argument Workhorses)** (Impact: 124.0)
    * *Intent:* // Builds a TPUCompile node that compiles the bodies of the function call // `nodes`.
  * `DistributedTPURewritePass::LowerOutsideCompilationFunctionalNodes` **(Many-Argument Workhorses)** (Impact: 97.3)
  * `DistributedTPURewritePass::CopyOutsideCompilationEdges` **(Many-Argument Workhorses)** (Impact: 66.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 196 instances
* *State Mutation (weighted view):* 650
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 548`, Structural Keywords (return/def/void/export) `structural_boundaries: 308`, Calls & Signatures With Arguments `args: 284`, Function Declarations `func_start: 120`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* State Mutation `state_mutation: 258`, TODO / Stub Markers `planned_debt: 9`, Unreferenced Definitions `unreferenced_by_name: 37`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 94`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Immutability (const/readonly/final) `immutability_locks: 424`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 87):` container.h, btree_map.h, flat_hash_map.h, flat_hash_set.h, check.h, log.h, status.h, statusor.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tensorflow/compiler/mlir/lite/ir/tfl_ops.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.878)
- **Top Global Matches:** file_cluster_4: 5.878, file_cluster_6: 10.567, file_cluster_15: 11.185
- **Magnitude:** 3134.36 | **LOC:** 6120 | **CtrlFlow:** 24.9% | **Authorship Centralization:** 71.4%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **89**; blast radius 0.022; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.8%), Debt Markers (formerly Tech Debt) (96.8%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (71.9%)
- **Documentation Coverage:** 96.5517% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetReshapeOutputType` **(Many-Argument Workhorses)** (Impact: 62.0)
  * `FullyConnectedOp::fold` **(Many-Argument Workhorses)** (Impact: 61.2)
  * `Conv2DOp::inferReturnTypes` **(Many-Argument Workhorses)** (Impact: 55.0)
  * `VerifyConcatenationOpTypes` **(Many-Argument Workhorses)** (Impact: 48.5)
    * *Intent:* // Verify operand types and the result type: // // 1. Operand type ranks must be equal to the output...
  * `UnidirectionalSequenceLSTMOp::inferReturnTypes` **(Many-Argument Workhorses)** (Impact: 48.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 229 instances
* *State Mutation (weighted view):* 712
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 800`, Structural Keywords (return/def/void/export) `structural_boundaries: 1291`, Calls & Signatures With Arguments `args: 325`, Function Declarations `func_start: 228`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* State Mutation `state_mutation: 254`, TODO / Stub Markers `planned_debt: 35`, Unreferenced Definitions `unreferenced_by_name: 152`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 91`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Documentation Blocks `doc: 29`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 172`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.022
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 24):` Core, const_init.h, flat_hash_map.h, flat_hash_set.h, status.h, statusor.h, escaping.h, mutex.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tensorflow/core/grappler/optimizers/constant_folding.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.799)
- **Top Global Matches:** file_cluster_8: 6.799, file_cluster_6: 12.259, file_cluster_4: 20.75
- **Magnitude:** 3097.46 | **LOC:** 4134 | **CtrlFlow:** 30.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **44**; blast radius 0.022; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.5%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (71.0%), Guard Balance (formerly Safety Score) (59.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ConstantFolding::SimplifyArithmeticOperations` **(Many-Argument Workhorses)** (Impact: 172.7)
  * `ConstantFolding::ConstantPushDown` **(Many-Argument Workhorses)** (Impact: 127.7)
  * `ConstantFolding::MaterializeShapes` **(Compute Cores)** (Impact: 87.8)
    * *Intent:* // Materialize the shapes using constants whenever possible.
  * `ConstantFolding::MulConvPushDown` **(Many-Argument Workhorses)** (Impact: 74.1)
  * `ConstantFolding::SimplifyStridedSlice` **(Many-Argument Workhorses)** (Impact: 71.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 210 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 656
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 737`, Structural Keywords (return/def/void/export) `structural_boundaries: 434`, Calls & Signatures With Arguments `args: 269`, Function Declarations `func_start: 87`
* *Risk/State:* State Mutation `state_mutation: 236`, TODO / Stub Markers `planned_debt: 11`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 69`
* *Architecture:* Imports & Includes `import: 44`
* *Defense:* Test Assertions `test: 3`, Immutability (const/readonly/final) `immutability_locks: 351`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.022
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 54):` status.h, str_cat.h, string_view.h, substitute.h, algorithm, cmath, limits, allocator.h...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `tensorflow/python/eager/polymorphic_function/polymorphic_function_test.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.667)
- **Top Global Matches:** file_cluster_12: 7.667, file_cluster_13: 8.957, file_cluster_10: 9.428
- **Magnitude:** 3089.74 | **LOC:** 5054 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **31**; blast radius 0.019; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (66.2%), Guard Balance (formerly Safety Score) (59.1%)
- **Documentation Coverage:** 99.7113% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testConcreteFunctionStructuredSignatureError` **(Many-Argument Workhorses)** (Impact: 21.5)
    * *Intent:* # pylint: enable=g-long-lambda
  * `testConcreteFunctionFlatSignatureError` **(Many-Argument Workhorses)** (Impact: 21.5)
    * *Intent:* # pylint: enable=g-long-lambda
  * `testClone` **(Many-Argument Workhorses)** (Impact: 13.8)
  * `testCapturesVariables` **(Annotated & Test Methods)** (Impact: 9.6)
  * `testImplementsAttributeAsNameAttrList` **(Compute Cores)** (Impact: 8.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 168 instances
* *Async & Concurrency (weighted view):* 44
* *State Mutation (weighted view):* 1112
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 121`, Structural Keywords (return/def/void/export) `structural_boundaries: 1243`, Calls & Signatures With Arguments `args: 672`, Function Declarations `func_start: 570`, Class / Struct Declarations `class_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 55`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 776`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 71`, Unreferenced Definitions `unreferenced_by_name: 239`
* *Architecture:* Public / Exported Surface `api: 487`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 75`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 6`, Test Assertions `test: 569`, Resource Cleanup (close/free/dispose) `cleanup: 181`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 54):` absl.testing, collections, dataclasses, functools, itertools, multiprocessing.pool, numpy, pickle...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tensorflow/lite/delegates/gpu/common/tasks/conv_generic.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.486)
- **Top Global Matches:** file_cluster_6: 6.486, file_cluster_4: 9.794, file_cluster_8: 16.079
- **Magnitude:** 2973.16 | **LOC:** 2055 | **CtrlFlow:** 29.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 0.023; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.9%), Guard Balance (formerly Safety Score) (80.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ConvGeneric::GuessBestParams` **(Many-Argument Workhorses)** (Impact: 529.9)
  * `ConvGeneric::GenerateConv` **(Many-Argument Workhorses)** (Impact: 492.6)
  * `GetConvParamsForA7A8` **(Many-Argument Workhorses)** (Impact: 92.5)
  * `GetConvParamsForA9AndHigher` **(Many-Argument Workhorses)** (Impact: 80.2)
  * `GenerateBlockCoords` **(Many-Argument Workhorses)** (Impact: 76.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 434 instances
* *State Mutation (weighted view):* 1386
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 442`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 96`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 518`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Imports & Includes `import: 11`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 249`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.023
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 17):` substitute.h, algorithm, string, data_type.h, shape.h, status.h, util.h, work_group_picking.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `tensorflow/python/ops/nn_ops.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.554)
- **Top Global Matches:** file_cluster_12: 8.554, file_cluster_4: 9.192, file_cluster_7: 9.875
- **Magnitude:** 2947.06 | **LOC:** 6703 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **100** in-repo importer(s); it depends on **12**; blast radius 0.179; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.7%), Complexity Load (formerly Cognitive Load) (61.4%)
- **Documentation Coverage:** 62.6214% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `convolution_internal` **(Many-Argument Workhorses)** (Impact: 114.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 90.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 68.2)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 66.5)
  * `pool` **(Many-Argument Workhorses)** (Impact: 65.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 363 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 1254
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 307`, Structural Keywords (return/def/void/export) `structural_boundaries: 383`, Calls & Signatures With Arguments `args: 113`, Function Declarations `func_start: 112`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 112`, State Mutation `state_mutation: 528`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 90`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 76`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 39`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.179
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 18):` functools, numbers, numpy, tensorflow.python.eager, tensorflow.python.framework, tensorflow.python.ops, tensorflow.python.ops.gen_nn_ops, tensorflow.python.platform...
  * `Imported By (In-Degree: 100):` (Excluded from Brief to save tokens)

### `tensorflow/compiler/tf2tensorrt/convert/convert_nodes_test.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.753)
- **Top Global Matches:** file_cluster_4: 6.753, file_cluster_15: 10.935, file_cluster_16: 11.98
- **Magnitude:** 2913.36 | **LOC:** 9952 | **CtrlFlow:** 8.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **63**; blast radius 0.017; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (69.6%), Guard Balance (formerly Safety Score) (53.7%), Debt Markers (formerly Tech Debt) (30.4%), Complexity Load (formerly Cognitive Load) (19.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `OpConverter_Select::RunTest` **(Many-Argument Workhorses)** (Impact: 173.4)
  * `ConvertRange` **(Many-Argument Workhorses)** (Impact: 96.0)
  * `TestMatMulHelper` **(Many-Argument Workhorses)** (Impact: 80.5)
    * *Intent:* // Helper function for testing MatMul and BatchMatMul. get_matmul is a function // used to generate ...
  * `ConvertPool` **(Many-Argument Workhorses)** (Impact: 47.4)
  * `RunTests` **(Compute Cores)** (Impact: 46.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 255 instances
* *State Mutation (weighted view):* 862
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 623`, Structural Keywords (return/def/void/export) `structural_boundaries: 691`, Calls & Signatures With Arguments `args: 383`, Function Declarations `func_start: 172`, Class / Struct Declarations `class_start: 43`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 352`, TODO / Stub Markers `planned_debt: 12`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 65`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 63`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Test Assertions `test: 187`, Immutability (const/readonly/final) `immutability_locks: 362`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 82):` Core, container.h, call_once.h, inlined_vector.h, match.h, numbers.h, str_cat.h, str_format.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tensorflow/python/framework/test_util.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.291)
- **Top Global Matches:** file_cluster_5: 7.291, file_cluster_12: 8.851, file_cluster_7: 10.756
- **Magnitude:** 2897.66 | **LOC:** 4313 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **459** in-repo importer(s); it depends on **40**; blast radius 1.544; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.6%), Connectivity (formerly Api Exposure) (64.6%)
- **Documentation Coverage:** 56.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_find_reference_cycle` **(Many-Argument Workhorses)** (Impact: 59.3)
  * `_assertAllCloseRecursive` **(Many-Argument Workhorses)** (Impact: 48.9)
  * `assertAllEqual` **(Many-Argument Workhorses)** (Impact: 40.9)
    * *Intent:* """Asserts that two numpy arrays or Tensors have the same values. Args: a: the expected numpy ndarra...
  * `assertAllCloseAccordingToType` **(Many-Argument Workhorses)** (Impact: 34.8)
  * `_assertArrayLikeAllClose` **(Many-Argument Workhorses)** (Impact: 29.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 271 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 891
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 383`, Structural Keywords (return/def/void/export) `structural_boundaries: 737`, Calls & Signatures With Arguments `args: 232`, Function Declarations `func_start: 230`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 113`, State Mutation `state_mutation: 349`, TODO / Stub Markers `planned_debt: 9`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 205`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 86`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 103`, Documentation Blocks `doc: 138`, Test Assertions `test: 44`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 59`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.544
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 46):` absl.testing, collections, collections.abc, contextlib, functools, gc, google.protobuf, itertools...
  * `Imported By (In-Degree: 459):` (Excluded from Brief to save tokens)

### `tensorflow/compiler/mlir/tosa/transforms/legalize_common.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.7)
- **Top Global Matches:** file_cluster_6: 5.7, file_cluster_8: 12.307, file_cluster_4: 12.475
- **Magnitude:** 2864.76 | **LOC:** 5064 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **37**; blast radius 0.021; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.2%), Complexity Load (formerly Cognitive Load) (57.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `convertStridedSliceOp` **(Many-Argument Workhorses)** (Impact: 234.5)
    * *Intent:* // Lowers StridedSlice to a sequence of TOSA ops.
  * `convertResizeOp` **(Many-Argument Workhorses)** (Impact: 133.4)
    * *Intent:* // Lowers ResizeBilinear and ResizeNearestNeighbor to TOSA resize.
  * `convertPackOp` **(Many-Argument Workhorses)** (Impact: 92.9)
    * *Intent:* // Lowers the Pack operator to TOSA.
  * `convertReduceOpCommon` **(Many-Argument Workhorses)** (Impact: 85.7)
    * *Intent:* // Common function for lowering reduce operations to TOSA ops. // Nan propagation mode is only appli...
  * `convertGatherOp` **(Many-Argument Workhorses)** (Impact: 83.4)
    * *Intent:* // Lowers Gather operators to a sequence of TOSA ops.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 322 instances
* *State Mutation (weighted view):* 1039
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 429`, Structural Keywords (return/def/void/export) `structural_boundaries: 693`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 57`
* *Risk/State:* State Mutation `state_mutation: 395`, Commented-Out Code `dead_code: 23`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 42`
* *Architecture:* Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 65`, Immutability (const/readonly/final) `immutability_locks: 50`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.021
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 7):` algorithm, climits, cmath, cstddef, cstdint, iterator, limits, ArrayRef.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tensorflow/python/feature_column/feature_column_test.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 10.161)
- **Top Global Matches:** file_cluster_15: 10.161, file_cluster_16: 10.209, file_cluster_12: 10.378
- **Magnitude:** 2844.92 | **LOC:** 6662 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 0.017; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Debt Markers (formerly Tech Debt) (99.5%), Guard Balance (formerly Safety Score) (55.6%), Complexity Load (formerly Cognitive Load) (44.1%)
- **Documentation Coverage:** 95.2818% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_get_dense_tensor` **(Many-Argument Workhorses)** (Impact: 34.8)
  * `test_get_dense_tensor` **(Many-Argument Workhorses)** (Impact: 33.5)
  * `_test_input_layer` **(Stateful Encapsulated Methods)** (Impact: 14.3)
  * `test_linear_model` **(I/O & Config Routines)** (Impact: 8.7)
  * `test_keras_linear_model` **(I/O & Config Routines)** (Impact: 8.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 1314
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 1098`, Calls & Signatures With Arguments `args: 416`, Function Declarations `func_start: 412`, Class / Struct Declarations `class_start: 31`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, Process Exit, Eval & Shell Execution `high_risk_execution: 53`, State Mutation `state_mutation: 1244`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 61`, Unreferenced Definitions `unreferenced_by_name: 135`
* *Architecture:* Public / Exported Surface `api: 375`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 23`, Test Assertions `test: 1179`, Resource Cleanup (close/free/dispose) `cleanup: 446`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 17):` absl.testing, collections, copy, numpy, tensorflow.core.example, tensorflow.core.protobuf, tensorflow.python.client, tensorflow.python.eager...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tensorflow/core/util/example_proto_fast_parsing.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.974)
- **Top Global Matches:** file_cluster_6: 5.974, file_cluster_4: 11.731, file_cluster_8: 13.585
- **Magnitude:** 2812.96 | **LOC:** 3108 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **27**; blast radius 0.022; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `FastParseSerializedExample` **(Many-Argument Workhorses)** (Impact: 392.1)
  * `FastParseSingleExample` **(Many-Argument Workhorses)** (Impact: 215.9)
  * `FastParseExample` **(Many-Argument Workhorses)** (Impact: 143.0)
  * `ParseSequenceDenseFeatures` **(Many-Argument Workhorses)** (Impact: 133.6)
    * *Intent:* // Parses dense features in `sequence_features`, and writes their parsed // values to `sequence_resu...
  * `ParseSequenceRaggedFeatures` **(Many-Argument Workhorses)** (Impact: 125.9)
    * *Intent:* // Parses ragged features in `sequence_features`, and writes their parsed // values to `sequence_res...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 259 instances
* *State Mutation (weighted view):* 832
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 665`, Structural Keywords (return/def/void/export) `structural_boundaries: 397`, Calls & Signatures With Arguments `args: 96`, Function Declarations `func_start: 71`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 314`, TODO / Stub Markers `planned_debt: 15`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 159`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.022
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 23):` casts.h, flat_hash_map.h, status.h, substitute.h, algorithm, functional, optional, example.pb.h...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `tensorflow/python/eager/pywrap_tfe_src.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.065)
- **Top Global Matches:** file_cluster_4: 8.065, file_cluster_15: 10.174, file_cluster_16: 11.408
- **Magnitude:** 2770.0 | **LOC:** 4259 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **61**; blast radius 0.025; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.5%), Debt Markers (formerly Tech Debt) (56.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MakeIntList` **(Compute Cores)** (Impact: 440.1)
  * `SetOpAttrList` **(Many-Argument Workhorses)** (Impact: 118.4)
  * `TFE_Py_FastPathExecute_C` **(Compute Cores)** (Impact: 104.9)
  * `SetOpAttrScalar` **(Many-Argument Workhorses)** (Impact: 101.0)
  * `RecordGradient` **(Many-Argument Workhorses)** (Impact: 88.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 9 instances
* *Amplified Cascading Flux:* 195 instances
* *Manual Memory Allocation (weighted view):* 29
* *State Mutation (weighted view):* 605
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 561`, Structural Keywords (return/def/void/export) `structural_boundaries: 543`, Calls & Signatures With Arguments `args: 291`, Function Declarations `func_start: 190`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 215`, TODO / Stub Markers `planned_debt: 11`, Unreferenced Definitions `unreferenced_by_name: 59`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 61`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Test Assertions `test: 3`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 174`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 50):` flat_hash_map.h, leak_check.h, status.h, str_cat.h, string_view.h, span.h, atomic, cstdint...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `tensorflow/core/grappler/optimizers/remapper.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.876)
- **Top Global Matches:** file_cluster_6: 5.876, file_cluster_4: 10.924, file_cluster_8: 14.39
- **Magnitude:** 2728.48 | **LOC:** 5411 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **31**; blast radius 0.019; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.9%), Mutation Surface (formerly State Flux) (20.9%), Complexity Load (formerly Cognitive Load) (18.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Remapper::Optimize` **(Many-Argument Workhorses)** (Impact: 183.2)
  * `FindMatMulBiasAddAndGelu` **(Many-Argument Workhorses)** (Impact: 126.9)
    * *Intent:* // Gelu in python api generates a number of nodes in the graph. Depending on the // parmeter `approx...
  * `RequiresInferredShapes` **(Many-Argument Workhorses)** (Impact: 119.5)
    * *Intent:* // Check if a node is a candidate to one of the patterns that require inferred // shapes: // (1) Spl...
  * `FindMklLayerNorm` **(Many-Argument Workhorses)** (Impact: 95.6)
    * *Intent:* // Keras LayerNormalization api uses multiple TensorFlow ops. Current fusion // pattern is only for ...
  * `FindFusedBatchNormEx` **(Many-Argument Workhorses)** (Impact: 92.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 95 instances
* *State Mutation (weighted view):* 322
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 561`, Structural Keywords (return/def/void/export) `structural_boundaries: 735`, Calls & Signatures With Arguments `args: 226`, Function Declarations `func_start: 109`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* State Mutation `state_mutation: 132`, TODO / Stub Markers `planned_debt: 20`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Imports & Includes `import: 31`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 428`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 38):` flat_hash_set.h, algorithm, cstdlib, map, set, string, tensor_shape.h, versions.pb.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tensorflow/dtensor/python/tests/spmd_test.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.376)
- **Top Global Matches:** file_cluster_15: 7.376, file_cluster_13: 8.132, file_cluster_16: 8.162
- **Magnitude:** 2650.24 | **LOC:** 5085 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.017; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (66.1%), Complexity Load (formerly Cognitive Load) (39.4%), Connectivity (formerly Api Exposure) (11.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_merge_layouts_for_matmul` **(Stateful Encapsulated Methods)** (Impact: 28.7)
  * `testTensorScatterUpdate` **(Many-Argument Workhorses)** (Impact: 14.4)
  * `testStridedSliceUpdateOps` **(Many-Argument Workhorses)** (Impact: 14.1)
  * `testBatchMatMul` **(Many-Argument Workhorses)** (Impact: 13.6)
    * *Intent:* # Swap layout 2 and 3, so that test name is correct (contracting and # non_contracting dims switch w...
  * `testMatMul` **(Many-Argument Workhorses)** (Impact: 13.5)
    * *Intent:* # Swap layout 1 and 2, so that test name is correct (contracting and # non_contracting dims switch w...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 250 instances
* *State Mutation (weighted view):* 1621
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 118`, Structural Keywords (return/def/void/export) `structural_boundaries: 393`, Calls & Signatures With Arguments `args: 211`, Function Declarations `func_start: 189`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 1121`, TODO / Stub Markers `planned_debt: 6`, Duplicated Logic `duplicate_logic: 13`, Unreferenced Definitions `unreferenced_by_name: 143`
* *Architecture:* Public / Exported Surface `api: 186`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 1`, Test Assertions `test: 194`, Resource Cleanup (close/free/dispose) `cleanup: 63`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 23):` absl.testing, numpy, os, tensorflow.dtensor.python, tensorflow.dtensor.python.tests, tensorflow.python.eager, tensorflow.python.eager.polymorphic_function, tensorflow.python.framework...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `tensorflow/core/kernels/dense_update_functor_gpu.cu.cc` (CPP) | Magnitude: 7.62 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 27), Calls & Signatures With Arguments (args: 15), Space Indentation (indent_spaces: 15), Preprocessor Directives & Macros (macros: 7)
- `tensorflow/core/util/ragged_to_dense_util.h` (CPP) | Magnitude: 3.88 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Calls & Signatures With Arguments (args: 7), Immutability (const/readonly/final) (immutability_locks: 7), Imports & Includes (import: 6)
- `tensorflow/lite/delegates/gpu/common/task/tensor_desc.h` (CPP) | Magnitude: 212.08 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 296), Immutability (const/readonly/final) (immutability_locks: 139), Structural Keywords (return/def/void/export) (structural_boundaries: 77), Calls & Signatures With Arguments (args: 59)
- `tensorflow/core/framework/variant_tensor_data.h` (CPP) | Magnitude: 50.66 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Calls & Signatures With Arguments (args: 24), Immutability (const/readonly/final) (immutability_locks: 23)
- `tensorflow/core/kernels/mlir_generated/base_unary_ops_test.h` (CPP) | Magnitude: 50.62 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 142), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Immutability (const/readonly/final) (immutability_locks: 33), Variable Declarations (core_var_decl: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `tensorflow/core/common_runtime/request_cost_accessor_registry_test.cc` (CPP) | Magnitude: 7.86 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Test Assertions (test: 5), Calls & Signatures With Arguments (args: 4)
- `tensorflow/core/grappler/optimizers/tfg_optimizer_hook_test.cc` (CPP) | Magnitude: 24.12 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Imports & Includes (import: 18), Pointers & Addressing (pointers: 17), Calls & Signatures With Arguments (args: 16)
- `tensorflow/core/distributed_runtime/remote_device_test.cc` (CPP) | Magnitude: 13.14 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Imports & Includes (import: 13), Pointers & Addressing (pointers: 13), Calls & Signatures With Arguments (args: 9)
- `tensorflow/lite/kernels/eigen_support_test.cc` (CPP) | Magnitude: 41.08 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 103), Pointers & Addressing (pointers: 48), Test Assertions (test: 38), State Mutation (state_mutation: 19)
- `tensorflow/python/saved_model/pywrap_saved_model.cc` (CPP) | Magnitude: 2.72 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Imports & Includes (import: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tensorflow/lite/toco/toco_port.h` (CPP) | Magnitude: 21.04 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 24), Space Indentation (indent_spaces: 22), Bitwise Operations (bitwise_ops: 20), Immutability (const/readonly/final) (immutability_locks: 16)
- `tensorflow/compiler/mlir/quantization/stablehlo/python/integration_test/quantize_model_test.py` (PYTHON) | Magnitude: 604.92 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1244), Variable Declarations (core_var_decl: 349), snake_case Names (design_snake_case: 348), State Mutation (state_mutation: 193)
- `tensorflow/lite/kernels/hashtable_find.cc` (CPP) | Magnitude: 14.26 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Pointers & Addressing (pointers: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Immutability (const/readonly/final) (immutability_locks: 10)
- `tensorflow/core/kernels/data/parallel_filter_dataset_op_test.cc` (CPP) | Magnitude: 67.32 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 272), Calls & Signatures With Arguments (args: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Function Declarations (func_start: 27)
- `tensorflow/lite/kernels/shim/tf_op_shim.h` (CPP) | Magnitude: 23.2 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Immutability (const/readonly/final) (immutability_locks: 21), Imports & Includes (import: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `tensorflow/java/src/main/java/org/tensorflow/GraphOperation.java` (JAVA) | Magnitude: 50.36 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 110), Calls & Signatures With Arguments (args: 20), Function Declarations (func_start: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 18)
- `tensorflow/compiler/mlir/quantization/tensorflow/python/py_function_lib.py` (PYTHON) | Magnitude: 228.38 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 311), Structural Keywords (return/def/void/export) (structural_boundaries: 98), Variable Declarations (core_var_decl: 46), snake_case Names (design_snake_case: 43)
- `tensorflow/lite/kernels/ctc/ctc_beam_search_decoder.cc` (CPP) | Magnitude: 120.88 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 165), Variable Declarations (core_var_decl: 45), snake_case Names (design_snake_case: 43), Pointers & Addressing (pointers: 35)
- `tensorflow/python/kernel_tests/linalg/linear_operator_inversion_test.py` (PYTHON) | Magnitude: 101.92 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 102), Variable Declarations (core_var_decl: 49), snake_case Names (design_snake_case: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 39)
- `tensorflow/python/kernel_tests/signal/dct_ops_test.py` (PYTHON) | Magnitude: 266.72 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 144), Variable Declarations (core_var_decl: 70), snake_case Names (design_snake_case: 68), State Mutation (state_mutation: 66)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tensorflow/lite/testing/op_tests/binary_op.py` (PYTHON) | Magnitude: 148.46 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 311), Variable Declarations (core_var_decl: 45), snake_case Names (design_snake_case: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 25)
- `tensorflow/python/autograph/operators/data_structures_test.py` (PYTHON) | Magnitude: 90.52 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 116), Structural Keywords (return/def/void/export) (structural_boundaries: 62), Variable Declarations (core_var_decl: 49), snake_case Names (design_snake_case: 49)
- `tensorflow/python/kernel_tests/data_structures/conditional_accumulator_test.py` (PYTHON) | Magnitude: 454.24 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 366), Variable Declarations (core_var_decl: 156), snake_case Names (design_snake_case: 156), State Mutation (state_mutation: 120)
- `tensorflow/compiler/tests/fused_batchnorm_test.py` (PYTHON) | Magnitude: 222.26 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 262), Variable Declarations (core_var_decl: 142), snake_case Names (design_snake_case: 135), State Mutation (state_mutation: 103)
- `tensorflow/compiler/tf2xla/xla_expression_test.cc` (CPP) | Magnitude: 24.52 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Test Assertions (test: 33), Calls & Signatures With Arguments (args: 27), Imports & Includes (import: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `tensorflow/compiler/tests/listdiff_op_test.py` (PYTHON) | Magnitude: 87.48 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Variable Declarations (core_var_decl: 23), snake_case Names (design_snake_case: 23)
- `tensorflow/python/ops/manip_ops.py` (PYTHON) | Magnitude: 4.5 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 4), Deep Learning Frameworks (dl_frameworks: 4), Decorators, Annotations & Attributes (decorators: 3)
- `tensorflow/python/modules_with_exports.py` (PYTHON) | Magnitude: 25.64 | Delta: **0.205** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 255), Imports & Includes (import: 121), Deep Learning Frameworks (dl_frameworks: 121), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 28)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `tensorflow/core/kernels/fuzzing/example_proto_fast_parsing_fuzz.cc` (CPP) | Magnitude: 6.3 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Imports & Includes (import: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 6)
- `tensorflow/compiler/mlir/lite/tools/versioning/op_signature_test.cc` (CPP) | Magnitude: 0.01 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 64), Test Assertions (test: 36), Pointers & Addressing (pointers: 21), Variable Declarations (core_var_decl: 19)
- `tensorflow/core/distributed_runtime/worker_interface.h` (CPP) | Magnitude: 54.68 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 144), Structural Keywords (return/def/void/export) (structural_boundaries: 66), Calls & Signatures With Arguments (args: 33), Immutability (const/readonly/final) (immutability_locks: 32)
- `tensorflow/lite/kernels/cpu_backend_gemm_ruy.h` (CPP) | Magnitude: 35.44 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Pointers & Addressing (pointers: 23), Immutability (const/readonly/final) (immutability_locks: 14)
- `tensorflow/lite/kernels/internal/reference/log_softmax.h` (CPP) | Magnitude: 136.22 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 170), Variable Declarations (core_var_decl: 71), snake_case Names (design_snake_case: 58), Immutability (const/readonly/final) (immutability_locks: 57)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `tensorflow/python/keras/initializers/initializers_v2.py` (PYTHON) | Magnitude: 418.62 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 263), Structural Keywords (return/def/void/export) (structural_boundaries: 115), Variable Declarations (core_var_decl: 93), snake_case Names (design_snake_case: 91)
- `tensorflow/python/ops/distributions/exponential.py` (PYTHON) | Magnitude: 32.4 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Variable Declarations (core_var_decl: 30), snake_case Names (design_snake_case: 30)
- `tensorflow/python/kernel_tests/linalg/matrix_exponential_op_test.py` (PYTHON) | Magnitude: 170.86 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 178), Structural Keywords (return/def/void/export) (structural_boundaries: 64), State Mutation (state_mutation: 58), Variable Declarations (core_var_decl: 57)
- `tensorflow/python/autograph/pyct/common_transformers/anf.py` (PYTHON) | Magnitude: 368.6 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 306), Structural Keywords (return/def/void/export) (structural_boundaries: 141), State Mutation (state_mutation: 61), Calls & Signatures With Arguments (args: 58)
- `tensorflow/python/trackable/asset.py` (PYTHON) | Magnitude: 32.62 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Imports & Includes (import: 11), Deep Learning Frameworks (dl_frameworks: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `tensorflow/lite/profiling/telemetry/telemetry_test.cc` (CPP) | Magnitude: 17.1 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Calls & Signatures With Arguments (args: 14), Test Assertions (test: 12), Imports & Includes (import: 10)
- `tensorflow/core/kernels/mkl/mkl_requantize_ops_test.cc` (CPP) | Magnitude: 20.04 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 113), Variable Declarations (core_var_decl: 40), snake_case Names (design_snake_case: 40), Calls & Signatures With Arguments (args: 37)
- `tensorflow/lite/delegates/gpu/gl/kernels/space_to_depth.cc` (CPP) | Magnitude: 14.5 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Variable Declarations (core_var_decl: 18), snake_case Names (design_snake_case: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 12)
- `tensorflow/lite/delegates/coreml/builders/softmax_op_builder.h` (CPP) | Magnitude: 3.0 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Imports & Includes (import: 5), Defensive Checks (assert/try/guards) (safety: 4)
- `tensorflow/lite/delegates/gpu/gl/kernels/tile_test.cc` (CPP) | Magnitude: 11.32 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Test Assertions (test: 16), Calls & Signatures With Arguments (args: 12), Immutability (const/readonly/final) (immutability_locks: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tensorflow/core/common_runtime/next_pluggable_device/direct_plugin_variable.cc` (CPP) | Magnitude: 3.38 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Imports & Includes (import: 3), Space Indentation (indent_spaces: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1)
- `tensorflow/core/tpu/kernels/sparse_core_ops_utils_test.cc` (CPP) | Magnitude: 7.66 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 15), Test Assertions (test: 6)
- `tensorflow/core/grappler/utils/tpu_test.cc` (CPP) | Magnitude: 7.44 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Pointers & Addressing (pointers: 9), Calls & Signatures With Arguments (args: 6), Test Assertions (test: 6)
- `tensorflow/compiler/mlir/lite/utils/stateful_ops_utils.cc` (CPP) | Magnitude: 7.22 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Imports & Includes (import: 5), Space Indentation (indent_spaces: 5), Branches & Conditionals (branch: 1)
- `tensorflow/lite/delegates/gpu/metal/kernels/depthwise_conv_test.mm` (OBJECTIVE-C) | Magnitude: 13.92 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Test Assertions (test: 9), Function Declarations (func_start: 6), Public / Exported Surface (api: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `tensorflow/core/kernels/random_binomial_op.cc` (CPP) | Magnitude: 272.12 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 356), Variable Declarations (core_var_decl: 85), snake_case Names (design_snake_case: 80), Structural Keywords (return/def/void/export) (structural_boundaries: 60)
- `tensorflow/c/eager/custom_device_testutil.cc` (CPP) | Magnitude: 117.22 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 130), Pointers & Addressing (pointers: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 41), State Mutation (state_mutation: 27)
- `tensorflow/core/kernels/linalg/matrix_diag_op.cc` (CPP) | Magnitude: 208.82 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 403), Variable Declarations (core_var_decl: 95), snake_case Names (design_snake_case: 93), Immutability (const/readonly/final) (immutability_locks: 71)
- `tensorflow/python/ops/parsing_config.py` (PYTHON) | Magnitude: 659.04 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 437), Variable Declarations (core_var_decl: 124), Branches & Conditionals (branch: 121), snake_case Names (design_snake_case: 117)
- `tensorflow/lite/kernels/add_test.cc` (CPP) | Magnitude: 696.6 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 843), Variable Declarations (core_var_decl: 207), snake_case Names (design_snake_case: 187), Explicit Casts & Conversions (explicit_casts: 176)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `tensorflow/tools/proto_splitter/util.py` (PYTHON) | Magnitude: 0.17 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 92), State Mutation (state_mutation: 39), Variable Declarations (core_var_decl: 33), snake_case Names (design_snake_case: 29)
- `tensorflow/lite/tools/benchmark/experimental/delegate_performance/android/src/main/java/org/tensorflow/lite/benchmark/delegateperformance/ModelBenchmarkReport.java` (JAVA) | Magnitude: 0.12 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 121), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Variable Declarations (core_var_decl: 28), State Mutation (state_mutation: 21)
- `tensorflow/core/kernels/mkl/mkl_fused_mish_op.cc` (CPP) | Magnitude: 7.32 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 11)
- `tensorflow/lite/delegates/gpu/gl/gl_buffer.h` (CPP) | Magnitude: 78.58 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 150), Structural Keywords (return/def/void/export) (structural_boundaries: 68), Calls & Signatures With Arguments (args: 44), Immutability (const/readonly/final) (immutability_locks: 35)
- `ci/official/utilities/convert_msys_paths_to_win_paths.py` (PYTHON) | Magnitude: 36.52 | Delta: **0.151** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Branches & Conditionals (branch: 8), Variable Declarations (core_var_decl: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `tensorflow/lite/kernels/transpose_conv.cc` (CPP) | Magnitude: 544.48 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 714), Pointers & Addressing (pointers: 317), State Mutation (state_mutation: 113), Branches & Conditionals (branch: 97)
- `tensorflow/lite/tools/optimize/calibration/builtin_logging_ops/lstm.cc` (CPP) | Magnitude: 0.37 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 506), Immutability (const/readonly/final) (immutability_locks: 136), Variable Declarations (core_var_decl: 79), snake_case Names (design_snake_case: 79)
- `tensorflow/lite/delegates/gpu/common/tasks/conv_constants.cc` (CPP) | Magnitude: 310.36 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 224), State Mutation (state_mutation: 53), Variable Declarations (core_var_decl: 45), Immutability (const/readonly/final) (immutability_locks: 43)
- `tensorflow/python/framework/graph_to_function_def.py` (PYTHON) | Magnitude: 220.36 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 96), State Mutation (state_mutation: 38), Branches & Conditionals (branch: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 28)
- `tensorflow/lite/tools/utils.cc` (CPP) | Magnitude: 0.17 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 163), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Branches & Conditionals (branch: 45), Explicit Casts & Conversions (explicit_casts: 30)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `tensorflow/tools/common/traverse.py` (PYTHON) | Magnitude: 0.07 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Branches & Conditionals (branch: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9), State Mutation (state_mutation: 9)
- `tensorflow/python/compiler/tensorrt/test/trt_mode_test.py` (PYTHON) | Magnitude: 44.82 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 15)
- `tensorflow/python/platform/gfile.py` (PYTHON) | Magnitude: 7.72 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 47), Imports & Includes (import: 15), Deep Learning Frameworks (dl_frameworks: 15), Space Indentation (indent_spaces: 6)
- `tensorflow/python/autograph/pyct/static_analysis/reaching_definitions_py3_test.py` (PYTHON) | Magnitude: 67.66 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Test Assertions (test: 16), State Mutation (state_mutation: 15)
- `tensorflow/python/distribute/shared_variable_creator_test.py` (PYTHON) | Magnitude: 37.54 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Test Assertions (test: 10), State Mutation (state_mutation: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `tensorflow/lite/experimental/shlo/ops/benchmark_util.h` (CPP) | Magnitude: 13.84 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Calls & Signatures With Arguments (args: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 8)
- `tensorflow/lite/testing/generate_testspec.cc` (CPP) | Magnitude: 102.46 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 141), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Immutability (const/readonly/final) (immutability_locks: 25), Branches & Conditionals (branch: 24)
- `tensorflow/lite/kernels/internal/strided_slice_logic.h` (CPP) | Magnitude: 242.32 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 164), State Mutation (state_mutation: 51), Variable Declarations (core_var_decl: 45), snake_case Names (design_snake_case: 45)
- `tensorflow/core/tfrt/mlrt/kernel/kernel_runner_utils.h` (CPP) | Magnitude: 81.1 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Variable Declarations (core_var_decl: 20), snake_case Names (design_snake_case: 20)
- `tensorflow/compiler/mlir/tfrt/transforms/cross_device_transfer.cc` (CPP) | Magnitude: 86.5 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 97), Branches & Conditionals (branch: 30), Variable Declarations (core_var_decl: 23), Imports & Includes (import: 22)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `tensorflow/lite/delegates/xnnpack/weight_cache.cc` -> Churn: **76.02%** | Cog Load: 20.4182% | Debt: 94.8113%
- `tensorflow/compiler/mlir/lite/ir/tfl_ops.cc` -> Churn: **71.94%** | Cog Load: 35.0445% | Debt: 96.7547%
- `tensorflow/core/kernels/batching_util/batch_resource_base.cc` -> Churn: **61.99%** | Cog Load: 57.4866% | Debt: 55.576%
- `tensorflow/core/framework/op_kernel.cc` -> Churn: **58.45%** | Cog Load: 22.5562% | Debt: 90.4784%
- `tensorflow/lite/core/api/flatbuffer_conversions.cc` -> Churn: **55.68%** | Cog Load: 84.8128% | Debt: 32.9851%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `tensorflow/python/ops/image_ops_test.py` -> **A. Unique TensorFlower** (100.0% isolated ownership) | Magnitude: 5297.18
- `tensorflow/core/grappler/optimizers/constant_folding.cc` -> **A. Unique TensorFlower** (100.0% isolated ownership) | Magnitude: 3097.46
- `tensorflow/core/grappler/optimizers/remapper.cc` -> **A. Unique TensorFlower** (100.0% isolated ownership) | Magnitude: 2728.48
- `tensorflow/core/grappler/optimizers/arithmetic_optimizer.cc` -> **A. Unique TensorFlower** (100.0% isolated ownership) | Magnitude: 2473.5
- `tensorflow/python/ops/image_ops_impl.py` -> **A. Unique TensorFlower** (100.0% isolated ownership) | Magnitude: 2248.06

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `tensorflow/python/util/tf_decorator.py` -> **Severity: 1008.119** (Blast Radius: 13.129 * Doc Risk: 76.7857%)
- `tensorflow/lite/core/c/common.h` -> **Severity: 640.8** (Blast Radius: 6.408 * Doc Risk: 100.0%)
- `tensorflow/python/util/tf_export.py` -> **Severity: 500.214** (Blast Radius: 12.637 * Doc Risk: 39.5833%)
- `tensorflow/core/ir/types/dialect.h` -> **Severity: 479.8** (Blast Radius: 4.798 * Doc Risk: 100.0%)
- `tensorflow/core/tfrt/mlrt/bytecode/span.h` -> **Severity: 421.7** (Blast Radius: 4.217 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 2040 literal sites + 35 sites through wrappers = 2075
- **`memory_alloc`:** 4584 literal sites + 1712 sites through wrappers = 6296
- **`panics_and_aborts`:** 7617 literal sites + 28 sites through wrappers = 7645

- `ScheduleTask` (function, memory_alloc, primitive): 150 call sites in 1 files -- `tensorflow/core/kernels/batching_util/shared_batch_scheduler_test.cc`
- `TFE_NewContextOptions` (function, memory_alloc, primitive): 112 call sites in 25 files -- `tensorflow/c/eager/c_api.cc`
- `TfLiteModelCreateFromFile` (function, memory_alloc, primitive): 56 call sites in 11 files -- `tensorflow/lite/core/c/c_api.cc`
- `TF_NewBuffer` (function, memory_alloc, primitive): 44 call sites in 16 files -- `tensorflow/c/tf_buffer.cc`
- `TF_NewGraph` (function, memory_alloc, primitive): 38 call sites in 11 files -- `tensorflow/c/c_api.cc`
- `VALIDATE` (macro, memory_alloc, primitive): 35 call sites in 1 files -- `tensorflow/core/framework/op_def_util.cc`
- `TF_TensorFromTensor` (function, memory_alloc, primitive): 34 call sites in 9 files -- `tensorflow/c/tf_tensor.cc`
- `ScheduleTask` (function, memory_alloc, primitive): 33 call sites in 1 files -- `tensorflow/core/kernels/batching_util/adaptive_shared_batch_scheduler_test.cc`
- `SetGraph` (function, memory_alloc, primitive): 33 call sites in 1 files -- `tensorflow/lite/arena_planner_test.cc`
- `TF_NewOperation` (function, memory_alloc, via TF_NewOperationLocked): 30 call sites in 11 files -- `tensorflow/c/c_api.cc`
- `KeyFoo` (function, memory_alloc, primitive): 29 call sites in 1 files -- `tensorflow/core/framework/rendezvous_test.cc`
- `AssignCustomAllocForTensor` (function, memory_alloc, via NewCustomAlloc): 21 call sites in 1 files -- `tensorflow/lite/interpreter_test.cc`
*(+399 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 843386 call pairs -- scoped 39.3%, unique 0.7%, ambiguous 20.9%, external 39.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| cpp | 565883 | 34.5% | 0.9% | 19.3% | 45.3% |
| python | 264585 | 50.2% | 0.0% | 24.6% | 25.2% |
| java | 6620 | 39.6% | 3.0% | 9.9% | 47.5% |
| objective-c | 2256 | 8.6% | 13.0% | 38.3% | 40.2% |
| shell | 1650 | 12.5% | 0.3% | 0.7% | 86.5% |
| go | 1509 | 34.7% | 0.0% | 5.6% | 59.6% |
| swift | 346 | 9.2% | 11.0% | 14.7% | 65.0% |
| c | 317 | 62.8% | 1.3% | 0.0% | 36.0% |
| ruby | 92 | 0.0% | 0.0% | 0.0% | 100.0% |
| csharp | 72 | 65.3% | 0.0% | 2.8% | 31.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 9533 source files by call graph, 3837 headers by include count, 11010 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `tensorflow/python/framework/ops.py` | 536 (+560 possible) | 1768 | 3719 |
| `tensorflow/python/eager/context.py` | 471 (+82 possible) | 1758 | 6013 |
| `tensorflow/python/framework/test_util.py` | 449 (+421 possible) | 1598 | 1785 |
| `tensorflow/python/ops/variables.py` | 384 (+79 possible) | 2048 | 1532 |
| `tensorflow/python/client/_pywrap_tf_session.pyi` | 368 (+6 possible) | 830 | 1673 |

| Header | Files that include it |
|---|---|
| `tensorflow/core/lib/core/status.h` | 1076 |
| `tensorflow/core/framework/tensor.h` | 1057 |
| `tensorflow/core/framework/op_kernel.h` | 1056 |
| `tensorflow/core/platform/test.h` | 898 |
| `tensorflow/core/platform/types.h` | 896 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| tensorflow | 2906 | 5206 | 0 |
| absl | 2850 | 4491 | 0 |
| xla | 729 | 1725 | 0 |
| unsupported | 442 | 443 | 0 |
| Eigen | 144 | 162 | 0 |
| third_party | 84 | 107 | 0 |
| gast | 42 | 42 | 0 |
| org.junit | 38 | 193 | 0 |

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
