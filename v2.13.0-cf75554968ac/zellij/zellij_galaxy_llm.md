# ARCHITECTURAL_BRIEF: zellij
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/zellij-org/zellij.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 383 analyzed artifact(s), 246074 LOC.
- **Load-bearing artifact:** `zellij-utils/src/data.rs` -- 132 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `zellij-utils/src/plugin_api/plugin_command.rs` -- pulls in 270 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `zellij-server/src/screen.rs` at magnitude 4821.12 (structural weight, not risk).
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
| Total Artifacts | 1571 |
| Analyzed Artifacts (Scanned) | 383 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1188 |
| Total LOC | 246074 |
| Volatility Index | 0.005 |
| % Scanned of codebase = | 24.4% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5341 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1287 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 55.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.1811 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 7 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUST | 298 | 239336 | 77.8% |
| MARKDOWN | 28 | 0 | 7.3% |
| YAML | 18 | 1529 | 4.7% |
| PROTO | 17 | 3646 | 4.4% |
| JAVASCRIPT | 10 | 1227 | 2.6% |
| SHELL | 7 | 94 | 1.8% |
| CSS | 2 | 162 | 0.5% |
| XML | 1 | 0 | 0.3% |
| JSON | 1 | 50 | 0.3% |
| HTML | 1 | 30 | 0.3% |

## 4.1 SOURCE ENCODINGS
All 383 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 29%, Data / Markup / Trivial 18%, Declarative / Non-Code 9%, State Mutators Files 8%, Large Core Modules (2) 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 355 | 92.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 28 | 7.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1188*

