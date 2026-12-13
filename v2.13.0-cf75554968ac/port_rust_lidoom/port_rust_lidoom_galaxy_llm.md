# ARCHITECTURAL_BRIEF: port_rust_lidoom
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/fwcd/lidoom.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 12 analyzed artifact(s), 693 LOC.
- **Load-bearing artifact:** `src/message.rs` -- 6 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/doom.rs` -- pulls in 27 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/mapper.rs` at magnitude 110.18 (structural weight, not risk).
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
| Total Artifacts | 18 |
| Analyzed Artifacts (Scanned) | 12 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 6 |
| Total LOC | 693 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 66.7% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.1528 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.6181 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.0625 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUST | 8 | 636 | 66.7% |
| YAML | 2 | 53 | 16.7% |
| MARKDOWN | 1 | 0 | 8.3% |
| SHELL | 1 | 4 | 8.3% |

## 4.1 SOURCE ENCODINGS
All 12 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 42%, Declarative / Non-Code 17%, Large Core Modules (3) 17%, State Mutators Files 17%, Generic / Templated Code Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 11 | 91.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1 | 8.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 6*

**Composition by Extension & Reason:**
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')
- `.toml`: 1x Unsupported Format (.toml)
- `.gif`: 1x Excluded (Explicitly Denied Extension: '.gif')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 79.5 | 17.1 | 13.2 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 30.1 | 48.5 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 25.1 | 5.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 16.5 | 2.4 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 59.8 | 19.8 | 17.0 | 3.5 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 45.4 | 25.2 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 81.5 | 16.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 63.6 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 19 | 3 | 6 | `src/gui.rs` |
| cleanup | 0 | 0 | 0 | - |
| guards | 25 | 7 | 6 | `src/gui.rs` |
| danger | 16 | 4 | 2 | `src/main.rs` |
| concurrency | 48 | 6 | 11 | `src/main.rs` |
| connectivity | 25 | 10 | 6 | `src/message.rs` |
| io | 0 | 0 | 0 | - |
| crypto | 0 | 0 | 0 | - |
| ipc | 4 | 1 | 0 | `src/main.rs` |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 21 | 6 | 4 | `src/doom.rs` |
| tests | 3 | 2 | 1 | `src/doom.rs` |
| docs | 16 | 4 | 3 | `src/message.rs` |
| debt | 9 | 5 | 2 | `.github/workflows/publish.yml` |
| mutation | 79 | 9 | 17 | `src/gui.rs` |
| dead_code | 1 | 1 | 0 | `src/main.rs` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 10 | 2 | 2 | `src/gui.rs` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.75**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `.github/workflows/build.yml` (Hits: 0)
- `.github/workflows/publish.yml` (Hits: 0)
- `README.md` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **message.rs** (`src/message.rs`) — 6 inbound connections
2. **constants.rs** (`src/constants.rs`) — 3 inbound connections
3. **mapper.rs** (`src/mapper.rs`) — 2 inbound connections
4. **controller.rs** (`src/controller.rs`) — 1 inbound connections
5. **doom.rs** (`src/doom.rs`) — 1 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **doom.rs** (`src/doom.rs`) — 27 outbound dependencies
2. **gui.rs** (`src/gui.rs`) — 22 outbound dependencies
3. **controller.rs** (`src/controller.rs`) — 19 outbound dependencies
4. **main.rs** (`src/main.rs`) — 18 outbound dependencies
5. **mapper.rs** (`src/mapper.rs`) — 13 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `run` **(Many-Argument Workhorses)** (@ `src/gui.rs`) -> Impact: **55.6** | LOC: 108
- `run` **(Defensive Guards)** (@ `src/mapper.rs`) -> Impact: **50.9** | LOC: 83
- `run` **(Defensive Guards)** (@ `src/controller.rs`) -> Impact: **24.4** | LOC: 37
- `draw_frame` **(Type Conversions)** (@ `src/doom.rs`) -> Impact: **12.9** | LOC: 34
- `convert_key` **(Type Conversions)** (@ `src/controller.rs`) -> Impact: **6.6** | LOC: 19
- `gamepad_button_to_action` **(State Mutators)** (@ `src/mapper.rs`) -> Impact: **6.5** | LOC: 16
- `main` **(Annotated & Test Methods)** (@ `src/main.rs`) -> Impact: **5.9** | LOC: 58
- `run` **(Generic / Templated Code)** (@ `src/updater.rs`) -> Impact: **5.6** | LOC: 8
- `convert_key` **(I/O & Config Routines)** (@ `src/gui.rs`) -> Impact: **4.3** | LOC: 42
- `convert_gamepad_button` **(State Mutators)** (@ `src/controller.rs`) -> Impact: **3.7** | LOC: 18

