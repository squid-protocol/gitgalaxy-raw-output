# ARCHITECTURAL_BRIEF: lazygit
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/jesseduffield/lazygit.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1010 analyzed artifact(s), 100357 LOC.
- **Load-bearing artifact:** `pkg/config/app_config.go` -- 511 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pkg/gui/gui.go` -- pulls in 48 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pkg/i18n/english.go` at magnitude 1118.84 (structural weight, not risk).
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
| Total Artifacts | 2113 |
| Analyzed Artifacts (Scanned) | 1010 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1103 |
| Total LOC | 100357 |
| Volatility Index | 0.002 |
| % Scanned of codebase = | 47.8% |
| Dominant Lang | GO |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5475 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3639 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 5.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.9281 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 52 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| GO | 943 | 95308 | 93.4% |
| MARKDOWN | 31 | 0 | 3.1% |
| SHELL | 13 | 156 | 1.3% |
| YAML | 11 | 539 | 1.1% |
| JSON | 7 | 4165 | 0.7% |
| NIX | 3 | 124 | 0.3% |
| DOCKERFILE | 1 | 13 | 0.1% |
| MAKEFILE | 1 | 52 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 1010 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 47%, Large Core Modules (3) 12%, Parameter Forwarders Files 7%, Large Core Modules 7%, Data / Markup / Trivial 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 979 | 96.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 31 | 3.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1103*

