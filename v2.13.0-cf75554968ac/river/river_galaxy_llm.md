# ARCHITECTURAL_BRIEF: river
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/ifreund/river.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 70 analyzed artifact(s), 11165 LOC.
- **Load-bearing artifact:** `river/util.zig` -- 44 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `river/Seat.zig` -- pulls in 27 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `river/Window.zig` at magnitude 623.64 (structural weight, not risk).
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
| Total Artifacts | 87 |
| Analyzed Artifacts (Scanned) | 70 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 17 |
| Total LOC | 11165 |
| Volatility Index | 0.1 |
| % Scanned of codebase = | 80.5% |
| Dominant Lang | ZIG |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2444 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3526 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 66.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.605 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 3 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| ZIG | 54 | 11137 | 77.1% |
| XML | 11 | 0 | 15.7% |
| MARKDOWN | 4 | 0 | 5.7% |
| C | 1 | 28 | 1.4% |

## 4.1 SOURCE ENCODINGS
All 70 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 40%, Data / Markup / Trivial 21%, State Mutators Files 20%, Large Core Modules (3) 7%, Type Conversions Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 66 | 94.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 4 | 5.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 17*

**Composition by Extension & Reason:**
- `.yml`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.txt`: 4x Excluded (ignored directory: LICENSES)
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.desktop`: 1x Excluded (Unsupported Extension: '.desktop')
- `.scd`: 1x Excluded (Unsupported Extension: '.scd')
- `.xml`: 1x Excluded (Static Asset Blob without Intent: 1855 LOC)
- `.zon`: 1x Statistical Anomaly (Z-Score: -6.41 < -4.75)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 35.3 | 10.0 | 9.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 41.9 | 48.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 37.8 | 3.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 14.2 | 2.5 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 80.8 | 31.5 | 34.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 14.7 | 0.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 47.3 | 43.2 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 4.0 | 2.3 | 2.0 | 4.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 8.3 | 100.0 | 31.5 | 23.1 | 8.3 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 71.4 | 87.5 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 230 | 36 | 8 | `river/Cursor.zig` |
| cleanup | 320 | 50 | 10 | `river/Server.zig` |
| guards | 1152 | 54 | 45 | `river/Seat.zig` |
| danger | 441 | 50 | 18 | `river/LibinputDevice.zig` |
| concurrency | 32 | 4 | 0 | `river/LockManager.zig` |
| connectivity | 295 | 55 | 9 | `river/Window.zig` |
| io | 13 | 9 | 1 | `river/main.zig` |
| crypto | 0 | 0 | 0 | - |
| ipc | 8 | 8 | 1 | `river/Cursor.zig` |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 46 | 41 | 1 | `river/process.zig` |
| tests | 14 | 2 | 0 | `common/slotmap.zig` |
| docs | 345 | 34 | 15 | `common/deque.zig` |
| debt | 32 | 18 | 2 | `river/KeyboardGroup.zig` |
| mutation | 2133 | 55 | 72 | `river/Window.zig` |
| dead_code | 1 | 1 | 0 | `river/wlroots_log_wrapper.c` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 96 | 16 | 6 | `river/Cursor.zig` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.6667**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.8**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `river/main.zig` (Hits: 5)
- `build.zig` (Hits: 1)
- `river/Cursor.zig` (Hits: 1)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **util.zig** (`river/util.zig`) — 44 inbound connections
2. **main.zig** (`river/main.zig`) — 42 inbound connections
3. **Seat.zig** (`river/Seat.zig`) — 21 inbound connections
4. **SceneNodeData.zig** (`river/SceneNodeData.zig`) — 15 inbound connections
5. **Output.zig** (`river/Output.zig`) — 14 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **Seat.zig** (`river/Seat.zig`) — 27 outbound dependencies
2. **Server.zig** (`river/Server.zig`) — 25 outbound dependencies
3. **Cursor.zig** (`river/Cursor.zig`) — 18 outbound dependencies
4. **Window.zig** (`river/Window.zig`) — 15 outbound dependencies
5. **InputManager.zig** (`river/InputManager.zig`) — 12 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `handleRequest` **(Many-Argument Workhorses)** (@ `river/LibinputDevice.zig`) -> Impact: **198.5** | LOC: 330
- `handleRequest` **(Many-Argument Workhorses)** (@ `river/Window.zig`) -> Impact: **84.3** | LOC: 167
- `createObject` **(Many-Argument Workhorses)** (@ `river/LibinputDevice.zig`) -> Impact: **63.7** | LOC: 130
- `manageStart` **(Defensive Guards)** (@ `river/Window.zig`) -> Impact: **62.6** | LOC: 149
  * *Intent:* /// Send dirty state as part of a manage sequence.
- `allowlist` **(Compute Cores)** (@ `river/Server.zig`) -> Impact: **57.9** | LOC: 49
  * *Intent:* /// Returns true if the global is allowlisted for security contexts