*Function archetypes referenced above:*
  * **Annotated & Test Methods**: n/a
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Generic / Templated Code**: generic / type-parameterized (templated) function
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **State Mutators**: general-purpose function that reassigns or mutates state
  * **Type Conversions**: cast- and conversion-heavy function

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src` | 8 | 362.52 | 22.51% | 7.91% |
| `.github/workflows` | 2 | 12.16 | 1.58% | 0.0% |
| `__monolith__` | 2 | 5.48 | 2.56% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/main.rs` -> **25.1327%** Exposure
- `src/gui.rs` -> **13.7842%** Exposure
- `src/controller.rs` -> **12.5845%** Exposure
- `src/doom.rs` -> **11.7682%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/mapper.rs` -> **81.4663%** Exposure
- `src/gui.rs` -> **50.0%** Exposure
- `src/doom.rs` -> **22.5316%** Exposure
- `.github/workflows/build.yml` -> **16.7982%** Exposure
- `src/main.rs` -> **13.7452%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/main.rs` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `109` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/mapper.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.103)
- **Top Global Matches:** file_cluster_6: 9.103, file_cluster_8: 13.731, file_cluster_4: 14.507
- **Magnitude:** 110.18 | **LOC:** 145 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 101.812; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (81.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Defensive Guards)** (Impact: 50.9)
  * `gamepad_button_to_action` **(State Mutators)** (Impact: 6.5)
  * `key_to_action` **(State Mutators)** (Impact: 3.7)
  * `movement_dir_to_action` **(State Mutators)** (Impact: 3.2)
  * `camera_dir_to_action` **(Generic / Templated Code)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 101.812
  * `Betweenness (structural):` 0.009091 | `Closeness (structural):` 0.181818
  * `Imports (Out-Degree: 1):` anyhow::Result, crate::message::Action, crate::message::ControllerMessage, crate::message::GamepadButton, crate::message::GamepadStick, crate::message::GamepadTrigger, crate::message::Key, crate::message::MapperMessage...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/gui.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.732)