**Composition by Extension & Reason:**
- `.go`: 790x Excluded (ignored directory: vendor), 1x Excluded (Machine-Generated Source Code Signature: 495 LOC)
- `.md`: 70x Excluded (ignored directory: vendor), 26x Excluded (ignored directory: docs), 9x Excluded (Machine-Generated Source Code Signature: 420 LOC)
- `no_extension`: 92x Excluded (ignored directory: vendor), 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Unsupported Format (.undeterminable)
- `.s`: 39x Excluded (ignored directory: vendor)
- `.yml`: 22x Excluded (ignored directory: vendor), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: .vscode)
- `.sh`: 11x Excluded (ignored directory: vendor)
- `.json`: 3x Excluded (ignored directory: .vscode), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Static Asset Blob without Intent: 1054 LOC)
- `.txt`: 4x Excluded (ignored directory: vendor)
- `.bash`: 3x Excluded (ignored directory: vendor)
- `.lock`: 1x Excluded (Unsupported Extension: '.lock'), 1x Excluded (ignored directory: vendor)
- `.toml`: 2x Excluded (ignored directory: vendor)
- `.yaml`: 2x Excluded (ignored directory: vendor)
- `.c`: 2x Excluded (ignored directory: vendor)
- `.tmpl`: 2x Excluded (ignored directory: vendor)
- `.mod`: 1x Unsupported Format (.mod)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 98.3 | 6.6 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 77.1 | 17.5 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 28.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 7.8 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 5.1 | 3.5 | 3.5 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 99.3 | 1.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 19.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 7.8 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 4.5 | 0.3 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 5.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 41.0 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 362 | 141 | 1 | `pkg/gui/presentation/graph/graph.go` |
| cleanup | 146 | 64 | 0 | `pkg/gui/controllers/helpers/refresh_helper.go` |
| guards | 2384 | 337 | 7 | `pkg/gui/controllers/files_controller.go` |
| danger | 494 | 104 | 1 | `pkg/app/entry_point.go` |
| concurrency | 291 | 59 | 0 | `pkg/tasks/tasks.go` |
| connectivity | 6204 | 910 | 12 | `pkg/i18n/english.go` |
| io | 163 | 51 | 0 | `pkg/commands/oscommands/os.go` |
| crypto | 0 | 0 | 0 | - |
| ipc | 22 | 12 | 0 | `pkg/gui/controllers/helpers/signal_handling.go` |
| time | 91 | 33 | 0 | `pkg/gui/presentation/commits_test.go` |
| serialization | 6 | 4 | 0 | `pkg/app/daemon/daemon.go` |
| regex | 79 | 31 | 0 | `pkg/gui/controllers/undo_controller.go` |
| events | 38 | 12 | 0 | `pkg/commands/oscommands/cmd_obj_runner.go` |
| tests | 896 | 86 | 0 | `pkg/commands/hosting_service/hosting_service_test.go` |
| docs | 664 | 253 | 2 | `pkg/integration/components/view_driver.go` |
| debt | 715 | 84 | 0 | `pkg/utils/rebase_todo_test.go` |
| mutation | 4484 | 784 | 12 | `pkg/gui/views.go` |
| dead_code | 2025 | 453 | 6 | `pkg/integration/components/shell.go` |
| credential | 67 | 1 | 0 | `pkg/i18n/translations/ja.json` |
| threat | 1 | 1 | 0 | `pkg/commands/models/commit.go` |
| ml_ai | 18 | 10 | 0 | `pkg/gui/controllers/workspace_reset_controller.go` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pkg/commands/oscommands/os.go` (Hits: 11)
- `pkg/config/app_config.go` (Hits: 10)
- `pkg/commands/oscommands/copy.go` (Hits: 9)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **app_config.go** (`pkg/config/app_config.go`) — 511 inbound connections
2. **alert_driver.go** (`pkg/integration/components/alert_driver.go`) — 473 inbound connections
3. **common.go** (`pkg/gui/types/common.go`) — 160 inbound connections
4. **author.go** (`pkg/commands/models/author.go`) — 118 inbound connections
5. **utils.go** (`pkg/utils/utils.go`) — 113 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **gui.go** (`pkg/gui/gui.go`) — 48 outbound dependencies
2. **README.md** (`README.md`) — 22 outbound dependencies
3. **app.go** (`pkg/app/app.go`) — 22 outbound dependencies
4. **entry_point.go** (`pkg/app/entry_point.go`) — 22 outbound dependencies
5. **refresh_helper.go** (`pkg/gui/controllers/helpers/refresh_helper.go`) — 17 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `getBoxDrawingChars` **(Compute Cores)** (@ `pkg/gui/presentation/graph/cell.go`) -> Impact: **180.7** | LOC: 37
- `displayCommit` **(Many-Argument Workhorses)** (@ `pkg/gui/presentation/commits.go`) -> Impact: **125.3** | LOC: 115
- `getBranchDisplayStrings` **(Many-Argument Workhorses)** (@ `pkg/gui/presentation/branches.go`) -> Impact: **113.1** | LOC: 140
  * *Intent:* // getBranchDisplayStrings returns the display string of branch
- `GetCommitListDisplayStrings` **(Many-Argument Workhorses)** (@ `pkg/gui/presentation/commits.go`) -> Impact: **100.1** | LOC: 171
- `NewCmdTask` **(Many-Argument Workhorses)** (@ `pkg/tasks/tasks.go`) -> Impact: **95.6** | LOC: 213
- `renderPipeSet` **(Many-Argument Workhorses)** (@ `pkg/gui/presentation/graph/graph.go`) -> Impact: **69.2** | LOC: 103
- `layout` **(Compute Cores)** (@ `pkg/gui/layout.go`) -> Impact: **68.9** | LOC: 191
  * *Intent:* // layout is called for every screen re-render e.g. when the screen is resized
- `renderLayout` **(Compute Cores)** (@ `pkg/gui/controllers/helpers/window_arrangement_helper_test.go`) -> Impact: **68.2** | LOC: 147
- `getNextPipes` **(Many-Argument Workhorses)** (@ `pkg/gui/presentation/graph/graph.go`) -> Impact: **66.2** | LOC: 165
- `getFileLine` **(Many-Argument Workhorses)** (@ `pkg/gui/presentation/files.go`) -> Impact: **59.0** | LOC: 71

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pkg/gui/controllers` | 64 | 3940.84 | 8.51% | 54.91% |
| `pkg/commands/git_commands` | 58 | 3856.16 | 15.73% | 64.53% |
| `pkg/gui/controllers/helpers` | 43 | 3309.46 | 13.93% | 64.39% |
| `pkg/gui` | 25 | 1977.02 | 21.6% | 60.77% |
| `pkg/gui/presentation` | 18 | 1466.6 | 25.32% | 31.79% |
| `pkg/gui/context` | 36 | 1426.26 | 10.49% | 78.8% |
| `pkg/integration/components` | 25 | 1362.42 | 5.11% | 72.94% |
| `pkg/utils` | 32 | 1267.48 | 10.29% | 59.32% |
| `pkg/config` | 13 | 1227.02 | 8.44% | 31.27% |
| `pkg/i18n` | 3 | 1192.84 | 5.18% | 28.22% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `pkg/commands/git_commands/bisect_info.go` -> **100.0%** Exposure
- `pkg/commands/oscommands/cmd_obj.go` -> **100.0%** Exposure
- `pkg/gui/context/filtered_list.go` -> **100.0%** Exposure
- `pkg/gui/context/view_trait.go` -> **100.0%** Exposure
- `pkg/gui/gui_common.go` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `pkg/config/app_config.go` -> **100.0%** Exposure
- `pkg/config/editor_presets.go` -> **100.0%** Exposure
- `pkg/gui/controllers/helpers/branches_helper.go` -> **100.0%** Exposure
- `pkg/gui/controllers/helpers/confirmation_helper.go` -> **100.0%** Exposure
- `pkg/gui/controllers/helpers/diff_helper.go` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pkg/integration/components/shell.go` -> **42** Orphaned Functions | **0** Duplicates
- `pkg/gui/gui.go` -> **37** Orphaned Functions | **0** Duplicates
- `pkg/gui/gui_common.go` -> **36** Orphaned Functions | **0** Duplicates
- `pkg/integration/components/views.go` -> **30** Orphaned Functions | **0** Duplicates
- `pkg/gui/context/base_context.go` -> **28** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3228` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pkg/i18n/english.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.39)
- **Top Global Matches:** file_cluster_2: 5.39, file_cluster_17: 7.209, file_cluster_15: 7.604
- **Magnitude:** 1118.84 | **LOC:** 2264 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 53.8%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); blast radius 5.903; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Connectivity (formerly Api Exposure) (18.0%), Debt Markers (formerly Tech Debt) (8.9%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `EnglishTranslationSet` **(I/O & Config Routines)** (Impact: 2.5)
    * *Intent:* // exporting this so we can use it in tests
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1072`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 5.903
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.132314
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `pkg/gui/gui.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.966)
- **Top Global Matches:** file_cluster_15: 6.966, file_cluster_11: 7.931, file_cluster_16: 8.61
- **Magnitude:** 512.04 | **LOC:** 1194 | **CtrlFlow:** 11.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **48**; blast radius 1.301; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.5%), Debt Markers (formerly Tech Debt) (98.3%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (73.7%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onNewRepo` **(Many-Argument Workhorses)** (Impact: 40.3)
  * `Run` **(Compute Cores)** (Impact: 21.7)
    * *Intent:* // Run: setup the gui with keybindings and start the mainloop
  * `initialContext` **(Compute Cores)** (Impact: 18.4)
  * `checkForChangedConfigsThatDontAutoReload` **(Many-Argument Workhorses)** (Impact: 12.9)
  * `RunAndHandleError` **(Defensive Guards)** (Impact: 12.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 36 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 6
* *Manual Memory Allocation (weighted view):* 11
* *State Mutation (weighted view):* 145
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 89`, Structural Keywords (return/def/void/export) `structural_boundaries: 145`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 73`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 37`
* *Architecture:* Public / Exported Surface `api: 71`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 9`, Locks & Synchronization `sync_locks: 10`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.301
  * `Betweenness (structural):` 0.006555 | `Closeness (structural):` 0.019049
  * `Imports (Out-Degree: 70):` context, errors, fmt, gocui, boxlayout, types, commands, git_commands...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `pkg/gui/controllers/files_controller.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.364)
- **Top Global Matches:** file_cluster_15: 7.364, file_cluster_10: 8.148, file_cluster_12: 8.166
- **Magnitude:** 502.48 | **LOC:** 1590 | **CtrlFlow:** 12.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 0.354; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (73.7%), Mutation Surface (formerly State Flux) (57.4%), Guard Balance (formerly Safety Score) (51.5%)
- **Documentation Coverage:** 93.6709% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pressWithLock` **(Defensive Guards)** (Impact: 31.4)
  * `GetOnRenderToMain` **(I/O & Config Routines)** (Impact: 25.9)
  * `toggleStagedAllWithLock` **(Defensive Guards)** (Impact: 16.8)
  * `remove` **(Compute Cores)** (Impact: 15.6)
  * `openCopyMenu` **(I/O & Config Routines)** (Impact: 15.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 90
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 150`, Structural Keywords (return/def/void/export) `structural_boundaries: 244`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 30`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 6`, Locks & Synchronization `sync_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.354
  * `Betweenness (structural):` 4.4e-05 | `Closeness (structural):` 0.009226
  * `Imports (Out-Degree: 26):` errors, fmt, set, gocui, git_commands, models, context, filetree...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pkg/gui/controllers/local_commits_controller.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.433)
- **Top Global Matches:** file_cluster_15: 6.433, file_cluster_10: 7.343, file_cluster_11: 7.76
- **Magnitude:** 486.8 | **LOC:** 1560 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 71.4%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **14**; blast radius 0.51; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (78.8%), Debt Markers (formerly Tech Debt) (60.1%), Guard Balance (formerly Safety Score) (50.4%)
- **Documentation Coverage:** 93.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `revert` **(Many-Argument Workhorses)** (Impact: 18.6)
  * `midRebaseMoveCommandEnabled` **(Compute Cores)** (Impact: 17.4)
    * *Intent:* // Ensures that if we are mid-rebase, we're only selecting commits that can be moved
  * `canDropCommits` **(Many-Argument Workhorses)** (Impact: 17.4)
  * `drop` **(Many-Argument Workhorses)** (Impact: 16.8)
  * `moveFixupCommitToOwnerStackedBranch` **(Compute Cores)** (Impact: 13.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 121`, Structural Keywords (return/def/void/export) `structural_boundaries: 229`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 71`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 19`, TODO / Stub Markers `planned_debt: 43`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.51
  * `Betweenness (structural):` 0.000207 | `Closeness (structural):` 0.010229
  * `Imports (Out-Degree: 34):` errors, gocui, git_commands, models, context, traits, helpers, keybindings...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pkg/gui/presentation/commits.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.953)