**Composition by Extension & Reason:**
- `.snap`: 901x Unsupported Format (.snap), 6x Excluded (Saturation: Line 5 exceeds 500 chars), 4x Excluded (Saturation: Line 6 exceeds 500 chars)
- `no_extension`: 38x Unsupported Format (.undeterminable), 19x Excluded (Binary Format Detected), 13x Excluded (Saturation: Line 49 exceeds 500 chars)
- `.kdl`: 62x Excluded (Unsupported Extension: '.kdl'), 22x Unsupported Format (.kdl)
- `.toml`: 20x Unsupported Format (.toml), 15x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Unsupported Extension: '.toml')
- `.wasm`: 17x Excluded (Unsupported Extension: '.wasm')
- `.yaml`: 3x Zero-Density Threshold (LOC: 557, Signals: 0), 1x Zero-Density Threshold (LOC: 251, Signals: 0), 1x Zero-Density Threshold (LOC: 569, Signals: 0)
- `.md`: 6x Excluded (ignored directory: docs), 1x Excluded (ignored directory: vendored)
- `.js`: 3x Excluded (Saturation: Line 1 exceeds 500 chars), 1x Excluded (Saturation: Line 28 exceeds 500 chars), 1x Excluded (Saturation: Line 30 exceeds 500 chars)
- `.rs`: 5x Excluded (ignored directory: vendored)
- `.ico`: 2x Excluded (Explicitly Denied Extension: '.ico')
- `.six`: 2x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.bmp`: 2x Excluded (Explicitly Denied Extension: '.bmp')
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')
- `.gif`: 1x Excluded (Explicitly Denied Extension: '.gif')
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 70.5 | 13.3 | 9.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 36.3 | 50.5 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 7.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 32.7 | 2.4 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 94.3 | 33.0 | 31.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 7.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 36.7 | 15.8 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 15.4 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 5.6 | 0.7 | 0.1 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 82.5 | 15.4 | 6.3 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 73.5 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 68.6 | 0.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 3670 | 127 | 13 | `zellij-server/src/panes/unit/grid_tests.rs` |
| cleanup | 125 | 32 | 0 | `zellij-client/src/web_client/unit/web_client_tests.rs` |
| guards | 4368 | 220 | 32 | `zellij-utils/src/kdl/mod.rs` |
| danger | 7453 | 125 | 16 | `zellij-server/src/tab/unit/tab_tests.rs` |
| concurrency | 3142 | 65 | 9 | `zellij-server/src/unit/screen_tests.rs` |
| connectivity | 9131 | 296 | 51 | `zellij-utils/assets/prost_ipc/client_server_contract.rs` |
| io | 361 | 71 | 2 | `zellij-client/src/web_client/unit/web_client_tests.rs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 5 | 4 | 0 | `zellij-client/src/lib.rs` |
| time | 877 | 58 | 2 | `zellij-server/src/unit/screen_tests.rs` |
| serialization | 46 | 15 | 0 | `zellij-client/src/web_client/unit/web_client_tests.rs` |
| regex | 22 | 9 | 0 | `zellij-client/src/stdin_ansi_parser.rs` |
| events | 596 | 79 | 3 | `zellij-server/src/screen.rs` |
| tests | 5623 | 83 | 14 | `zellij-server/src/tab/unit/tab_tests.rs` |
| docs | 2932 | 122 | 16 | `zellij-tile/src/shim.rs` |
| debt | 698 | 114 | 5 | `src/commands.rs` |
| mutation | 39708 | 302 | 255 | `zellij-server/src/tab/unit/tab_integration_tests.rs` |
| dead_code | 540 | 47 | 1 | `zellij-server/src/tab/mod.rs` |
| credential | 6 | 4 | 0 | `zellij-client/src/remote_attach/unit/remote_attach_tests.rs` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 132 | 32 | 0 | `zellij-server/src/panes/tiled_panes/tiled_pane_grid.rs` |
| ui | 22 | 7 | 0 | `zellij-client/assets/xterm.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.3333**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `zellij-client/src/web_client/unit/web_client_tests.rs` (Hits: 49)
- `zellij-client/assets/index.html` (Hits: 19)
- `zellij-client/src/unit/terminal_loop_tests.rs` (Hits: 16)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **data.rs** (`zellij-utils/src/data.rs`) — 132 inbound connections
2. **errors.rs** (`zellij-utils/src/errors.rs`) — 75 inbound connections
3. **prelude.rs** (`zellij-tile/src/prelude.rs`) — 64 inbound connections
4. **pane_size.rs** (`zellij-utils/src/pane_size.rs`) — 51 inbound connections
5. **layout.rs** (`zellij-utils/src/input/layout.rs`) — 47 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **plugin_command.rs** (`zellij-utils/src/plugin_api/plugin_command.rs`) — 270 outbound dependencies
2. **protobuf_conversion.rs** (`zellij-utils/src/ipc/protobuf_conversion.rs`) — 229 outbound dependencies
3. **zellij_exports.rs** (`zellij-server/src/plugins/zellij_exports.rs`) — 203 outbound dependencies
4. **action.rs** (`zellij-utils/src/plugin_api/action.rs`) — 118 outbound dependencies
5. **screen.rs** (`zellij-server/src/screen.rs`) — 104 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `screen_thread_main` **(Many-Argument Workhorses)** (@ `zellij-server/src/screen.rs`) -> Impact: **2334.1** | LOC: 4192
  * *Intent:* // The box is here in order to make the // NewClient enum smaller
- `route_action` **(Many-Argument Workhorses)** (@ `zellij-server/src/route.rs`) -> Impact: **1061.6** | LOC: 1926
- `try_from` **(Many-Argument Workhorses)** (@ `zellij-utils/src/plugin_api/plugin_command.rs`) -> Impact: **584.2** | LOC: 2039
- `actions_from_cli` **(Many-Argument Workhorses)** (@ `zellij-utils/src/input/actions.rs`) -> Impact: **443.4** | LOC: 1508
- `csi_dispatch` **(Many-Argument Workhorses)** (@ `zellij-server/src/panes/grid.rs`) -> Impact: **407.5** | LOC: 605
- `plugin_thread_main` **(Many-Argument Workhorses)** (@ `zellij-server/src/plugins/mod.rs`) -> Impact: **355.8** | LOC: 1014
- `update` **(Many-Argument Workhorses)** (@ `default-plugins/fixture-plugin-for-tests/src/main.rs`) -> Impact: **308.3** | LOC: 866
- `try_from` **(Many-Argument Workhorses)** (@ `zellij-utils/src/plugin_api/action.rs`) -> Impact: **261.2** | LOC: 954
- `try_from` **(Many-Argument Workhorses)** (@ `zellij-utils/src/ipc/protobuf_conversion.rs`) -> Impact: **239.7** | LOC: 919
- `to_kdl` **(Many-Argument Workhorses)** (@ `zellij-utils/src/kdl/mod.rs`) -> Impact: **178.5** | LOC: 714

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `zellij-server/src` | 15 | 10199.42 | 14.51% | 9.46% |
| `zellij-server/src/panes` | 12 | 7159.72 | 26.86% | 4.88% |
| `zellij-server/src/tab` | 6 | 5248.3 | 18.95% | 19.16% |
| `zellij-utils/src/kdl` | 2 | 4589.58 | 22.33% | 6.75% |
| `zellij-utils/src` | 23 | 4184.1 | 7.7% | 4.2% |
| `zellij-server/src/panes/tiled_panes` | 4 | 3899.58 | 26.08% | 34.1% |
| `zellij-utils/src/input` | 13 | 3478.46 | 15.76% | 6.92% |
| `zellij-server/src/tab/unit` | 3 | 3431.28 | 5.13% | 4.42% |
| `zellij-server/src/plugins` | 9 | 3373.58 | 11.69% | 5.41% |
| `zellij-utils/src/plugin_api` | 27 | 3220.3 | 4.11% | 0.85% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `zellij-utils/assets/completions/comp.bash` -> **99.999%** Exposure
- `zellij-utils/assets/completions/comp.zsh` -> **99.999%** Exposure
- `.github/workflows/release.yml` -> **98.6527%** Exposure
- `zellij-server/src/panes/floating_panes/mod.rs` -> **97.8089%** Exposure
- `zellij-server/src/tab/mod.rs` -> **97.5406%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `default-plugins/layout-manager/src/screens/layout_list/mod.rs` -> **100.0%** Exposure
- `default-plugins/layout-manager/src/screens/layout_list/search.rs` -> **100.0%** Exposure
- `zellij-server/src/ui/components/nested_list.rs` -> **100.0%** Exposure
- `zellij-server/src/ui/components/table.rs` -> **100.0%** Exposure
- `zellij-server/src/ui/components/text.rs` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `zellij-server/src/tab/mod.rs` -> **216** Orphaned Functions | **0** Duplicates
- `zellij-server/src/panes/tiled_panes/mod.rs` -> **66** Orphaned Functions | **0** Duplicates
- `zellij-server/src/panes/floating_panes/mod.rs` -> **52** Orphaned Functions | **0** Duplicates
- `default-plugins/status-bar/src/main.rs` -> **28** Orphaned Functions | **0** Duplicates
- `zellij-utils/src/kdl/mod.rs` -> **27** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `zellij-client/src/remote_attach/unit/remote_attach_tests.rs` -> **68.6348%** Exposure
- `zellij-client/src/web_client/unit/web_client_tests.rs` -> **10.5012%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `22` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `5149` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `zellij-server/src/screen.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.087)
- **Top Global Matches:** file_cluster_4: 8.087, file_cluster_6: 12.271, file_cluster_15: 13.215
- **Magnitude:** 4821.12 | **LOC:** 9125 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 87.5%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **104**; blast radius 1.2; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (82.5%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (62.1%), Connectivity (formerly Api Exposure) (54.2%)
- **Documentation Coverage:** 82.243% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `screen_thread_main` **(Many-Argument Workhorses)** (Impact: 2334.1)
    * *Intent:* // The box is here in order to make the // NewClient enum smaller
  * `apply_layout` **(Many-Argument Workhorses)** (Impact: 98.8)
  * `render_to_clients` **(Compute Cores)** (Impact: 68.5)
  * `focus_plugin_pane` **(Many-Argument Workhorses)** (Impact: 57.3)
  * `break_multiple_panes_to_tab_with_index` **(Many-Argument Workhorses)** (Impact: 50.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 178 instances
* *State Mutation (weighted view):* 607
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1371`, Structural Keywords (return/def/void/export) `structural_boundaries: 1289`, Calls & Signatures With Arguments `args: 404`, Function Declarations `func_start: 131`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 251`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 9`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 102`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 288`, Documentation Blocks `doc: 109`, Test Assertions `test: 7`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.2
  * `Betweenness (structural):` 0.00324 | `Closeness (structural):` 0.067644
  * `Imports (Out-Degree: 33):` screen_tests.rs, crate::ClientId, crate::ServerInstruction, crate::background_jobs::BackgroundJob, crate::os_input_output::ResizeCache, crate::output::Output, crate::pane_groups::PaneGroups, crate::panes::PaneId...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `zellij-server/src/panes/grid.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.384)
- **Top Global Matches:** file_cluster_4: 8.384, file_cluster_15: 10.469, file_cluster_12: 11.007
- **Magnitude:** 3474.12 | **LOC:** 4798 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 85.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **58**; blast radius 1.633; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (69.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (67.7%)
- **Documentation Coverage:** 92.7928% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `csi_dispatch` **(Many-Argument Workhorses)** (Impact: 407.5)
  * `osc_dispatch` **(Many-Argument Workhorses)** (Impact: 113.2)
  * `change_size` **(Many-Argument Workhorses)** (Impact: 93.3)
  * `compute_plugin_highlight_selections` **(Compute Cores)** (Impact: 46.0)
    * *Intent:* /// Pre-compute plugin highlight selections across all logical line groups in /// the viewport. Hove...
  * `get_selected_text` **(Compute Cores)** (Impact: 42.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 275 instances
* *State Mutation (weighted view):* 1017
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 810`, Structural Keywords (return/def/void/export) `structural_boundaries: 959`, Calls & Signatures With Arguments `args: 274`, Function Declarations `func_start: 194`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 467`, TODO / Stub Markers `planned_debt: 17`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* Public / Exported Surface `api: 194`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 113`, Documentation Blocks `doc: 61`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.633
  * `Betweenness (structural):` 0.006963 | `Closeness (structural):` 0.085537
  * `Imports (Out-Degree: 17):` grid_tests.rs, crate::output::CharacterChunk, crate::output::HighlightSelection, crate::output::OutputBuffer, crate::output::SixelImageChunk, crate::panes::Selection, crate::panes::alacritty_functions::parse_number, crate::panes::alacritty_functions::xparse_color...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `zellij-server/src/tab/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.89)
- **Top Global Matches:** file_cluster_15: 7.89, file_cluster_0: 8.058, file_cluster_10: 9.001
- **Magnitude:** 3389.1 | **LOC:** 6061 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 92.9%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **96**; blast radius 1.943; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (97.5%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.8%), Guard Balance (formerly Safety Score) (49.3%)
- **Documentation Coverage:** 99.6974% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `suppress_pane_and_replace_with_pid` **(Many-Argument Workhorses)** (Impact: 55.5)
  * `new_no_preference_pane` **(Many-Argument Workhorses)** (Impact: 49.8)
  * `new_stacked_pane` **(Many-Argument Workhorses)** (Impact: 48.8)
  * `write_to_pane_id` **(Many-Argument Workhorses)** (Impact: 48.8)
  * `extract_pane` **(Many-Argument Workhorses)** (Impact: 47.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 81 instances
* *Manual Memory Allocation (weighted view):* 19
* *State Mutation (weighted view):* 335
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 732`, Structural Keywords (return/def/void/export) `structural_boundaries: 1036`, Calls & Signatures With Arguments `args: 663`, Function Declarations `func_start: 420`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 173`, TODO / Stub Markers `planned_debt: 25`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 216`
* *Architecture:* Public / Exported Surface `api: 259`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 207`, Documentation Blocks `doc: 5`, Test Assertions `test: 3`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.943
  * `Betweenness (structural):` 0.013516 | `Closeness (structural):` 0.078919
  * `Imports (Out-Degree: 38):` clipboard, copy_command, layout_applier, mouse_handler, swap_layouts, layout_applier_tests.rs, tab_integration_tests.rs, tab_tests.rs...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `zellij-utils/src/kdl/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.856)
- **Top Global Matches:** file_cluster_4: 8.856, file_cluster_12: 11.493, file_cluster_9: 12.45
- **Magnitude:** 2959.8 | **LOC:** 7185 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 81.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **67**; blast radius 9.991; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.8%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (68.7%), Guard Balance (formerly Safety Score) (55.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `to_kdl` **(Many-Argument Workhorses)** (Impact: 178.5)
  * `try_from` **(Many-Argument Workhorses)** (Impact: 100.2)
  * `to_kdl` **(Defensive Guards)** (Impact: 87.1)
  * `from_string` **(Defensive Guards)** (Impact: 56.5)
  * `from_kdl` **(Defensive Guards)** (Impact: 56.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 309 instances
* *State Mutation (weighted view):* 1065
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 766`, Structural Keywords (return/def/void/export) `structural_boundaries: 1609`, Calls & Signatures With Arguments `args: 520`, Function Declarations `func_start: 129`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 136`, State Mutation `state_mutation: 447`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 44`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 310`, Documentation Blocks `doc: 6`, Test Assertions `test: 54`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.991
  * `Betweenness (structural):` 0.005813 | `Closeness (structural):` 0.256112
  * `Imports (Out-Degree: 14):` kdl_layout_parser, crate::data::BareKey, crate::data::DEFAULT_STYLES, crate::data::Direction, crate::data::FloatingPaneCoordinates, crate::data::InputMode, crate::data::KeyWithModifier, crate::data::LayoutInfo...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `zellij-server/src/plugins/unit/plugin_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.001)
- **Top Global Matches:** file_cluster_12: 8.001, file_cluster_7: 8.5, file_cluster_5: 9.478
- **Magnitude:** 1788.2 | **LOC:** 12897 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **43**; blast radius 0.712; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (60.0%), Guard Balance (formerly Safety Score) (54.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (48.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mode_update_payload_is_lightweight_for_opted_in_plugins` **(I/O & Config Routines)** (Impact: 20.8)
  * `reconfiguration_resends_keybinds_to_opted_in_plugins` **(I/O & Config Routines)** (Impact: 13.1)
  * `plugin_receives_config_change_event` **(I/O & Config Routines)** (Impact: 10.9)
  * `get_session_environment_variables_plugin_command` **(I/O & Config Routines)** (Impact: 9.9)
  * `granted_permission_request_result` **(I/O & Config Routines)** (Impact: 9.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 19 instances
* *Async & Concurrency (weighted view):* 207
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 362`, Structural Keywords (return/def/void/export) `structural_boundaries: 2924`, Calls & Signatures With Arguments `args: 324`, Function Declarations `func_start: 150`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 496`, State Mutation `state_mutation: 43`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 146`, Async & Concurrency `concurrency: 197`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 153`, Test Assertions `test: 167`, Locks & Synchronization `sync_locks: 328`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.712
  * `Betweenness (structural):` 2e-05 | `Closeness (structural):` 0.051993
  * `Imports (Out-Degree: 18):` crate::ServerInstruction, crate::background_jobs::BackgroundJob, crate::channels::SenderWithContext, crate::panes::PaneId, crate::plugins::PluginInstruction, crate::pty::PtyInstruction, crate::pty_writer::PtyWriteInstruction, crate::screen::ScreenInstruction...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zellij-server/src/route.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.442)
- **Top Global Matches:** file_cluster_4: 7.442, file_cluster_15: 9.179, file_cluster_12: 9.51
- **Magnitude:** 1756.78 | **LOC:** 3192 | **CtrlFlow:** 12.0% | **Authorship Centralization:** 82.1%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **55**; blast radius 1.048; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.8%), Mutation Surface (formerly State Flux) (72.2%), Guard Balance (formerly Safety Score) (52.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `route_action` **(Many-Argument Workhorses)** (Impact: 1061.6)
  * `route_thread_main` **(Many-Argument Workhorses)** (Impact: 172.0)
  * `build_tabs_table_row` **(Many-Argument Workhorses)** (Impact: 14.6)
  * `build_table_row` **(Many-Argument Workhorses)** (Impact: 14.2)
  * `build_tabs_table_header` **(Many-Argument Workhorses)** (Impact: 13.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 80 instances
* *State Mutation (weighted view):* 251
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 335`, Structural Keywords (return/def/void/export) `structural_boundaries: 283`, Calls & Signatures With Arguments `args: 83`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 91`
* *Architecture:* Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Test Assertions `test: 13`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.048
  * `Betweenness (structural):` 0.002576 | `Closeness (structural):` 0.076197
  * `Imports (Out-Degree: 18):` crate::ClientId, crate::ServerInstruction, crate::SessionMetaData, crate::SessionState, crate::global_async_runtime::get_tokio_runtime, crate::os_input_output::ServerOsApi, crate::panes::PaneId, crate::plugins::PluginInstruction...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `zellij-server/src/tab/unit/tab_integration_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.72)
- **Top Global Matches:** file_cluster_7: 7.72, file_cluster_14: 9.666, file_cluster_5: 9.701
- **Magnitude:** 1717.98 | **LOC:** 14801 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 82.4%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **65**; blast radius 0.709; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Connectivity (formerly Api Exposure) (64.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (64.2%), Mutation Surface (formerly State Flux) (12.3%)
- **Documentation Coverage:** 99.5781% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_new_tab_with_swap_layouts` **(Many-Argument Workhorses)** (Impact: 12.4)
  * `focus_follows_mouse_skips_stacked_one_liner_pane` **(I/O & Config Routines)** (Impact: 10.3)
  * `render_stacks_without_pane_frames` **(I/O & Config Routines)** (Impact: 9.7)
  * `cannot_decrease_stack_size_beyond_minimum_height` **(I/O & Config Routines)** (Impact: 7.6)
  * `close_stacked_pane_with_previously_focused_other_pane` **(I/O & Config Routines)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 20 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 13
* *State Mutation (weighted view):* 145
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 3085`, Calls & Signatures With Arguments `args: 256`, Function Declarations `func_start: 247`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1565`, Process Exit, Eval & Shell Execution `high_risk_execution: 16`, State Mutation `state_mutation: 105`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 228`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 4`, Test Assertions `test: 434`, Locks & Synchronization `sync_locks: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.709
  * `Betweenness (structural):` 6.3e-05 | `Closeness (structural):` 0.055474
  * `Imports (Out-Degree: 24):` crate::Arc, crate::ClientId, crate::ServerInstruction, crate::os_input_output::AsyncReader, crate::os_input_output::ServerOsApi, crate::pane_groups::PaneGroups, crate::panes::PaneId, crate::panes::grid::Grid...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zellij-server/src/unit/screen_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.92)
- **Top Global Matches:** file_cluster_7: 7.92, file_cluster_12: 8.159, file_cluster_5: 8.692
- **Magnitude:** 1676.9 | **LOC:** 8080 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 85.2%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **80**; blast radius 0.7; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.0%), Connectivity (formerly Api Exposure) (67.7%), Guard Balance (formerly Safety Score) (62.8%), Mutation Surface (formerly State Flux) (27.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `background_plugin_receives_broadcasts_regardless_of_active_tab` **(I/O & Config Routines)** (Impact: 12.3)
  * `new` **(Compute Cores)** (Impact: 10.9)
  * `integration_scrollback_from_pre_subscription_pty_bytes` **(I/O & Config Routines)** (Impact: 10.8)
  * `run_with_alias` **(Many-Argument Workhorses)** (Impact: 10.6)
    * *Intent:* // same as the above function, but starts a plugin with a plugin alias
  * `run` **(Many-Argument Workhorses)** (Impact: 10.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 25 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 24
* *Async & Concurrency (weighted view):* 298
* *State Mutation (weighted view):* 262
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 134`, Structural Keywords (return/def/void/export) `structural_boundaries: 2153`, Calls & Signatures With Arguments `args: 254`, Function Declarations `func_start: 199`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 463`, Process Exit, Eval & Shell Execution `high_risk_execution: 26`, State Mutation `state_mutation: 212`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 209`, Async & Concurrency `concurrency: 238`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Test Assertions `test: 411`, Locks & Synchronization `sync_locks: 236`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.7
  * `Betweenness (structural):` 4.3e-05 | `Closeness (structural):` 0.049657
  * `Imports (Out-Degree: 26):` crate::ClientId, crate::ServerInstruction, crate::SessionMetaData, crate::ThreadSenders, crate::background_jobs::BackgroundJob, crate::channels::SenderWithContext, crate::os_input_output::AsyncReader, crate::os_input_output::ServerOsApi...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zellij-utils/src/kdl/kdl_layout_parser.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.776)
- **Top Global Matches:** file_cluster_6: 7.776, file_cluster_4: 8.499, file_cluster_9: 14.96
- **Magnitude:** 1629.78 | **LOC:** 2602 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **38**; blast radius 1.022; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (35.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_floating_pane_node_with_template` **(Many-Argument Workhorses)** (Impact: 78.1)
  * `populate_layout_child` **(Many-Argument Workhorses)** (Impact: 73.8)
  * `differentiate_pane_and_floating_pane_template` **(Compute Cores)** (Impact: 57.9)
  * `parse_pane_node_with_template` **(Many-Argument Workhorses)** (Impact: 51.6)
  * `layout_with_one_pane` **(Many-Argument Workhorses)** (Impact: 44.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 84 instances
* *State Mutation (weighted view):* 265
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 480`, Structural Keywords (return/def/void/export) `structural_boundaries: 527`, Calls & Signatures With Arguments `args: 225`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 97`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 9`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 128`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.022
  * `Betweenness (structural):` 0.000164 | `Closeness (structural):` 0.181373
  * `Imports (Out-Degree: 5):` crate::input::command::RunCommand, crate::input::config::ConfigError, crate::input::layout::FloatingPaneLayout, crate::input::layout::Layout, crate::input::layout::LayoutConstraint, crate::input::layout::PercentOrFixed, crate::input::layout::PluginUserConfiguration, crate::input::layout::Run...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/tests/e2e/cases.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.354)
- **Top Global Matches:** file_cluster_8: 9.354, file_cluster_6: 13.112, file_cluster_4: 20.919
- **Magnitude:** 1431.92 | **LOC:** 2955 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **24**; blast radius 2.42; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.7%), Connectivity (formerly Api Exposure) (64.3%), Guard Balance (formerly Safety Score) (55.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (39.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mirrored_sessions` **(I/O & Config Routines)** (Impact: 36.5)
  * `multiple_users_in_different_tabs` **(I/O & Config Routines)** (Impact: 28.9)
  * `watcher_client_functionality` **(I/O & Config Routines)** (Impact: 28.6)
  * `multiple_users_in_different_panes_and_same_tab` **(I/O & Config Routines)** (Impact: 26.8)
  * `multiple_users_in_same_pane_and_tab` **(I/O & Config Routines)** (Impact: 24.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 38 instances
* *Amplified Cascading Flux:* 91 instances
* *Async & Concurrency (weighted view):* 266
* *State Mutation (weighted view):* 344
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 313`, Structural Keywords (return/def/void/export) `structural_boundaries: 665`, Calls & Signatures With Arguments `args: 172`, Function Declarations `func_start: 45`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 162`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 90`, Async & Concurrency `concurrency: 76`, Imports & Includes `import: 8`
* *Defense:* Test Assertions `test: 48`, Immutability (const/readonly/final) `immutability_locks: 47`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.42
  * `Betweenness (structural):` 4.3e-05 | `Closeness (structural):` 0.005846
  * `Imports (Out-Degree: 4):` crate::tests::e2e::steps::check_focus_on_second_tab, crate::tests::e2e::steps::check_second_tab_opened, crate::tests::e2e::steps::check_third_tab_is_left_wrapped, crate::tests::e2e::steps::check_third_tab_is_right_wrapped, crate::tests::e2e::steps::check_third_tab_moved_left, crate::tests::e2e::steps::check_third_tab_moved_to_beginning, crate::tests::e2e::steps::check_third_tab_opened, crate::tests::e2e::steps::move_tab_left...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `zellij-server/src/panes/tiled_panes/tiled_pane_grid.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.681)
- **Top Global Matches:** file_cluster_4: 7.681, file_cluster_6: 10.626, file_cluster_12: 12.968
- **Magnitude:** 1406.8 | **LOC:** 2362 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **27**; blast radius 0.753; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.7%), Connectivity (formerly Api Exposure) (52.5%)
- **Documentation Coverage:** 95.2381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `change_pane_size` **(Many-Argument Workhorses)** (Impact: 157.7)
    * *Intent:* /// Change a tiled panes size based on the given strategy. /// /// Returns true upon successful resi...
  * `contiguous_panes_with_alignment` **(Many-Argument Workhorses)** (Impact: 49.4)
    * *Intent:* /// Searches for contiguous panes
  * `can_change_pane_size` **(Many-Argument Workhorses)** (Impact: 49.0)
    * *Intent:* // Check if panes in the desired direction can be resized. Returns the maximum resize that's // poss...
  * `fill_geom_holes_horizontally_downwards` **(Many-Argument Workhorses)** (Impact: 36.3)
  * `fill_geom_holes_vertically_to_the_right` **(Many-Argument Workhorses)** (Impact: 36.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 98 instances
* *State Mutation (weighted view):* 314
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 344`, Structural Keywords (return/def/void/export) `structural_boundaries: 549`, Calls & Signatures With Arguments `args: 240`, Function Declarations `func_start: 72`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 118`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 70`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.753
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.047183
  * `Imports (Out-Degree: 9):` Direction, Direction::Down, Direction::Left, Direction::Right, Direction::Up, crate::panes::PaneId, crate::tab::MIN_TERMINAL_HEIGHT, crate::tab::MIN_TERMINAL_WIDTH...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zellij-server/src/panes/tiled_panes/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.462)
- **Top Global Matches:** file_cluster_12: 7.462, file_cluster_5: 8.433, file_cluster_15: 10.241
- **Magnitude:** 1371.46 | **LOC:** 2800 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **44**; blast radius 0.958; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (81.7%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (58.9%), Guard Balance (formerly Safety Score) (52.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `render` **(Many-Argument Workhorses)** (Impact: 106.7)
  * `stacked_resize_pane_with_id` **(Many-Argument Workhorses)** (Impact: 96.1)
  * `set_pane_frames` **(Compute Cores)** (Impact: 28.9)
  * `toggle_pane_fullscreen` **(Many-Argument Workhorses)** (Impact: 23.6)
  * `add_pane_with_stacked_resize` **(Many-Argument Workhorses)** (Impact: 23.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 180
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 303`, Structural Keywords (return/def/void/export) `structural_boundaries: 642`, Calls & Signatures With Arguments `args: 200`, Function Declarations `func_start: 128`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 66`, State Mutation `state_mutation: 92`, TODO / Stub Markers `planned_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 66`
* *Architecture:* Public / Exported Surface `api: 114`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 116`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.958
  * `Betweenness (structural):` 0.003676 | `Closeness (structural):` 0.063135
  * `Imports (Out-Degree: 17):` pane_resizer, stacked_panes, tiled_pane_grid, crate::ClientId, crate::os_input_output::ServerOsApi, crate::output::Output, crate::panes::ActivePanes, crate::panes::PaneId...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `zellij-utils/src/data.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.292)
- **Top Global Matches:** file_cluster_0: 6.292, file_cluster_15: 8.393, file_cluster_13: 9.271
- **Magnitude:** 1335.9 | **LOC:** 3612 | **CtrlFlow:** 7.0% | **Authorship Centralization:** 81.5%
- **Blast Radius:** changing it is visible to **132** in-repo importer(s); it depends on **43**; blast radius 89.057; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (91.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.0%), Guard Balance (formerly Safety Score) (51.0%), Mutation Surface (formerly State Flux) (34.6%)
- **Documentation Coverage:** 96.8153% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new` **(Many-Argument Workhorses)** (Impact: 29.0)
  * `from_cli` **(Many-Argument Workhorses)** (Impact: 22.6)
  * `from_config` **(Many-Argument Workhorses)** (Impact: 22.0)
  * `extract_text_by_columns` **(Many-Argument Workhorses)** (Impact: 15.4)
    * *Intent:* /// Extract text from a line between two column positions, accounting for wide characters
  * `eq` **(Compute Cores)** (Impact: 13.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 143
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 192`, Structural Keywords (return/def/void/export) `structural_boundaries: 423`, Calls & Signatures With Arguments `args: 216`, Function Declarations `func_start: 181`, Class / Struct Declarations `class_start: 75`
* *Risk/State:* State Mutation `state_mutation: 75`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 465`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 142`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 89.057
  * `Betweenness (structural):` 0.05442 | `Closeness (structural):` 0.40039
  * `Imports (Out-Degree: 12):` clap::ArgEnum, crate::home::default_layout_dir, crate::input::actions::Action, crate::input::actions::RunCommandAction, crate::input::config::ConversionError, crate::input::config::KdlError, crate::input::keybinds::Keybinds, crate::input::layout::Layout...
  * `Imported By (In-Degree: 132):` (Excluded from Brief to save tokens)

### `zellij-utils/src/input/layout.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.692)
- **Top Global Matches:** file_cluster_0: 7.692, file_cluster_12: 9.148, file_cluster_15: 9.274
- **Magnitude:** 1212.26 | **LOC:** 2104 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **47** in-repo importer(s); it depends on **34**; blast radius 44.787; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (88.7%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (75.8%), Guard Balance (formerly Safety Score) (54.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `split_space` **(Many-Argument Workhorses)** (Impact: 79.5)
  * `position_panes_in_space` **(Many-Argument Workhorses)** (Impact: 34.7)
  * `adjust_geoms_for_rounding_errors` **(Many-Argument Workhorses)** (Impact: 30.2)
  * `list_available_layouts` **(Defensive Guards)** (Impact: 23.5)
  * `truncate` **(Compute Cores)** (Impact: 22.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 67 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 241
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 296`, Structural Keywords (return/def/void/export) `structural_boundaries: 344`, Calls & Signatures With Arguments `args: 179`, Function Declarations `func_start: 118`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 107`, TODO / Stub Markers `planned_debt: 9`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 162`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 56`, Documentation Blocks `doc: 2`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 44.787
  * `Betweenness (structural):` 0.005719 | `Closeness (structural):` 0.283482
  * `Imports (Out-Degree: 10):` layout_test.rs, crate::data::Direction, crate::data::LayoutInfo, crate::data::LayoutMetadata, crate::data::LayoutParsingError, crate::data::LayoutWithError, crate::downloader::Downloader, crate::home::default_layout_dir...
  * `Imported By (In-Degree: 47):` (Excluded from Brief to save tokens)

### `zellij-utils/src/plugin_api/plugin_command.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 9.916)
- **Top Global Matches:** file_cluster_0: 9.916, file_cluster_10: 10.413, file_cluster_12: 10.438
- **Magnitude:** 1119.6 | **LOC:** 4886 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 87.5%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **270**; blast radius 4.818; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (57.7%), Guard Balance (formerly Safety Score) (48.4%), Connectivity (formerly Api Exposure) (9.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `try_from` **(Many-Argument Workhorses)** (Impact: 584.2)
  * `try_from` **(Many-Argument Workhorses)** (Impact: 152.4)
  * `into` **(Type Conversions)** (Impact: 9.6)
  * `into` **(Type Conversions)** (Impact: 9.6)
  * `key_to_rebind_to_plugin_command_assets` **(State Mutators)** (Impact: 7.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 588`, Structural Keywords (return/def/void/export) `structural_boundaries: 269`, Calls & Signatures With Arguments `args: 276`, Function Declarations `func_start: 85`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 113`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.818
  * `Betweenness (structural):` 0.000488 | `Closeness (structural):` 0.169765
  * `Imports (Out-Degree: 6):` crate::data::BreakPanesToNewTabResponse, crate::data::BreakPanesToTabWithIdResponse, crate::data::BreakPanesToTabWithIndexResponse, crate::data::ConnectToSession, crate::data::DeleteLayoutResponse, crate::data::EditLayoutResponse, crate::data::FloatingPaneCoordinates, crate::data::FocusOrCreateTabResponse...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `zellij-server/src/plugins/zellij_exports.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.283)
- **Top Global Matches:** file_cluster_15: 9.283, file_cluster_10: 9.304, file_cluster_0: 10.12
- **Magnitude:** 1111.56 | **LOC:** 5353 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 84.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **203**; blast radius 1.031; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (72.4%), Guard Balance (formerly Safety Score) (49.8%), Connectivity (formerly Api Exposure) (23.8%)
- **Documentation Coverage:** 99.5516% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `host_run_plugin_command` **(I/O & Config Routines)** (Impact: 66.8)
  * `try_save_layout` **(Many-Argument Workhorses)** (Impact: 20.7)
  * `load_new_plugin` **(Many-Argument Workhorses)** (Impact: 20.2)
  * `translate_plugin_path` **(Defensive Guards)** (Impact: 19.9)
  * `switch_session` **(Many-Argument Workhorses)** (Impact: 18.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 11 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 193`, Structural Keywords (return/def/void/export) `structural_boundaries: 884`, Calls & Signatures With Arguments `args: 609`, Function Declarations `func_start: 218`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 20`, TODO / Stub Markers `planned_debt: 11`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 51`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 50`, Documentation Blocks `doc: 2`, Locks & Synchronization `sync_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.031
  * `Betweenness (structural):` 0.002972 | `Closeness (structural):` 0.053461
  * `Imports (Out-Degree: 28):` crate::ServerInstruction, crate::background_jobs::BackgroundJob, crate::global_async_runtime::get_tokio_runtime, crate::panes::PaneId, crate::plugins::DumpSessionLayoutResponse, crate::plugins::plugin_map::PluginEnv, crate::plugins::wasm_bridge::handle_plugin_crash, crate::pty::ClientTabIndexOrPaneId...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `zellij-server/src/tab/unit/tab_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.314)
- **Top Global Matches:** file_cluster_7: 8.314, file_cluster_12: 10.233, file_cluster_14: 10.346
- **Magnitude:** 993.72 | **LOC:** 15590 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 72.7%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **35**; blast radius 0.709; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Connectivity (formerly Api Exposure) (59.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (46.4%), Debt Markers (formerly Tech Debt) (13.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `close_pane_with_multiple_panes_to_the_left_away_from_screen_edges` **(I/O & Config Routines)** (Impact: 8.0)
  * `close_pane_with_multiple_panes_to_the_right_away_from_screen_edges` **(I/O & Config Routines)** (Impact: 8.0)
  * `create_new_tab_with_layout` **(Many-Argument Workhorses)** (Impact: 7.9)
  * `close_pane_with_multiple_panes_above_it_away_from_screen_edges` **(I/O & Config Routines)** (Impact: 7.0)
  * `close_pane_with_multiple_panes_below_it_away_from_screen_edges` **(I/O & Config Routines)** (Impact: 7.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 891`, Calls & Signatures With Arguments `args: 158`, Function Declarations `func_start: 157`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1632`, Process Exit, Eval & Shell Execution `high_risk_execution: 15`, State Mutation `state_mutation: 28`, FIXME / HACK Markers `fragile_debt: 60`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 149`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 1326`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.709
  * `Betweenness (structural):` 4.9e-05 | `Closeness (structural):` 0.055474
  * `Imports (Out-Degree: 13):` crate::ClientId, crate::os_input_output::AsyncReader, crate::os_input_output::ServerOsApi, crate::pane_groups::PaneGroups, crate::panes::PaneId, crate::panes::sixel::SixelImageStore, crate::screen::CopyOptions, crate::thread_bus::ThreadSenders...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `default-plugins/session-manager/src/ui/components.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.7)
- **Top Global Matches:** file_cluster_4: 6.7, file_cluster_15: 8.635, file_cluster_16: 9.954
- **Magnitude:** 983.28 | **LOC:** 1848 | **CtrlFlow:** 13.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **13**; blast radius 3.188; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (86.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (72.8%), Guard Balance (formerly Safety Score) (53.9%)
- **Documentation Coverage:** 96.1905% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `render_unified_results` **(Many-Argument Workhorses)** (Impact: 166.9)
  * `render_controls_line` **(Many-Argument Workhorses)** (Impact: 54.1)
  * `render_new_session_block` **(Many-Argument Workhorses)** (Impact: 47.0)
  * `render_new_session_folder_prompt` **(Many-Argument Workhorses)** (Impact: 36.0)
  * `rebuild` **(Many-Argument Workhorses)** (Impact: 34.6)
    * *Intent:* /// Rebuild the cache from the current `unified_results`.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 178
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 206`, Structural Keywords (return/def/void/export) `structural_boundaries: 353`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* State Mutation `state_mutation: 72`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 88`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 18`, Test Assertions `test: 12`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.188
  * `Betweenness (structural):` 0.000448 | `Closeness (structural):` 0.01023
  * `Imports (Out-Degree: 7):` crate::ActiveScreen, crate::NewSessionInfo, crate::single_screen::UnifiedSearchResult, crate::ui::PaneUiInfo, crate::ui::SessionUiInfo, crate::ui::TabUiInfo, humantime::format_duration, self::*...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `zellij-utils/assets/prost_ipc/client_server_contract.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.049)
- **Top Global Matches:** file_cluster_0: 7.049, file_cluster_13: 8.015, file_cluster_2: 9.482
- **Magnitude:** 974.18 | **LOC:** 3175 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 89.3%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (94.3%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.8%), Complexity Load (formerly Cognitive Load) (2.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `as_str_name` **(I/O & Config Routines)** (Impact: 4.3)
    * *Intent:* /// String value of the enum field names used in the ProtoBuf definition. /// /// The values are not...
  * `from_str_name` **(I/O & Config Routines)** (Impact: 4.3)
    * *Intent:* /// Creates an enum from field names used in the ProtoBuf definition.
  * `as_str_name` **(State Mutators)** (Impact: 3.9)
    * *Intent:* /// String value of the enum field names used in the ProtoBuf definition. /// /// The values are not...
  * `from_str_name` **(State Mutators)** (Impact: 3.9)
    * *Intent:* /// Creates an enum from field names used in the ProtoBuf definition.
  * `as_str_name` **(State Mutators)** (Impact: 3.8)
    * *Intent:* /// String value of the enum field names used in the ProtoBuf definition. /// /// The values are not...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 289`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 257`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 792`
* *Defense:* Documentation Blocks `doc: 144`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.689
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zellij-server/src/output/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.558)
- **Top Global Matches:** file_cluster_4: 7.558, file_cluster_0: 9.526, file_cluster_15: 10.043
- **Magnitude:** 972.5 | **LOC:** 1327 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 87.5%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **26**; blast radius 2.662; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (63.7%), Guard Balance (formerly Safety Score) (57.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `remove_covered_sixel_parts` **(Many-Argument Workhorses)** (Impact: 97.4)
  * `serialize_chunks` **(Many-Argument Workhorses)** (Impact: 73.1)
  * `remove_covered_parts` **(Many-Argument Workhorses)** (Impact: 39.2)
  * `serialize_chunks_with_newlines` **(Many-Argument Workhorses)** (Impact: 34.8)
  * `serialize_with_size` **(Many-Argument Workhorses)** (Impact: 34.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 74 instances
* *State Mutation (weighted view):* 257
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 172`, Structural Keywords (return/def/void/export) `structural_boundaries: 304`, Calls & Signatures With Arguments `args: 83`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 109`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 68`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 1`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.662
  * `Betweenness (structural):` 0.0061 | `Closeness (structural):` 0.088389
  * `Imports (Out-Degree: 11):` unit, crate::ClientId, crate::panes::DEFAULT_STYLES, crate::panes::EMPTY_TERMINAL_CHARACTER, crate::panes::LinkHandler, crate::panes::PaneId, crate::panes::Row, crate::panes::Selection...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `zellij-server/src/pty.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.388)
- **Top Global Matches:** file_cluster_6: 8.388, file_cluster_4: 9.385, file_cluster_0: 16.058
- **Magnitude:** 951.42 | **LOC:** 2262 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 64.3%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **47**; blast radius 1.22; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (51.4%), Guard Balance (formerly Safety Score) (49.3%), Mutation Surface (formerly State Flux) (49.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `spawn_terminals_for_layout` **(Many-Argument Workhorses)** (Impact: 165.8)
  * `pty_thread_main` **(Many-Argument Workhorses)** (Impact: 146.9)
  * `spawn_terminals_for_layout_override` **(Many-Argument Workhorses)** (Impact: 113.2)
  * `apply_run_instruction` **(Many-Argument Workhorses)** (Impact: 70.9)
  * `spawn_terminal` **(Many-Argument Workhorses)** (Impact: 30.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 39 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 127
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 245`, Structural Keywords (return/def/void/export) `structural_boundaries: 336`, Calls & Signatures With Arguments `args: 122`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 49`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 29`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 79`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.22
  * `Betweenness (structural):` 0.000731 | `Closeness (structural):` 0.067301
  * `Imports (Out-Degree: 17):` crate::ClientId, crate::ServerInstruction, crate::background_jobs::BackgroundJob, crate::background_jobs::write_session_state_to_disk, crate::global_async_runtime::get_tokio_runtime, crate::os_input_output::AsyncReader, crate::os_input_output::NullAsyncReader, crate::panes::PaneId...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `zellij-server/src/panes/tiled_panes/stacked_panes.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.2)
- **Top Global Matches:** file_cluster_4: 8.2, file_cluster_9: 8.81, file_cluster_15: 9.807
- **Magnitude:** 945.82 | **LOC:** 1234 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 0.894; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.4%), Connectivity (formerly Api Exposure) (53.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `combine_horizontally_aligned_panes_to_stack` **(Many-Argument Workhorses)** (Impact: 35.9)
  * `expand_pane` **(Compute Cores)** (Impact: 34.2)
  * `combine_vertically_aligned_panes_to_stack` **(Many-Argument Workhorses)** (Impact: 33.8)
  * `fill_space_over_visible_stacked_pane` **(Compute Cores)** (Impact: 26.5)
  * `resize_panes_in_stack` **(Many-Argument Workhorses)** (Impact: 24.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 84 instances
* *State Mutation (weighted view):* 296
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 242`, Structural Keywords (return/def/void/export) `structural_boundaries: 399`, Calls & Signatures With Arguments `args: 115`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 128`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.894
  * `Betweenness (structural):` 0.000466 | `Closeness (structural):` 0.048212
  * `Imports (Out-Degree: 5):` stacked_panes_tests.rs, crate::panes::PaneId, crate::tab::MIN_TERMINAL_HEIGHT, crate::tab::Pane, std::cell::RefCell, std::collections::HashMap, std::collections::HashSet, std::rc::Rc...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `default-plugins/session-manager/src/main.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.521)
- **Top Global Matches:** file_cluster_6: 5.521, file_cluster_4: 12.284, file_cluster_8: 12.434
- **Magnitude:** 944.9 | **LOC:** 1309 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **27**; blast radius 0.99; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.5%), Complexity Load (formerly Cognitive Load) (53.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_selection` **(Compute Cores)** (Impact: 104.9)
  * `render` **(Many-Argument Workhorses)** (Impact: 99.7)
  * `handle_single_screen_search_key` **(Many-Argument Workhorses)** (Impact: 87.7)
  * `handle_attach_to_session` **(Many-Argument Workhorses)** (Impact: 83.3)
  * `handle_resurrect_session_key` **(Compute Cores)** (Impact: 28.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 108 instances
* *State Mutation (weighted view):* 350
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 271`, Structural Keywords (return/def/void/export) `structural_boundaries: 172`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 134`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.99
  * `Betweenness (structural):` 0.000179 | `Closeness (structural):` 0.005846
  * `Imports (Out-Degree: 11):` new_session_info, resurrectable_sessions, session_list, single_screen, ui, new_session_info::NewSessionInfo, resurrectable_sessions::ResurrectableSessions, session_list::SessionList...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zellij-utils/src/input/actions.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.518)
- **Top Global Matches:** file_cluster_12: 8.518, file_cluster_5: 9.486, file_cluster_7: 10.667
- **Magnitude:** 920.98 | **LOC:** 3874 | **CtrlFlow:** 7.3% | **Authorship Centralization:** 85.7%
- **Blast Radius:** changing it is visible to **38** in-repo importer(s); it depends on **43**; blast radius 11.238; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (68.7%), Connectivity (formerly Api Exposure) (63.0%), Guard Balance (formerly Safety Score) (53.4%), Mutation Surface (formerly State Flux) (12.2%)
- **Documentation Coverage:** 98.9474% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `actions_from_cli` **(Many-Argument Workhorses)** (Impact: 443.4)
  * `suggest_key_fix` **(Compute Cores)** (Impact: 12.6)
  * `populate_originating_plugin` **(Compute Cores)** (Impact: 10.3)
  * `test_send_keys_multiple_keys` **(Annotated & Test Methods)** (Impact: 4.1)
  * `test_new_pane_tiled_with_tab_id` **(Annotated & Test Methods)** (Impact: 4.1)
    * *Intent:* // Tab-targeting for pane creation commands
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 259`, Structural Keywords (return/def/void/export) `structural_boundaries: 494`, Calls & Signatures With Arguments `args: 263`, Function Declarations `func_start: 99`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 86`, Process Exit, Eval & Shell Execution `high_risk_execution: 54`, State Mutation `state_mutation: 20`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 96`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Documentation Blocks `doc: 74`, Test Assertions `test: 358`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.238
  * `Betweenness (structural):` 0.005365 | `Closeness (structural):` 0.290126
  * `Imports (Out-Degree: 9):` crate::cli::CliAction, crate::data::BareKey, crate::data::CommandOrPlugin, crate::data::Direction, crate::data::FloatingPaneCoordinates, crate::data::InputMode, crate::data::KeyModifier, crate::data::KeyWithModifier...
  * `Imported By (In-Degree: 38):` (Excluded from Brief to save tokens)

### `zellij-server/src/plugins/wasm_bridge.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.672)
- **Top Global Matches:** file_cluster_12: 7.672, file_cluster_5: 7.74, file_cluster_7: 10.213
- **Magnitude:** 919.54 | **LOC:** 2316 | **CtrlFlow:** 9.0% | **Authorship Centralization:** 76.9%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **75**; blast radius 0.849; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (62.6%), Mutation Surface (formerly State Flux) (59.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (58.6%)
- **Documentation Coverage:** 99.0196% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `apply_event_to_plugin` **(Many-Argument Workhorses)** (Impact: 50.2)
  * `load_plugin` **(Many-Argument Workhorses)** (Impact: 45.4)
  * `reconfigure` **(Many-Argument Workhorses)** (Impact: 35.6)
  * `apply_cached_events_and_resizes_for_plugin` **(Many-Argument Workhorses)** (Impact: 34.1)
  * `pipe_messages` **(Many-Argument Workhorses)** (Impact: 32.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 43 instances
* *State Mutation (weighted view):* 150
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 167`, Structural Keywords (return/def/void/export) `structural_boundaries: 441`, Calls & Signatures With Arguments `args: 141`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 66`, State Mutation `state_mutation: 64`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 70`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 3`, Locks & Synchronization `sync_locks: 86`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.849
  * `Betweenness (structural):` 0.000798 | `Closeness (structural):` 0.053677
  * `Imports (Out-Degree: 28):` crate::ClientId, crate::ServerInstruction, crate::background_jobs::BackgroundJob, crate::global_async_runtime::get_tokio_runtime, crate::panes::PaneId, crate::plugins::pipes::PendingPipes, crate::plugins::pipes::PipeStateChange, crate::plugins::pipes::apply_pipe_message_to_plugin...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `default-plugins/multiple-select/src/main.rs` (RUST) | Magnitude: 317.5 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 560), Structural Keywords (return/def/void/export) (structural_boundaries: 131), Variable Declarations (core_var_decl: 73), snake_case Names (design_snake_case: 71)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `zellij-client/src/old_config_converter/unit/convert_config_tests.rs` (RUST) | Magnitude: 48.36 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Variable Declarations (core_var_decl: 32), snake_case Names (design_snake_case: 32)
- `zellij-client/assets/modals.js` (JAVASCRIPT) | Magnitude: 26.85 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 500), State Mutation (state_mutation: 69), Variable Declarations (core_var_decl: 64), camelCase Names (design_camel_case: 43)
- `zellij-client/src/old_config_converter/unit/convert_layout_tests.rs` (RUST) | Magnitude: 60.56 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 114), Structural Keywords (return/def/void/export) (structural_boundaries: 74), Variable Declarations (core_var_decl: 40), snake_case Names (design_snake_case: 40)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `zellij-server/src/panes/tiled_panes/unit/stacked_panes_tests.rs` (RUST) | Magnitude: 277.7 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1096), Structural Keywords (return/def/void/export) (structural_boundaries: 188), Calls & Signatures With Arguments (args: 102), Function Declarations (func_start: 74)
- `zellij-utils/src/input/unit/keybinds_test.rs` (RUST) | Magnitude: 83.44 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 520), Structural Keywords (return/def/void/export) (structural_boundaries: 83), Variable Declarations (core_var_decl: 77), snake_case Names (design_snake_case: 77)
- `zellij-server/src/plugins/wasm_bridge.rs` (RUST) | Magnitude: 919.54 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2071), Structural Keywords (return/def/void/export) (structural_boundaries: 441), Variable Declarations (core_var_decl: 225), snake_case Names (design_snake_case: 176)
- `zellij-server/src/panes/search.rs` (RUST) | Magnitude: 499.42 | Delta: **0.142** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 504), Structural Keywords (return/def/void/export) (structural_boundaries: 127), Branches & Conditionals (branch: 103), Variable Declarations (core_var_decl: 65)
- `default-plugins/link/src/main.rs` (RUST) | Magnitude: 248.48 | Delta: **0.146** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 349), Structural Keywords (return/def/void/export) (structural_boundaries: 97), Branches & Conditionals (branch: 59), Variable Declarations (core_var_decl: 51)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `zellij-server/src/pane_groups.rs` (RUST) | Magnitude: 175.26 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 409), Structural Keywords (return/def/void/export) (structural_boundaries: 155), Variable Declarations (core_var_decl: 112), snake_case Names (design_snake_case: 91)
- `zellij-utils/assets/prost/api.input_mode.rs` (RUST) | Magnitude: 13.76 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Documentation Blocks (doc: 21), Variable Declarations (core_var_decl: 15), PascalCase Names (design_pascal_case: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `zellij-server/src/plugins/zellij_exports.rs` (RUST) | Magnitude: 1111.56 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4223), Structural Keywords (return/def/void/export) (structural_boundaries: 884), Variable Declarations (core_var_decl: 712), Calls & Signatures With Arguments (args: 609)
- `default-plugins/share/src/ui_components.rs` (RUST) | Magnitude: 306.56 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 483), Structural Keywords (return/def/void/export) (structural_boundaries: 87), Variable Declarations (core_var_decl: 70), snake_case Names (design_snake_case: 69)
- `default-plugins/layout-manager/src/ui/layout_table.rs` (RUST) | Magnitude: 256.8 | Delta: **0.127** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 363), Structural Keywords (return/def/void/export) (structural_boundaries: 86), Branches & Conditionals (branch: 63), Variable Declarations (core_var_decl: 63)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `zellij-utils/src/home_unix.rs` (RUST) | Magnitude: 9.06 | Delta: **0.134** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `default-plugins/status-bar/src/tip/mod.rs` (RUST) | Magnitude: 24.24 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Public / Exported Surface (api: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 3), Imports & Includes (import: 2)
- `zellij-server/src/panes/mod.rs` (RUST) | Magnitude: 35.48 | Delta: **0.17** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 24), Public / Exported Surface (api: 20), Imports & Includes (import: 11), Private Scope (private/static/_name) (encapsulation: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `zellij-tile/src/prelude.rs` (RUST) | Magnitude: 19.12 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Public / Exported Surface (api: 6), Imports & Includes (import: 6)
- `.github/workflows/release.yml` (YAML) | Magnitude: 117.56 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 365), Branches & Conditionals (branch: 44), Calls & Signatures With Arguments (args: 44), Function Declarations (func_start: 26)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `zellij-client/src/old_config_converter/old_layout.rs` (RUST) | Magnitude: 345.42 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 435), Structural Keywords (return/def/void/export) (structural_boundaries: 74), Branches & Conditionals (branch: 56), State Mutation (state_mutation: 51)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `zellij-server/src/panes/link_handler.rs` (RUST) | Magnitude: 47.46 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 107), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Variable Declarations (core_var_decl: 19), snake_case Names (design_snake_case: 18)
- `src/tests/e2e/remote_runner.rs` (RUST) | Magnitude: 368.14 | Delta: **0.147** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 923), Structural Keywords (return/def/void/export) (structural_boundaries: 283), Variable Declarations (core_var_decl: 150), snake_case Names (design_snake_case: 148)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `zellij-server/src/tab/mod.rs` -> Churn: **74.83%** | Cog Load: 16.8561% | Debt: 97.5406%
- `zellij-server/src/panes/grid.rs` -> Churn: **67.66%** | Cog Load: 56.6171% | Debt: 10.2919%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `zellij-server/src/screen.rs` -> **Aram Drevekenin** (87.5% isolated ownership) | Magnitude: 4821.12
- `zellij-server/src/panes/grid.rs` -> **Aram Drevekenin** (85.0% isolated ownership) | Magnitude: 3474.12
- `zellij-server/src/tab/mod.rs` -> **Aram Drevekenin** (92.9% isolated ownership) | Magnitude: 3389.1
- `zellij-utils/src/kdl/mod.rs` -> **Aram Drevekenin** (81.0% isolated ownership) | Magnitude: 2959.8
- `zellij-server/src/plugins/unit/plugin_tests.rs` -> **Aram Drevekenin** (100.0% isolated ownership) | Magnitude: 1788.2

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `zellij-utils/src/data.rs` -> **Severity: 1.884** (Bridge: 0.0544 * Flux: 34.6226%)
- `zellij-server/src/panes/terminal_pane.rs` -> **Severity: 0.876** (Bridge: 0.0123 * Flux: 71.1419%)
- `zellij-server/src/panes/grid.rs` -> **Severity: 0.696** (Bridge: 0.007 * Flux: 99.907%)
- `zellij-server/src/tab/mod.rs` -> **Severity: 0.662** (Bridge: 0.0135 * Flux: 48.9745%)
- `zellij-server/src/output/mod.rs` -> **Severity: 0.608** (Bridge: 0.0061 * Flux: 99.7507%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `zellij-utils/src/data.rs` -> **Severity: 20.403** (Embedded: 0.4004 * Error Risk: 50.9587%)
- `zellij-utils/src/errors.rs` -> **Severity: 16.812** (Embedded: 0.3417 * Error Risk: 49.2052%)
- `zellij-utils/src/input/actions.rs` -> **Severity: 15.494** (Embedded: 0.2901 * Error Risk: 53.4053%)
- `zellij-utils/src/pane_size.rs` -> **Severity: 15.431** (Embedded: 0.2873 * Error Risk: 53.7063%)
- `zellij-utils/src/input/layout.rs` -> **Severity: 15.327** (Embedded: 0.2835 * Error Risk: 54.0676%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `zellij-utils/src/data.rs` -> **Severity: 8622.08** (Blast Radius: 89.057 * Doc Risk: 96.8153%)
- `zellij-utils/src/input/layout.rs` -> **Severity: 4478.7** (Blast Radius: 44.787 * Doc Risk: 100.0%)
- `zellij-utils/src/channels.rs` -> **Severity: 3459.65** (Blast Radius: 69.193 * Doc Risk: 50.0%)
- `zellij-utils/src/errors.rs` -> **Severity: 2528.897** (Blast Radius: 78.166 * Doc Risk: 32.3529%)
- `zellij-utils/src/consts.rs` -> **Severity: 1913.177** (Blast Radius: 31.215 * Doc Risk: 61.2903%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 396 literal sites + 207 sites through wrappers = 603

- `object_to_stdout` (function, debug_prints, primitive): 195 call sites in 1 files -- `zellij-tile/src/shim.rs`
- `print_text` (function, debug_prints, primitive): 4 call sites in 1 files -- `zellij-tile/src/ui_components/text.rs`
- `render_text_with_underline` (function, debug_prints, primitive): 3 call sites in 2 files -- `default-plugins/share/src/ui_components.rs`
- `render_search_term` (function, debug_prints, primitive): 2 call sites in 1 files -- `default-plugins/strider/src/shared.rs`
- `print_conversion_title_message` (function, debug_prints, primitive): 1 call sites in 1 files -- `zellij-client/src/old_config_converter/convert_old_yaml_files.rs`
- `print_converting_config_message` (function, debug_prints, primitive): 1 call sites in 1 files -- `zellij-client/src/old_config_converter/convert_old_yaml_files.rs`
- `status` (function, debug_prints, primitive): 1 call sites in 1 files -- `xtask/src/main.rs`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 58152 call pairs -- scoped 30.0%, unique 0.0%, ambiguous 13.9%, external 56.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 57944 | 30.0% | 0.0% | 13.9% | 56.0% |
| javascript | 179 | 25.7% | 0.0% | 2.8% | 71.5% |
| shell | 29 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 295 source files by call graph, 0 headers by include count, 88 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `zellij-server/src/panes/terminal_character.rs` | 141 (+3 possible) | 809 | 1185 |
| `zellij-utils/src/kdl/mod.rs` | 137 (+2 possible) | 661 | 1325 |
| `zellij-server/src/panes/active_panes.rs` | 107 (+17 possible) | 686 | 607 |
| `zellij-utils/src/data.rs` | 100 (+33 possible) | 421 | 480 |
| `zellij-server/src/panes/grid.rs` | 93 (+11 possible) | 365 | 443 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| serde | 33 | 71 | 0 |
| tokio | 24 | 36 | 0 |
| ansi_term | 19 | 79 | 0 |
| unicode_width | 18 | 21 | 0 |
| anyhow | 17 | 25 | 0 |
| insta | 16 | 16 | 0 |
| interprocess | 13 | 23 | 0 |
| uuid | 12 | 12 | 0 |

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
