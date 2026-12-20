# ARCHITECTURAL_BRIEF: sdk
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/dart-lang/sdk` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 26897 analyzed artifact(s), 4315827 LOC.
- **Load-bearing artifact:** `pkg/expect/lib/expect.dart` -- 5727 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pkg/analyzer/test/src/diagnostics/test_all.dart` -- pulls in 623 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `tests/web/deferred/many_parts/libB.dart` at magnitude 23266.74 (structural weight, not risk).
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
| Total Artifacts | 54062 |
| Analyzed Artifacts (Scanned) | 26897 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 27165 |
| Total LOC | 4315827 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 49.8% |
| Dominant Lang | DART |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.7768 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1325 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 14.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | n/a (not computed) | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1073 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| DART | 23859 | 3680012 | 88.7% |
| CPP | 1080 | 540071 | 4.0% |
| YAML | 743 | 14111 | 2.8% |
| MARKDOWN | 340 | 0 | 1.3% |
| PLAINTEXT | 277 | 18 | 1.0% |
| JAVA | 148 | 10669 | 0.6% |
| PYTHON | 134 | 23472 | 0.5% |
| JSON | 123 | 2122 | 0.5% |
| HTML | 44 | 17663 | 0.2% |
| SHELL | 41 | 1733 | 0.2% |
| XML | 38 | 0 | 0.1% |
| JAVASCRIPT | 24 | 19710 | 0.1% |
| ASSEMBLY | 10 | 417 | 0.0% |
| C | 8 | 580 | 0.0% |
| MAKEFILE | 7 | 215 | 0.0% |
| CSS | 6 | 3732 | 0.0% |
| PROTO | 6 | 770 | 0.0% |
| BATCH | 6 | 64 | 0.0% |
| OBJECTIVE-C | 1 | 18 | 0.0% |
| CSV | 1 | 449 | 0.0% |
| PHP | 1 | 1 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 26879 |
| unknown | unknown | 16 |
| utf-8 | bom | 2 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 22%, State Mutators Files 21%, Large Core Modules (2) 12%, Interface Declarations Files 10%, Large Core Modules (3) 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 26275 | 97.7% |
| Unknown | 16 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 601 | 2.2% |
| Static: Minified & Vendor Opaque Mass | 5 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 27165*