- **Top Global Matches:** file_cluster_8: 5.953, file_cluster_6: 14.491, file_cluster_3: 22.865
- **Magnitude:** 485.32 | **LOC:** 533 | **CtrlFlow:** 24.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **17**; blast radius 0.434; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.9%), Complexity Load (formerly Cognitive Load) (47.8%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `displayCommit` **(Many-Argument Workhorses)** (Impact: 125.3)
  * `GetCommitListDisplayStrings` **(Many-Argument Workhorses)** (Impact: 100.1)
  * `getHashColor` **(Many-Argument Workhorses)** (Impact: 41.0)
  * `getBisectStatus` **(Many-Argument Workhorses)** (Impact: 28.3)
  * `getBisectStatusText` **(Compute Cores)** (Impact: 16.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 110
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 89`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 40`, TODO / Stub Markers `planned_debt: 11`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 2`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.434
  * `Betweenness (structural):` 0.000157 | `Closeness (structural):` 0.019357
  * `Imports (Out-Degree: 14):` fmt, set, git_commands, models, common, authors, graph, icons...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pkg/config/app_config.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.769)
- **Top Global Matches:** file_cluster_4: 5.769, file_cluster_15: 8.87, file_cluster_11: 9.594
- **Magnitude:** 430.04 | **LOC:** 737 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **511** in-repo importer(s); it depends on **14**; blast radius 90.746; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (26.3%)
- **Documentation Coverage:** 58.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadUserConfig` **(Many-Argument Workhorses)** (Impact: 35.2)
  * `changeCustomCommandStreamAndOutputToOutputEnum` **(Compute Cores)** (Impact: 33.6)
  * `computeMigratedConfig` **(Many-Argument Workhorses)** (Impact: 31.8)
    * *Intent:* // A pure function helper for testing purposes
  * `NewAppConfig` **(Many-Argument Workhorses)** (Impact: 22.5)
    * *Intent:* // NewAppConfig makes a new app config
  * `migrateUserConfig` **(Many-Argument Workhorses)** (Impact: 15.8)
    * *Intent:* // Do any backward-compatibility migrations of things that have changed in the // config over time; ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 43 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 135
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 49`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 44`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 15`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 90.746
  * `Betweenness (structural):` 0.003289 | `Closeness (structural):` 0.545346
  * `Imports (Out-Degree: 5):` errors, fmt, xdg, orderedset, utils, yaml_utils, lo, yaml.v3...
  * `Imported By (In-Degree: 511):` (Excluded from Brief to save tokens)

### `pkg/config/user_config.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.282)
- **Top Global Matches:** file_cluster_13: 7.282, file_cluster_11: 7.65, file_cluster_2: 8.616
- **Magnitude:** 414.68 | **LOC:** 1081 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **2**; blast radius 17.415; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (73.7%), Guard Balance (formerly Safety Score) (50.0%), Debt Markers (formerly Tech Debt) (24.7%), Connectivity (formerly Api Exposure) (17.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetDefaultConfig` **(I/O & Config Routines)** (Impact: 3.0)
  * `GetDescription` **(Interface Declarations)** (Impact: 2.4)
  * `JSONSchemaExtend` **(State Mutators)** (Impact: 1.8)
  * `RefreshIntervalDuration` **(Type Conversions)** (Impact: 1.1)
  * `FetchIntervalDuration` **(Type Conversions)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 34`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 388`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 17.415
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.326148
  * `Imports (Out-Degree: 0):` jsonschema, time
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `pkg/commands/git_commands/commit_loader.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.316)
- **Top Global Matches:** file_cluster_4: 6.316, file_cluster_9: 9.295, file_cluster_15: 10.003
- **Magnitude:** 361.2 | **LOC:** 609 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **16**; blast radius 0.553; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Debt Markers (formerly Tech Debt) (89.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.6%)
- **Documentation Coverage:** 61.1111% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getConflictedCommitImpl` **(Many-Argument Workhorses)** (Impact: 43.0)
  * `getHydratedTodoCommits` **(Many-Argument Workhorses)** (Impact: 24.9)
  * `GetCommits` **(Compute Cores)** (Impact: 22.4)
    * *Intent:* // GetCommits obtains the commits of the current branch
  * `getRebasingCommits` **(Many-Argument Workhorses)** (Impact: 21.3)
    * *Intent:* // getRebasingCommits obtains the commits that we're in the process of rebasing // git-rebase-todo e...
  * `extractCommitFromLine` **(Many-Argument Workhorses)** (Impact: 19.1)
    * *Intent:* // extractCommitFromLine takes a line from a git log and extracts the hash, message, date, and tag i...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 35 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 108
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 75`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 38`, TODO / Stub Markers `planned_debt: 21`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.553
  * `Betweenness (structural):` 0.001199 | `Closeness (structural):` 0.135438
  * `Imports (Out-Degree: 15):` bytes, fmt, set, models, oscommands, common, utils, lo...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `pkg/tasks/tasks.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.076)