- **Top Global Matches:** file_cluster_8: 8.732, file_cluster_6: 18.092, file_cluster_3: 20.838
- **Magnitude:** 78.1 | **LOC:** 171 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **22**; blast radius 57.574; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (50.0%), Guard Balance (formerly Safety Score) (48.5%), Concurrency Surface (formerly Concurrency) (25.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Many-Argument Workhorses)** (Impact: 55.6)
  * `convert_key` **(I/O & Config Routines)** (Impact: 4.3)
  * `convert_mouse_button` **(Generic / Templated Code)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 3`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 57.574
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.090909
  * `Imports (Out-Degree: 2):` anyhow::Result, anyhow::anyhow, crate::constants::DOOM_HEIGHT, crate::constants::DOOM_WIDTH, crate::message::ControllerMessage, crate::message::GUIMessage, crate::message::Key, crate::message::MouseButton...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/controller.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.735)
- **Top Global Matches:** file_cluster_0: 6.735, file_cluster_15: 9.2, file_cluster_13: 9.923
- **Magnitude:** 52.88 | **LOC:** 102 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **19**; blast radius 57.574; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (98.7%), Complexity Load (formerly Cognitive Load) (27.3%), Connectivity (formerly Api Exposure) (17.0%), Debt Markers (formerly Tech Debt) (12.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Defensive Guards)** (Impact: 24.4)
  * `convert_key` **(Type Conversions)** (Impact: 6.6)
  * `convert_gamepad_button` **(State Mutators)** (Impact: 3.7)
  * `convert_mouse_button` **(Generic / Templated Code)** (Impact: 3.2)
  * `convert_gamepad_axis2d` **(Generic / Templated Code)** (Impact: 3.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 57.574
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.090909
  * `Imports (Out-Degree: 1):` anyhow::Result, crate::message::ControllerMessage, crate::message::GamepadButton, crate::message::GamepadStick, crate::message::GamepadTrigger, crate::message::Key, crate::message::MouseButton, futures::Stream...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/doom.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.97)
- **Top Global Matches:** file_cluster_0: 6.97, file_cluster_10: 8.563, file_cluster_13: 9.351
- **Magnitude:** 46.16 | **LOC:** 124 | **CtrlFlow:** 7.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **27**; blast radius 63.104; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (85.2%), Guard Balance (formerly Safety Score) (51.2%), Connectivity (formerly Api Exposure) (45.9%), Mutation Surface (formerly State Flux) (22.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `draw_frame` **(Type Conversions)** (Impact: 12.9)
  * `convert_action` **(State Mutators)** (Impact: 3.6)
  * `get_key` **(Callbacks & Closures)** (Impact: 3.4)
  * `run` **(State Mutators)** (Impact: 3.2)
  * `new` **(Generic / Templated Code)** (Impact: 2.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 3`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 63.104
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.090909
  * `Imports (Out-Degree: 2):` crate::constants::DOOM_HEIGHT, crate::constants::DOOM_WIDTH, crate::message::Action, crate::message::GUIMessage, crate::message::MapperMessage, crate::message::UpdaterMessage, doomgeneric::game::DoomGeneric, doomgeneric::input::KeyData...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/message.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 4.175)
