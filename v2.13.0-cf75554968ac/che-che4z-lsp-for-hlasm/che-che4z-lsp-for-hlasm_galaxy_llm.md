# ARCHITECTURAL_BRIEF: che-che4z-lsp-for-hlasm
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/eclipse-che4z/che-che4z-lsp-for-hlasm.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 916 analyzed artifact(s), 116070 LOC.
- **Load-bearing artifact:** `parser_library/include/range.h` -- 108 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `parser_library/src/workspace_manager.cpp` -- pulls in 42 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `parser_library/src/parsing/parser_impl.cpp` at magnitude 2395.96 (structural weight, not risk).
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
| Total Artifacts | 1090 |
| Analyzed Artifacts (Scanned) | 916 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 174 |
| Total LOC | 116070 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 84.0% |
| Dominant Lang | CPP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5145 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1023 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 8.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.9655 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 22 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CPP | 626 | 104544 | 68.3% |
| TYPESCRIPT | 82 | 8802 | 9.0% |
| PLAINTEXT | 64 | 0 | 7.0% |
| MARKDOWN | 42 | 0 | 4.6% |
| HLASM | 34 | 352 | 3.7% |
| XML | 19 | 57 | 2.1% |
| SHELL | 14 | 98 | 1.5% |
| JSON | 13 | 997 | 1.4% |
| M4 | 11 | 118 | 1.2% |
| YAML | 5 | 764 | 0.5% |
| LUA | 4 | 135 | 0.4% |
| JAVASCRIPT | 2 | 203 | 0.2% |

## 4.1 SOURCE ENCODINGS
All 916 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 21%, Declarative / Non-Code 19%, Large Core Modules (3) 13%, Large Core Modules (2) 12%, State Mutators Files 12%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 791 | 86.4% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 106 | 11.6% |
| Static: Minified & Vendor Opaque Mass | 19 | 2.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 174*