- **Top Global Matches:** file_cluster_6: 8.076, file_cluster_4: 9.747, file_cluster_12: 16.2
- **Magnitude:** 341.16 | **LOC:** 432 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **11**; blast radius 4.152; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.1%), Concurrency Surface (formerly Concurrency) (85.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `NewCmdTask` **(Many-Argument Workhorses)** (Impact: 95.6)
  * `NewTask` **(Many-Argument Workhorses)** (Impact: 13.5)
  * `ReadToEnd` **(Callbacks & Closures)** (Impact: 6.1)
  * `Close` **(Callbacks & Closures)** (Impact: 6.0)
    * *Intent:* // Close closes the task manager, killing whatever task may currently be running
  * `NewViewBufferManager` **(Many-Argument Workhorses)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Race Conditions:* 17 instances
* *Amplified Cascading Flux:* 28 instances
* *Async & Concurrency (weighted view):* 102
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 30`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 17`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`, Locks & Synchronization `sync_locks: 12`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.152
  * `Betweenness (structural):` 0.001021 | `Closeness (structural):` 0.166556
  * `Imports (Out-Degree: 4):` bufio, fmt, gocui, oscommands, utils, go-deadlock, logrus, io...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `pkg/gui/patch_exploring/state.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.264)
- **Top Global Matches:** file_cluster_15: 6.264, file_cluster_11: 6.872, file_cluster_16: 7.946
- **Magnitude:** 333.8 | **LOC:** 439 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 0.497; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (98.9%), Mutation Surface (formerly State Flux) (85.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.2%)
- **Documentation Coverage:** 85.1351% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `NewState` **(Many-Argument Workhorses)** (Impact: 52.9)
  * `SelectPreviousHunk` **(I/O & Config Routines)** (Impact: 8.9)
  * `selectionRangeForCurrentBlockOfChanges` **(I/O & Config Routines)** (Impact: 8.2)
  * `SelectedViewRange` **(Compute Cores)** (Impact: 7.8)
  * `CycleSelection` **(State Mutators)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 123
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 45`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.497
  * `Betweenness (structural):` 4.7e-05 | `Closeness (structural):` 0.019245
  * `Imports (Out-Degree: 6):` set, gocui, patch, utils, lo, strings
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pkg/gui/presentation/branches.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.677)
- **Top Global Matches:** file_cluster_6: 7.677, file_cluster_4: 8.071, file_cluster_9: 13.939
- **Magnitude:** 315.82 | **LOC:** 288 | **CtrlFlow:** 25.2% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **14**; blast radius 1.265; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.8%), Complexity Load (formerly Cognitive Load) (67.3%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getBranchDisplayStrings` **(Many-Argument Workhorses)** (Impact: 113.1)
    * *Intent:* // getBranchDisplayStrings returns the display string of branch
  * `BranchStatus` **(Many-Argument Workhorses)** (Impact: 38.3)
  * `divergenceStr` **(Many-Argument Workhorses)** (Impact: 14.4)
  * `prColor` **(Compute Cores)** (Impact: 10.6)
  * `match` **(Compute Cores)** (Impact: 9.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 112
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 38`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.265
  * `Betweenness (structural):` 0.00076 | `Closeness (structural):` 0.042745
  * `Imports (Out-Degree: 17):` fmt, git_commands, models, config, icons, style, types, i18n...
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `pkg/commands/git_commands/working_tree.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.858)
- **Top Global Matches:** file_cluster_15: 5.858, file_cluster_12: 7.259, file_cluster_11: 7.658
- **Magnitude:** 307.7 | **LOC:** 610 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 62.5%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **11**; blast radius 0.718; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (95.2%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (78.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (78.2%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DiscardAllDirChanges` **(Compute Cores)** (Impact: 28.5)
  * `WorktreeFileDiffCmdObj` **(Many-Argument Workhorses)** (Impact: 24.2)
    * *Intent:* // WorktreeFileDiffCmdObj returns a command object for diffing a file or directory // in the working...
  * `DiscardAllFileChanges` **(Defensive Guards)** (Impact: 24.1)
    * *Intent:* // DiscardAllFileChanges directly
  * `removeEmptyDirs` **(Defensive Guards)** (Impact: 20.7)
    * *Intent:* // Removes empty directories left behind after deleting files, but only for directories that // are ...
  * `ShowFileDiffCmdObj` **(Many-Argument Workhorses)** (Impact: 16.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 14`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 37`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 22`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.718
  * `Betweenness (structural):` 0.007441 | `Closeness (structural):` 0.139822
  * `Imports (Out-Degree: 9):` fmt, errors, set, models, oscommands, lo, os, path...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `pkg/gui/controllers/helpers/refresh_helper.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.069)
- **Top Global Matches:** file_cluster_4: 8.069, file_cluster_12: 9.619, file_cluster_15: 11.463
- **Magnitude:** 304.42 | **LOC:** 953 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **17**; blast radius 1.251; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (67.9%), Mutation Surface (formerly State Flux) (58.8%), Guard Balance (formerly Safety Score) (53.2%)
- **Documentation Coverage:** 88.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Refresh` **(Compute Cores)** (Impact: 58.2)
  * `refreshStateFiles` **(I/O & Config Routines)** (Impact: 24.5)
  * `refreshBranches` **(Many-Argument Workhorses)** (Impact: 14.8)
    * *Intent:* // self.refreshStatus is called at the end of this because that's when we can // be sure there is a ...
  * `refreshReflogCommits` **(I/O & Config Routines)** (Impact: 13.0)
    * *Intent:* // the reflogs panel is the only panel where we cache data, in that we only // load entries that hav...
  * `promptForBaseGithubRepo` **(Defensive Guards)** (Impact: 10.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 105`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 15`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 4`, Locks & Synchronization `sync_locks: 20`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.251
  * `Betweenness (structural):` 0.004164 | `Closeness (structural):` 0.032997
  * `Imports (Out-Degree: 47):` fmt, set, gocui, git_commands, models, config, context, filetree...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `pkg/gui/presentation/files.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.84)
- **Top Global Matches:** file_cluster_4: 5.84, file_cluster_15: 10.025, file_cluster_9: 10.784
- **Magnitude:** 303.22 | **LOC:** 349 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 0.434; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.6%), Guard Balance (formerly Safety Score) (66.7%)
- **Documentation Coverage:** 93.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getFileLine` **(Many-Argument Workhorses)** (Impact: 59.0)
  * `getCommitFileLine` **(Many-Argument Workhorses)** (Impact: 40.0)
  * `renderAux` **(Many-Argument Workhorses)** (Impact: 19.2)
  * `fileNameAtDepth` **(Many-Argument Workhorses)** (Impact: 17.3)
  * `getColorForChangeStatus` **(Compute Cores)** (Impact: 12.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 103
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 37`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.434
  * `Betweenness (structural):` 6.8e-05 | `Closeness (structural):` 0.01929
  * `Imports (Out-Degree: 17):` color, models, patch, config, filetree, icons, style, theme...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pkg/gui/controllers/branches_controller.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.925)
- **Top Global Matches:** file_cluster_15: 5.925, file_cluster_10: 7.351, file_cluster_11: 7.463
- **Magnitude:** 298.98 | **LOC:** 987 | **CtrlFlow:** 9.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 0.354; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (66.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (61.0%), Guard Balance (formerly Safety Score) (52.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `viewUpstreamOptions` **(Compute Cores)** (Impact: 25.5)
  * `delete` **(Compute Cores)** (Impact: 16.0)
  * `createPullRequestMenu` **(Many-Argument Workhorses)** (Impact: 13.5)
  * `withPrFgColor` **(Compute Cores)** (Impact: 12.8)
  * `withPrBgColor` **(Compute Cores)** (Impact: 12.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 75`, Structural Keywords (return/def/void/export) `structural_boundaries: 134`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 26`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.354
  * `Betweenness (structural):` 3.7e-05 | `Closeness (structural):` 0.009226
  * `Imports (Out-Degree: 35):` errors, fmt, color, gocui, git_commands, models, context, helpers...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pkg/gui/presentation/graph/cell.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.833)
- **Top Global Matches:** file_cluster_4: 7.833, file_cluster_6: 10.541, file_cluster_12: 13.175
- **Magnitude:** 287.7 | **LOC:** 184 | **CtrlFlow:** 61.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 0.402; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.8%), Debt Markers (formerly Tech Debt) (93.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getBoxDrawingChars` **(Compute Cores)** (Impact: 180.7)
  * `render` **(I/O & Config Routines)** (Impact: 14.4)
  * `cachedSprint` **(Compute Cores)** (Impact: 11.5)
  * `setRight` **(Compute Cores)** (Impact: 5.5)
    * *Intent:* //nolint:unparam
  * `setLeft` **(Compute Cores)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 26`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 1`
* *Defense:* Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.402
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.017277
  * `Imports (Out-Degree: 1):` color, style, io, sync
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pkg/gui/presentation/graph/graph.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.541)
- **Top Global Matches:** file_cluster_8: 8.541, file_cluster_6: 9.911, file_cluster_4: 17.811
- **Magnitude:** 277.82 | **LOC:** 388 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 0.425; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (70.2%), Complexity Load (formerly Cognitive Load) (63.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `renderPipeSet` **(Many-Argument Workhorses)** (Impact: 69.2)
  * `getNextPipes` **(Many-Argument Workhorses)** (Impact: 66.2)
  * `RenderAux` **(Many-Argument Workhorses)** (Impact: 11.8)
  * `equalHashes` **(Compute Cores)** (Impact: 5.6)
  * `RenderCommitGraph` **(Parameter Forwarders)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 27 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 32`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.425
  * `Betweenness (structural):` 8.5e-05 | `Closeness (structural):` 0.021683
  * `Imports (Out-Degree: 7):` cmp, set, models, style, utils, lo, runtime, slices...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pkg/gui/controllers/helpers/window_arrangement_helper.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.168)
- **Top Global Matches:** file_cluster_4: 6.168, file_cluster_9: 9.827, file_cluster_15: 10.474
- **Magnitude:** 257.66 | **LOC:** 499 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 0.444; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.3%), Complexity Load (formerly Cognitive Load) (39.5%)
- **Documentation Coverage:** 94.1176% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `infoSectionChildren` **(Compute Cores)** (Impact: 32.0)
  * `getMidSectionWeights` **(Compute Cores)** (Impact: 18.4)
  * `sidePanelChildren` **(Compute Cores)** (Impact: 18.0)
  * `splitMainPanelSideBySide` **(Compute Cores)** (Impact: 12.2)
  * `GetWindowDimensions` **(Compute Cores)** (Impact: 10.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 87
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 29`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.444
  * `Betweenness (structural):` 0.000111 | `Closeness (structural):` 0.013162
  * `Imports (Out-Degree: 6):` fmt, boxlayout, config, types, utils, slices, maps, math...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pkg/commands/git_commands/rebase.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.635)
- **Top Global Matches:** file_cluster_15: 5.635, file_cluster_10: 7.331, file_cluster_11: 7.37
- **Magnitude:** 253.7 | **LOC:** 591 | **CtrlFlow:** 9.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **10**; blast radius 0.59; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (67.5%), Guard Balance (formerly Safety Score) (50.2%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DiscardOldFileChanges` **(Defensive Guards)** (Impact: 23.9)
    * *Intent:* // DiscardOldFileChanges discards changes to a file from an old commit
  * `GenericAmend` **(Defensive Guards)** (Impact: 16.9)
  * `GenericMergeOrRebaseAction` **(Compute Cores)** (Impact: 13.2)
    * *Intent:* // GenericMerge takes a commandType of "merge" or "rebase" and a command of "abort", "skip" or "cont...
  * `BeginInteractiveRebaseForCommitRange` **(Many-Argument Workhorses)** (Impact: 10.4)
  * `RewordCommit` **(Defensive Guards)** (Impact: 9.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 12`, TODO / Stub Markers `planned_debt: 15`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 34`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.59
  * `Betweenness (structural):` 0.002697 | `Closeness (structural):` 0.139149
  * `Imports (Out-Degree: 15):` fmt, errors, daemon, models, oscommands, utils, lo, todo...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `pkg/gui/controllers/helpers/fixup_helper.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.691)
- **Top Global Matches:** file_cluster_6: 5.691, file_cluster_4: 11.642, file_cluster_8: 13.515
- **Magnitude:** 246.2 | **LOC:** 413 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 0.441; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.1%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `blameAddedLines` **(Many-Argument Workhorses)** (Impact: 40.4)
  * `parseDiff` **(Compute Cores)** (Impact: 27.9)
    * *Intent:* // Parse the diff output into hunks, and return two lists of hunks: the first // are ones that conta...
  * `HandleFindBaseCommitForFixupPress` **(I/O & Config Routines)** (Impact: 20.2)
  * `IsFixupCommit` **(Compute Cores)** (Impact: 9.6)
    * *Intent:* // Check whether the given subject line is the subject of a fixup commit, and // returns (trimmedSub...
  * `removeFixupCommits` **(Compute Cores)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 24 instances
* *Async & Concurrency (weighted view):* 28
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 24`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.441
  * `Betweenness (structural):` 0.000178 | `Closeness (structural):` 0.011073
  * `Imports (Out-Degree: 8):` errors, fmt, set, models, types, utils, lo, errgroup...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pkg/integration/components/view_driver.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.239)
- **Top Global Matches:** file_cluster_15: 6.239, file_cluster_10: 6.787, file_cluster_11: 6.868
- **Magnitude:** 245.6 | **LOC:** 654 | **CtrlFlow:** 11.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **4**; blast radius 21.802; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (86.3%), Debt Markers (formerly Tech Debt) (81.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.7%)
- **Documentation Coverage:** 39.0244% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assertLines` **(Many-Argument Workhorses)** (Impact: 27.5)
  * `NavigateToLine` **(Compute Cores)** (Impact: 17.5)
    * *Intent:* // this will look for a list item in the current panel and if it finds it, it will // enter the keyp...
  * `ContainsLines` **(Compute Cores)** (Impact: 13.6)
    * *Intent:* // asserts that somewhere in the view there are consecutive lines matching the given matchers.
  * `Focus` **(I/O & Config Routines)** (Impact: 10.6)
    * *Intent:* // focus the view (assumes the view is a side-view)
  * `SelectedLines` **(Compute Cores)** (Impact: 8.6)
    * *Intent:* // asserts on the lines that are selected in the view. Don't use the `IsSelected` matcher with this ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 14`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 25`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.802
  * `Betweenness (structural):` 0.014138 | `Closeness (structural):` 0.24501
  * `Imports (Out-Degree: 9):` fmt, gocui, lo, strings
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `pkg/integration/components/shell.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.364)
- **Top Global Matches:** file_cluster_15: 5.364, file_cluster_11: 6.93, file_cluster_12: 7.759
- **Magnitude:** 243.86 | **LOC:** 526 | **CtrlFlow:** 5.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **8**; blast radius 2.169; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (73.7%), Guard Balance (formerly Safety Score) (51.5%)
- **Documentation Coverage:** 78.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CopyFile` **(Defensive Guards)** (Impact: 12.0)
  * `CreateRepoHistory` **(I/O & Config Routines)** (Impact: 7.1)
    * *Intent:* // This creates a repo history of commits // It uses a branching strategy where each feature branch ...
  * `CreateFile` **(Defensive Guards)** (Impact: 6.0)
  * `RunShellCommand` **(Defensive Guards)** (Impact: 5.2)
  * `CreateNCommitsStartingAt` **(Compute Cores)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 8 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 13`, Unreferenced Definitions `unreferenced_by_name: 42`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 60`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 12`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.169
  * `Betweenness (structural):` 6.3e-05 | `Closeness (structural):` 0.133252
  * `Imports (Out-Degree: 1):` fmt, io, rand, os, exec, filepath, runtime, time
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `pkg/gui/controllers/helpers/window_arrangement_helper_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.147)
- **Top Global Matches:** file_cluster_3: 7.147, file_cluster_8: 20.664, file_cluster_6: 33.459
- **Magnitude:** 225.98 | **LOC:** 730 | **CtrlFlow:** 6.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.35; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (59.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (41.6%), Complexity Load (formerly Cognitive Load) (24.9%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `renderLayout` **(Compute Cores)** (Impact: 68.2)
  * `TestGetWindowDimensions` **(I/O & Config Routines)** (Impact: 8.2)
    * *Intent:* // The best way to add test cases here is to set your args and then get the // test to fail and copy...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 135
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 77`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.35
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` cmp, fmt, boxlayout, config, types, lo, slices, strings...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pkg/integration/clients/tui.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.329)
- **Top Global Matches:** file_cluster_4: 7.329, file_cluster_15: 10.649, file_cluster_10: 11.05
- **Magnitude:** 223.0 | **LOC:** 409 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 0.499; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (75.6%), Guard Balance (formerly Safety Score) (54.1%), Debt Markers (formerly Tech Debt) (10.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `RunTUI` **(Defensive Guards)** (Impact: 55.1)
  * `layout` **(Defensive Guards)** (Impact: 25.2)
  * `suspendAndRunTest` **(Defensive Guards)** (Impact: 8.0)
  * `runTuiTest` **(Many-Argument Workhorses)** (Impact: 5.7)
  * `filterWithString` **(Callbacks & Closures)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 19 instances
* *Amplified Cascading Flux:* 32 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 98
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 19`, State Mutation `state_mutation: 34`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.499
  * `Betweenness (structural):` 0.00031 | `Closeness (structural):` 0.000991
  * `Imports (Out-Degree: 9):` errors, fmt, gocui, utils, gui, style, components, tests...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pkg/gui/controllers/helpers/merge_and_rebase_helper.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.136)