- **Top Global Matches:** file_cluster_13: 4.175, file_cluster_2: 4.657, file_cluster_17: 5.875
- **Magnitude:** 26.48 | **LOC:** 95 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **4**; blast radius 310.374; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (59.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 310.374
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.556818
  * `Imports (Out-Degree: 0):` lighthouse_client::protocol::Delta, lighthouse_client::protocol::Direction, lighthouse_client::protocol::Frame, lighthouse_client::protocol::Vec2
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/main.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.909)
- **Top Global Matches:** file_cluster_7: 8.909, file_cluster_14: 9.921, file_cluster_5: 11.02
- **Magnitude:** 24.32 | **LOC:** 90 | **CtrlFlow:** 2.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 52.044; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (27.9%), Debt Markers (formerly Tech Debt) (25.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Annotated & Test Methods)** (Impact: 5.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 16`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 52.044
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` constants, controller, doom, gui, mapper, message, updater, anyhow::Result...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/constants.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 7.577)
- **Top Global Matches:** file_cluster_17: 7.577, file_cluster_2: 8.133, file_cluster_15: 8.762
- **Magnitude:** 13.56 | **LOC:** 5 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 91.766; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (31.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 91.766
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.272727
  * `Imports (Out-Degree: 0):` doomgeneric::game::DOOMGENERIC_RESX, doomgeneric::game::DOOMGENERIC_RESY
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/updater.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.462)
- **Top Global Matches:** file_cluster_0: 6.462, file_cluster_13: 10.66, file_cluster_15: 10.696
- **Magnitude:** 10.84 | **LOC:** 16 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 57.574; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (90.6%), Connectivity (formerly Api Exposure) (20.1%), Complexity Load (formerly Cognitive Load) (13.2%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Generic / Templated Code)** (Impact: 5.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 57.574
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.090909
  * `Imports (Out-Degree: 1):` anyhow::Result, crate::message::UpdaterMessage, lighthouse_client::Lighthouse, lighthouse_client::TokioWebSocket, tokio::sync::mpsc, tracing::debug
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `.github/workflows/publish.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.008)
- **Top Global Matches:** file_cluster_2: 6.008, file_cluster_17: 7.546, file_cluster_15: 7.552
- **Magnitude:** 7.58 | **LOC:** 38 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 52.044; role: Isolated/Orphan
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (3.5%), Complexity Load (formerly Cognitive Load) (3.2%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Check version` **(I/O & Config Routines)** (Impact: 2.5)
  * `Set environment url` **(I/O & Config Routines)** (Impact: 1.2)
  * `Build` **(I/O & Config Routines)** (Impact: 1.1)
  * `Publish` **(I/O & Config Routines)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 52.044
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` checkout@v4, rust-toolchain@stable
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `.github/workflows/build.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.853)
- **Top Global Matches:** file_cluster_2: 4.853, file_cluster_17: 6.569, file_cluster_13: 6.673
- **Magnitude:** 4.58 | **LOC:** 24 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 52.044; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (49.9%), Mutation Surface (formerly State Flux) (16.8%), Connectivity (formerly Api Exposure) (3.5%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Build` **(I/O & Config Routines)** (Impact: 1.1)
  * `Test` **(I/O & Config Routines)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 52.044
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` checkout@v4
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `buildenv.sh` (SHELL | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 6.649)
- **Top Global Matches:** file_cluster_14: 6.649, file_cluster_7: 8.57, file_cluster_5: 12.447
- **Magnitude:** 3.28 | **LOC:** 5 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Complexity Load (formerly Cognitive Load) (5.1%), Connectivity (formerly Api Exposure) (3.5%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 52.044
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `README.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 2.2 | **LOC:** 110 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 52.044; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 52.044
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` screencast.gif, mapper.rs
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

*No file sits within 2% of a second archetype -- no mixed-responsibility candidates.*

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/mapper.rs` -> **Severity: 0.741** (Bridge: 0.0091 * Flux: 81.4663%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/mapper.rs` -> **Severity: 9.15** (Embedded: 0.1818 * Error Risk: 50.3247%)
- `src/doom.rs` -> **Severity: 4.656** (Embedded: 0.0909 * Error Risk: 51.2193%)
- `src/gui.rs` -> **Severity: 4.412** (Embedded: 0.0909 * Error Risk: 48.5298%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/mapper.rs` -> **Severity: 10181.2** (Blast Radius: 101.812 * Doc Risk: 100.0%)
- `src/doom.rs` -> **Severity: 6310.4** (Blast Radius: 63.104 * Doc Risk: 100.0%)
- `src/controller.rs` -> **Severity: 5757.4** (Blast Radius: 57.574 * Doc Risk: 100.0%)
- `src/gui.rs` -> **Severity: 5757.4** (Blast Radius: 57.574 * Doc Risk: 100.0%)
- `src/updater.rs` -> **Severity: 5757.4** (Blast Radius: 57.574 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 131 call pairs -- scoped 9.9%, unique 0.0%, ambiguous 0.0%, external 90.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 129 | 10.1% | 0.0% | 0.0% | 89.9% |
| shell | 2 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 8 source files by call graph, 0 headers by include count, 4 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/doom.rs` | 1 | 1 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| lighthouse_client | 7 | 28 | 0 |
| tokio | 6 | 8 | 0 |
| anyhow | 5 | 6 | 0 |
| tracing | 4 | 4 | 0 |
| doomgeneric | 2 | 16 | 0 |
| clap | 1 | 1 | 0 |
| futures | 1 | 2 | 0 |
| sdl2 | 1 | 6 | 0 |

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