**Composition by Extension & Reason:**
- `.snap`: 54x Unsupported Format (.snap)
- `.listing`: 44x Unsupported Format (.listing)
- `no_extension`: 29x Unsupported Format (.undeterminable), 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 8x Excluded (ignored directory: .vscode), 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Massive Static Asset Blob: 9592 LOC)
- `.png`: 6x Excluded (Explicitly Denied Extension: '.png')
- `.js`: 5x Excluded (ignored directory: build)
- `.output`: 5x Excluded (Unsupported Extension: '.output')
- `.gif`: 3x Excluded (Explicitly Denied Extension: '.gif')
- `.mjs`: 1x Excluded (ignored directory: build)
- `.svg`: 1x Excluded (Massive Static Asset Blob: 27274 LOC)
- `.dict`: 1x Excluded (Unsupported Extension: '.dict')
- `.thh`: 1x Excluded (Embedded Array/Matrix Payload: 12808 commas in 2951 LOC)
- `.tokens`: 1x Unsupported Format (.tokens)
- `.in`: 1x Excluded (Embedded Array/Matrix Payload: 2012 commas in 526 LOC)
- `.hlasm`: 1x Zero-Density Threshold (LOC: 58, Signals: 0)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 15.2 | 5.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 24.6 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 17.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 10.2 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 10.1 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 7.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 18.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 99.8 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 48.8 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 70.2 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 2307 | 256 | 7 | `parser_library/test/checking/asm_instr_check_test.cpp` |
| cleanup | 159 | 50 | 0 | `language_server/test/dap/dap_feature_test.cpp` |
| guards | 15804 | 612 | 44 | `parser_library/src/parsing/parser_impl.cpp` |
| danger | 381 | 86 | 0 | `clients/vscode-hlasmplugin/src/hlasmDownloadCommands.ts` |
| concurrency | 1307 | 92 | 1 | `clients/vscode-hlasmplugin/src/hlasmDownloadCommands.ts` |
| connectivity | 1023 | 312 | 3 | `clients/vscode-hlasmplugin/src/test/mocks.ts` |
| io | 215 | 28 | 0 | `utils/src/emscripten_path.cpp` |
| crypto | 1 | 1 | 0 | `clients/vscode-hlasmplugin/src/tools.ts` |
| ipc | 6 | 3 | 0 | `scripts/prereq.wasm.sh` |
| time | 13 | 7 | 0 | `parser_library/src/workspace_manager.cpp` |
| serialization | 847 | 85 | 0 | `language_server/test/dap/dap_feature_test.cpp` |
| regex | 364 | 49 | 0 | `clients/vscode-hlasmplugin/src/hlasmListingServices.ts` |
| events | 109 | 31 | 0 | `language_server/src/lsp/lsp_server.cpp` |
| tests | 7899 | 182 | 20 | `utils/test/resource_location_test.cpp` |
| docs | 593 | 30 | 0 | `language_server/test/regress_test.cpp` |
| debt | 258 | 90 | 0 | `clients/vscode-hlasmplugin/src/test/suite/hlasmExternalFiles.test.ts` |
| mutation | 15547 | 580 | 46 | `parser_library/test/checking/asm_instr_check_test.cpp` |
| dead_code | 4347 | 354 | 13 | `parser_library/src/diagnostic_op.cpp` |
| credential | 10 | 9 | 0 | `utils/src/encoding.cpp` |
| threat | 34 | 5 | 0 | `clients/vscode-hlasmplugin/src/conversions.ts` |
| ml_ai | 14 | 7 | 0 | `clients/vscode-hlasmplugin/src/customEditorCommands.ts` |
| ui | 21 | 1 | 0 | `clients/vscode-hlasmplugin/scripts/syntaxes/tmgrammarGenerator.ts` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **4.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `utils/src/emscripten_path.cpp` (Hits: 48)
- `utils/src/native_path.cpp` (Hits: 39)
- `utils/include/utils/path.h` (Hits: 27)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **range.h** (`parser_library/include/range.h`) — 108 inbound connections
2. **analyzer.cpp** (`parser_library/src/analyzer.cpp`) — 91 inbound connections
3. **id_index.h** (`parser_library/src/context/id_index.h`) — 90 inbound connections
4. **common_testing.h** (`parser_library/test/common_testing.h`) — 89 inbound connections
5. **resource_location.h** (`utils/include/utils/resource_location.h`) — 72 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **workspace_manager.cpp** (`parser_library/src/workspace_manager.cpp`) — 42 outbound dependencies
2. **debugger.cpp** (`parser_library/src/debugging/debugger.cpp`) — 41 outbound dependencies
3. **parser_impl.cpp** (`parser_library/src/parsing/parser_impl.cpp`) — 35 outbound dependencies
4. **db2_preprocessor.cpp** (`parser_library/src/processing/preprocessors/db2_preprocessor.cpp`) — 34 outbound dependencies
5. **asm_processor.cpp** (`parser_library/src/processing/instruction_sets/asm_processor.cpp`) — 33 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `processListing` **(Many-Argument Workhorses)** (@ `clients/vscode-hlasmplugin/src/hlasmListingServices.ts`) -> Impact: **192.7** | LOC: 293
- `check_nominal` **(Many-Argument Workhorses)** (@ `parser_library/src/checking/data_definition/data_instruction.cpp`) -> Impact: **167.9** | LOC: 130
- `assembler_instruction::check_assembler_process_operand` **(Many-Argument Workhorses)** (@ `parser_library/src/checking/asm_instr_class.cpp`) -> Impact: **164.0** | LOC: 301
- `opencode_provider::process_ordinary` **(Many-Argument Workhorses)** (@ `parser_library/src/processing/opencode_provider.cpp`) -> Impact: **106.6** | LOC: 123
- `using_collection::using_context::evaluate` **(Many-Argument Workhorses)** (@ `parser_library/src/context/using.cpp`) -> Impact: **103.8** | LOC: 119
- `ca_function::evaluate` **(Compute Cores)** (@ `parser_library/src/expressions/conditional_assembly/terms/ca_function.cpp`) -> Impact: **99.0** | LOC: 114
- `xattr::check` **(Many-Argument Workhorses)** (@ `parser_library/src/checking/asm_instr_check.cpp`) -> Impact: **92.2** | LOC: 123
- `check_operands` **(Many-Argument Workhorses)** (@ `parser_library/src/checking/machine_check.cpp`) -> Impact: **89.7** | LOC: 79
- `lsp_context::document_symbol` **(Compute Cores)** (@ `parser_library/src/lsp/lsp_context.cpp`) -> Impact: **87.5** | LOC: 195
- `parser2::lex_macro_operand` **(Many-Argument Workhorses)** (@ `parser_library/src/parsing/parser_impl.cpp`) -> Impact: **86.0** | LOC: 79

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `clients/vscode-hlasmplugin/src` | 47 | 5557.98 | 46.64% | 5.75% |
| `clients/vscode-hlasmplugin/src/test/suite` | 28 | 3191.6 | 38.35% | 0.0% |
| `parser_library/src/workspaces` | 25 | 2828.04 | 22.43% | 33.68% |
| `parser_library/src/parsing` | 3 | 2408.46 | 11.56% | 33.46% |
| `parser_library/src/checking` | 18 | 2271.96 | 10.04% | 18.96% |
| `parser_library/src/context/ordinary_assembly` | 33 | 2086.5 | 20.18% | 38.46% |
| `parser_library/src/context` | 34 | 1998.06 | 17.17% | 27.07% |
| `parser_library/src/processing/instruction_sets` | 16 | 1965.22 | 14.92% | 25.7% |
| `parser_library/src/lsp` | 19 | 1876.36 | 17.71% | 19.04% |
| `parser_library/src` | 29 | 1833.62 | 9.35% | 38.38% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `language_server/src/feature.cpp` -> **100.0%** Exposure
- `language_server/src/native_server_streams.cpp` -> **100.0%** Exposure
- `parser_library/src/context/macro_param_data.cpp` -> **100.0%** Exposure
- `parser_library/src/context/ordinary_assembly/dependency_solver_redirect.cpp` -> **100.0%** Exposure
- `parser_library/src/error_messages.h` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `parser_library/src/config/b4g_config.cpp` -> **100.0%** Exposure
- `parser_library/src/config/pgm_conf.cpp` -> **100.0%** Exposure
- `parser_library/src/config/proc_grps.cpp` -> **100.0%** Exposure
- `parser_library/src/lexing/tools.cpp` -> **100.0%** Exposure
- `parser_library/src/workspaces/file.cpp` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `parser_library/src/diagnostic_op.cpp` -> **345** Orphaned Functions | **0** Duplicates
- `parser_library/src/parsing/parser_impl.cpp` -> **116** Orphaned Functions | **0** Duplicates
- `parser_library/test/checking/asm_instr_diag_test.cpp` -> **105** Orphaned Functions | **0** Duplicates
- `parser_library/test/context/using_test.cpp` -> **93** Orphaned Functions | **0** Duplicates
- `parser_library/test/checking/data_definition/data_definition_check_test.cpp` -> **80** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `5` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3588` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `parser_library/src/parsing/parser_impl.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.236)
- **Top Global Matches:** file_cluster_4: 6.236, file_cluster_6: 10.748, file_cluster_15: 11.534
- **Magnitude:** 2395.96 | **LOC:** 4622 | **CtrlFlow:** 26.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **35**; blast radius 0.717; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (90.3%), Debt Markers (formerly Tech Debt) (89.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parser2::lex_macro_operand` **(Many-Argument Workhorses)** (Impact: 86.0)
  * `parser2::try_model_ops` **(Compute Cores)** (Impact: 68.4)
  * `parser2::with_model` **(Compute Cores)** (Impact: 55.8)
  * `parser2::parse_self_def_term_in_mach` **(Many-Argument Workhorses)** (Impact: 55.4)
  * `parser2::op_rem_body_deferred` **(Compute Cores)** (Impact: 53.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 190 instances
* *State Mutation (weighted view):* 609
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 933`, Structural Keywords (return/def/void/export) `structural_boundaries: 1024`, Calls & Signatures With Arguments `args: 200`, Function Declarations `func_start: 192`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 229`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 116`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 129`, Immutability (const/readonly/final) `immutability_locks: 319`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.717
  * `Betweenness (structural):` 0.006642 | `Closeness (structural):` 0.053244
  * `Imports (Out-Degree: 52):` algorithm, charconv, data_def_type_base.h, concepts, hlasm_context.h, literal_pool.h, well_known.h, cstdint...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `parser_library/src/checking/asm_instr_check.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.197)