- `commitOutputState` **(Defensive Guards)** (@ `river/OutputManager.zig`) -> Impact: **51.2** | LOC: 147
- `manageStart` **(Defensive Guards)** (@ `river/Seat.zig`) -> Impact: **49.8** | LOC: 147
- `Deque` **(Compute Cores)** (@ `common/deque.zig`) -> Impact: **46.4** | LOC: 250
  * *Intent:* /// A contiguous, growable, double-ended queue. /// /// Pushing/popping items from either end of the queue is O(1).
- `handleKey` **(Many-Argument Workhorses)** (@ `river/KeyboardGroup.zig`) -> Impact: **44.9** | LOC: 101
- `blocklist` **(Compute Cores)** (@ `river/Server.zig`) -> Impact: **44.7** | LOC: 27
  * *Intent:* /// Returns true if the global is blocked for security contexts

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `river` | 51 | 5237.5 | 12.14% | 4.4% |
| `common` | 3 | 344.06 | 10.05% | 7.47% |
| `__monolith__` | 5 | 54.64 | 1.78% | 0.0% |
| `protocol` | 5 | 52.6 | 0.0% | 0.0% |
| `logo` | 3 | 31.56 | 0.0% | 0.0% |
| `protocol/upstream` | 3 | 31.56 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `river/wlroots_log_wrapper.c` -> **37.7541%** Exposure
- `river/Keyboard.zig` -> **18.5489%** Exposure
- `river/IdleInhibitManager.zig` -> **18.2426%** Exposure
- `river/KeyboardGroup.zig` -> **16.8487%** Exposure
- `river/XdgPopup.zig` -> **13.3879%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `common/deque.zig` -> **100.0%** Exposure
- `river/Window.zig` -> **99.8502%** Exposure
- `river/Keyboard.zig` -> **99.6869%** Exposure
- `river/XdgToplevel.zig` -> **99.5891%** Exposure
- `river/Decoration.zig` -> **98.9199%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `river/wlroots_log_wrapper.c` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `446` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `river/Window.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.713)
- **Top Global Matches:** file_cluster_4: 7.713, file_cluster_6: 10.032, file_cluster_12: 12.037
- **Magnitude:** 623.64 | **LOC:** 1212 | **CtrlFlow:** 16.4% | **Authorship Centralization:** 84.2%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **15**; blast radius 28.804; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Mutation Surface (formerly State Flux) (99.9%), Connectivity (formerly Api Exposure) (74.5%), Guard Balance (formerly Safety Score) (54.7%)
- **Documentation Coverage:** 70.1754% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleRequest` **(Many-Argument Workhorses)** (Impact: 84.3)
  * `manageStart` **(Defensive Guards)** (Impact: 62.6)
    * *Intent:* /// Send dirty state as part of a manage sequence.
  * `manageFinish` **(Compute Cores)** (Impact: 29.8)
    * *Intent:* /// Applies window management state from the window manager and sends a configure /// to the window ...
  * `renderStart` **(Defensive Guards)** (Impact: 23.4)
  * `applySurfaceClip` **(Many-Argument Workhorses)** (Impact: 19.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 66 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 223
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 141`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 91`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 32`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 97`, Documentation Blocks `doc: 50`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 28.804
  * `Betweenness (structural):` 0.062661 | `Closeness (structural):` 0.347455
  * `Imports (Out-Degree: 11):` Decoration.zig, Output.zig, Scene.zig, SceneNodeData.zig, Seat.zig, WmNode.zig, XdgToplevel.zig, XwaylandWindow.zig...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `river/Seat.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.225)
- **Top Global Matches:** file_cluster_12: 7.225, file_cluster_4: 9.392, file_cluster_7: 9.645
- **Magnitude:** 427.0 | **LOC:** 1035 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 92.9%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **27**; blast radius 43.404; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (85.0%), Connectivity (formerly Api Exposure) (80.8%), Guard Balance (formerly Safety Score) (48.8%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `manageStart` **(Defensive Guards)** (Impact: 49.8)
  * `handleRequest` **(Defensive Guards)** (Impact: 23.1)
  * `manageFinish` **(Defensive Guards)** (Impact: 22.9)
  * `matchXkbBinding` **(Many-Argument Workhorses)** (Impact: 22.7)
    * *Intent:* /// Handle any user-defined mapping for passed keycode, modifiers and keyboard state /// Returns tru...
  * `focus` **(Defensive Guards)** (Impact: 21.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 103
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 43`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 98`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 43.404
  * `Betweenness (structural):` 0.185478 | `Closeness (structural):` 0.377857
  * `Imports (Out-Degree: 22):` Cursor.zig, DragIcon.zig, InputDevice.zig, InputManager.zig, InputRelay.zig, Keyboard.zig, KeyboardGroup.zig, LayerShellSeat.zig...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `river/Cursor.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.161)