- **Top Global Matches:** file_cluster_15: 6.136, file_cluster_10: 7.346, file_cluster_11: 7.399
- **Magnitude:** 219.32 | **LOC:** 557 | **CtrlFlow:** 11.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **12**; blast radius 0.493; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.7%), Debt Markers (formerly Tech Debt) (50.5%)
- **Documentation Coverage:** 91.1765% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `RebaseOntoRef` **(Compute Cores)** (Impact: 25.2)
  * `genericMergeCommand` **(Compute Cores)** (Impact: 20.6)
  * `MergeRefIntoCheckedOutBranch` **(Compute Cores)** (Impact: 17.1)
  * `CheckMergeOrRebaseWithRefreshOptions` **(Compute Cores)** (Impact: 14.6)
  * `fastForwardMergeUserPreference` **(I/O & Config Routines)** (Impact: 7.2)
    * *Intent:* // Returns wantsFastForward, wantsNonFastForward. These will never both be true, but they can both b...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 63
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 23`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 20`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.493
  * `Betweenness (structural):` 0.000211 | `Closeness (structural):` 0.023831
  * `Imports (Out-Degree: 20):` errors, fmt, gocui, git_commands, models, types, utils, lo...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `pkg/integration/tests/filter_and_search/filter_by_file_status.go` (GO) | Magnitude: 17.28 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 59), Closures & Lambdas (closures: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Pointers & Addressing (pointers: 2)
- `pkg/integration/tests/commit/add_co_author_while_committing.go` (GO) | Magnitude: 16.92 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 41), Closures & Lambdas (closures: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Pointers & Addressing (pointers: 2)
- `pkg/integration/tests/reflog/cherry_pick.go` (GO) | Magnitude: 16.92 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 41), Closures & Lambdas (closures: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Pointers & Addressing (pointers: 2)
- `pkg/integration/tests/reflog/reset.go` (GO) | Magnitude: 16.92 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 41), Closures & Lambdas (closures: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Pointers & Addressing (pointers: 2)
- `pkg/integration/tests/branch/unset_upstream.go` (GO) | Magnitude: 17.1 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 50), Closures & Lambdas (closures: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Pointers & Addressing (pointers: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `pkg/gui/controllers/context_lines_controller.go` (GO) | Magnitude: 33.96 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Pointers & Addressing (pointers: 11), Branches & Conditionals (branch: 9)
- `pkg/gui/controllers/switch_to_diff_files_controller.go` (GO) | Magnitude: 39.58 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Pointers & Addressing (pointers: 12), Branches & Conditionals (branch: 11)
- `pkg/gui/controllers/list_controller.go` (GO) | Magnitude: 113.14 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 178), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Pointers & Addressing (pointers: 32), Calls & Signatures With Arguments (args: 26)
- `.github/workflows/ci.yml` (YAML) | Magnitude: 56.72 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 207), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Calls & Signatures With Arguments (args: 19), Function Declarations (func_start: 19)
- `pkg/integration/components/alert_driver.go` (GO) | Magnitude: 17.94 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 17), Pointers & Addressing (pointers: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `pkg/commands/git_commands/submodule.go` (GO) | Magnitude: 122.7 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 178), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Branches & Conditionals (branch: 28), Pointers & Addressing (pointers: 20)
- `pkg/commands/git_commands/status.go` (GO) | Magnitude: 35.18 | Delta: **0.124** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Pointers & Addressing (pointers: 11), Public / Exported Surface (api: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `pkg/logs/tail/logs_default.go` (GO) | Magnitude: 8.22 | Delta: **0.16** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 16), Process Exit, Eval & Shell Execution (high_risk_execution: 5), Error Exits (raise/throw/abort) (panics_and_aborts: 4), Branches & Conditionals (branch: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `pkg/gui/controllers/commit_message_controller.go` (GO) | Magnitude: 56.2 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 109), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Pointers & Addressing (pointers: 21), Calls & Signatures With Arguments (args: 17)
- `pkg/gui/controllers/git_flow_controller.go` (GO) | Magnitude: 18.08 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 84), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Pointers & Addressing (pointers: 9), Calls & Signatures With Arguments (args: 4)
- `pkg/integration/components/confirmation_driver.go` (GO) | Magnitude: 20.72 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 19), Pointers & Addressing (pointers: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 7)
- `pkg/gui/filetree/commit_file_tree.go` (GO) | Magnitude: 77.68 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 77), Pointers & Addressing (pointers: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Public / Exported Surface (api: 23)
- `pkg/fakes/log.go` (GO) | Magnitude: 23.12 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Branches & Conditionals (branch: 4), Public / Exported Surface (api: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `pkg/integration/tests/demo/custom_patch.go` (GO) | Magnitude: 17.38 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 59), Closures & Lambdas (closures: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Global State (globals: 2)
- `pkg/integration/tests/custom_commands/check_for_conflicts.go` (GO) | Magnitude: 16.76 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 33), Closures & Lambdas (closures: 3), Pointers & Addressing (pointers: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `pkg/integration/tests/interactive_rebase/amend_fixup_commit.go` (GO) | Magnitude: 16.94 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 42), Closures & Lambdas (closures: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Pointers & Addressing (pointers: 2)
- `pkg/integration/tests/interactive_rebase/rebase_with_commit_that_becomes_empty.go` (GO) | Magnitude: 16.74 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 32), Closures & Lambdas (closures: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Pointers & Addressing (pointers: 2)
- `pkg/integration/tests/stash/drop_multiple.go` (GO) | Magnitude: 16.94 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 42), Closures & Lambdas (closures: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Pointers & Addressing (pointers: 2)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `pkg/gui/controllers/local_commits_controller.go` -> Churn: **78.79%** | Cog Load: 9.237% | Debt: 60.0787%
- `pkg/commands/git_commands/working_tree.go` -> Churn: **78.16%** | Cog Load: 14.4715% | Debt: 95.2325%
- `pkg/gui/gui.go` -> Churn: **73.74%** | Cog Load: 42.4619% | Debt: 98.2836%
- `pkg/gui/menu_panel.go` -> Churn: **66.38%** | Cog Load: 54.9858% | Debt: 74.4868%
- `pkg/gui/presentation/branches.go` -> Churn: **64.47%** | Cog Load: 67.3089% | Debt: 15.6172%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `pkg/gui/presentation/commits.go` -> **Jesse Duffield** (100.0% isolated ownership) | Magnitude: 485.32
- `pkg/config/app_config.go` -> **Jesse Duffield** (100.0% isolated ownership) | Magnitude: 430.04
- `pkg/commands/git_commands/commit_loader.go` -> **Jesse Duffield** (100.0% isolated ownership) | Magnitude: 361.2
- `pkg/gui/patch_exploring/state.go` -> **Stefan Haller** (100.0% isolated ownership) | Magnitude: 333.8
- `pkg/gui/controllers/branches_controller.go` -> **Stefan Haller** (100.0% isolated ownership) | Magnitude: 298.98

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pkg/integration/components/alert_driver.go` -> **Severity: 1.633** (Bridge: 0.0479 * Flux: 34.1028%)
- `pkg/integration/components/view_driver.go` -> **Severity: 1.22** (Bridge: 0.0141 * Flux: 86.2991%)
- `pkg/commands/git.go` -> **Severity: 0.801** (Bridge: 0.0491 * Flux: 16.3055%)
- `pkg/integration/components/test_test.go` -> **Severity: 0.732** (Bridge: 0.0317 * Flux: 23.0772%)
- `pkg/commands/patch/patch.go` -> **Severity: 0.668** (Bridge: 0.0068 * Flux: 98.6814%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pkg/config/app_config.go` -> **Severity: 30.549** (Embedded: 0.5453 * Error Risk: 56.0184%)
- `pkg/integration/components/alert_driver.go` -> **Severity: 23.367** (Embedded: 0.4569 * Error Risk: 51.1427%)
- `pkg/utils/utils.go` -> **Severity: 20.796** (Embedded: 0.4107 * Error Risk: 50.6383%)
- `pkg/utils/slice.go` -> **Severity: 19.379** (Embedded: 0.3349 * Error Risk: 57.8695%)
- `pkg/utils/yaml_utils/yaml_utils.go` -> **Severity: 17.236** (Embedded: 0.3182 * Error Risk: 54.1747%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pkg/config/app_config.go` -> **Severity: 5263.268** (Blast Radius: 90.746 * Doc Risk: 58.0%)
- `pkg/integration/components/alert_driver.go` -> **Severity: 4221.36** (Blast Radius: 70.356 * Doc Risk: 60.0%)
- `pkg/integration/components/test_test.go` -> **Severity: 2776.4** (Blast Radius: 27.764 * Doc Risk: 100.0%)
- `pkg/integration/components/views.go` -> **Severity: 2377.7** (Blast Radius: 23.777 * Doc Risk: 100.0%)
- `pkg/gui/types/common.go` -> **Severity: 2040.401** (Blast Radius: 30.606 * Doc Risk: 66.6667%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 14480 call pairs -- scoped 46.3%, unique 0.0%, ambiguous 25.5%, external 28.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| go | 14442 | 46.4% | 0.0% | 25.6% | 28.0% |
| shell | 38 | 7.9% | 0.0% | 0.0% | 92.1% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 484 source files by call graph, 0 headers by include count, 526 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pkg/gui/gui.go` | 82 (+24 possible) | 230 | 223 |
| `pkg/gui/gui_common.go` | 72 (+46 possible) | 167 | 142 |
| `pkg/gui/context/base_context.go` | 67 (+30 possible) | 117 | 105 |
| `pkg/gui/style/text_style.go` | 51 | 70 | 78 |
| `pkg/commands/oscommands/cmd_obj.go` | 47 (+21 possible) | 110 | 167 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| github.com/samber/lo | 134 | 134 | 0 |
| github.com/jesseduffield/gocui | 101 | 101 | 0 |
| github.com/stretchr/testify | 70 | 70 | 0 |
| github.com/go-errors/errors | 27 | 27 | 0 |
| github.com/jesseduffield/generics | 23 | 23 | 0 |
| github.com/gookit/color | 18 | 18 | 0 |
| github.com/sirupsen/logrus | 18 | 18 | 0 |
| github.com/sasha-s/go-deadlock | 14 | 14 | 0 |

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
