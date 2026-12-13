# ARCHITECTURAL_BRIEF: @node-red_editor-api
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
- **Scope:** 28 analyzed artifact(s), 2749 LOC.
- **Load-bearing artifact:** `package/lib/util.js` -- 16 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `package/lib/editor/index.js` -- pulls in 13 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `package/lib/editor/theme.js` at magnitude 364.9 (structural weight, not risk).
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
| Total Artifacts | 29 |
| Analyzed Artifacts (Scanned) | 28 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1 |
| Total LOC | 2749 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 96.6% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3494 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.5652 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.4845 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 26 | 2749 | 92.9% |
| MARKDOWN | 1 | 0 | 3.6% |
| PLAINTEXT | 1 | 0 | 3.6% |

## 4.1 SOURCE ENCODINGS
All 28 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Callbacks & Closures Files 29%, State Mutators Files 18%, Compute Cores Files 14%, Large Core Modules (3) 14%, Large Core Modules (2) 11%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 26 | 92.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2 | 7.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1*

**Composition by Extension & Reason:**
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 98.9 | 51.2 | 59.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 44.9 | 75.5 | 55.1 | 54.0 | 49.9 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 85.9 | 12.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 20.5 | 2.6 | 80.0 |
| Connectivity (formerly API Exposure) | 2.4 | 71.2 | 35.3 | 40.1 | 40.1 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 74.7 | 99.8 | 100.0 |
| Mutation Surface (formerly State Flux Exposure) | 25.3 | 100.0 | 83.0 | 97.5 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 66.5 | 7.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 95.6 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 2 | 2 | 0 | `package/lib/auth/index.js` |
| cleanup | 6 | 2 | 0 | `package/lib/editor/comms.js` |
| guards | 94 | 21 | 7 | `package/lib/editor/projects.js` |
| danger | 0 | 0 | 0 | - |
| concurrency | 205 | 22 | 11 | `package/lib/editor/projects.js` |
| connectivity | 130 | 26 | 6 | `package/lib/editor/projects.js` |
| io | 4 | 2 | 0 | `package/lib/editor/theme.js` |
| crypto | 4 | 4 | 1 | `package/lib/auth/index.js` |
| ipc | 0 | 0 | 0 | - |
| time | 9 | 3 | 0 | `package/lib/auth/tokens.js` |
| serialization | 7 | 3 | 0 | `package/lib/editor/comms.js` |
| regex | 31 | 9 | 4 | `package/lib/admin/index.js` |
| events | 11 | 1 | 0 | `package/lib/editor/comms.js` |
| tests | 0 | 0 | 0 | - |
| docs | 35 | 24 | 1 | `package/lib/index.js` |
| debt | 22 | 12 | 3 | `package/lib/auth/index.js` |
| mutation | 682 | 26 | 49 | `package/lib/editor/theme.js` |
| dead_code | 19 | 9 | 3 | `package/lib/auth/index.js` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **2.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `package/lib/editor/theme.js` (Hits: 2)
- `package/lib/editor/ui.js` (Hits: 2)
- `package/README.md` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **util.js** (`package/lib/util.js`) — 16 inbound connections
2. **index.js** (`package/lib/auth/index.js`) — 4 inbound connections
3. **theme.js** (`package/lib/editor/theme.js`) — 4 inbound connections
4. **permissions.js** (`package/lib/auth/permissions.js`) — 3 inbound connections
5. **tokens.js** (`package/lib/auth/tokens.js`) — 3 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.js** (`package/lib/editor/index.js`) — 13 outbound dependencies
2. **index.js** (`package/lib/auth/index.js`) — 11 outbound dependencies
3. **index.js** (`package/lib/admin/index.js`) — 10 outbound dependencies
4. **strategies.js** (`package/lib/auth/strategies.js`) — 9 outbound dependencies
5. **comms.js** (`package/lib/editor/comms.js`) — 8 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `CommsConnection` **(Many-Argument Workhorses)** (@ `package/lib/editor/comms.js`) -> Impact: **49.0** | LOC: 113
- `loadThemePlugin` **(I/O & Config Routines)** (@ `package/lib/editor/theme.js`) -> Impact: **46.0** | LOC: 121
  * *Intent:* /** * Check if a theme is enabled and load its settings. * This is done lazily as it has to happen after the plugins have been loaded, but before the ...
- `app` **(I/O & Config Routines)** (@ `package/lib/editor/theme.js`) -> Impact: **45.9** | LOC: 158
- `app` **(Callbacks & Closures)** (@ `package/lib/editor/projects.js`) -> Impact: **42.0** | LOC: 460
- `init` **(Many-Argument Workhorses)** (@ `package/lib/index.js`) -> Impact: **36.5** | LOC: 60
  * *Intent:* /** * Initialise the module. */