- **Top Global Matches:** file_cluster_12: 7.161, file_cluster_7: 9.398, file_cluster_5: 10.072
- **Magnitude:** 321.4 | **LOC:** 928 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **18**; blast radius 9.183; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (80.0%), Mutation Surface (formerly State Flux) (73.4%), Guard Balance (formerly Safety Score) (50.3%), Connectivity (formerly Api Exposure) (45.8%)
- **Documentation Coverage:** 94.3396% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processButton` **(Many-Argument Workhorses)** (Impact: 36.4)
  * `handleRequestSetCursor` **(Defensive Guards)** (Impact: 17.4)
  * `processMotionRelative` **(Many-Argument Workhorses)** (Impact: 16.8)
  * `updateHovered` **(Defensive Guards)** (Impact: 16.0)
  * `setTheme` **(Defensive Guards)** (Impact: 13.6)
    * *Intent:* /// Set the cursor theme for the given seat, as well as the xwayland theme if /// this is the defaul...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 28`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 12`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Documentation Blocks `doc: 26`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.183
  * `Betweenness (structural):` 0.008544 | `Closeness (structural):` 0.247775
  * `Imports (Out-Degree: 14):` DragIcon.zig, InputDevice.zig, LockSurface.zig, Output.zig, PointerBinding.zig, PointerConstraint.zig, Scene.zig, Seat.zig...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `river/LibinputDevice.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 13.438)