- **Top Global Matches:** file_cluster_6: 7.197, file_cluster_4: 9.383, file_cluster_15: 16.699
- **Magnitude:** 977.22 | **LOC:** 1397 | **CtrlFlow:** 28.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **7**; blast radius 0.684; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `xattr::check` **(Many-Argument Workhorses)** (Impact: 92.2)
  * `cattr::check` **(Many-Argument Workhorses)** (Impact: 71.3)
  * `acontrol::check` **(Many-Argument Workhorses)** (Impact: 70.7)
  * `stack_instr::check` **(Many-Argument Workhorses)** (Impact: 52.3)
  * `ictl::check` **(Many-Argument Workhorses)** (Impact: 47.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 265`, Structural Keywords (return/def/void/export) `structural_boundaries: 244`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 61`
* *Risk/State:* State Mutation `state_mutation: 22`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 60`
* *Architecture:* Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Immutability (const/readonly/final) `immutability_locks: 216`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.684
  * `Betweenness (structural):` 0.001091 | `Closeness (structural):` 0.039958
  * `Imports (Out-Degree: 11):` array, asm_instr_check.h, checker_helper.h, diagnostic_collector.h, tools.h, regex, string_operations.h
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `parser_library/src/processing/preprocessors/db2_preprocessor.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.518)
- **Top Global Matches:** file_cluster_4: 5.518, file_cluster_15: 10.583, file_cluster_6: 10.893
- **Magnitude:** 953.8 | **LOC:** 1216 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **34**; blast radius 0.46; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.3%), Guard Balance (formerly Safety Score) (67.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_args` **(Many-Argument Workhorses)** (Impact: 64.5)
  * `generate_replacement` **(Many-Argument Workhorses)** (Impact: 61.1)
  * `process_sql_type_operands` **(Many-Argument Workhorses)** (Impact: 32.0)
  * `lob_info` **(Compute Cores)** (Impact: 31.2)
  * `find_start_of_line_comment` **(Many-Argument Workhorses)** (Impact: 27.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 85 instances
* *Async & Concurrency (weighted view):* 9
* *State Mutation (weighted view):* 412
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 180`, Structural Keywords (return/def/void/export) `structural_boundaries: 167`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 242`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Immutability (const/readonly/final) `immutability_locks: 85`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.46
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 24):` algorithm, array, cassert, cctype, concepts, diagnostic_consumer.h, document.h, initializer_list...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `parser_library/src/processing/instruction_sets/asm_processor.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.767)
- **Top Global Matches:** file_cluster_6: 6.767, file_cluster_4: 8.325, file_cluster_15: 15.598
- **Magnitude:** 919.48 | **LOC:** 1614 | **CtrlFlow:** 30.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **33**; blast radius 0.484; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (35.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `asm_processor::process_ORG` **(Compute Cores)** (Impact: 60.2)
  * `asm_processor::handle_cattr_ops` **(Many-Argument Workhorses)** (Impact: 59.3)
  * `asm_processor::process_EQU` **(Compute Cores)** (Impact: 52.7)
  * `asm_processor::process_data_instruction` **(Compute Cores)** (Impact: 51.4)
  * `asm_processor::process_MNOTE` **(Compute Cores)** (Impact: 39.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 133
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 306`, Structural Keywords (return/def/void/export) `structural_boundaries: 310`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 45`, TODO / Stub Markers `planned_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Immutability (const/readonly/final) `immutability_locks: 147`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.484
  * `Betweenness (structural):` 0.000387 | `Closeness (structural):` 0.002456
  * `Imports (Out-Degree: 61):` analyzing_context.h, asm_processor.h, charconv, asm_instr_check.h, diagnostic_collector.h, common_types.h, hlasm_context.h, literal_pool.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `clients/vscode-hlasmplugin/src/hlasmListingServices.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.676)
- **Top Global Matches:** file_cluster_4: 7.676, file_cluster_6: 8.014, file_cluster_15: 14.677
- **Magnitude:** 914.3 | **LOC:** 907 | **CtrlFlow:** 29.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 0.887; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.7%), Guard Balance (formerly Safety Score) (69.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processListing` **(Many-Argument Workhorses)** (Impact: 192.7)
  * `createSectionMap` **(Many-Argument Workhorses)** (Impact: 55.0)
  * `isolateSymbol` **(Compute Cores)** (Impact: 54.4)
  * `createListingServices` **(Defensive Guards)** (Impact: 35.6)
  * `listingAsSymbol` **(Compute Cores)** (Impact: 21.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 119 instances
* *State Mutation (weighted view):* 370
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 197`, Structural Keywords (return/def/void/export) `structural_boundaries: 140`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 132`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.887
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.004458
  * `Imports (Out-Degree: 1):` constants, vscode
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `parser_library/src/workspaces/workspace_configuration.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.984)
- **Top Global Matches:** file_cluster_4: 5.984, file_cluster_15: 9.701, file_cluster_16: 10.888
- **Magnitude:** 907.12 | **LOC:** 1333 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **33**; blast radius 0.719; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.9%), Concurrency Surface (formerly Concurrency) (88.6%), Debt Markers (formerly Tech Debt) (87.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `workspace_configuration::find_and_add_libs` **(Many-Argument Workhorses)** (Impact: 46.8)
  * `workspace_configuration::load_proc_config` **(Many-Argument Workhorses)** (Impact: 45.9)
  * `workspace_configuration::load_pgm_config` **(Many-Argument Workhorses)** (Impact: 30.9)
  * `workspace_configuration::load_alternative_config_if_needed` **(Defensive Guards)** (Impact: 30.1)
  * `workspace_configuration::refresh_libraries` **(Compute Cores)** (Impact: 26.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 87 instances
* *Async & Concurrency (weighted view):* 57
* *State Mutation (weighted view):* 273
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 195`, Structural Keywords (return/def/void/export) `structural_boundaries: 216`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 99`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* File & Network I/O `io: 2`, Async & Concurrency `concurrency: 17`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 47`, Immutability (const/readonly/final) `immutability_locks: 166`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.719
  * `Betweenness (structural):` 0.001635 | `Closeness (structural):` 0.036654
  * `Imports (Out-Degree: 36):` algorithm, array, atomic, charconv, compare, compiler_options.h, deque, diagnostic_op.h...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `clients/vscode-hlasmplugin/src/hlasmDownloadCommands.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.026)
- **Top Global Matches:** file_cluster_12: 8.026, file_cluster_4: 9.686, file_cluster_5: 9.758
- **Magnitude:** 878.1 | **LOC:** 778 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **16**; blast radius 0.58; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (99.7%), Guard Balance (formerly Safety Score) (59.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unterse` **(Stateful Encapsulated Methods)** (Impact: 48.4)
  * `downloadDependencies` **(Many-Argument Workhorses)** (Impact: 39.4)
  * `downloadDependenciesWithClient` **(Many-Argument Workhorses)** (Impact: 26.5)
  * `adjustJobHeader` **(Compute Cores)** (Impact: 23.4)
  * `extractDsn` **(Compute Cores)** (Impact: 22.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 36 instances
* *Amplified Cascading Flux:* 38 instances
* *Async & Concurrency (weighted view):* 312
* *State Mutation (weighted view):* 133
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 279`, Calls & Signatures With Arguments `args: 118`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 57`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 25`, Async & Concurrency `concurrency: 132`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.58
  * `Betweenness (structural):` 1.7e-05 | `Closeness (structural):` 0.003412
  * `Imports (Out-Degree: 10):` FBStreamingConvertor, constants, eventsHandler, extension, helpers, mfCreds, serverFactory.common, telemetry...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `parser_library/src/workspaces/workspace.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.6)
- **Top Global Matches:** file_cluster_15: 6.6, file_cluster_16: 8.476, file_cluster_4: 8.671
- **Magnitude:** 768.12 | **LOC:** 1154 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **31**; blast radius 0.825; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.3%), Debt Markers (formerly Tech Debt) (98.2%), Concurrency Surface (formerly Concurrency) (93.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `filter_and_emplace_mac_cpy_definitions` **(Many-Argument Workhorses)** (Impact: 28.1)
  * `generate_merged_fade_messages` **(Many-Argument Workhorses)** (Impact: 27.5)
  * `parse_library` **(Many-Argument Workhorses)** (Impact: 26.9)
    * *Intent:* // Inherited via parse_lib_provider
  * `workspace::did_close_file` **(Defensive Guards)** (Impact: 26.4)
  * `workspace::did_change_watched_files` **(Many-Argument Workhorses)** (Impact: 23.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 62 instances
* *Async & Concurrency (weighted view):* 55
* *State Mutation (weighted view):* 212
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 174`, Structural Keywords (return/def/void/export) `structural_boundaries: 235`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 88`, TODO / Stub Markers `planned_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 37`
* *Architecture:* Async & Concurrency `concurrency: 15`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Immutability (const/readonly/final) `immutability_locks: 126`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.825
  * `Betweenness (structural):` 0.016013 | `Closeness (structural):` 0.049066
  * `Imports (Out-Degree: 46):` algorithm, analyzer.h, cassert, completion_item.h, completion_trigger_kind.h, hlasm_context.h, document_symbol_item.h, fade_messages.h...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `parser_library/src/diagnostic_op.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.317)
- **Top Global Matches:** file_cluster_15: 7.317, file_cluster_16: 9.169, file_cluster_11: 9.191
- **Magnitude:** 757.04 | **LOC:** 2709 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **40** in-repo importer(s); it depends on **5**; blast radius 1.885; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Dead Code Surface (formerly Dead Code) (7.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `diagnostic_op::error_optional_number_of_operands` **(Compute Cores)** (Impact: 11.7)
  * `diagnostic_op::mnote_diagnostic` **(Compute Cores)** (Impact: 10.4)
  * `diagnostic_op::ext_diagnostic` **(Compute Cores)** (Impact: 9.4)
  * `diagnostic_op::error_U005_invalid_range` **(Many-Argument Workhorses)** (Impact: 8.8)
  * `diagnostic_op::error_D008` **(Many-Argument Workhorses)** (Impact: 8.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 357`, Calls & Signatures With Arguments `args: 137`, Function Declarations `func_start: 347`
* *Risk/State:* Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 345`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 353`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.885
  * `Betweenness (structural):` 0.000666 | `Closeness (structural):` 0.093686
  * `Imports (Out-Degree: 6):` diagnostic_op.h, type_traits, concat.h, resource_location.h, unicode_text.h
  * `Imported By (In-Degree: 40):` (Excluded from Brief to save tokens)

### `parser_library/src/context/hlasm_context.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.684)
- **Top Global Matches:** file_cluster_15: 6.684, file_cluster_11: 8.207, file_cluster_16: 8.888
- **Magnitude:** 726.32 | **LOC:** 1239 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **42** in-repo importer(s); it depends on **25**; blast radius 2.233; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (97.7%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (74.6%), Complexity Load (formerly Cognitive Load) (58.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_var_sym_value` **(Many-Argument Workhorses)** (Impact: 40.4)
  * `hlasm_context::find_opcode_mnemo` **(Compute Cores)** (Impact: 35.9)
  * `hlasm_context::add_scoped_system_variables` **(Many-Argument Workhorses)** (Impact: 34.1)
  * `hlasm_context::init_instruction_map` **(Compute Cores)** (Impact: 19.4)
  * `hlasm_context::get_attribute_value_ord` **(Compute Cores)** (Impact: 18.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 188
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 151`, Structural Keywords (return/def/void/export) `structural_boundaries: 353`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 117`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 94`, Unreferenced Definitions `unreferenced_by_name: 63`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Immutability (const/readonly/final) `immutability_locks: 156`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.233
  * `Betweenness (structural):` 0.016346 | `Closeness (structural):` 0.103111
  * `Imports (Out-Degree: 49):` id_storage.h, well_known.h, ctime, diagnostic_tools.h, ebcdic_encoding.h, evaluation_context.h, mach_expression.h, external_functions.h...
  * `Imported By (In-Degree: 42):` (Excluded from Brief to save tokens)

### `parser_library/src/expressions/conditional_assembly/terms/ca_function.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.061)
- **Top Global Matches:** file_cluster_15: 7.061, file_cluster_4: 8.819, file_cluster_16: 8.824
- **Magnitude:** 653.72 | **LOC:** 758 | **CtrlFlow:** 31.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 0.61; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.0%), Complexity Load (formerly Cognitive Load) (84.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ca_function::evaluate` **(Compute Cores)** (Impact: 99.0)
  * `ca_function::get_undefined_attributed_symbols` **(Compute Cores)** (Impact: 20.4)
  * `ca_function::resolve_expression_tree` **(Compute Cores)** (Impact: 18.6)
  * `ca_function::B2C` **(Compute Cores)** (Impact: 15.6)
  * `ca_function::B2X` **(Compute Cores)** (Impact: 15.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 74 instances
* *State Mutation (weighted view):* 222
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 164`, Structural Keywords (return/def/void/export) `structural_boundaries: 134`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 45`
* *Risk/State:* State Mutation `state_mutation: 74`, Unreferenced Definitions `unreferenced_by_name: 44`
* *Architecture:* Imports & Includes `import: 11`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 67`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.61
  * `Betweenness (structural):` 0.001658 | `Closeness (structural):` 0.04043
  * `Imports (Out-Degree: 22):` bitset, ca_function.h, ca_string.h, cassert, charconv, hlasm_context.h, ebcdic_encoding.h, ca_expr_visitor.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `clients/vscode-hlasmplugin/src/hlasmExternalFiles.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.969)
- **Top Global Matches:** file_cluster_12: 8.969, file_cluster_5: 9.009, file_cluster_0: 9.927
- **Magnitude:** 639.3 | **LOC:** 776 | **CtrlFlow:** 26.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **8**; blast radius 1.552; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (95.9%), Complexity Load (formerly Cognitive Load) (92.3%), Debt Markers (formerly Tech Debt) (80.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `clearCache` **(Defensive Guards)** (Impact: 45.9)
  * `extractUriDetails` **(Many-Argument Workhorses)** (Impact: 22.6)
  * `setClient` **(Defensive Guards)** (Impact: 19.2)
  * `clearCacheByPredicate` **(Defensive Guards)** (Impact: 19.2)
  * `getCachedResult` **(Stateful Encapsulated Methods)** (Impact: 18.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 28 instances
* *Async & Concurrency (weighted view):* 168
* *State Mutation (weighted view):* 90
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 131`, Structural Keywords (return/def/void/export) `structural_boundaries: 256`, Calls & Signatures With Arguments `args: 111`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 34`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 88`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.552
  * `Betweenness (structural):` 7e-05 | `Closeness (structural):` 0.009247
  * `Imports (Out-Degree: 6):` eventsHandler, helpers, serverFactory.common, tools, tools.common, uriUtils, vscode, vscode-languageclient
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `parser_library/src/lsp/lsp_context.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.74)
- **Top Global Matches:** file_cluster_6: 7.74, file_cluster_4: 7.766, file_cluster_15: 14.628
- **Magnitude:** 627.38 | **LOC:** 837 | **CtrlFlow:** 30.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **18**; blast radius 1.355; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (86.3%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (78.6%), Complexity Load (formerly Cognitive Load) (69.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lsp_context::document_symbol` **(Compute Cores)** (Impact: 87.5)
  * `lsp_context::find_hover` **(Many-Argument Workhorses)** (Impact: 85.3)
  * `lsp_context::find_definition_location` **(Many-Argument Workhorses)** (Impact: 68.1)
  * `compute_reachable_symbol_set` **(Many-Argument Workhorses)** (Impact: 42.6)
  * `lsp_context::completion` **(Many-Argument Workhorses)** (Impact: 28.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 43 instances
* *State Mutation (weighted view):* 137
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 187`, Structural Keywords (return/def/void/export) `structural_boundaries: 214`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 31`
* *Risk/State:* State Mutation `state_mutation: 51`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Immutability (const/readonly/final) `immutability_locks: 129`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.355
  * `Betweenness (structural):` 0.004946 | `Closeness (structural):` 0.062308
  * `Imports (Out-Degree: 34):` cassert, completion_trigger_kind.h, hlasm_context.h, macro.h, section.h, using.h, document_symbol_item.h, instruction.h...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `parser_library/src/checking/data_definition/data_instruction.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.747)
- **Top Global Matches:** file_cluster_6: 6.747, file_cluster_4: 8.682, file_cluster_15: 16.097
- **Magnitude:** 615.6 | **LOC:** 678 | **CtrlFlow:** 29.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 0.46; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.4%), Complexity Load (formerly Cognitive Load) (57.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_nominal` **(Many-Argument Workhorses)** (Impact: 167.9)
  * `check_data_instruction_operands` **(Many-Argument Workhorses)** (Impact: 56.2)
  * `check_S_SY_operand` **(Many-Argument Workhorses)** (Impact: 50.8)
  * `check_q_nominal` **(Many-Argument Workhorses)** (Impact: 30.0)
  * `check_base` **(Many-Argument Workhorses)** (Impact: 26.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 50 instances
* *State Mutation (weighted view):* 151
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 157`, Structural Keywords (return/def/void/export) `structural_boundaries: 116`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 51`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Immutability (const/readonly/final) `immutability_locks: 99`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.46
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 30):` data_check.h, asm_instr_check.h, checker_helper.h, diagnostic_collector.h, using_label_checker.h, compiler_options.h, section.h, symbol.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `parser_library/src/processing/preprocessors/cics_preprocessor.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.534)
- **Top Global Matches:** file_cluster_4: 5.534, file_cluster_15: 10.581, file_cluster_6: 10.688
- **Magnitude:** 600.78 | **LOC:** 1403 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **30**; blast radius 0.897; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_and_substitute` **(Many-Argument Workhorses)** (Impact: 78.1)
  * `process_asm_statement` **(Compute Cores)** (Impact: 31.4)
  * `generate_replacement` **(Compute Cores)** (Impact: 30.3)
    * *Intent:* // Inherited via preprocessor
  * `try_dfh_lookup` **(Many-Argument Workhorses)** (Impact: 26.8)
  * `try_asm_xopts` **(Compute Cores)** (Impact: 21.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 74 instances
* *State Mutation (weighted view):* 256
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 118`, Structural Keywords (return/def/void/export) `structural_boundaries: 112`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 108`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Immutability (const/readonly/final) `immutability_locks: 56`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.897
  * `Betweenness (structural):` 0.001512 | `Closeness (structural):` 0.053004
  * `Imports (Out-Degree: 23):` algorithm, array, cassert, charconv, diagnostic.h, diagnostic_consumer.h, document.h, logical_line.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `parser_library/src/workspace_manager.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.774)
- **Top Global Matches:** file_cluster_15: 6.774, file_cluster_11: 8.512, file_cluster_10: 8.524
- **Magnitude:** 596.34 | **LOC:** 1229 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **42**; blast radius 1.816; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (96.3%), Mutation Surface (formerly State Flux) (94.5%), Guard Balance (formerly Safety Score) (51.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `idle_handler` **(Compute Cores)** (Impact: 31.1)
  * `list_directory_files_external` **(Defensive Guards)** (Impact: 18.3)
  * `perform_action` **(I/O & Config Routines)** (Impact: 14.8)
  * `did_change_watched_files` **(Defensive Guards)** (Impact: 13.6)
  * `did_change_file` **(Many-Argument Workhorses)** (Impact: 12.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 49 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 188
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 277`, Calls & Signatures With Arguments `args: 108`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 90`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 39`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 77`, Immutability (const/readonly/final) `immutability_locks: 107`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.816
  * `Betweenness (structural):` 0.017882 | `Closeness (structural):` 0.046471
  * `Imports (Out-Degree: 31):` algorithm, atomic, charconv, chrono, completion_item.h, debugger_configuration.h, deque, document_symbol_item.h...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `parser_library/src/processing/opencode_provider.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.396)
- **Top Global Matches:** file_cluster_4: 6.396, file_cluster_6: 10.808, file_cluster_15: 11.616
- **Magnitude:** 579.96 | **LOC:** 954 | **CtrlFlow:** 24.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **16**; blast radius 0.501; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.2%), Debt Markers (formerly Tech Debt) (81.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `opencode_provider::process_ordinary` **(Many-Argument Workhorses)** (Impact: 106.6)
  * `opencode_provider::get_next` **(Compute Cores)** (Impact: 39.7)
  * `opencode_provider::process_lookahead` **(Many-Argument Workhorses)** (Impact: 30.4)
  * `opencode_provider::extract_next_logical_line` **(I/O & Config Routines)** (Impact: 22.4)
  * `opencode_provider::suspend_copy_processing` **(Compute Cores)** (Impact: 17.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 45 instances
* *Async & Concurrency (weighted view):* 14
* *State Mutation (weighted view):* 150
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 167`, Structural Keywords (return/def/void/export) `structural_boundaries: 188`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 35`
* *Risk/State:* State Mutation `state_mutation: 60`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* Async & Concurrency `concurrency: 4`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Immutability (const/readonly/final) `immutability_locks: 81`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.501
  * `Betweenness (structural):` 0.004875 | `Closeness (structural):` 0.052636
  * `Imports (Out-Degree: 45):` algorithm, analyzer.h, hlasm_context.h, well_known.h, format, library_info_transitional.h, lsp_context.h, opencode_provider.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `clients/vscode-hlasmplugin/src/test/suite/hlasmListingServices.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 3.904)
- **Top Global Matches:** file_cluster_10: 3.904, file_cluster_2: 5.568, file_cluster_13: 6.568
- **Magnitude:** 556.95 | **LOC:** 259 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 0.476; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.6%), Complexity Load (formerly Cognitive Load) (34.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 31
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Async & Concurrency `concurrency: 11`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.476
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.001092
  * `Imports (Out-Degree: 1):` hlasmListingServices, assert, vscode
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `parser_library/src/debugging/debugger.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.017)
- **Top Global Matches:** file_cluster_4: 7.017, file_cluster_15: 9.992, file_cluster_11: 11.196
- **Magnitude:** 538.5 | **LOC:** 809 | **CtrlFlow:** 23.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **41**; blast radius 0.983; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.1%), Debt Markers (formerly Tech Debt) (94.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `analyze` **(Many-Argument Workhorses)** (Impact: 58.0)
  * `evaluate` **(Compute Cores)** (Impact: 55.2)
  * `evaluate_exact_match` **(Many-Argument Workhorses)** (Impact: 38.1)
  * `to_string` **(Compute Cores)** (Impact: 24.8)
  * `scopes` **(Compute Cores)** (Impact: 24.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 42 instances
* *Async & Concurrency (weighted view):* 8
* *State Mutation (weighted view):* 152
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 129`, Structural Keywords (return/def/void/export) `structural_boundaries: 156`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 68`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Immutability (const/readonly/final) `immutability_locks: 78`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.983
  * `Betweenness (structural):` 0.001096 | `Closeness (structural):` 0.003275
  * `Imports (Out-Degree: 58):` algorithm, analyzer.h, atomic, hlasm_context.h, ordinary_assembly_dependency_solver.h, system_variable.h, well_known.h, debug_lib_provider.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `parser_library/src/processing/statement_analyzers/lsp_analyzer.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.449)
- **Top Global Matches:** file_cluster_4: 6.449, file_cluster_15: 10.522, file_cluster_6: 11.303
- **Magnitude:** 507.7 | **LOC:** 676 | **CtrlFlow:** 28.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **27**; blast radius 0.483; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (93.5%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (77.2%), Guard Balance (formerly Safety Score) (58.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lsp_analyzer::analyze` **(Many-Argument Workhorses)** (Impact: 63.5)
  * `lsp_analyzer::collect_branch_info` **(Compute Cores)** (Impact: 46.2)
  * `lsp_analyzer::collect_occurrence` **(Compute Cores)** (Impact: 37.3)
  * `get_branch_operand` **(Compute Cores)** (Impact: 23.2)
  * `lsp_analyzer::collect_occurrence` **(Compute Cores)** (Impact: 21.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 118
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 139`, Structural Keywords (return/def/void/export) `structural_boundaries: 137`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 42`, Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Immutability (const/readonly/final) `immutability_locks: 93`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.483
  * `Betweenness (structural):` 0.002966 | `Closeness (structural):` 0.052486
  * `Imports (Out-Degree: 42):` algorithm, array, hlasm_context.h, ordinary_assembly_dependency_solver.h, postponed_statement.h, symbol_dependency_tables.h, source_context.h, special_instructions.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `parser_library/src/context/ordinary_assembly/symbol_dependency_tables.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.9)
- **Top Global Matches:** file_cluster_15: 6.9, file_cluster_4: 8.46, file_cluster_11: 8.99
- **Magnitude:** 501.5 | **LOC:** 882 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **16**; blast radius 0.583; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (97.9%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (77.0%), Complexity Load (formerly Cognitive Load) (64.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `symbol_dependency_tables::check_loctr_cycle` **(Compute Cores)** (Impact: 33.9)
  * `resolve_unknown_loctr_dependency` **(Many-Argument Workhorses)** (Impact: 33.8)
  * `symbol_dependency_tables::update_dependencies` **(Compute Cores)** (Impact: 33.6)
  * `symbol_dependency_tables::has_cycle` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `symbol_dependency_tables::extract_dependencies` **(Many-Argument Workhorses)** (Impact: 28.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 144
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 104`, Structural Keywords (return/def/void/export) `structural_boundaries: 193`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 70`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Immutability (const/readonly/final) `immutability_locks: 120`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.583
  * `Betweenness (structural):` 0.009149 | `Closeness (structural):` 0.063967
  * `Imports (Out-Degree: 24):` algorithm, array, cassert, cstddef, deque, diagnostic_tools.h, functional, location_counter.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `parser_library/src/checking/asm_instr_class.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.665)
- **Top Global Matches:** file_cluster_6: 6.665, file_cluster_8: 11.782, file_cluster_4: 13.685
- **Magnitude:** 489.74 | **LOC:** 861 | **CtrlFlow:** 25.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.513; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.3%), Debt Markers (formerly Tech Debt) (35.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assembler_instruction::check_assembler_process_operand` **(Many-Argument Workhorses)** (Impact: 164.0)
  * `assembler_instruction::check_using_parameters` **(Many-Argument Workhorses)** (Impact: 64.5)
  * `assembler_instruction::check_fail_parameters` **(Many-Argument Workhorses)** (Impact: 56.0)
  * `assembler_instruction::check_codepage_parameter` **(Compute Cores)** (Impact: 26.6)
    * *Intent:* // process instruction functions
  * `assembler_instruction::operands_size_corresponding` **(Many-Argument Workhorses)** (Impact: 25.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 135`, Structural Keywords (return/def/void/export) `structural_boundaries: 112`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`
* *Risk/State:* State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Immutability (const/readonly/final) `immutability_locks: 79`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.513
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.030896
  * `Imports (Out-Degree: 4):` array, asm_instr_class.h, charconv, checker_helper.h, diagnostic_collector.h, optional, string_view
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `utils/src/resource_location.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.282)
- **Top Global Matches:** file_cluster_4: 6.282, file_cluster_6: 9.307, file_cluster_15: 12.151
- **Magnitude:** 489.54 | **LOC:** 648 | **CtrlFlow:** 29.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **49** in-repo importer(s); it depends on **12**; blast radius 15.285; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.3%), Debt Markers (formerly Tech Debt) (91.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `normalize_path` **(Many-Argument Workhorses)** (Impact: 56.4)
  * `remove_dot_segments` **(Compute Cores)** (Impact: 36.4)
    * *Intent:* // Algorithm from RFC 3986
  * `resource_location::relative_reference_resolution` **(Compute Cores)** (Impact: 34.3)
  * `resource_location::lexically_relative` **(Compute Cores)** (Impact: 25.5)
  * `windows_normalization_data` **(Defensive Guards)** (Impact: 20.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 172
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 66`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 46`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 15.285
  * `Betweenness (structural):` 0.003116 | `Closeness (structural):` 0.141905
  * `Imports (Out-Degree: 7):` algorithm, array, assert.h, cstddef, iterator, regex, utility, encoding.h...
  * `Imported By (In-Degree: 49):` (Excluded from Brief to save tokens)

### `parser_library/test/checking/asm_instr_check_test.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.297)
- **Top Global Matches:** file_cluster_15: 8.297, file_cluster_17: 8.911, file_cluster_13: 8.962
- **Magnitude:** 472.04 | **LOC:** 1087 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.46; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (40.5%), Connectivity (formerly Api Exposure) (1.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `instruction_test` **(Type Conversions)** (Impact: 30.4)
  * `ccw` **(State Mutators)** (Impact: 2.9)
  * `process` **(State Mutators)** (Impact: 2.5)
  * `using_instr` **(State Mutators)** (Impact: 2.5)
  * `mnote` **(State Mutators)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 363
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 119`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 357`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Test Assertions `test: 150`, Immutability (const/readonly/final) `immutability_locks: 152`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.46
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` diagnostic_collector.h, instr_operand.h, instruction_checker.h, gtest.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `utils/test/task_test.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.427)
- **Top Global Matches:** file_cluster_4: 9.427, file_cluster_6: 11.389, file_cluster_9: 13.276
- **Magnitude:** 452.44 | **LOC:** 414 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.46; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (50.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `basics_with_suspends` **(Many-Argument Workhorses)** (Impact: 31.0)
  * `await_partially_started_coroutine` **(Compute Cores)** (Impact: 21.0)
  * `yield` **(Many-Argument Workhorses)** (Impact: 19.3)
  * `basics` **(Many-Argument Workhorses)** (Impact: 16.8)
  * `values_with_suspends` **(Callbacks & Closures)** (Impact: 15.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 37 instances
* *Amplified Cascading Flux:* 22 instances
* *Async & Concurrency (weighted view):* 238
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 25`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Async & Concurrency `concurrency: 53`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 54`, Immutability (const/readonly/final) `immutability_locks: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.46
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` gmock.h, gtest.h, task.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `utils/include/utils/factory.h` (CPP) | Magnitude: 4.3 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 5), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 2), Preprocessor Directives & Macros (macros: 2)
- `utils/include/utils/text_convertor.h` (CPP) | Magnitude: 15.88 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Immutability (const/readonly/final) (immutability_locks: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Calls & Signatures With Arguments (args: 12)
- `utils/include/utils/transform_inserter.h` (CPP) | Magnitude: 14.36 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Pointers & Addressing (pointers: 7), Variable Declarations (core_var_decl: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `parser_library/src/analyzer.cpp` (CPP) | Magnitude: 77.2 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 99), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Pointers & Addressing (pointers: 27), Function Declarations (func_start: 20)
- `language_server/test/dap/dap_sessions_test.cpp` (CPP) | Magnitude: 15.84 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Test Assertions (test: 10), Serialization & Parsing (JSON etc.) (serialization_parsing: 8)
- `parser_library/src/diagnostic_op.h` (CPP) | Magnitude: 17.04 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 411), Immutability (const/readonly/final) (immutability_locks: 370), Calls & Signatures With Arguments (args: 136), Pointers & Addressing (pointers: 14)
- `language_server/src/blocking_queue.h` (CPP) | Magnitude: 42.98 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Immutability (const/readonly/final) (immutability_locks: 12), Locks & Synchronization (sync_locks: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `clients/vscode-hlasmplugin/src/hlasmExternalFiles.ts` (TYPESCRIPT) | Magnitude: 639.3 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 572), Structural Keywords (return/def/void/export) (structural_boundaries: 256), Branches & Conditionals (branch: 131), Calls & Signatures With Arguments (args: 111)
- `clients/vscode-hlasmplugin/src/test/suite/asyncMutex.test.ts` (TYPESCRIPT) | Magnitude: 74.24 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Async & Concurrency (concurrency: 16), Variable Declarations (core_var_decl: 14)
- `clients/vscode-hlasmplugin/src/hlasmExternalFilesEndevor.ts` (TYPESCRIPT) | Magnitude: 362.74 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 392), Structural Keywords (return/def/void/export) (structural_boundaries: 162), Branches & Conditionals (branch: 88), Calls & Signatures With Arguments (args: 79)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `parser_library/test/expressions/ca_expr_list_test.cpp` (CPP) | Magnitude: 55.54 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 125), Calls & Signatures With Arguments (args: 35), Test Assertions (test: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 23)
- `utils/test/path_test.cpp` (CPP) | Magnitude: 1.88 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Test Assertions (test: 2), Imports & Includes (import: 2), Function Declarations (func_start: 1)
- `parser_library/test/expressions/ca_var_sym_test.cpp` (CPP) | Magnitude: 14.54 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Test Assertions (test: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `language_server/test/virtual_file_provider_test.cpp` (CPP) | Magnitude: 13.04 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Test Assertions (test: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Serialization & Parsing (JSON etc.) (serialization_parsing: 10)
- `language_server/test/pseudo_convertors_test.cpp` (CPP) | Magnitude: 9.54 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Test Assertions (test: 13), Immutability (const/readonly/final) (immutability_locks: 9), Variable Declarations (core_var_decl: 6)
- `parser_library/include/external_functions.h` (CPP) | Magnitude: 17.92 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Defensive Checks (assert/try/guards) (safety: 13), Imports & Includes (import: 9)
- `parser_library/test/context/ord_sym_test.cpp` (CPP) | Magnitude: 85.02 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 215), Test Assertions (test: 111), Pointers & Addressing (pointers: 34), Function Declarations (func_start: 27)
- `parser_library/src/checking/instr_operand.cpp` (CPP) | Magnitude: 16.68 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Calls & Signatures With Arguments (args: 13), Function Declarations (func_start: 9), Imports & Includes (import: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `parser_library/src/lsp/completion_item.cpp` (CPP) | Magnitude: 3.98 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Calls & Signatures With Arguments (args: 6), Immutability (const/readonly/final) (immutability_locks: 2), Branches & Conditionals (branch: 1)
- `example_workspace/forward_dependency.hlasm` (HLASM) | Magnitude: 14.68 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Immutability (const/readonly/final) (immutability_locks: 2)
- `parser_library/src/lsp/macro_info.h` (CPP) | Magnitude: 18.08 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9)
- `parser_library/test/lsp/lsp_context_macro_map_test.cpp` (CPP) | Magnitude: 9.36 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Test Assertions (test: 14), Pointers & Addressing (pointers: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 7)
- `parser_library/test/workspace_manager_response_mock.h` (CPP) | Magnitude: 16.26 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 2), Preprocessor Directives & Macros (macros: 2), Space Indentation (indent_spaces: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `utils/test/time_test.cpp` (CPP) | Magnitude: 6.38 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Test Assertions (test: 6), Immutability (const/readonly/final) (immutability_locks: 4), Function Declarations (func_start: 3)
- `parser_library/src/processing/statement_processors/macrodef_processing_info.h` (CPP) | Magnitude: 3.6 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 11), Imports & Includes (import: 8)
- `parser_library/src/processing/statement_processors/lookahead_processing_info.h` (CPP) | Magnitude: 11.56 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Calls & Signatures With Arguments (args: 5), Function Declarations (func_start: 4)
- `utils/test/filter_vector_test.cpp` (CPP) | Magnitude: 53.48 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 108), Test Assertions (test: 52), State Mutation (state_mutation: 26), Function Declarations (func_start: 9)
- `parser_library/test/expressions/logical_expression_test.cpp` (CPP) | Magnitude: 114.96 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 358), Test Assertions (test: 134), Calls & Signatures With Arguments (args: 73), Function Declarations (func_start: 34)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `parser_library/fuzzer/fuzzer.cpp` (CPP) | Magnitude: 116.66 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 139), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Branches & Conditionals (branch: 31), Variable Declarations (core_var_decl: 27)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `clients/vscode-hlasmplugin/src/connectionPool.ts` (TYPESCRIPT) | Magnitude: 60.4 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Calls & Signatures With Arguments (args: 10), Async & Concurrency (concurrency: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `parser_library/src/lsp/lsp_context.cpp` (CPP) | Magnitude: 627.38 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 568), Structural Keywords (return/def/void/export) (structural_boundaries: 214), Branches & Conditionals (branch: 187), Pointers & Addressing (pointers: 168)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `clients/vscode-hlasmplugin/src/test/suite/hlasmExternalFiles.test.ts` (TYPESCRIPT) | Magnitude: 270.38 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 272), Structural Keywords (return/def/void/export) (structural_boundaries: 142), Async & Concurrency (concurrency: 84), Calls & Signatures With Arguments (args: 68)
- `clients/vscode-hlasmplugin/src/continuationHandler.ts` (TYPESCRIPT) | Magnitude: 217.62 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 156), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Variable Declarations (core_var_decl: 40), Branches & Conditionals (branch: 39)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `parser_library/src/lexing/tools.cpp` (CPP) | Magnitude: 50.72 | Delta: **0.138** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), State Mutation (state_mutation: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Branches & Conditionals (branch: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `parser_library/src/checking/asm_instr_check.cpp` -> **slavek-kucera** (100.0% isolated ownership) | Magnitude: 977.22
- `clients/vscode-hlasmplugin/src/hlasmListingServices.ts` -> **slavek-kucera** (100.0% isolated ownership) | Magnitude: 914.3
- `clients/vscode-hlasmplugin/src/hlasmDownloadCommands.ts` -> **slavek-kucera** (100.0% isolated ownership) | Magnitude: 878.1
- `parser_library/src/context/hlasm_context.cpp` -> **slavek-kucera** (100.0% isolated ownership) | Magnitude: 726.32
- `clients/vscode-hlasmplugin/src/hlasmExternalFiles.ts` -> **slavek-kucera** (100.0% isolated ownership) | Magnitude: 639.3

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `parser_library/src/workspace_manager.cpp` -> **Severity: 1.689** (Bridge: 0.0179 * Flux: 94.4724%)
- `parser_library/src/workspaces/workspace.cpp` -> **Severity: 1.574** (Bridge: 0.016 * Flux: 98.2644%)
- `parser_library/src/processing/processing_manager.cpp` -> **Severity: 1.476** (Bridge: 0.0151 * Flux: 97.5736%)
- `parser_library/src/context/hlasm_context.cpp` -> **Severity: 1.22** (Bridge: 0.0163 * Flux: 74.6312%)
- `parser_library/src/context/ordinary_assembly/symbol_dependency_tables.cpp` -> **Severity: 0.705** (Bridge: 0.0091 * Flux: 77.0167%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `utils/src/resource_location.cpp` -> **Severity: 9.165** (Embedded: 0.1419 * Error Risk: 64.5828%)
- `parser_library/src/context/id_index.h` -> **Severity: 7.103** (Embedded: 0.1589 * Error Risk: 44.7101%)
- `utils/include/utils/resource_location.h` -> **Severity: 7.073** (Embedded: 0.1575 * Error Risk: 44.9176%)
- `utils/src/encoding.cpp` -> **Severity: 6.797** (Embedded: 0.1061 * Error Risk: 64.0403%)
- `utils/src/path_conversions.cpp` -> **Severity: 6.761** (Embedded: 0.106 * Error Risk: 63.77%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `parser_library/include/range.h` -> **Severity: 3949.9** (Blast Radius: 39.499 * Doc Risk: 100.0%)
- `utils/include/utils/insist.h` -> **Severity: 2683.6** (Blast Radius: 26.836 * Doc Risk: 100.0%)
- `utils/src/insist.cpp` -> **Severity: 2343.5** (Blast Radius: 23.435 * Doc Risk: 100.0%)
- `parser_library/src/context/id_index.h` -> **Severity: 1855.2** (Blast Radius: 18.552 * Doc Risk: 100.0%)
- `utils/include/utils/platform.h` -> **Severity: 1684.9** (Blast Radius: 16.849 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 40 literal sites + 48 sites through wrappers = 88
- **`memory_alloc`:** 14 literal sites + 14 sites through wrappers = 28
- **`panics_and_aborts`:** 145 literal sites + 3 sites through wrappers = 148

- `log_i` (function, debug_prints, primitive): 30 call sites in 1 files -- `benchmark/benchmark.cpp`
- `create_workspace_manager` (function, memory_alloc, via create_workspace_manager_impl): 11 call sites in 3 files -- `parser_library/include/workspace_manager.h`
- `log_e` (function, debug_prints, primitive): 11 call sites in 1 files -- `benchmark/benchmark.cpp`
- `log_if` (function, debug_prints, primitive): 5 call sites in 1 files -- `benchmark/benchmark.cpp`
- `splitFailed` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `clients/vscode-hlasmplugin/src/hlasmDownloadCommands.ts`
- `consume` (function, memory_alloc, primitive): 2 call sites in 1 files -- `language_server/src/emscripten_server_streams.cpp`
- `log_w` (function, debug_prints, primitive): 2 call sites in 1 files -- `benchmark/benchmark.cpp`
- `create_workspace_manager_impl` (function, memory_alloc, primitive): 1 call sites in 1 files -- `parser_library/src/workspace_manager.cpp`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 33025 call pairs -- scoped 49.6%, unique 0.1%, ambiguous 13.4%, external 36.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| cpp | 30567 | 51.3% | 0.1% | 14.0% | 34.6% |
| typescript | 2363 | 28.7% | 0.0% | 6.2% | 65.1% |
| shell | 33 | 0.0% | 0.0% | 0.0% | 100.0% |
| lua | 27 | 0.0% | 0.0% | 0.0% | 100.0% |
| javascript | 19 | 57.9% | 0.0% | 0.0% | 42.1% |
| hlasm | 16 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 420 source files by call graph, 284 headers by include count, 212 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `parser_library/src/analyzer.cpp` | 67 (+24 possible) | 620 | 9 |
| `parser_library/src/config/assembler_options.cpp` | 50 (+1 possible) | 103 | 452 |
| `parser_library/src/context/hlasm_context.cpp` | 44 (+17 possible) | 179 | 601 |
| `parser_library/src/diagnostic_op.cpp` | 40 | 190 | 128 |
| `parser_library/src/context/ordinary_assembly/symbol_value.cpp` | 30 (+3 possible) | 58 | 162 |

| Header | Files that include it |
|---|---|
| `parser_library/src/context/hlasm_context.h` | 67 |
| `utils/include/utils/resource_location.h` | 61 |
| `utils/include/utils/platform.h` | 35 |
| `parser_library/include/range.h` | 31 |
| `parser_library/src/lsp/lsp_context.h` | 31 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| vscode | 57 | 57 | 0 |
| vscode-languageclient | 17 | 17 | 0 |
| basic-ftp | 4 | 4 | 0 |
| mocha | 2 | 2 | 0 |
| @vscode/test-electron | 1 | 1 | 0 |
| instruction_details.thh | 1 | 1 | 0 |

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