- `init` **(Compute Cores)** (@ `package/lib/auth/users.js`) -> Impact: **32.3** | LOC: 52
- `hasPermission` **(Compute Cores)** (@ `package/lib/auth/permissions.js`) -> Impact: **29.7** | LOC: 40
- `passwordTokenExchange` **(Many-Argument Workhorses)** (@ `package/lib/auth/strategies.js`) -> Impact: **26.9** | LOC: 48
- `login` **(Defensive Guards)** (@ `package/lib/auth/index.js`) -> Impact: **26.6** | LOC: 47
- `extend` **(Compute Cores)** (@ `package/lib/admin/settings.js`) -> Impact: **21.9** | LOC: 23

*Function archetypes referenced above:*
  * **Callbacks & Closures**: built around closures/callbacks (handlers, async continuations)
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `package/lib/editor` | 10 | 1100.04 | 42.47% | 15.68% |
| `package/lib/auth` | 6 | 633.72 | 68.42% | 10.84% |
| `package/lib/admin` | 8 | 489.52 | 52.66% | 3.65% |
| `package/lib` | 2 | 126.8 | 37.05% | 40.65% |
| `package` | 2 | 2.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `package/lib/editor/index.js` -> **85.9404%** Exposure
- `package/lib/util.js` -> **58.1805%** Exposure
- `package/lib/auth/index.js` -> **54.7502%** Exposure
- `package/lib/admin/index.js` -> **29.1709%** Exposure
- `package/lib/index.js` -> **23.1244%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `package/lib/auth/users.js` -> **100.0%** Exposure
- `package/lib/editor/theme.js` -> **100.0%** Exposure
- `package/lib/auth/tokens.js` -> **99.9994%** Exposure
- `package/lib/editor/comms.js` -> **99.9961%** Exposure
- `package/lib/admin/settings.js` -> **99.9932%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `package/lib/auth/index.js` -> **2** Orphaned Functions | **0** Duplicates
- `package/lib/editor/index.js` -> **2** Orphaned Functions | **0** Duplicates
- `package/lib/admin/index.js` -> **1** Orphaned Functions | **0** Duplicates
- `package/lib/index.js` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `42` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `package/lib/editor/theme.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.738)
- **Top Global Matches:** file_cluster_8: 8.738, file_cluster_6: 10.258, file_cluster_4: 18.089
- **Magnitude:** 364.9 | **LOC:** 414 | **CtrlFlow:** 26.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 56.46; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (88.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.5%)
- **Documentation Coverage:** 90.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadThemePlugin` **(I/O & Config Routines)** (Impact: 46.0)
    * *Intent:* /** * Check if a theme is enabled and load its settings. * This is done lazily as it has to happen a...
  * `app` **(I/O & Config Routines)** (Impact: 45.9)
  * `serveFilesFromTheme` **(Many-Argument Workhorses)** (Impact: 16.9)
  * `init` **(State Mutators)** (Impact: 9.5)
  * `serveFile` **(Defensive Guards)** (Impact: 2.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 66 instances
* *Async & Concurrency (weighted view):* 18
* *State Mutation (weighted view):* 212
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 80`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 56.46
  * `Betweenness (structural):` 0.002849 | `Closeness (structural):` 0.181481
  * `Imports (Out-Degree: 1):` util, clone, fs, path, util
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/lib/editor/comms.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.776)
- **Top Global Matches:** file_cluster_4: 7.776, file_cluster_10: 9.919, file_cluster_15: 10.485
- **Magnitude:** 244.24 | **LOC:** 293 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 25.328; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (87.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CommsConnection` **(Many-Argument Workhorses)** (Impact: 49.0)
  * `start` **(Callbacks & Closures)** (Impact: 12.8)
  * `completeConnection` **(Many-Argument Workhorses)** (Impact: 12.1)
  * `handleAuthPacket` **(Callbacks & Closures)** (Impact: 11.2)
  * `upgrade` **(Defensive Guards)** (Impact: 9.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 20 instances
* *Async & Concurrency (weighted view):* 38
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 15`
* *Risk/State:* State Mutation `state_mutation: 36`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 25.328
  * `Betweenness (structural):` 0.007123 | `Closeness (structural):` 0.074074
  * `Imports (Out-Degree: 4):` permissions, strategies, tokens, users, util, crypto, url, ws
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/editor/projects.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.834)
- **Top Global Matches:** file_cluster_6: 9.834, file_cluster_4: 12.676, file_cluster_8: 17.077
- **Magnitude:** 221.62 | **LOC:** 545 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 21.912; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (78.7%), Connectivity (formerly Api Exposure) (63.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `app` **(Callbacks & Closures)** (Impact: 42.0)
  * `getProject` **(Defensive Guards)** (Impact: 6.0)
  * `getProjectStatus` **(Defensive Guards)** (Impact: 6.0)
  * `listProjects` **(Callbacks & Closures)** (Impact: 2.3)
  * `getProjectRemotes` **(Callbacks & Closures)** (Impact: 2.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 105
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 98`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 13`
* *Architecture:* Public / Exported Surface `api: 32`, Async & Concurrency `concurrency: 65`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.912
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.049383
  * `Imports (Out-Degree: 2):` auth, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/auth/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.014)
- **Top Global Matches:** file_cluster_15: 6.014, file_cluster_10: 7.293, file_cluster_16: 8.355
- **Magnitude:** 179.36 | **LOC:** 286 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 36.862; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Concurrency Surface (formerly Concurrency) (94.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (59.8%)
- **Documentation Coverage:** 95.4545% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `login` **(Defensive Guards)** (Impact: 26.6)
  * `genericStrategy` **(Many-Argument Workhorses)** (Impact: 19.8)
  * `needsPermission` **(Callbacks & Closures)** (Impact: 9.4)
    * *Intent:* /** * Returns an Express middleware function that ensures the user making a request * has the necess...
  * `revoke` **(Compute Cores)** (Impact: 9.3)
  * `completeVerify` **(Callbacks & Closures)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 17 instances
* *Async & Concurrency (weighted view):* 15
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 14`
* *Risk/State:* State Mutation `state_mutation: 19`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 36.862
  * `Betweenness (structural):` 0.024217 | `Closeness (structural):` 0.148148
  * `Imports (Out-Degree: 5):` theme, permissions, strategies, tokens, users, util, crypto, express-session...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/lib/admin/nodes.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.54)
- **Top Global Matches:** file_cluster_10: 5.54, file_cluster_15: 8.787, file_cluster_2: 8.966
- **Magnitude:** 141.34 | **LOC:** 208 | **CtrlFlow:** 7.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 24.133; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (94.3%), Complexity Load (formerly Cognitive Load) (81.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `post` **(Defensive Guards)** (Impact: 9.9)
  * `getSet` **(Defensive Guards)** (Impact: 8.1)
  * `getAll` **(Callbacks & Closures)** (Impact: 7.9)
  * `putModule` **(Callbacks & Closures)** (Impact: 4.5)
  * `putSet` **(Callbacks & Closures)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 51
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 9`, Commented-Out Code `dead_code: 2`
* *Architecture:* Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 21`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 24.133
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.083333
  * `Imports (Out-Degree: 1):` util
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/auth/users.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.602)
- **Top Global Matches:** file_cluster_4: 7.602, file_cluster_15: 11.445, file_cluster_6: 11.552
- **Magnitude:** 139.62 | **LOC:** 135 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 38.49; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.4%), Complexity Load (formerly Cognitive Load) (90.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init` **(Compute Cores)** (Impact: 32.3)
  * `authenticate` **(Callbacks & Closures)** (Impact: 9.3)
  * `cleanUser` **(Compute Cores)** (Impact: 4.6)
  * `default` **(Interface Declarations)** (Impact: 2.0)
  * `get` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 22 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 67
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 23`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 38.49
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.164983
  * `Imports (Out-Degree: 0):` bcrypt, bcryptjs, clone, util
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/lib/auth/strategies.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.103)
- **Top Global Matches:** file_cluster_10: 7.103, file_cluster_15: 8.651, file_cluster_16: 9.374
- **Magnitude:** 132.78 | **LOC:** 188 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 31.744; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.9%), Complexity Load (formerly Cognitive Load) (80.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `passwordTokenExchange` **(Many-Argument Workhorses)** (Impact: 26.9)
  * `authenticateUserToken` **(Defensive Guards)** (Impact: 17.0)
  * `bearerStrategy` **(State Mutators)** (Impact: 9.6)
  * `clientPasswordStrategy` **(State Mutators)** (Impact: 8.5)
  * `authenticate` **(Callbacks & Closures)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 10 instances
* *Async & Concurrency (weighted view):* 21
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 14`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 31.744
  * `Betweenness (structural):` 0.008547 | `Closeness (structural):` 0.133333
  * `Imports (Out-Degree: 4):` clients, permissions, tokens, users, util, passport, passport-http-bearer, passport-oauth2-client-password...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/auth/tokens.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.047)
- **Top Global Matches:** file_cluster_10: 7.047, file_cluster_15: 8.73, file_cluster_16: 9.577
- **Magnitude:** 116.58 | **LOC:** 145 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 38.49; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.3%), Guard Balance (formerly Safety Score) (61.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `expireSessions` **(Compute Cores)** (Impact: 12.6)
  * `get` **(Callbacks & Closures)** (Impact: 9.3)
  * `init` **(Defensive Guards)** (Impact: 6.3)
  * `create` **(Callbacks & Closures)** (Impact: 5.3)
  * `loadSessions` **(Callbacks & Closures)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 27
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 17`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 38.49
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.164983
  * `Imports (Out-Degree: 0):` crypto
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/lib/editor/ui.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.434)
- **Top Global Matches:** file_cluster_10: 7.434, file_cluster_15: 7.662, file_cluster_16: 8.996
- **Magnitude:** 85.82 | **LOC:** 118 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 21.912; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.7%), Complexity Load (formerly Cognitive Load) (83.0%), Guard Balance (formerly Safety Score) (56.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `editor` **(Compute Cores)** (Impact: 11.3)
  * `icon` **(Defensive Guards)** (Impact: 8.0)
  * `ensureSlash` **(Compute Cores)** (Impact: 6.5)
  * `moduleResource` **(Defensive Guards)** (Impact: 6.2)
  * `init` **(State Mutators)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.912
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.049383
  * `Imports (Out-Degree: 2):` util, theme, crypto, express, fs, mime, mustache, path
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/admin/plugins.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.79)
- **Top Global Matches:** file_cluster_10: 5.79, file_cluster_15: 8.951, file_cluster_2: 9.15
- **Magnitude:** 83.86 | **LOC:** 83 | **CtrlFlow:** 9.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 22.316; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.8%), Complexity Load (formerly Cognitive Load) (98.9%), Guard Balance (formerly Safety Score) (54.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getConfig` **(Defensive Guards)** (Impact: 8.2)
  * `getAll` **(Callbacks & Closures)** (Impact: 7.9)
  * `getCatalogs` **(Callbacks & Closures)** (Impact: 4.3)
  * `getModule` **(Callbacks & Closures)** (Impact: 2.3)
  * `init` **(State Mutators)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 35
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 22.316
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.049383
  * `Imports (Out-Degree: 1):` util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/admin/flows.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.407)
- **Top Global Matches:** file_cluster_10: 7.407, file_cluster_9: 9.368, file_cluster_15: 9.465
- **Magnitude:** 74.82 | **LOC:** 96 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 22.316; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (91.2%), Complexity Load (formerly Cognitive Load) (79.0%), Guard Balance (formerly Safety Score) (50.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `post` **(Defensive Guards)** (Impact: 17.0)
  * `get` **(Defensive Guards)** (Impact: 11.3)
  * `postState` **(Callbacks & Closures)** (Impact: 4.1)
  * `getState` **(Callbacks & Closures)** (Impact: 2.3)
  * `init` **(State Mutators)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 23
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 22.316
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.049383
  * `Imports (Out-Degree: 1):` util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/admin/settings.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.532)
- **Top Global Matches:** file_cluster_15: 7.532, file_cluster_10: 7.81, file_cluster_9: 8.183
- **Magnitude:** 68.58 | **LOC:** 72 | **CtrlFlow:** 28.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 22.316; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (59.0%), Complexity Load (formerly Cognitive Load) (55.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `extend` **(Compute Cores)** (Impact: 21.9)
  * `runtimeSettings` **(Compute Cores)** (Impact: 7.8)
  * `init` **(State Mutators)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 18
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 22.316
  * `Betweenness (structural):` 0.000712 | `Closeness (structural):` 0.049383
  * `Imports (Out-Degree: 1):` theme, util, clone
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/util.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.355)
- **Top Global Matches:** file_cluster_15: 7.355, file_cluster_10: 7.508, file_cluster_16: 8.315
- **Magnitude:** 65.26 | **LOC:** 80 | **CtrlFlow:** 34.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **2**; blast radius 281.081; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (71.2%), Guard Balance (formerly Safety Score) (60.0%), Debt Markers (formerly Tech Debt) (58.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rejectHandler` **(Compute Cores)** (Impact: 16.9)
  * `errorHandler` **(Many-Argument Workhorses)** (Impact: 9.5)
  * `getRequestLogObject` **(Compute Cores)** (Impact: 7.4)
  * `createExpressApp` **(Compute Cores)** (Impact: 4.8)
  * `determineLangFromHeaders` **(Compute Cores)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 5`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 281.081
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.6
  * `Imports (Out-Degree: 0):` util, express
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `package/lib/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.77)
- **Top Global Matches:** file_cluster_11: 6.77, file_cluster_15: 7.221, file_cluster_16: 8.065
- **Magnitude:** 61.54 | **LOC:** 147 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 20.095; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Guard Balance (formerly Safety Score) (56.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (39.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init` **(Many-Argument Workhorses)** (Impact: 36.5)
    * *Intent:* /** * Initialise the module. */
  * `start` **(Interface Declarations)** (Impact: 2.2)
    * *Intent:* /** * Start the module. */
  * `stop` **(State Mutators)** (Impact: 2.2)
    * *Intent:* /** * Stop the module. */
  * `httpAdmin` **(Interface Declarations)** (Impact: 1.1)
    * *Intent:* /** * The Express app used to serve the Node-RED Editor */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 20.095
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` admin, auth, editor, util, body-parser, cors, passport
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/lib/editor/library.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.657)
- **Top Global Matches:** file_cluster_10: 7.657, file_cluster_15: 8.728, file_cluster_9: 9.374
- **Magnitude:** 49.12 | **LOC:** 82 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 21.912; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.9%), Complexity Load (formerly Cognitive Load) (70.3%), Dead Code Surface (formerly Dead Code) (66.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getEntry` **(Defensive Guards)** (Impact: 11.5)
    * *Intent:* // getLibraryConfig: function(req,res) { // var opts = { // user: req.user, // library: req.params.i...
  * `saveEntry` **(Defensive Guards)** (Impact: 8.0)
  * `init` **(State Mutators)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 9
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 6`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.912
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.049383
  * `Imports (Out-Degree: 1):` util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/admin/context.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.016)
- **Top Global Matches:** file_cluster_10: 5.016, file_cluster_2: 8.542, file_cluster_13: 8.646
- **Magnitude:** 43.3 | **LOC:** 62 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 22.316; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (78.2%), Mutation Surface (formerly State Flux) (77.9%), Guard Balance (formerly Safety Score) (51.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get` **(Callbacks & Closures)** (Impact: 4.4)
  * `delete` **(Callbacks & Closures)** (Impact: 2.5)
  * `init` **(State Mutators)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 22.316
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.049383
  * `Imports (Out-Degree: 1):` util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/editor/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.306)