- **Top Global Matches:** file_cluster_8: 13.438, file_cluster_6: 14.231, file_cluster_4: 20.806
- **Magnitude:** 301.2 | **LOC:** 550 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 9.064; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (79.1%), Connectivity (formerly Api Exposure) (34.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (30.3%), Complexity Load (formerly Cognitive Load) (16.1%)
- **Documentation Coverage:** 84.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleRequest` **(Many-Argument Workhorses)** (Impact: 198.5)
  * `createObject` **(Many-Argument Workhorses)** (Impact: 63.7)
  * `send` **(Compute Cores)** (Impact: 5.6)
  * `handleRequestInert` **(State Mutators)** (Impact: 4.3)
  * `init` **(Defensive Guards)** (Impact: 4.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 127`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 52`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 70`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.064
  * `Betweenness (structural):` 0.004296 | `Closeness (structural):` 0.209921
  * `Imports (Out-Degree: 5):` InputDevice.zig, LibinputAccelConfig.zig, c.zig, main.zig, std, util.zig, wayland, wlroots
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `river/Server.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.095)
- **Top Global Matches:** file_cluster_4: 10.095, file_cluster_6: 10.178, file_cluster_12: 14.262
- **Magnitude:** 239.32 | **LOC:** 573 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 87.5%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **25**; blast radius 21.255; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (94.6%), Guard Balance (formerly Safety Score) (41.1%), Mutation Surface (formerly State Flux) (35.3%), Connectivity (formerly Api Exposure) (24.8%)
- **Documentation Coverage:** 63.1579% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `allowlist` **(Compute Cores)** (Impact: 57.9)
    * *Intent:* /// Returns true if the global is allowlisted for security contexts
  * `blocklist` **(Compute Cores)** (Impact: 44.7)
    * *Intent:* /// Returns true if the global is blocked for security contexts
  * `init` **(Defensive Guards)** (Impact: 20.1)
  * `handleRequestSetCursorShape` **(Defensive Guards)** (Impact: 15.6)
  * `globalFilter` **(Defensive Guards)** (Impact: 15.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 10`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 3`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 77`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 21.255
  * `Betweenness (structural):` 0.15832 | `Closeness (structural):` 0.321581
  * `Imports (Out-Degree: 21):` IdleInhibitManager.zig, InputManager.zig, LayerShell.zig, LibinputConfig.zig, LockManager.zig, Output.zig, OutputManager.zig, Scene.zig...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `river/WindowManager.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.485)
- **Top Global Matches:** file_cluster_12: 7.485, file_cluster_4: 8.082, file_cluster_15: 9.327
- **Magnitude:** 238.96 | **LOC:** 563 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 90.9%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 6.537; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (72.4%), Guard Balance (formerly Safety Score) (51.1%), Connectivity (formerly Api Exposure) (43.1%)
- **Documentation Coverage:** 97.0588% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `renderFinish` **(Defensive Guards)** (Impact: 32.2)
    * *Intent:* /// Finish the update sequence and drop stashed buffers. This means that /// the next frame drawn wi...
  * `manageStart` **(Defensive Guards)** (Impact: 16.5)
  * `manageFinish` **(Defensive Guards)** (Impact: 11.7)
  * `renderStart` **(Defensive Guards)** (Impact: 11.1)
  * `handleRequest` **(Many-Argument Workhorses)** (Impact: 10.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 27`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.537
  * `Betweenness (structural):` 0.001381 | `Closeness (structural):` 0.219048
  * `Imports (Out-Degree: 9):` Output.zig, Scene.zig, Seat.zig, ShellSurface.zig, Window.zig, WmNode.zig, main.zig, slotmap...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `river/Output.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.008)
- **Top Global Matches:** file_cluster_4: 8.008, file_cluster_6: 8.441, file_cluster_12: 13.885
- **Magnitude:** 230.42 | **LOC:** 549 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **9**; blast radius 26.968; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.8%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (63.2%), Connectivity (formerly Api Exposure) (56.3%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `manageStart` **(Defensive Guards)** (Impact: 28.2)
  * `renderAndCommit` **(Compute Cores)** (Impact: 25.8)
  * `create` **(Defensive Guards)** (Impact: 14.6)
  * `handleDestroy` **(Many-Argument Workhorses)** (Impact: 10.6)
  * `handlePresent` **(Compute Cores)** (Impact: 10.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 20 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 33`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 9`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 28`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 26.968
  * `Betweenness (structural):` 0.016991 | `Closeness (structural):` 0.339647
  * `Imports (Out-Degree: 6):` LayerShellOutput.zig, LockSurface.zig, SceneNodeData.zig, Window.zig, main.zig, std, util.zig, wayland...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `common/deque.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.427)
- **Top Global Matches:** file_cluster_12: 7.427, file_cluster_4: 7.655, file_cluster_15: 8.03
- **Magnitude:** 214.74 | **LOC:** 435 | **CtrlFlow:** 10.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 7.354; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (58.7%), Guard Balance (formerly Safety Score) (35.3%)
- **Documentation Coverage:** 6.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Deque` **(Compute Cores)** (Impact: 46.4)
    * *Intent:* /// A contiguous, growable, double-ended queue. /// /// Pushing/popping items from either end of the...
  * `ensureTotalCapacityPrecise` **(Many-Argument Workhorses)** (Impact: 21.8)
    * *Intent:* /// If the current capacity is less than `new_capacity`, this function will /// modify the deque so ...
  * `fuzzAgainstArrayList` **(Defensive Guards)** (Impact: 19.3)
  * `bufferIndex` **(Compute Cores)** (Impact: 5.6)
    * *Intent:* /// Returns the index in `buffer` where the element at the given /// index in the logical deque is s...
  * `growCapacity` **(Compute Cores)** (Impact: 5.5)
    * *Intent:* /// Called when memory growth is necessary. Returns a capacity larger than /// minimum that grows su...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 62`, Documentation Blocks `doc: 68`, Test Assertions `test: 5`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.354
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.248481
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `river/OutputManager.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.204)
- **Top Global Matches:** file_cluster_4: 9.204, file_cluster_12: 11.107, file_cluster_7: 12.432
- **Magnitude:** 214.32 | **LOC:** 455 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 6.537; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (57.4%), Guard Balance (formerly Safety Score) (53.7%), Connectivity (formerly Api Exposure) (33.3%)
- **Documentation Coverage:** 70.5882% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `commitOutputState` **(Defensive Guards)** (Impact: 51.2)
  * `validateConfigCoordinates` **(Compute Cores)** (Impact: 19.9)
  * `handleManagerApply` **(Many-Argument Workhorses)** (Impact: 15.6)
  * `handlePowerManagerSetMode` **(Type Conversions)** (Impact: 13.3)
  * `autoLayout` **(Defensive Guards)** (Impact: 9.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 59
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.537
  * `Betweenness (structural):` 0.00092 | `Closeness (structural):` 0.219048
  * `Imports (Out-Degree: 8):` DragIcon.zig, LockSurface.zig, Output.zig, SceneNodeData.zig, Window.zig, XwaylandOverrideRedirect.zig, build_options, main.zig...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `river/XdgToplevel.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.389)