**Composition by Extension & Reason:**
- `.expect`: 25005x Excluded (Unsupported Extension: '.expect'), 284x Excluded (ignored directory: coverage)
- `.dart`: 164x Excluded: Neighborhood Micro-Mass Limit Exceeded, 52x Excluded (ignored directory: coverage), 17x Excluded (ignored directory: third_party)
- `no_extension`: 122x Unsupported Format (.darttemplate), 111x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 27x Excluded (Unsupported Extension: '.outline_extracted')
- `.options`: 211x Excluded (Unsupported Extension: '.options'), 2x Excluded (ignored directory: coverage)
- `.gni`: 55x Excluded (Unsupported Extension: '.gni'), 36x Excluded (ignored directory: build), 11x Unsupported Format (.gni)
- `.html`: 81x Excluded: Neighborhood Micro-Mass Limit Exceeded, 3x Excluded (ignored directory: third_party)
- `.yaml`: 4x Excluded (ignored directory: third_party), 4x Zero-Density Threshold (LOC: 56, Signals: 0), 4x Zero-Density Threshold (LOC: 52, Signals: 0)
- `.status`: 66x Excluded (Unsupported Extension: '.status'), 6x Excluded (ignored directory: third_party)
- `.json`: 51x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Excluded (ignored directory: logs), 3x Excluded (ignored directory: .vscode)
- `.crash_dart`: 67x Excluded (Unsupported Extension: '.crash_dart')
- `.gn`: 27x Excluded (ignored directory: build), 11x Excluded (Unsupported Extension: '.gn'), 7x Excluded (ignored directory: third_party)
- `.wat`: 41x Excluded (Unsupported Extension: '.wat')
- `.py`: 24x Excluded (ignored directory: build), 6x Excluded (ignored directory: third_party), 1x Excluded (Machine-Generated Source Code Signature: 50 LOC)
- `.md`: 10x Excluded (ignored directory: third_party), 8x Excluded (ignored directory: docs), 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.h`: 24x Excluded (ignored directory: third_party), 1x Excluded (Machine-Generated Source Code Signature: 23802 LOC), 1x Excluded (Machine-Generated Source Code Signature: 54 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 9.7 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.2 | 23.8 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 16.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.2 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 14.8 | 5.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 21.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 11.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.6 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.8 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 2.1 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 83.2 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 26273 | 3533 | 1 | `runtime/vm/compiler/assembler/assembler_riscv_test.cc` |
| cleanup | 4714 | 1349 | 0 | `tests/lib/async/stream_controller_test.dart` |
| guards | 325776 | 14677 | 23 | `runtime/vm/object.cc` |
| danger | 65093 | 8151 | 4 | `pkg/_fe_analyzer_shared/lib/src/parser/parser_impl.dart` |
| concurrency | 167476 | 6731 | 11 | `pkg/analyzer/test/src/dart/analysis/driver_test.dart` |
| connectivity | 162684 | 21173 | 11 | `tests/web/deferred/many_parts/libB.dart` |
| io | 11349 | 1726 | 0 | `pkg/analysis_server/doc/api.html` |
| crypto | 2 | 2 | 0 | `tools/bots/bot_utils.py` |
| ipc | 2279 | 723 | 0 | `tests/ffi/async_void_function_callbacks_test.dart` |
| time | 2012 | 823 | 0 | `tests/corelib/duration_test.dart` |
| serialization | 1737 | 467 | 0 | `pkg/analysis_server/lib/protocol/protocol_generated.dart` |
| regex | 3496 | 556 | 0 | `tests/corelib/regexp/regexp_test.dart` |
| events | 6575 | 1046 | 0 | `tests/lib/async/stream_controller_async_test.dart` |
| tests | 48267 | 2118 | 0 | `runtime/vm/compiler/assembler/assembler_riscv_test.cc` |
| docs | 171557 | 5346 | 6 | `sdk/lib/typed_data/typed_data.dart` |
| debt | 53071 | 7468 | 4 | `runtime/vm/compiler/backend/il.h` |
| mutation | 662693 | 18899 | 46 | `tests/language/regress/regress41983_test.dart` |
| dead_code | 57433 | 15956 | 3 | `runtime/vm/compiler/assembler/assembler_riscv.cc` |
| credential | 4111 | 19 | 0 | `benchmarks/StringPool/dart/version1a.dart` |
| threat | 328 | 70 | 0 | `tests/corelib/regexp/pcre-test-4_test.dart` |
| ml_ai | 4070 | 693 | 0 | `sdk/lib/_internal/vm/lib/typed_data_patch.dart` |
| ui | 1511 | 86 | 0 | `pkg/analysis_server/doc/api.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.6667**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pkg/analysis_server/doc/api.html` (Hits: 975)
- `pkg/frontend_server/test/frontend_server_test.dart` (Hits: 374)
- `pkg/analyzer_plugin/doc/api.html` (Hits: 355)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **expect.dart** (`pkg/expect/lib/expect.dart`) — 5727 inbound connections
2. **process_check_arguments_script.dart** (`tests/standalone/io/process_check_arguments_script.dart`) — 3786 inbound connections
3. **diagnostic.dart** (`pkg/analyzer/lib/src/diagnostic/diagnostic.dart`) — 1105 inbound connections
4. **async_helper.dart** (`pkg/expect/lib/async_helper.dart`) — 784 inbound connections
5. **context_collection_resolution.dart** (`pkg/analyzer/test/src/dart/resolution/context_collection_resolution.dart`) — 779 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_all.dart** (`pkg/analyzer/test/src/diagnostics/test_all.dart`) — 623 outbound dependencies
2. **test_all.dart** (`pkg/analysis_server/test/src/services/correction/fix/test_all.dart`) — 277 outbound dependencies
3. **fix_internal.dart** (`pkg/analysis_server/lib/src/services/correction/fix_internal.dart`) — 263 outbound dependencies
4. **rules.dart** (`pkg/linter/lib/src/rules.dart`) — 256 outbound dependencies
5. **all.dart** (`pkg/linter/test/rules/all.dart`) — 243 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `main` **(Compute Cores)** (@ `tests/language/syntax/deep_nesting_statement_test.dart`) -> Impact: **3089.1** | LOC: 2942
- `ConstantInstr::EmitMoveToLocation` **(Many-Argument Workhorses)** (@ `runtime/vm/compiler/backend/il_riscv.cc`) -> Impact: **3065.9** | LOC: 6355
- `dartProgram` **(Compute Cores)** (@ `pkg/dart_runtime_service/test/web/sse_smoke_driver.dart.js`) -> Impact: **1822.8** | LOC: 4217
- `ExpressionVisitor` **(I/O & Config Routines)** (@ `pkg/dev_compiler/lib/src/kernel/compiler_new.dart`) -> Impact: **1794.5** | LOC: 9770
- `Compiler` **(Stateful Encapsulated Methods)** (@ `pkg/dev_compiler/lib/src/kernel/compiler.dart`) -> Impact: **1739.2** | LOC: 9144
- `incByIfThenElseDispatch256` **(Defensive Guards)** (@ `pkg/front_end/benchmarks/patterns/generated/datatype256.dart`) -> Impact: **912.6** | LOC: 515
- `NullShortingMixin` **(I/O & Config Routines)** (@ `pkg/analyzer/lib/src/generated/resolver.dart`) -> Impact: **722.0** | LOC: 4920
- `main` **(I/O & Config Routines)** (@ `pkg/_fe_analyzer_shared/test/flow_analysis/flow_analysis_test.dart`) -> Impact: **698.7** | LOC: 12813
- `incByIfThenElseDispatch192` **(Defensive Guards)** (@ `pkg/front_end/benchmarks/patterns/generated/datatype192.dart`) -> Impact: **684.5** | LOC: 387
- `deserialize` **(Many-Argument Workhorses)** (@ `pkg/wasm_builder/lib/src/ir/instruction.dart`) -> Impact: **681.7** | LOC: 494

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `runtime/vm` | 461 | 117576.32 | 20.41% | 48.51% |
| `tests/standalone/io/certificates` | 16 | 75001.42 | 0.0% | 0.0% |
| `tests/language/function_type` | 101 | 68335.12 | 28.53% | 0.0% |
| `pkg/analyzer/test/src/diagnostics` | 623 | 54750.88 | 0.87% | 0.0% |
| `runtime/vm/compiler/backend` | 75 | 53618.38 | 21.8% | 54.4% |
| `pkg/analysis_server/test/src/services/correction/fix` | 275 | 40608.64 | 2.78% | 0.0% |
| `pkg/linter/test/rules` | 245 | 32326.68 | 1.16% | 0.0% |
| `runtime/vm/compiler/assembler` | 30 | 28976.88 | 19.72% | 37.0% |
| `tests/standalone/io` | 365 | 25559.02 | 15.97% | 0.0% |
| `runtime/bin` | 211 | 25436.6 | 23.47% | 45.18% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `tools/patches/utils.sh` -> **100.0%** Exposure
- `tools/dom/scripts/emitter_test.py` -> **100.0%** Exposure
- `benchmarks/AsyncLiveVars/dart/AsyncLiveVars.dart` -> **100.0%** Exposure
- `benchmarks/FfiBoringssl/dart/types.dart` -> **100.0%** Exposure
- `benchmarks/FfiMemory/dart/FfiMemory.dart` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `pkg/dart2wasm/tool/compile_benchmark` -> **100.0%** Exposure
- `pkg/dart2wasm/tool/run_benchmark` -> **100.0%** Exposure
- `pkg/vm/tool/dart_precompiled_runtime2` -> **100.0%** Exposure
- `pkg/vm/tool/dump_kernel` -> **100.0%** Exposure
- `pkg/vm/tool/precompiler2` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `runtime/vm/compiler/backend/il.h` -> **0** Orphaned Functions | **735** Duplicates
- `pkg/analysis_server/lib/protocol/protocol_generated.dart` -> **323** Orphaned Functions | **354** Duplicates
- `pkg/analysis_server_client/lib/src/protocol/protocol_generated.dart` -> **323** Orphaned Functions | **354** Duplicates
- `sdk/lib/_internal/vm/lib/typed_data_patch.dart` -> **164** Orphaned Functions | **299** Duplicates
- `runtime/vm/compiler/assembler/assembler_riscv.cc` -> **456** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `runtime/bin/secure_socket_utils_test.cc` -> **99.9997%** Exposure
- `tests/standalone/io/issue_26954_test.dart` -> **99.9946%** Exposure
- `pkg/compiler/test/codesize/swarm/appengine/main.py` -> **20.7243%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `14` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `70343` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `tests/web/deferred/many_parts/libB.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.453)
- **Top Global Matches:** file_cluster_0: 7.453, file_cluster_13: 11.347, file_cluster_5: 12.588
- **Magnitude:** 23266.74 | **LOC:** 24584 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **1**; blast radius 0.111; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `v` **(Generic / Templated Code)** (Impact: 2.2)
  * `f_000_000_000_000_1` **(Generic / Templated Code)** (Impact: 1.8)
  * `f_000_000_000_001_1` **(Generic / Templated Code)** (Impact: 1.8)
  * `f_000_000_000_010_1` **(Generic / Templated Code)** (Impact: 1.8)
  * `f_000_000_000_011_1` **(Generic / Templated Code)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 8192`, Calls & Signatures With Arguments `args: 8192`, Function Declarations `func_start: 8192`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 8192`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.111
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 2):` expect.dart
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `tests/language/regress/regress41983_test.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.456)
- **Top Global Matches:** file_cluster_2: 6.456, file_cluster_17: 8.308, file_cluster_15: 8.321
- **Magnitude:** 20418.16 | **LOC:** 20015 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.014; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (88.1%), Complexity Load (formerly Cognitive Load) (25.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 20015
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 20001`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.014
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 2):` expect.dart
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `runtime/vm/object.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 11.057)
- **Top Global Matches:** file_cluster_4: 11.057, file_cluster_15: 11.158, file_cluster_16: 12.251
- **Magnitude:** 16001.38 | **LOC:** 28795 | **CtrlFlow:** 16.3% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **240** in-repo importer(s); it depends on **76**; blast radius 0.281; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (79.0%), Mutation Surface (formerly State Flux) (78.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (71.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Class::IsSubtypeOf` **(Many-Argument Workhorses)** (Impact: 110.5)
    * *Intent:* // Checks if type T0 is a subtype of type T1. // Type T0 is specified by class 'cls' parameterized w...
  * `Function::RecognizedKindForceOptimize` **(Compute Cores)** (Impact: 97.7)
  * `Class::GenerateUserVisibleName` **(Compute Cores)** (Impact: 97.2)
  * `VerifyEntryPoint` **(Many-Argument Workhorses)** (Impact: 91.3)
  * `AbstractType::IsSubtypeOf` **(Many-Argument Workhorses)** (Impact: 86.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1153 instances
* *State Mutation (weighted view):* 4052
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3232`, Structural Keywords (return/def/void/export) `structural_boundaries: 3542`, Calls & Signatures With Arguments `args: 2970`, Function Declarations `func_start: 1712`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, State Mutation `state_mutation: 1746`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 61`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 1326`, Imports & Includes `import: 76`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 3`, Test Assertions `test: 26`, Immutability (const/readonly/final) `immutability_locks: 3647`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.281
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 187):` dart_api.h, integers.h, stacktrace.h, memory, assert.h, text_buffer.h, unaligned.h, unicode.h...
  * `Imported By (In-Degree: 240):` (Excluded from Brief to save tokens)

### `pkg/analyzer/test/src/dart/analysis/driver_test.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 19.433)
- **Top Global Matches:** file_cluster_15: 19.433, file_cluster_16: 19.789, file_cluster_11: 20.143
- **Magnitude:** 15304.42 | **LOC:** 102578 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **53**; blast radius 0.018; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (75.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (51.4%), Guard Balance (formerly Safety Score) (50.1%), Connectivity (formerly Api Exposure) (12.2%)
- **Documentation Coverage:** 99.8869% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_runChangeScenario` **(Many-Argument Workhorses)** (Impact: 40.1)
  * `_runLibraryManifestScenario` **(Many-Argument Workhorses)** (Impact: 27.0)
  * `_listenSchedulerEvents` **(Stateful Encapsulated Methods)** (Impact: 19.5)
  * `async` **(I/O & Config Routines)** (Impact: 10.0)
  * `async` **(I/O & Config Routines)** (Impact: 9.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 240 instances
* *Amplified Cascading Flux:* 15 instances
* *Async & Concurrency (weighted view):* 3898
* *State Mutation (weighted view):* 333
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 2458`, Calls & Signatures With Arguments `args: 3432`, Function Declarations `func_start: 5882`, Class / Struct Declarations `class_start: 2707`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 303`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 143`
* *Architecture:* File & Network I/O `io: 34`, Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 2698`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 12`, Test Assertions `test: 109`, Locks & Synchronization `sync_locks: 5`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.018
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 30):` $innerUri, diff.dart, element_printer.dart, b.dart, context_collection_resolution.dart, node_text_expectations.dart, resolution.dart, :...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pkg/dart_runtime_service/test/web/sse_smoke_driver.dart.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 18.533)
- **Top Global Matches:** file_cluster_4: 18.533, file_cluster_15: 18.653, file_cluster_12: 19.246
- **Magnitude:** 10770.02 | **LOC:** 4217 | **CtrlFlow:** 38.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.026; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (88.0%), Concurrency Surface (formerly Concurrency) (54.7%), Complexity Load (formerly Cognitive Load) (49.9%), Connectivity (formerly Api Exposure) (41.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dartProgram` **(Compute Cores)** (Impact: 1822.8)
  * `t` **(Compute Cores)** (Impact: 112.1)
  * `aj` **(Many-Argument Workhorses)** (Impact: 64.8)
  * `ae` **(Compute Cores)** (Impact: 56.3)
  * `bg` **(Compute Cores)** (Impact: 51.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 1333 instances
* *Async & Concurrency (weighted view):* 116
* *State Mutation (weighted view):* 4328
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1425`, Structural Keywords (return/def/void/export) `structural_boundaries: 1705`, Calls & Signatures With Arguments `args: 1093`, Function Declarations `func_start: 1228`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 1662`, Duplicated Logic `duplicate_logic: 59`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pkg/analysis_server/lib/protocol/protocol_generated.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.766)
- **Top Global Matches:** file_cluster_0: 8.766, file_cluster_13: 9.348, file_cluster_10: 9.619
- **Magnitude:** 9582.6 | **LOC:** 19424 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **174** in-repo importer(s); it depends on **5**; blast radius 0.811; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (99.0%), Guard Balance (formerly Safety Score) (39.7%), Complexity Load (formerly Cognitive Load) (21.2%)
- **Documentation Coverage:** 75.3634% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ElementDeclaration.fromJson` **(Many-Argument Workhorses)** (Impact: 56.8)
  * `FlutterOutline.fromJson` **(Many-Argument Workhorses)** (Impact: 53.3)
  * `ExtractMethodFeedback.fromJson` **(Many-Argument Workhorses)** (Impact: 49.6)
  * `HoverInformation.fromJson` **(Many-Argument Workhorses)** (Impact: 45.6)
  * `FlutterWidgetProperty.fromJson` **(Many-Argument Workhorses)** (Impact: 42.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 812 instances
* *State Mutation (weighted view):* 2630
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1452`, Structural Keywords (return/def/void/export) `structural_boundaries: 1967`, Calls & Signatures With Arguments `args: 1289`, Function Declarations `func_start: 1441`, Class / Struct Declarations `class_start: 211`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1006`, TODO / Stub Markers `planned_debt: 211`, Duplicated Logic `duplicate_logic: 354`, Unreferenced Definitions `unreferenced_by_name: 323`
* *Architecture:* Public / Exported Surface `api: 211`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2613`, Documentation Blocks `doc: 2603`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.811
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 5):` dart:convert, protocol.dart, protocol_internal.dart, protocol_common.dart, client_uri_converter.dart
  * `Imported By (In-Degree: 174):` (Excluded from Brief to save tokens)

### `pkg/_fe_analyzer_shared/lib/src/parser/parser_impl.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 11.875)
- **Top Global Matches:** file_cluster_6: 11.875, file_cluster_4: 15.466, file_cluster_8: 17.631
- **Magnitude:** 9303.24 | **LOC:** 12395 | **CtrlFlow:** 23.0% | **Authorship Centralization:** 46.7%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **27**; blast radius 0.064; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (71.2%)
- **Documentation Coverage:** 36.6224% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseMethod` **(Many-Argument Workhorses)** (Impact: 460.3)
  * `_parsePrecedenceExpressionLoop` **(Many-Argument Workhorses)** (Impact: 245.6)
  * `parseClassOrMixinOrExtensionOrEnumMemberImpl` **(Many-Argument Workhorses)** (Impact: 233.2)
    * *Intent:* /// constructorDeclaration | /// methodDeclaration /// ; /// /// mixinMember: /// fieldDeclaration |...
  * `parseFormalParameter` **(Many-Argument Workhorses)** (Impact: 207.4)
    * *Intent:* /// ; /// /// functionFormalParameter: /// metadata 'covariant'? returnType? identifier formalParame...
  * `parseExpressionStatementOrDeclarationAfterModifiers` **(Many-Argument Workhorses)** (Impact: 161.6)
    * *Intent:* /// See [parseExpressionStatementOrDeclaration]. /// /// If `start.next` is an `@` token (i.e. this ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 1045 instances
* *Async & Concurrency (weighted view):* 66
* *State Mutation (weighted view):* 3398
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1788`, Structural Keywords (return/def/void/export) `structural_boundaries: 746`, Calls & Signatures With Arguments `args: 282`, Function Declarations `func_start: 286`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1040`, State Mutation `state_mutation: 1308`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 58`
* *Architecture:* Public / Exported Surface `api: 25`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 535`, Documentation Blocks `doc: 1236`, Immutability (const/readonly/final) `immutability_locks: 29`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.064
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 27):` flags.dart, codes.dart, scanner.dart, token.dart, token_constants.dart, assert.dart, async_modifier.dart, block_kind.dart...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `pkg/front_end/lib/src/type_inference/inference_visitor.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.388)
- **Top Global Matches:** file_cluster_4: 8.388, file_cluster_6: 10.843, file_cluster_12: 14.074
- **Magnitude:** 8916.36 | **LOC:** 17567 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 54.2%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **43**; blast radius 0.033; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Mutation Surface (formerly State Flux) (99.7%), Guard Balance (formerly Safety Score) (55.5%), Connectivity (formerly Api Exposure) (53.5%)
- **Documentation Coverage:** 95.3608% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `InferenceVisitor` **(I/O & Config Routines)** (Impact: 236.7)
  * `_inferSpreadMapEntry` **(Many-Argument Workhorses)** (Impact: 112.8)
  * `_computePropertySet` **(Many-Argument Workhorses)** (Impact: 110.1)
    * *Intent:* /// /// [fileOffset] is used as the file offset for created nodes. [propertyName] /// is used for er...
  * `_computeIndexSet` **(Many-Argument Workhorses)** (Impact: 100.3)
    * *Intent:* /// Creates an index set operation of [writeTarget] on [receiver] using /// [index] and [value] as t...
  * `_computeIndexGet` **(Many-Argument Workhorses)** (Impact: 97.9)
    * *Intent:* /// Creates an index operation of [readTarget] on [receiver] using [index] as /// the argument. /// ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 974 instances
* *State Mutation (weighted view):* 3209
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1553`, Structural Keywords (return/def/void/export) `structural_boundaries: 735`, Calls & Signatures With Arguments `args: 474`, Function Declarations `func_start: 456`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 200`, State Mutation `state_mutation: 1261`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 42`
* *Architecture:* Public / Exported Surface `api: 224`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1050`, Documentation Blocks `doc: 179`, Immutability (const/readonly/final) `immutability_locks: 160`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.033
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 46):` experimental_flags.dart, compiler_context.dart, messages.dart, problems.dart, uri_offset.dart, library_builder.dart, dill_library_builder.dart, body_builder.dart...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `pkg/analysis_server_client/lib/src/protocol/protocol_generated.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.725)
- **Top Global Matches:** file_cluster_0: 8.725, file_cluster_13: 9.495, file_cluster_15: 9.651
- **Magnitude:** 8438.32 | **LOC:** 16855 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **4**; blast radius 0.206; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.3%)
- **Documentation Coverage:** 73.4738% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ElementDeclaration.fromJson` **(Many-Argument Workhorses)** (Impact: 51.3)
  * `FlutterOutline.fromJson` **(Many-Argument Workhorses)** (Impact: 47.8)
  * `ExtractMethodFeedback.fromJson` **(Many-Argument Workhorses)** (Impact: 44.6)
  * `HoverInformation.fromJson` **(Many-Argument Workhorses)** (Impact: 41.4)
  * `FlutterWidgetProperty.fromJson` **(Many-Argument Workhorses)** (Impact: 38.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 718 instances
* *State Mutation (weighted view):* 2442
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1322`, Structural Keywords (return/def/void/export) `structural_boundaries: 1924`, Calls & Signatures With Arguments `args: 1247`, Function Declarations `func_start: 1376`, Class / Struct Declarations `class_start: 211`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1006`, TODO / Stub Markers `planned_debt: 211`, Duplicated Logic `duplicate_logic: 354`, Unreferenced Definitions `unreferenced_by_name: 323`
* *Architecture:* Public / Exported Surface `api: 211`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1046`, Documentation Blocks `doc: 2603`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.206
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 4):` dart:convert, protocol_base.dart, protocol_common.dart, protocol_internal.dart
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `pkg/dev_compiler/lib/src/kernel/compiler_new.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 12.02)
- **Top Global Matches:** file_cluster_4: 12.02, file_cluster_12: 13.21, file_cluster_16: 14.434
- **Magnitude:** 6652.48 | **LOC:** 10110 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **40**; blast radius 0.065; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.8%)
- **Documentation Coverage:** 68.2785% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ExpressionVisitor` **(I/O & Config Routines)** (Impact: 1794.5)
  * `visitStaticInvocation` **(Compute Cores)** (Impact: 140.6)
  * `_emitClassSignature` **(Many-Argument Workhorses)** (Impact: 88.3)
    * *Intent:* /// Emit the signature on the class recording the runtime type information
  * `_defineClass` **(Many-Argument Workhorses)** (Impact: 80.4)
    * *Intent:* /// Emits code required to represent [c] as a series of statements in [body]. /// /// [properties] h...
  * `_emitBinaryOperator` **(Many-Argument Workhorses)** (Impact: 68.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 343 instances
* *Async & Concurrency (weighted view):* 23
* *State Mutation (weighted view):* 1199
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1070`, Structural Keywords (return/def/void/export) `structural_boundaries: 2070`, Calls & Signatures With Arguments `args: 534`, Function Declarations `func_start: 433`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 128`, State Mutation `state_mutation: 513`, Commented-Out Code `dead_code: 26`, TODO / Stub Markers `planned_debt: 111`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 116`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 504`, Documentation Blocks `doc: 974`, Immutability (const/readonly/final) `immutability_locks: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.065
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 36):` options.dart, js_names.dart, js_utils.dart, module_builder.dart, module_containers.dart, rewrite_async.dart, js_ast.dart, source_map_printer.dart...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `pkg/dev_compiler/lib/src/kernel/compiler.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 11.997)
- **Top Global Matches:** file_cluster_4: 11.997, file_cluster_12: 13.103, file_cluster_5: 14.283
- **Magnitude:** 6478.46 | **LOC:** 9287 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **37**; blast radius 0.071; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (33.1%)
- **Documentation Coverage:** 69.5825% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Compiler` **(Stateful Encapsulated Methods)** (Impact: 1739.2)
  * `visitStaticInvocation` **(Compute Cores)** (Impact: 131.1)
  * `_defineClass` **(Many-Argument Workhorses)** (Impact: 107.4)
  * `_emitClassSignature` **(Many-Argument Workhorses)** (Impact: 88.2)
    * *Intent:* /// Emit the signature on the class recording the runtime type information
  * `_emitBinaryOperator` **(Many-Argument Workhorses)** (Impact: 68.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 348 instances
* *Async & Concurrency (weighted view):* 23
* *State Mutation (weighted view):* 1191
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1037`, Structural Keywords (return/def/void/export) `structural_boundaries: 1950`, Calls & Signatures With Arguments `args: 521`, Function Declarations `func_start: 414`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 119`, State Mutation `state_mutation: 495`, Commented-Out Code `dead_code: 10`, TODO / Stub Markers `planned_debt: 104`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 110`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 479`, Documentation Blocks `doc: 866`, Immutability (const/readonly/final) `immutability_locks: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.071
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 34):` options.dart, js_names.dart, js_utils.dart, module_builder.dart, module_containers.dart, rewrite_async.dart, js_ast.dart, source_map_printer.dart...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `pkg/analysis_server/test/services/completion/dart/completion_test.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 12.953)
- **Top Global Matches:** file_cluster_11: 12.953, file_cluster_15: 13.19, file_cluster_12: 13.685
- **Magnitude:** 6393.36 | **LOC:** 11236 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **20**; blast radius 0.124; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Connectivity (formerly Api Exposure) (84.6%), Guard Balance (formerly Safety Score) (51.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_completion_import_lib_1` **(I/O & Config Routines)** (Impact: 137.0)
  * `test_completion_export_dart_1` **(I/O & Config Routines)** (Impact: 43.8)
  * `f` **(Interface Declarations)** (Impact: 3.5)
  * `f` **(Interface Declarations)** (Impact: 3.5)
  * `f` **(Defensive Guards)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 572 instances
* *Amplified Cascading Flux:* 9 instances
* *Async & Concurrency (weighted view):* 3853
* *State Mutation (weighted view):* 321
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 707`, Calls & Signatures With Arguments `args: 1160`, Function Declarations `func_start: 1475`, Class / Struct Declarations `class_start: 399`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 303`, TODO / Stub Markers `planned_debt: 31`, Duplicated Logic `duplicate_logic: 77`
* *Architecture:* Public / Exported Surface `api: 517`, Async & Concurrency `concurrency: 993`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Documentation Blocks `doc: 23`, Immutability (const/readonly/final) `immutability_locks: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.124
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 4):` completion_driver_test.dart, ^, ^uri, dart:^, dart:convert, dart:math, dart:math
import, exp1a.dart...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `runtime/vm/compiler/backend/il_riscv.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.382)
- **Top Global Matches:** file_cluster_4: 9.382, file_cluster_6: 10.736, file_cluster_15: 15.559
- **Magnitude:** 6264.98 | **LOC:** 7122 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 0.014; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (92.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.4%), Complexity Load (formerly Cognitive Load) (20.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ConstantInstr::EmitMoveToLocation` **(Many-Argument Workhorses)** (Impact: 3065.9)
  * `BinarySmiOpInstr::EmitNativeCode` **(Compute Cores)** (Impact: 155.6)
  * `StoreIndexedInstr::EmitNativeCode` **(Compute Cores)** (Impact: 89.5)
  * `BinaryInt64OpInstr::EmitNativeCode` **(Compute Cores)** (Impact: 78.9)
  * `BinaryInt32OpInstr::EmitNativeCode` **(Compute Cores)** (Impact: 77.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 62 instances
* *State Mutation (weighted view):* 188
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1238`, Structural Keywords (return/def/void/export) `structural_boundaries: 345`, Calls & Signatures With Arguments `args: 737`, Function Declarations `func_start: 222`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 64`, Commented-Out Code `dead_code: 13`, TODO / Stub Markers `planned_debt: 45`, Unreferenced Definitions `unreferenced_by_name: 183`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Test Assertions `test: 2`, Immutability (const/readonly/final) `immutability_locks: 602`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.014
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 54):` memory_sanitizer.h, flow_graph.h, flow_graph_compiler.h, il.h, locations.h, locations_helpers.h, range_analysis.h, native_calling_convention.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pkg/front_end/lib/src/kernel/body_builder.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.559)
- **Top Global Matches:** file_cluster_4: 9.559, file_cluster_12: 10.064, file_cluster_5: 11.571
- **Magnitude:** 5929.1 | **LOC:** 11556 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 47.6%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **78**; blast radius 0.046; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (93.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (91.2%), Connectivity (formerly Api Exposure) (72.7%), Guard Balance (formerly Safety Score) (47.0%)
- **Documentation Coverage:** 92.3594% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolveAndBuildConstructorInvocation` **(Many-Argument Workhorses)** (Impact: 448.9)
  * `processLookupResult` **(Many-Argument Workhorses)** (Impact: 289.9)
  * `endFormalParameter` **(Many-Argument Workhorses)** (Impact: 126.2)
  * `endSwitchCase` **(Many-Argument Workhorses)** (Impact: 109.2)
  * `beginSwitchCase` **(Many-Argument Workhorses)** (Impact: 98.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 419 instances
* *State Mutation (weighted view):* 1344
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1199`, Structural Keywords (return/def/void/export) `structural_boundaries: 353`, Calls & Signatures With Arguments `args: 436`, Function Declarations `func_start: 407`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 131`, State Mutation `state_mutation: 506`, Commented-Out Code `dead_code: 10`, TODO / Stub Markers `planned_debt: 57`
* *Architecture:* Public / Exported Surface `api: 240`, Imports & Includes `import: 78`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1164`, Documentation Blocks `doc: 163`, Immutability (const/readonly/final) `immutability_locks: 70`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.046
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 81):` experimental_flags.dart, lowering_predicates.dart, compiler_context.dart, constant_context.dart, crash.dart, extension_scope.dart, identifiers.dart, label_scope.dart...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `pkg/front_end/lib/src/util/parser_ast_helper.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 20.072)
- **Top Global Matches:** file_cluster_0: 20.072, file_cluster_13: 20.822, file_cluster_15: 21.206
- **Magnitude:** 5793.42 | **LOC:** 14214 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **12**; blast radius 0.119; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.4%), Connectivity (formerly Api Exposure) (91.5%), Concurrency Surface (formerly Concurrency) (64.9%), Guard Balance (formerly Safety Score) (39.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_debugPrintImpl` **(Stateful Encapsulated Methods)** (Impact: 15.2)
  * `endSwitchExpressionCase` **(Many-Argument Workhorses)** (Impact: 9.7)
  * `endCaseExpression` **(Defensive Guards)** (Impact: 8.5)
  * `handleParenthesizedCondition` **(Defensive Guards)** (Impact: 8.5)
  * `beginPatternGuard` **(State Mutators)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 1898`, Calls & Signatures With Arguments `args: 1879`, Function Declarations `func_start: 2637`, Class / Struct Declarations `class_start: 382`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 237`
* *Architecture:* Public / Exported Surface `api: 753`, Async & Concurrency `concurrency: 379`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1244`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.119
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 12):` messages.dart, flags.dart, assert.dart, block_kind.dart, constructor_reference_context.dart, declaration_kind.dart, formal_parameter_kind.dart, identifier_context.dart...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `runtime/vm/app_snapshot.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.982)
- **Top Global Matches:** file_cluster_15: 9.982, file_cluster_16: 11.288, file_cluster_4: 11.296
- **Magnitude:** 5506.56 | **LOC:** 10298 | **CtrlFlow:** 12.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **83** in-repo importer(s); it depends on **32**; blast radius 0.07; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Debt Markers (formerly Tech Debt) (88.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (61.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Serializer::NewClusterForClass` **(Many-Argument Workhorses)** (Impact: 141.3)
  * `Deserializer::ReadCluster` **(Compute Cores)** (Impact: 84.5)
  * `WriteFill` **(Many-Argument Workhorses)** (Impact: 65.9)
  * `Serializer::CreateArtificialNodeIfNeeded` **(Compute Cores)** (Impact: 57.7)
  * `Serializer::PrepareInstructions` **(Compute Cores)** (Impact: 54.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 630 instances
* *State Mutation (weighted view):* 2015
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 991`, Structural Keywords (return/def/void/export) `structural_boundaries: 1092`, Calls & Signatures With Arguments `args: 1074`, Function Declarations `func_start: 764`, Class / Struct Declarations `class_start: 135`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 755`, TODO / Stub Markers `planned_debt: 22`, Duplicated Logic `duplicate_logic: 24`, Unreferenced Definitions `unreferenced_by_name: 190`
* *Architecture:* Public / Exported Surface `api: 125`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 128`, Test Assertions `test: 11`, Immutability (const/readonly/final) `immutability_locks: 635`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.07
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 82):` memory, assert.h, utility, app_snapshot.h, bootstrap.h, bss_relocs.h, canonical_tables.h, class_id.h...
  * `Imported By (In-Degree: 83):` (Excluded from Brief to save tokens)

### `runtime/vm/compiler/backend/il.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.601)
- **Top Global Matches:** file_cluster_4: 7.601, file_cluster_15: 10.777, file_cluster_16: 11.905
- **Magnitude:** 5290.94 | **LOC:** 9109 | **CtrlFlow:** 26.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **49** in-repo importer(s); it depends on **42**; blast radius 0.06; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.9%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (73.6%), Guard Balance (formerly Safety Score) (56.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BinaryIntegerOpInstr::Canonicalize` **(Compute Cores)** (Impact: 152.5)
  * `LoadFieldInstr::Canonicalize` **(Compute Cores)** (Impact: 134.2)
  * `FfiCallInstr::EmitParamMoves` **(Many-Argument Workhorses)** (Impact: 84.3)
  * `SimdOpInstr::KindForOperator` **(Compute Cores)** (Impact: 54.6)
  * `StoreFieldInstr::EmitNativeCode` **(Compute Cores)** (Impact: 54.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 322 instances
* *Manual Memory Allocation (weighted view):* 115
* *State Mutation (weighted view):* 988
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1650`, Structural Keywords (return/def/void/export) `structural_boundaries: 1139`, Calls & Signatures With Arguments `args: 780`, Function Declarations `func_start: 472`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 344`, TODO / Stub Markers `planned_debt: 72`, Unreferenced Definitions `unreferenced_by_name: 415`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 8`, Immutability (const/readonly/final) `immutability_locks: 697`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.06
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 104):` assert.h, globals.h, bit_vector.h, bootstrap.h, code_entry_kind.h, dispatch_table_generator.h, object_pool_builder.h, code_statistics.h...
  * `Imported By (In-Degree: 49):` (Excluded from Brief to save tokens)

### `pkg/analysis_server/test/lsp/completion_dart_test.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.329)
- **Top Global Matches:** file_cluster_12: 9.329, file_cluster_15: 10.479, file_cluster_11: 10.513
- **Magnitude:** 5054.24 | **LOC:** 5793 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **69**; blast radius 0.014; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Connectivity (formerly Api Exposure) (70.5%), Guard Balance (formerly Safety Score) (49.6%), Complexity Load (formerly Cognitive Load) (41.6%)
- **Documentation Coverage:** 94.0594% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_completionTrigger_brace_string` **(I/O & Config Routines)** (Impact: 146.0)
  * `test_completionTrigger_brace_rawString` **(I/O & Config Routines)** (Impact: 118.1)
  * `test_completionTrigger_brace_interpolatedStringExpression` **(I/O & Config Routines)** (Impact: 118.0)
  * `expectLabels` **(Defensive Guards)** (Impact: 25.3)
    * *Intent:* /// Expect that invoking completion at the position marked in [content] in /// [completionFileUri] p...
  * `assertResolvedDocumentation` **(Defensive Guards)** (Impact: 14.1)
    * *Intent:* /// Checks whether the correct types of documentation are returned during /// `completionItem/resolv...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 388 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 2942
* *State Mutation (weighted view):* 223
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 1053`, Calls & Signatures With Arguments `args: 625`, Function Declarations `func_start: 862`, Class / Struct Declarations `class_start: 155`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 53`, State Mutation `state_mutation: 207`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 247`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 228`, Async & Concurrency `concurrency: 1002`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 70`, Documentation Blocks `doc: 76`, Test Assertions `test: 264`, Locks & Synchronization `sync_locks: 8`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.014
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 36):` imported.dart, other_file.dart, matchers.dart, matchers.dart, test_code_extensions.dart, ^, a.dart, b.dart...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/standalone/io/certificates/bad_server_key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.014
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/standalone/io/certificates/client1.p12` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.014
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/standalone/io/certificates/client1_key.p12` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.014
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/standalone/io/certificates/client1_key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.014
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/standalone/io/certificates/client1_key_malformed.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.014
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/standalone/io/certificates/client2_key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.014
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/standalone/io/certificates/client_authority.p12` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.014
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `pkg/front_end/testcases/nnbd/constants.dart` (DART) | Magnitude: 9.54 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Immutability (const/readonly/final) (immutability_locks: 23), Variable Declarations (core_var_decl: 23), Global State (globals: 21)
- `tests/hot_reload/call_deleted_super_setter/main.0.dart` (DART) | Magnitude: 13.72 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Calls & Signatures With Arguments (args: 6), Function Declarations (func_start: 5)
- `tests/hot_reload/compile_generics/main.0.dart` (DART) | Magnitude: 17.42 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 7), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 4)
- `tests/hot_reload/compile_generics/main.1.dart` (DART) | Magnitude: 17.42 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 7), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 4)
- `tests/standalone/io/many_pending_secure_sockets_test.dart` (DART) | Magnitude: 71.76 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Async & Concurrency (concurrency: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Variable Declarations (core_var_decl: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `tests/language/async/this_bound_test.dart` (DART) | Magnitude: 51.96 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Function Declarations (func_start: 14), Calls & Signatures With Arguments (args: 12)
- `tests/hot_reload/run_new_field_initializers_cyclic_initialization/main.0.dart` (DART) | Magnitude: 11.0 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 6), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `tests/standalone/io/http_proxy_test.dart` (DART) | Magnitude: 262.88 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 433), Variable Declarations (core_var_decl: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 59), Closures & Lambdas (closures: 59)
- `pkg/analyzer/test/src/diagnostics/yield_each_in_non_generator_test.dart` (DART) | Magnitude: 15.42 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Function Declarations (func_start: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 5)
- `tests/language/nnbd/late/instance_field_initializers_test.dart` (DART) | Magnitude: 39.6 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 76), State Mutation (state_mutation: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `pkg/compiler/test/codesize/swarm/ConfigHintDialog.dart` (DART) | Magnitude: 10.32 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 4)
- `pkg/analyzer/test/src/dart/resolution/optional_const_test.dart` (DART) | Magnitude: 61.02 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 214), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Async & Concurrency (concurrency: 21), Function Declarations (func_start: 18)
- `runtime/tests/vm/dart/isolates/reload_many_isolates_test.dart` (DART) | Magnitude: 16.62 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Async & Concurrency (concurrency: 10), Variable Declarations (core_var_decl: 6)
- `tests/web/runtime_type_closure_equals6_test.dart` (DART) | Magnitude: 8.64 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Function Declarations (func_start: 6), Calls & Signatures With Arguments (args: 4), Space Indentation (indent_spaces: 4)
- `pkg/front_end/testcases/inference/infer_assign_to_property_super.dart` (DART) | Magnitude: 47.4 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Function Declarations (func_start: 9), State Mutation (state_mutation: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `pkg/compiler/test/model/cfe_constant_evaluation_common.dart` (DART) | Magnitude: 122.2 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 798), Function Declarations (func_start: 68), Variable Declarations (core_var_decl: 58), Calls & Signatures With Arguments (args: 44)
- `pkg/analysis_server/tool/spec/generated/java/types/ExtractMethodOptions.java` (JAVA) | Magnitude: 78.76 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 118), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Public / Exported Surface (api: 19), Calls & Signatures With Arguments (args: 17)
- `pkg/analyzer/lib/src/error/const_argument_verifier.dart` (DART) | Magnitude: 132.94 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 186), Structural Keywords (return/def/void/export) (structural_boundaries: 58), Branches & Conditionals (branch: 45), Calls & Signatures With Arguments (args: 30)
- `pkg/analyzer/test/src/dart/resolution/type_inference/inference_update_1_test.dart` (DART) | Magnitude: 190.9 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 343), Function Declarations (func_start: 94), Calls & Signatures With Arguments (args: 77), Async & Concurrency (concurrency: 49)
- `pkg/analysis_server/test/src/cider/rename_test.dart` (DART) | Magnitude: 367.44 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 602), Structural Keywords (return/def/void/export) (structural_boundaries: 190), Calls & Signatures With Arguments (args: 187), Function Declarations (func_start: 185)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `pkg/_fe_analyzer_shared/lib/src/metadata/expressions.dart` (DART) | Magnitude: 266.44 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 445), Defensive Checks (assert/try/guards) (safety: 135), Structural Keywords (return/def/void/export) (structural_boundaries: 127), Function Declarations (func_start: 103)
- `pkg/front_end/testcases/no_such_method_forwarders/inherited_through_mixin_application.dart` (DART) | Magnitude: 16.84 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Function Declarations (func_start: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Calls & Signatures With Arguments (args: 5)
- `tests/language/instance/field_initializer_test.dart` (DART) | Magnitude: 14.1 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Calls & Signatures With Arguments (args: 11), Function Declarations (func_start: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `tests/language/regress/regress25609_test.dart` (DART) | Magnitude: 3.3 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2), Defensive Checks (assert/try/guards) (safety: 1)
- `sdk/lib/core/bool.dart` (DART) | Magnitude: 22.5 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Documentation Blocks (doc: 177), Space Indentation (indent_spaces: 16), Public / Exported Surface (api: 8), Function Declarations (func_start: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `pkg/front_end/parser_testcases/record/record_literal_04.dart` (DART) | Magnitude: 5.7 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 7), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6)
- `pkg/compiler/tool/kernel_visitor/test/info_visitor_test.dart` (DART) | Magnitude: 13.56 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 17), Closures & Lambdas (closures: 12)
- `pkg/front_end/testcases/patterns/coercion_in_if_case_element.dart` (DART) | Magnitude: 23.6 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Branches & Conditionals (branch: 7), Defensive Checks (assert/try/guards) (safety: 6), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 5)
- `pkg/vm_service/test/library_dependency_test.dart` (DART) | Magnitude: 22.74 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Test Assertions (test: 9), Async & Concurrency (concurrency: 9)
- `pkg/compiler/test/impact/data/expressions.dart` (DART) | Magnitude: 53.76 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 42), Calls & Signatures With Arguments (args: 31), Function Declarations (func_start: 31), Space Indentation (indent_spaces: 31)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `pkg/front_end/testcases/inference/null_aware_property_get.dart` (DART) | Magnitude: 4.88 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Defensive Checks (assert/try/guards) (safety: 3), Space Indentation (indent_spaces: 3), Calls & Signatures With Arguments (args: 2)
- `pkg/analysis_server/lib/src/cider/local_library_contributor.dart` (DART) | Magnitude: 133.08 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 204), Branches & Conditionals (branch: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Short-Circuit Boolean Operators (short_circuit: 16)
- `pkg/front_end/testcases/runtime_checks/covariant_keyword_setter_inherited_by_field.dart` (DART) | Magnitude: 7.32 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3), Class / Struct Declarations (class_start: 3)
- `pkg/analysis_server/benchmark/perf/flutter_completion_benchmark.dart` (DART) | Magnitude: 163.16 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 169), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Variable Declarations (core_var_decl: 26), Async & Concurrency (concurrency: 23)
- `runtime/vm/regexp/base.h` (CPP) | Magnitude: 45.86 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 58), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 57), Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 39)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `pkg/analyzer_plugin/lib/src/utilities/change_builder/change_builder_core.dart` (DART) | Magnitude: 445.72 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 634), Documentation Blocks (doc: 128), Structural Keywords (return/def/void/export) (structural_boundaries: 123), Variable Declarations (core_var_decl: 99)
- `tests/language/nnbd/try_catch/default_catch_type_error_test.dart` (DART) | Magnitude: 4.04 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2), Defensive Checks (assert/try/guards) (safety: 2)
- `pkg/analyzer/lib/src/dart/analysis/analysis_context_collection.dart` (DART) | Magnitude: 105.96 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 125), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Defensive Checks (assert/try/guards) (safety: 27), Variable Declarations (core_var_decl: 17)
- `pkg/linter/lib/src/rules/prefer_asserts_in_initializer_lists.dart` (DART) | Magnitude: 89.14 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 113), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Defensive Checks (assert/try/guards) (safety: 20), Function Declarations (func_start: 17)
- `pkg/linter/lib/src/rules/avoid_dynamic_calls.dart` (DART) | Magnitude: 99.22 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 136), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Branches & Conditionals (branch: 24), Function Declarations (func_start: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `runtime/vm/compiler/backend/slot_test.cc` (CPP) | Magnitude: 5.94 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Pointers & Addressing (pointers: 15), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 13)
- `tests/language/dot_shorthands/simple/simple_identifier_error_test.dart` (DART) | Magnitude: 3.66 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5), Variable Declarations (core_var_decl: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 3), snake_case Names (design_snake_case: 3)
- `tests/language/mixin_constructor_forwarding/const_constructor_with_field_error_test.dart` (DART) | Magnitude: 19.84 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Function Declarations (func_start: 13), Space Indentation (indent_spaces: 13), Unreferenced Definitions (unreferenced_by_name: 13), Immutability (const/readonly/final) (immutability_locks: 12)
- `tests/language/mixin_constructor_forwarding/const_constructor_with_field_legacy_error_test.dart` (DART) | Magnitude: 19.84 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Function Declarations (func_start: 13), Space Indentation (indent_spaces: 13), Unreferenced Definitions (unreferenced_by_name: 13), Immutability (const/readonly/final) (immutability_locks: 12)
- `tests/language/string/const_interpolation2_test.dart` (DART) | Magnitude: 3.78 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 52), Variable Declarations (core_var_decl: 45), snake_case Names (design_snake_case: 45), Space Indentation (indent_spaces: 42)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `pkg/front_end/testcases/inference/infer_parameter_type_setter_from_setter.dart` (DART) | Magnitude: 6.26 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3), Class / Struct Declarations (class_start: 2)
- `tests/lib/mirrors/is_odd_test.dart` (DART) | Magnitude: 1.34 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Documentation Blocks (doc: 2), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 2), Imports & Includes (import: 2)
- `tests/web/super_constructor2_test.dart` (DART) | Magnitude: 7.8 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Function Declarations (func_start: 3), Class / Struct Declarations (class_start: 3)
- `tests/language/super/call3_test.dart` (DART) | Magnitude: 14.98 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Function Declarations (func_start: 7), Class / Struct Declarations (class_start: 6)
- `tests/corelib/regexp/regexp_regress_56834_test.dart` (DART) | Magnitude: 2.5 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `runtime/tests/vm/dart/use_add_readonly_data_symbols_flag_test.dart` (DART) | Magnitude: 120.48 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 203), Branches & Conditionals (branch: 33), Variable Declarations (core_var_decl: 27), camelCase Names (design_camel_case: 24)
- `tools/dom/scripts/idlnode.py` (PYTHON) | Magnitude: 1.35 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 726), State Mutation (state_mutation: 277), Structural Keywords (return/def/void/export) (structural_boundaries: 220), Branches & Conditionals (branch: 177)
- `pkg/test_runner/lib/src/runtime_configuration.dart` (DART) | Magnitude: 376.0 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 460), Structural Keywords (return/def/void/export) (structural_boundaries: 101), Branches & Conditionals (branch: 64), Variable Declarations (core_var_decl: 54)
- `pkg/analyzer/lib/src/error/must_call_super_verifier.dart` (DART) | Magnitude: 117.3 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 162), Structural Keywords (return/def/void/export) (structural_boundaries: 68), Variable Declarations (core_var_decl: 33), Branches & Conditionals (branch: 32)
- `pkg/analyzer/lib/src/ignore_comments/ignore_info.dart` (DART) | Magnitude: 360.44 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 356), Structural Keywords (return/def/void/export) (structural_boundaries: 126), Branches & Conditionals (branch: 90), State Mutation (state_mutation: 55)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `tests/standalone/io/https_client_certificate_test.dart` (DART) | Magnitude: 8.68 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Closures & Lambdas (closures: 6), File & Network I/O (io: 5)
- `pkg/analyzer/lib/src/dart/micro/analysis_context.dart` (DART) | Magnitude: 64.8 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 150), Structural Keywords (return/def/void/export) (structural_boundaries: 61), Function Declarations (func_start: 24), Decorators, Annotations & Attributes (decorators: 22)
- `pkg/dds/test/client_resume_approvals_reload_test.dart` (DART) | Magnitude: 42.42 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Function Declarations (func_start: 7), Async & Concurrency (concurrency: 7)
- `tests/language/covariant/subtyping_unsafe_call2_test.dart` (DART) | Magnitude: 6.58 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 6), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `pkg/vm_service/test/regress_55559_test.dart` (DART) | Magnitude: 73.3 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Async & Concurrency (concurrency: 14), Variable Declarations (core_var_decl: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `pkg/front_end/test/comments_on_certain_arguments_tool.dart` (DART) | Magnitude: 312.06 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 362), Branches & Conditionals (branch: 62), Variable Declarations (core_var_decl: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 53)
- `runtime/vm/regexp/regexp.cc` (CPP) | Magnitude: 265.12 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 342), Pointers & Addressing (pointers: 84), Immutability (const/readonly/final) (immutability_locks: 51), Branches & Conditionals (branch: 46)
- `pkg/analyzer/lib/src/summary2/instance_member_inferrer.dart` (DART) | Magnitude: 465.68 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 526), Structural Keywords (return/def/void/export) (structural_boundaries: 155), Branches & Conditionals (branch: 111), Variable Declarations (core_var_decl: 71)
- `pkg/linter/lib/src/rules/prefer_is_empty.dart` (DART) | Magnitude: 174.38 | Delta: **0.147** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 187), Branches & Conditionals (branch: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Variable Declarations (core_var_decl: 18)
- `pkg/front_end/test/token_leak_git_test.dart` (DART) | Magnitude: 214.96 | Delta: **0.148** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 250), Structural Keywords (return/def/void/export) (structural_boundaries: 55), Variable Declarations (core_var_decl: 50), Branches & Conditionals (branch: 41)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `pkg/front_end/testcases/none/property_get.dart` (DART) | Magnitude: 22.36 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Defensive Checks (assert/try/guards) (safety: 16), Print / Console Output (debug_prints: 16), Variable Declarations (core_var_decl: 13)
- `pkg/_fe_analyzer_shared/test/flow_analysis/assigned_variables/data/field.dart` (DART) | Magnitude: 14.6 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3), Variable Declarations (core_var_decl: 2), snake_case Names (design_snake_case: 2), Short Names (design_short_vars: 2)
- `tests/lib/html/js_interop_1_test.dart` (DART) | Magnitude: 43.98 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Async & Concurrency (concurrency: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Locks & Synchronization (sync_locks: 5)
- `tests/language/const/map2_test.dart` (DART) | Magnitude: 10.46 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Immutability (const/readonly/final) (immutability_locks: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 5)
- `pkg/front_end/testcases/no_such_method_forwarders/default_argument_values.dart` (DART) | Magnitude: 14.08 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Branches & Conditionals (branch: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Function Declarations (func_start: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `pkg/analysis_server/lib/src/services/correction/dart/flutter_convert_to_children.dart` (DART) | Magnitude: 53.88 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Variable Declarations (core_var_decl: 19), camelCase Names (design_camel_case: 12)
- `tests/lib/isolate/error_exit_at_spawning_shared.dart` (DART) | Magnitude: 80.46 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Async & Concurrency (concurrency: 13), Branches & Conditionals (branch: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 9)
- `tests/lib/isolate/deferred_in_isolate2_test.dart` (DART) | Magnitude: 19.44 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Branches & Conditionals (branch: 5), Async & Concurrency (concurrency: 5)
- `tests/language/inference_update_2/scrutinee_promotion_switch_test.dart` (DART) | Magnitude: 148.44 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Branches & Conditionals (branch: 54), Calls & Signatures With Arguments (args: 21), Generics & Type Parameters (generics: 19)
- `tests/language/exception/try_catch_optimized5_test.dart` (DART) | Magnitude: 67.46 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Branches & Conditionals (branch: 12), Error Exits (raise/throw/abort) (panics_and_aborts: 10), State Mutation (state_mutation: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `pkg/analyzer/lib/src/generated/error_verifier.dart` -> Churn: **88.24%** | Cog Load: 7.6498% | Debt: 54.2842%
- `pkg/analyzer/lib/src/dart/resolver/resolution_visitor.dart` -> Churn: **78.55%** | Cog Load: 28.7326% | Debt: 99.9766%
- `pkg/vm/lib/transformations/record_use/record_instance.dart` -> Churn: **78.23%** | Cog Load: 6.8065% | Debt: 97.1877%
- `pkg/vm/lib/transformations/record_use/record_call.dart` -> Churn: **76.98%** | Cog Load: 8.6026% | Debt: 84.1131%
- `pkg/analyzer/lib/src/dart/element/element.dart` -> Churn: **71.24%** | Cog Load: 12.3847% | Debt: 99.9849%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `pkg/analyzer/test/src/dart/analysis/driver_test.dart` -> **Konstantin Shcheglov** (100.0% isolated ownership) | Magnitude: 15304.42
- `pkg/dart_runtime_service/test/web/sse_smoke_driver.dart.js` -> **Ben Konyi** (100.0% isolated ownership) | Magnitude: 10770.02
- `pkg/analysis_server_client/lib/src/protocol/protocol_generated.dart` -> **Paul Berry** (100.0% isolated ownership) | Magnitude: 8438.32
- `pkg/analysis_server/test/services/completion/dart/completion_test.dart` -> **Brian Wilkerson** (100.0% isolated ownership) | Magnitude: 6393.36
- `runtime/vm/compiler/backend/il_riscv.cc` -> **Ryan Macnak** (100.0% isolated ownership) | Magnitude: 6264.98

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `tests/standalone/dwarf_stack_trace_test.dart` -> **Severity: 2376.6** (Blast Radius: 23.766 * Doc Risk: 100.0%)
- `tests/standalone/io/process_check_arguments_script.dart` -> **Severity: 2252.3** (Blast Radius: 22.523 * Doc Risk: 100.0%)
- `pkg/expect/lib/expect.dart` -> **Severity: 1279.002** (Blast Radius: 41.686 * Doc Risk: 30.6818%)
- `sdk/lib/core/errors.dart` -> **Severity: 1042.516** (Blast Radius: 48.918 * Doc Risk: 21.3115%)
- `pkg/vm/testcases/transformations/deferred_loading/h.dart` -> **Severity: 902.9** (Blast Radius: 9.029 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 14227 literal sites + 1087 sites through wrappers = 15314
- **`memory_alloc`:** 3901 literal sites + 203 sites through wrappers = 4104
- **`panics_and_aborts`:** 21475 literal sites + 2359 sites through wrappers = 23834

- `f` (function, panics_and_aborts, primitive): 252 call sites in 1 files -- `pkg/front_end/testcases/nnbd/numbers_inferred.dart`
- `failedAt` (function, panics_and_aborts, primitive): 162 call sites in 53 files -- `pkg/compiler/lib/src/diagnostics/invariant.dart`
- `usageException` (function, debug_prints, primitive): 72 call sites in 30 files -- `pkg/dart2js_info/bin/src/usage_exception.dart`
- `usageException` (function, panics_and_aborts, primitive): 72 call sites in 30 files -- `pkg/dart2js_info/bin/src/usage_exception.dart`
- `use` (function, debug_prints, primitive): 64 call sites in 1 files -- `pkg/compiler/test/field_analysis/jdata/simple_initializers.dart`
- `kast` (function, panics_and_aborts, primitive): 49 call sites in 1 files -- `tests/language/optimize/inline_throw_test.dart`
- `unknown` (function, debug_prints, primitive): 42 call sites in 1 files -- `pkg/native_compiler/test/back_end/arm64/disassembler.dart`
- `_fail` (function, panics_and_aborts, primitive): 39 call sites in 1 files -- `pkg/expect/lib/expect.dart`
- `_reportError` (function, panics_and_aborts, primitive): 39 call sites in 1 files -- `pkg/_fe_analyzer_shared/lib/src/util/libraries_specification.dart`
- `error` (function, panics_and_aborts, primitive): 35 call sites in 1 files -- `pkg/js_ast/lib/src/builder.dart`
- `deconstruct` (function, panics_and_aborts, primitive): 32 call sites in 1 files -- `tests/language/nnbd/top_merge/top_merge_interfaces_direct_error_test.dart`
- `deconstruct` (function, panics_and_aborts, primitive): 32 call sites in 1 files -- `tests/language/nnbd/top_merge/top_merge_interfaces_mixin_error_test.dart`
*(+962 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 747419 call pairs -- scoped 55.5%, unique 0.1%, ambiguous 23.7%, external 20.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| dart | 562189 | 53.8% | 0.0% | 28.8% | 17.3% |
| cpp | 172190 | 63.6% | 0.6% | 8.0% | 27.8% |
| javascript | 5514 | 20.4% | 0.0% | 2.7% | 76.9% |
| python | 5115 | 25.8% | 0.0% | 12.3% | 61.9% |
| java | 2068 | 18.9% | 1.1% | 15.0% | 65.1% |
| shell | 206 | 27.2% | 0.0% | 0.0% | 72.8% |
| html | 91 | 17.6% | 0.0% | 0.0% | 82.4% |
| c | 43 | 2.3% | 53.5% | 0.0% | 44.2% |
| assembly | 3 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 23443 source files by call graph, 441 headers by include count, 3013 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pkg/expect/lib/async_helper.dart` | 489 (+283 possible) | 883 | 1001 |
| `pkg/expect/lib/expect.dart` | 472 (+2819 possible) | 1249 | 190 |
| `sdk/lib/core/errors.dart` | 275 (+239 possible) | 802 | 369 |
| `pkg/analyzer/lib/src/analysis_rule/analysis_rule.dart` | 240 (+1 possible) | 329 | 84 |
| `runtime/vm/object.cc` | 194 (+49 possible) | 1380 | 2518 |

| Header | Files that include it |
|---|---|
| `runtime/platform/globals.h` | 269 |
| `runtime/platform/assert.h` | 254 |
| `runtime/vm/globals.h` | 220 |
| `runtime/vm/object.h` | 214 |
| `runtime/platform/utils.h` | 150 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| com.google.gson | 93 | 328 | 0 |
| com.google.dart | 77 | 77 | 0 |
| openssl | 12 | 202 | 87 |
| icu | 9 | 30 | 7 |
| idlparser | 5 | 5 | 0 |
| com.google.common | 3 | 3 | 0 |
| INCLUDE | 2 | 2 | 0 |
| de.roderick | 2 | 6 | 0 |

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