- **Top Global Matches:** file_cluster_10: 8.306, file_cluster_15: 9.384, file_cluster_16: 9.751
- **Magnitude:** 42.64 | **LOC:** 133 | **CtrlFlow:** 9.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 23.511; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.8%), Debt Markers (formerly Tech Debt) (85.9%), Guard Balance (formerly Safety Score) (55.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init` **(Many-Argument Workhorses)** (Impact: 17.9)
  * `ensureRuntimeStarted` **(Callbacks & Closures)** (Impact: 6.5)
  * `start` **(Callbacks & Closures)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 4`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 14`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 23.511
  * `Betweenness (structural):` 0.011396 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 11):` nodes, auth, util, comms, credentials, library, locales, projects...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/auth/permissions.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.723)
- **Top Global Matches:** file_cluster_1: 5.723, file_cluster_3: 48.211, file_cluster_8: 70.041
- **Magnitude:** 40.5 | **LOC:** 66 | **CtrlFlow:** 37.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 38.49; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Guard Balance (formerly Safety Score) (52.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (32.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `hasPermission` **(Compute Cores)** (Impact: 29.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 38.49
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.164983
  * `Imports (Out-Degree: 0):` util
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/lib/editor/sshkeys.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.39)
- **Top Global Matches:** file_cluster_10: 5.39, file_cluster_2: 8.772, file_cluster_13: 8.941
- **Magnitude:** 39.62 | **LOC:** 95 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 29.408; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (92.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `app` **(Callbacks & Closures)** (Impact: 4.4)
  * `init` **(State Mutators)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Async & Concurrency (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 8`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 29.408
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.055556
  * `Imports (Out-Degree: 1):` util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/admin/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.001)
- **Top Global Matches:** file_cluster_9: 8.001, file_cluster_16: 13.375, file_cluster_15: 13.417
- **Magnitude:** 28.14 | **LOC:** 102 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 23.511; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (69.5%), Guard Balance (formerly Safety Score) (52.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Dead Code Surface (formerly Dead Code) (30.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init` **(Many-Argument Workhorses)** (Impact: 20.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 5`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 23.511
  * `Betweenness (structural):` 0.009259 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 9):` auth, util, context, diagnostics, flow, flows, nodes, plugins...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/admin/flow.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.121)
- **Top Global Matches:** file_cluster_10: 5.121, file_cluster_2: 8.852, file_cluster_13: 8.982
- **Magnitude:** 28.02 | **LOC:** 74 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 22.316; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.7%), Connectivity (formerly Api Exposure) (51.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `put` **(Callbacks & Closures)** (Impact: 2.4)
  * `get` **(Callbacks & Closures)** (Impact: 2.3)
  * `post` **(Callbacks & Closures)** (Impact: 2.3)
  * `delete` **(Callbacks & Closures)** (Impact: 2.3)
  * `init` **(State Mutators)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 22.316
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.049383
  * `Imports (Out-Degree: 1):` util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/auth/clients.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.734)
- **Top Global Matches:** file_cluster_10: 6.734, file_cluster_15: 7.426, file_cluster_2: 7.849
- **Magnitude:** 24.88 | **LOC:** 32 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 26.841; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (91.7%), Complexity Load (formerly Cognitive Load) (58.5%), Guard Balance (formerly Safety Score) (53.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get` **(Compute Cores)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 26.841
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.106754
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/editor/locales.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.213)
- **Top Global Matches:** file_cluster_10: 6.213, file_cluster_15: 8.098, file_cluster_2: 8.802
- **Magnitude:** 23.78 | **LOC:** 55 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 21.912; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (83.2%), Guard Balance (formerly Safety Score) (53.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (39.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get` **(Callbacks & Closures)** (Impact: 7.8)
  * `loadResource` **(Compute Cores)** (Impact: 5.7)
  * `init` **(State Mutators)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 5
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 3`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.912
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.049383
  * `Imports (Out-Degree: 0):` util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/admin/diagnostics.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.491)
- **Top Global Matches:** file_cluster_9: 8.491, file_cluster_10: 8.517, file_cluster_15: 9.529
- **Magnitude:** 21.46 | **LOC:** 24 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 22.316; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (53.3%), Guard Balance (formerly Safety Score) (50.7%), Mutation Surface (formerly State Flux) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getReport` **(Defensive Guards)** (Impact: 11.1)
  * `init` **(State Mutators)** (Impact: 1.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 22.316
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.049383
  * `Imports (Out-Degree: 1):` util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/editor/settings.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.693)
- **Top Global Matches:** file_cluster_10: 5.693, file_cluster_11: 8.112, file_cluster_13: 9.129
- **Magnitude:** 17.02 | **LOC:** 48 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 21.912; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (76.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (49.9%), Guard Balance (formerly Safety Score) (49.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `updateUserSettings` **(Callbacks & Closures)** (Impact: 2.3)
  * `userSettings` **(Callbacks & Closures)** (Impact: 2.1)
  * `init` **(State Mutators)** (Impact: 1.9)
  * `sshkeys` **(Interface Declarations)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.912
  * `Betweenness (structural):` 0.002849 | `Closeness (structural):` 0.049383
  * `Imports (Out-Degree: 2):` util, sshkeys
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `package/lib/admin/diagnostics.js` (JAVASCRIPT) | Magnitude: 21.46 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Variable Declarations (core_var_decl: 5), Calls & Signatures With Arguments (args: 4), Closures & Lambdas (closures: 4)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `package/lib/auth/index.js` -> **Severity: 2.42** (Bridge: 0.0242 * Flux: 99.9181%)
- `package/lib/editor/index.js` -> **Severity: 1.091** (Bridge: 0.0114 * Flux: 95.7598%)
- `package/lib/auth/strategies.js` -> **Severity: 0.854** (Bridge: 0.0085 * Flux: 99.8804%)
- `package/lib/editor/comms.js` -> **Severity: 0.712** (Bridge: 0.0071 * Flux: 99.9961%)
- `package/lib/admin/index.js` -> **Severity: 0.644** (Bridge: 0.0093 * Flux: 69.5467%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `package/lib/util.js` -> **Severity: 36.0** (Embedded: 0.6 * Error Risk: 60.0003%)
- `package/lib/editor/theme.js` -> **Severity: 13.706** (Embedded: 0.1815 * Error Risk: 75.5258%)
- `package/lib/auth/users.js` -> **Severity: 10.999** (Embedded: 0.165 * Error Risk: 66.6663%)
- `package/lib/auth/tokens.js` -> **Severity: 10.101** (Embedded: 0.165 * Error Risk: 61.2235%)
- `package/lib/auth/permissions.js` -> **Severity: 8.602** (Embedded: 0.165 * Error Risk: 52.1415%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `package/lib/util.js` -> **Severity: 28108.1** (Blast Radius: 281.081 * Doc Risk: 100.0%)
- `package/lib/editor/theme.js` -> **Severity: 5081.4** (Blast Radius: 56.46 * Doc Risk: 90.0%)
- `package/lib/auth/permissions.js` -> **Severity: 3849.0** (Blast Radius: 38.49 * Doc Risk: 100.0%)
- `package/lib/auth/tokens.js` -> **Severity: 3849.0** (Blast Radius: 38.49 * Doc Risk: 100.0%)
- `package/lib/auth/users.js` -> **Severity: 3849.0** (Blast Radius: 38.49 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 681 call pairs -- scoped 20.1%, unique 0.0%, ambiguous 0.6%, external 79.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 681 | 20.1% | 0.0% | 0.6% | 79.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 26 source files by call graph, 0 headers by include count, 2 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `package/lib/util.js` | 16 | 41 | 1 |
| `package/lib/auth/index.js` | 4 | 4 | 0 |
| `package/lib/editor/theme.js` | 3 (+1 possible) | 3 | 7 |
| `package/lib/auth/permissions.js` | 2 | 2 | 4 |
| `package/lib/auth/tokens.js` | 2 | 2 | 7 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @node-red/util | 7 | 7 | 0 |
| clone | 3 | 3 | 0 |
| passport | 3 | 3 | 0 |
| express | 2 | 2 | 0 |
| @node-rs/bcrypt | 1 | 1 | 0 |
| bcryptjs | 1 | 1 | 0 |
| body-parser | 1 | 1 | 0 |
| cors | 1 | 1 | 0 |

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