- **Top Global Matches:** file_cluster_7: 9.389, file_cluster_12: 9.415, file_cluster_5: 10.914
- **Magnitude:** 210.0 | **LOC:** 475 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 10.993; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (46.3%)
- **Documentation Coverage:** 77.2727% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `configure` **(Compute Cores)** (Impact: 28.6)
    * *Intent:* /// Send a configure event, return true if the configure should be tracked /// and current surfaces ...
  * `handleCommit` **(Type Conversions)** (Impact: 22.5)
  * `needsConfigure` **(Compute Cores)** (Impact: 20.7)
  * `handleRequestFullscreen` **(Type Conversions)** (Impact: 7.8)
  * `handleAckConfigure` **(Defensive Guards)** (Impact: 7.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 32`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 12`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.993
  * `Betweenness (structural):` 0.010342 | `Closeness (structural):` 0.249823
  * `Imports (Out-Degree: 7):` Output.zig, Seat.zig, Window.zig, XdgDecoration.zig, XdgPopup.zig, main.zig, std, util.zig...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `river/KeyboardGroup.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.754)
- **Top Global Matches:** file_cluster_4: 5.754, file_cluster_12: 9.711, file_cluster_15: 9.806
- **Magnitude:** 173.74 | **LOC:** 442 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 10.231; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (76.9%), Mutation Surface (formerly State Flux) (62.0%), Guard Balance (formerly Safety Score) (47.1%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleKey` **(Many-Argument Workhorses)** (Impact: 44.9)
  * `match` **(Compute Cores)** (Impact: 17.0)
  * `processKey` **(Compute Cores)** (Impact: 15.5)
  * `unref` **(Many-Argument Workhorses)** (Impact: 10.5)
  * `ledUpdate` **(Defensive Guards)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 10`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 18`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.231
  * `Betweenness (structural):` 0.000214 | `Closeness (structural):` 0.247775
  * `Imports (Out-Degree: 6):` InputDevice.zig, Keyboard.zig, Seat.zig, XkbBinding.zig, main.zig, std, util.zig, wayland...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `river/Keyboard.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.872)
- **Top Global Matches:** file_cluster_15: 6.872, file_cluster_12: 7.452, file_cluster_11: 7.601
- **Magnitude:** 139.52 | **LOC:** 251 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **9**; blast radius 16.923; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (69.4%), Connectivity (formerly Api Exposure) (61.4%), Guard Balance (formerly Safety Score) (48.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create` **(Defensive Guards)** (Impact: 20.3)
  * `processKey` **(Defensive Guards)** (Impact: 9.3)
  * `setGroup` **(Defensive Guards)** (Impact: 8.1)
  * `setKeymap` **(Defensive Guards)** (Impact: 7.6)
  * `maybeDestroy` **(Defensive Guards)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 18`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.923
  * `Betweenness (structural):` 0.004737 | `Closeness (structural):` 0.265163
  * `Imports (Out-Degree: 5):` InputDevice.zig, KeyboardGroup.zig, Seat.zig, main.zig, std, util.zig, wayland, wlroots...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `river/InputDevice.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.4)
- **Top Global Matches:** file_cluster_4: 10.4, file_cluster_6: 11.663, file_cluster_12: 13.331
- **Magnitude:** 137.42 | **LOC:** 296 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **11**; blast radius 18.805; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (63.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (62.1%), Guard Balance (formerly Safety Score) (52.1%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleRequest` **(Many-Argument Workhorses)** (Impact: 38.2)
  * `init` **(Many-Argument Workhorses)** (Impact: 34.3)
  * `deinit` **(Defensive Guards)** (Impact: 8.4)
  * `handleRemove` **(Defensive Guards)** (Impact: 6.4)
  * `createObject` **(Defensive Guards)** (Impact: 6.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.805
  * `Betweenness (structural):` 0.026611 | `Closeness (structural):` 0.272329
  * `Imports (Out-Degree: 8):` Keyboard.zig, LibinputDevice.zig, Seat.zig, Tablet.zig, XkbKeyboard.zig, c.zig, main.zig, std...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `river/XwaylandWindow.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.67)
- **Top Global Matches:** file_cluster_15: 6.67, file_cluster_2: 7.621, file_cluster_16: 7.805
- **Magnitude:** 135.44 | **LOC:** 347 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 93.3%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 11.554; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (92.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.9%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `configure` **(Compute Cores)** (Impact: 19.5)
    * *Intent:* /// Always returns false as we do not care about frame perfection for Xwayland windows.
  * `handleSetSizeHints` **(Defensive Guards)** (Impact: 9.4)
  * `create` **(Defensive Guards)** (Impact: 6.2)
  * `handleRequestConfigure` **(Compute Cores)** (Impact: 6.2)
  * `handleSetDecorations` **(State Mutators)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 21`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.554
  * `Betweenness (structural):` 0.000352 | `Closeness (structural):` 0.247775
  * `Imports (Out-Degree: 5):` Output.zig, Window.zig, XwaylandOverrideRedirect.zig, main.zig, std, util.zig, wayland, wlroots
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `river/TabletTool.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.677)
- **Top Global Matches:** file_cluster_4: 6.677, file_cluster_12: 10.507, file_cluster_15: 10.897
- **Magnitude:** 120.2 | **LOC:** 271 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 7.095; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (48.1%), Connectivity (formerly Api Exposure) (42.3%), Mutation Surface (formerly State Flux) (34.4%)
- **Documentation Coverage:** 84.2105% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `axis` **(Many-Argument Workhorses)** (Impact: 38.8)
  * `passthrough` **(Defensive Guards)** (Impact: 11.3)
    * *Intent:* /// Send a motion event for the surface under the tablet tool's cursor if any. /// Send a proximity_...
  * `tip` **(Many-Argument Workhorses)** (Impact: 9.4)
  * `allowSetCursor` **(Compute Cores)** (Impact: 8.7)
  * `maybeExitDown` **(Compute Cores)** (Impact: 7.3)
    * *Intent:* /// Exit down mode if the tool is up and there are no buttons pressed.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.095
  * `Betweenness (structural):` 0.000714 | `Closeness (structural):` 0.229004
  * `Imports (Out-Degree: 3):` Tablet.zig, main.zig, std, util.zig, wayland, wlroots
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `river/main.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.457)
- **Top Global Matches:** file_cluster_6: 8.457, file_cluster_4: 10.245, file_cluster_12: 15.882
- **Magnitude:** 110.92 | **LOC:** 295 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **42** in-repo importer(s); it depends on **9**; blast radius 91.632; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (64.3%), Connectivity (formerly Api Exposure) (55.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (46.0%), Guard Balance (formerly Safety Score) (39.2%)
- **Documentation Coverage:** 72.7273% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Defensive Guards)** (Impact: 37.3)
  * `logFn` **(Defensive Guards)** (Impact: 14.2)
  * `defaultInitPath` **(Defensive Guards)** (Impact: 9.2)
  * `detectClassic` **(Defensive Guards)** (Impact: 8.4)
  * `grepRiverctl` **(Defensive Guards)** (Impact: 8.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 6`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 5`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 2`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 91.632
  * `Betweenness (structural):` 0.184441 | `Closeness (structural):` 0.604571
  * `Imports (Out-Degree: 5):` Server.zig, build_options, builtin, c.zig, flags, process.zig, std, util.zig...
  * `Imported By (In-Degree: 42):` (Excluded from Brief to save tokens)

### `river/XkbKeyboard.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.504)
- **Top Global Matches:** file_cluster_12: 7.504, file_cluster_9: 9.548, file_cluster_7: 9.758
- **Magnitude:** 107.06 | **LOC:** 208 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 9.527; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (83.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.8%), Connectivity (formerly Api Exposure) (36.7%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sendState` **(Many-Argument Workhorses)** (Impact: 31.2)
  * `createObject` **(Defensive Guards)** (Impact: 19.2)
  * `handleRequest` **(Many-Argument Workhorses)** (Impact: 16.9)
  * `handleRequestInert` **(State Mutators)** (Impact: 4.3)
  * `init` **(Defensive Guards)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.527
  * `Betweenness (structural):` 0.006405 | `Closeness (structural):` 0.209921
  * `Imports (Out-Degree: 5):` InputDevice.zig, Keyboard.zig, XkbKeymap.zig, main.zig, std, util.zig, wayland, wlroots...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `river/XkbBinding.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.168)
- **Top Global Matches:** file_cluster_12: 7.168, file_cluster_7: 7.797, file_cluster_5: 9.421
- **Magnitude:** 90.74 | **LOC:** 229 | **CtrlFlow:** 11.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 10.193; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (78.9%), Guard Balance (formerly Safety Score) (54.9%), Connectivity (formerly Api Exposure) (45.7%)
- **Documentation Coverage:** 73.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `match` **(Many-Argument Workhorses)** (Impact: 27.4)
    * *Intent:* /// Compare binding with given keycode, modifiers and keyboard state
  * `handleRequest` **(Many-Argument Workhorses)** (Impact: 11.1)
  * `handleDestroy` **(Defensive Guards)** (Impact: 9.4)
  * `create` **(Many-Argument Workhorses)** (Impact: 4.4)
  * `handleRequestInert` **(State Mutators)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 8`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.193
  * `Betweenness (structural):` 0.000104 | `Closeness (structural):` 0.245761
  * `Imports (Out-Degree: 4):` Keyboard.zig, Seat.zig, main.zig, std, util.zig, wayland, wlroots, xkbcommon
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `river/LockManager.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.037)
- **Top Global Matches:** file_cluster_12: 7.037, file_cluster_15: 8.656, file_cluster_16: 9.915
- **Magnitude:** 83.84 | **LOC:** 246 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 6.537; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.0%), Guard Balance (formerly Safety Score) (50.2%), Connectivity (formerly Api Exposure) (33.3%), Complexity Load (formerly Cognitive Load) (9.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `maybeLock` **(Defensive Guards)** (Impact: 13.0)
  * `handleLock` **(Many-Argument Workhorses)** (Impact: 12.6)
  * `lockSurfaceFromOutput` **(Type Conversions)** (Impact: 7.6)
  * `handleUnlock` **(I/O & Config Routines)** (Impact: 4.0)
  * `handleDestroy` **(State Mutators)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 12`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 12`, Locks & Synchronization `sync_locks: 25`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.537
  * `Betweenness (structural):` 0.000188 | `Closeness (structural):` 0.219048
  * `Imports (Out-Degree: 4):` LockSurface.zig, Output.zig, build_options, main.zig, std, util.zig, wayland, wlroots
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `river/InputManager.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.833)
- **Top Global Matches:** file_cluster_12: 6.833, file_cluster_7: 8.782, file_cluster_15: 9.829
- **Magnitude:** 81.36 | **LOC:** 288 | **CtrlFlow:** 6.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 8.214; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (46.3%), Guard Balance (formerly Safety Score) (44.4%), Connectivity (formerly Api Exposure) (34.6%), Mutation Surface (formerly State Flux) (17.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleRequest` **(Defensive Guards)** (Impact: 18.1)
  * `bind` **(Defensive Guards)** (Impact: 7.6)
  * `init` **(Defensive Guards)** (Impact: 6.1)
  * `handleNewVirtualPointer` **(State Mutators)** (Impact: 6.0)
  * `handleRequestInert` **(State Mutators)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 5
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 3`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.214
  * `Betweenness (structural):` 0.007826 | `Closeness (structural):` 0.265163
  * `Imports (Out-Degree: 8):` InputDevice.zig, InputRelay.zig, Keyboard.zig, PointerConstraint.zig, Seat.zig, TextInput.zig, build_options, main.zig...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `river/LayerShell.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.185)
- **Top Global Matches:** file_cluster_12: 8.185, file_cluster_7: 9.198, file_cluster_5: 9.601
- **Magnitude:** 79.04 | **LOC:** 194 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 6.537; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (69.2%), Guard Balance (formerly Safety Score) (54.7%), Connectivity (formerly Api Exposure) (29.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (23.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleNewSurface` **(Many-Argument Workhorses)** (Impact: 16.2)
  * `checkExclusiveFocus` **(Defensive Guards)** (Impact: 15.7)
  * `handleRequest` **(Type Conversions)** (Impact: 13.7)
  * `supported` **(Defensive Guards)** (Impact: 6.1)
  * `bind` **(Defensive Guards)** (Impact: 2.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.537
  * `Betweenness (structural):` 0.002413 | `Closeness (structural):` 0.219048
  * `Imports (Out-Degree: 9):` LayerShellOutput.zig, LayerShellSeat.zig, LayerSurface.zig, Output.zig, SceneNodeData.zig, Seat.zig, main.zig, slotmap...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `river/Decoration.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.125)
- **Top Global Matches:** file_cluster_12: 7.125, file_cluster_7: 8.55, file_cluster_5: 9.856
- **Magnitude:** 77.16 | **LOC:** 166 | **CtrlFlow:** 11.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 7.902; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.9%), Guard Balance (formerly Safety Score) (54.5%), Connectivity (formerly Api Exposure) (35.8%), Complexity Load (formerly Cognitive Load) (22.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `renderFinish` **(Compute Cores)** (Impact: 11.7)
  * `handleRequest` **(Many-Argument Workhorses)** (Impact: 8.9)
  * `create` **(Many-Argument Workhorses)** (Impact: 6.6)
  * `clientCommit` **(Type Conversions)** (Impact: 6.1)
  * `handleRequestInert` **(State Mutators)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.902
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.232527
  * `Imports (Out-Degree: 3):` Scene.zig, build_options, main.zig, std, util.zig, wayland, wlroots
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `common/slotmap.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.37)
- **Top Global Matches:** file_cluster_15: 6.37, file_cluster_12: 7.61, file_cluster_16: 8.385
- **Magnitude:** 74.16 | **LOC:** 272 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **1**; blast radius 11.213; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (56.5%), Mutation Surface (formerly State Flux) (51.8%), Guard Balance (formerly Safety Score) (18.6%), Debt Markers (formerly Tech Debt) (9.4%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SlotMap` **(Compute Cores)** (Impact: 17.0)
  * `getSlot` **(Compute Cores)** (Impact: 5.6)
  * `put` **(Many-Argument Workhorses)** (Impact: 5.2)
  * `next` **(Defensive Guards)** (Impact: 4.7)
  * `remove` **(Defensive Guards)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 8`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 91`, Documentation Blocks `doc: 8`, Test Assertions `test: 7`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.24654
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `river/LayerShellOutput.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.81)
- **Top Global Matches:** file_cluster_12: 6.81, file_cluster_15: 8.131, file_cluster_16: 8.802
- **Magnitude:** 74.04 | **LOC:** 181 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 10.115; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (84.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.7%), Connectivity (formerly Api Exposure) (37.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sendConfigures` **(Many-Argument Workhorses)** (Impact: 19.9)
  * `manageStart` **(I/O & Config Routines)** (Impact: 8.4)
  * `handleRequest` **(Many-Argument Workhorses)** (Impact: 6.8)
  * `handleRequestInert` **(State Mutators)** (Impact: 4.3)
  * `arrange` **(State Mutators)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.115
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.227282
  * `Imports (Out-Degree: 4):` Output.zig, SceneNodeData.zig, main.zig, std, util.zig, wayland, wlroots
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `river/InputRelay.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.787)
- **Top Global Matches:** file_cluster_12: 6.787, file_cluster_15: 7.912, file_cluster_2: 8.459
- **Magnitude:** 72.84 | **LOC:** 234 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **7**; blast radius 13.803; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (46.3%), Guard Balance (formerly Safety Score) (44.7%), Connectivity (formerly Api Exposure) (43.4%), Mutation Surface (formerly State Flux) (27.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `focus` **(Defensive Guards)** (Impact: 15.5)
  * `handleInputMethodCommit` **(Defensive Guards)** (Impact: 11.4)
  * `sendInputMethodState` **(Defensive Guards)** (Impact: 8.7)
  * `newInputMethod` **(Defensive Guards)** (Impact: 6.3)
  * `disableTextInput` **(Defensive Guards)** (Impact: 4.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 4`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.803
  * `Betweenness (structural):` 0.010461 | `Closeness (structural):` 0.262857
  * `Imports (Out-Degree: 4):` InputPopup.zig, Seat.zig, TextInput.zig, std, util.zig, wayland, wlroots
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `river/XkbKeymap.zig` (ZIG) | Magnitude: 21.06 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 13), Pointers & Addressing (pointers: 12)
- `river/process.zig` (ZIG) | Magnitude: 17.58 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Branches & Conditionals (branch: 7), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6)
- `river/Tablet.zig` (ZIG) | Magnitude: 8.04 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Variable Declarations (core_var_decl: 10), Global State (globals: 8), snake_case Names (design_snake_case: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `river/Server.zig` (ZIG) | Magnitude: 239.32 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 323), Pointers & Addressing (pointers: 78), Defensive Checks (assert/try/guards) (safety: 77), Variable Declarations (core_var_decl: 60)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `river/XkbConfig.zig` (ZIG) | Magnitude: 53.02 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 103), Pointers & Addressing (pointers: 21), Variable Declarations (core_var_decl: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 19)
- `river/XdgToplevel.zig` (ZIG) | Magnitude: 210.0 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 289), Pointers & Addressing (pointers: 55), Branches & Conditionals (branch: 45), Variable Declarations (core_var_decl: 40)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `river/Window.zig` -> **Isaac Freund** (84.2% isolated ownership) | Magnitude: 623.64
- `river/Seat.zig` -> **Isaac Freund** (92.9% isolated ownership) | Magnitude: 427.0
- `river/Cursor.zig` -> **Isaac Freund** (100.0% isolated ownership) | Magnitude: 321.4
- `river/LibinputDevice.zig` -> **Isaac Freund** (100.0% isolated ownership) | Magnitude: 301.2
- `river/Server.zig` -> **Isaac Freund** (87.5% isolated ownership) | Magnitude: 239.32

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `river/Seat.zig` -> **Severity: 16.952** (Bridge: 0.1855 * Flux: 91.3962%)
- `river/main.zig` -> **Severity: 11.856** (Bridge: 0.1844 * Flux: 64.2803%)
- `river/Window.zig` -> **Severity: 6.257** (Bridge: 0.0627 * Flux: 99.8502%)
- `river/Server.zig` -> **Severity: 5.587** (Bridge: 0.1583 * Flux: 35.2909%)
- `river/SceneNodeData.zig` -> **Severity: 3.019** (Bridge: 0.0344 * Flux: 87.6926%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `river/util.zig` -> **Severity: 31.918** (Embedded: 0.6311 * Error Risk: 50.5714%)
- `river/main.zig` -> **Severity: 23.686** (Embedded: 0.6046 * Error Risk: 39.1777%)
- `river/LockSurface.zig` -> **Severity: 22.731** (Embedded: 0.3053 * Error Risk: 74.4444%)
- `river/SceneNodeData.zig` -> **Severity: 20.897** (Embedded: 0.3149 * Error Risk: 66.3636%)
- `river/PointerConstraint.zig` -> **Severity: 19.822** (Embedded: 0.2478 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `river/main.zig` -> **Severity: 6664.148** (Blast Radius: 91.632 * Doc Risk: 72.7273%)
- `river/SceneNodeData.zig` -> **Severity: 4110.0** (Blast Radius: 41.1 * Doc Risk: 100.0%)
- `river/Seat.zig` -> **Severity: 3978.701** (Blast Radius: 43.404 * Doc Risk: 91.6667%)
- `river/Output.zig` -> **Severity: 2472.068** (Blast Radius: 26.968 * Doc Risk: 91.6667%)
- `common/flags.zig` -> **Severity: 2125.5** (Blast Radius: 21.255 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 59 literal sites + 1 sites through wrappers = 60

- `sendFrameDone` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `river/Window.zig`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2822 call pairs -- scoped 5.8%, unique 0.0%, ambiguous 4.7%, external 89.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| zig | 2814 | 5.8% | 0.0% | 4.7% | 89.5% |
| c | 8 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 54 source files by call graph, 0 headers by include count, 16 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `river/Scene.zig` | 6 (+17 possible) | 17 | 24 |
| `river/SceneNodeData.zig` | 4 (+5 possible) | 4 | 3 |
| `river/Output.zig` | 3 | 9 | 6 |
| `river/util.zig` | 2 | 2 | 0 |
| `common/deque.zig` | 1 | 1 | 0 |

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
