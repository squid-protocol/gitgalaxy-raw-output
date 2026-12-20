# ARCHITECTURAL_BRIEF: css_doom_typescript
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/yurkagon/Doom-Nukem-CSS.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 210 analyzed artifact(s), 5668 LOC.
- **Load-bearing artifact:** `src/State/index.ts` -- 21 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/classes/Level/defaultAssets.ts` -- pulls in 32 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/classes/LevelMap/CollisionDetector/CollisionDetector.ts` at magnitude 116.62 (structural weight, not risk).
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
| Total Artifacts | 273 |
| Analyzed Artifacts (Scanned) | 210 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 63 |
| Total LOC | 5668 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 76.9% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5975 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0477 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 21.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 5.3499 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 37 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 172 | 3361 | 81.9% |
| CSS | 33 | 2202 | 15.7% |
| MARKDOWN | 1 | 0 | 0.5% |
| PLAINTEXT | 1 | 0 | 0.5% |
| HTML | 1 | 20 | 0.5% |
| JSON | 1 | 18 | 0.5% |
| JAVASCRIPT | 1 | 67 | 0.5% |

## 4.1 SOURCE ENCODINGS
All 210 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 47%, Declarative / Non-Code 19%, Large Core Modules 6%, Callbacks & Closures Files 6%, Encapsulated Accessors Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 208 | 99.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2 | 1.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 63*

**Composition by Extension & Reason:**
- `.jpg`: 23x Excluded (Explicitly Denied Extension: '.jpg')
- `.png`: 20x Excluded (Explicitly Denied Extension: '.png')
- `.wav`: 10x Excluded (Explicitly Denied Extension: '.wav')
- `.mp3`: 3x Excluded (Explicitly Denied Extension: '.mp3')
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.gif`: 2x Excluded (Explicitly Denied Extension: '.gif')
- `.json`: 1x Excluded (ignored directory: .vscode)
- `.template`: 1x Excluded (Unsupported Extension: '.template')
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 10.4 | 5.1 | 5.1 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 68.5 | 12.3 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.9 | 1.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 2.7 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 86.5 | 18.2 | 17.3 | 3.5 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 8.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 13.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 40.8 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 36.1 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 10 | 5 | 0 | `src/ui/screens/Menu/Menu.tsx` |
| cleanup | 10 | 8 | 0 | `src/classes/Scene/UpdateStrategy/TimeoutStrategy.ts` |
| guards | 222 | 46 | 4 | `src/classes/Enemy/Enemy.ts` |
| danger | 7 | 6 | 0 | `style/index.scss` |
| concurrency | 84 | 21 | 0 | `src/utils/ImageProcessor/ImageProcessor.ts` |
| connectivity | 398 | 172 | 5 | `src/classes/Player/Camera.ts` |
| io | 51 | 20 | 0 | `src/classes/Wall/style.scss` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 2 | 1 | 0 | `src/classes/Player/PlayerController.ts` |
| regex | 4 | 2 | 0 | `webpack.config.js` |
| events | 5 | 3 | 0 | `src/classes/Player/Control.ts` |
| tests | 0 | 0 | 0 | - |
| docs | 1 | 1 | 0 | `public/index.html` |
| debt | 4 | 4 | 0 | `src/classes/Level/Level.ts` |
| mutation | 633 | 100 | 9 | `src/models/House/data.ts` |
| dead_code | 40 | 4 | 0 | `src/models/House/style.scss` |
| credential | 0 | 0 | 0 | - |
| threat | 18 | 1 | 0 | `src/classes/Wall/textureData.ts` |
| ml_ai | 69 | 9 | 0 | `src/classes/LevelMap/CollisionDetector/CollisionDetector.ts` |
| ui | 165 | 41 | 3 | `src/ui/screens/About/About.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `src/classes/Wall/style.scss` (Hits: 18)
- `src/models/House/style.scss` (Hits: 12)
- `public/index.html` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **index.ts** (`src/State/index.ts`) — 21 inbound connections
2. **index.ts** (`src/classes/Sound/index.ts`) — 21 inbound connections
3. **Sound.ts** (`src/classes/Sound/Sound.ts`) — 18 inbound connections
4. **index.ts** (`src/classes/Player/index.ts`) — 16 inbound connections
5. **Player.ts** (`src/classes/Player/Player.ts`) — 14 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **defaultAssets.ts** (`src/classes/Level/defaultAssets.ts`) — 32 outbound dependencies
2. **textureData.ts** (`src/classes/Wall/textureData.ts`) — 19 outbound dependencies
3. **Level.ts** (`src/classes/Level/Level.ts`) — 12 outbound dependencies
4. **level.ts** (`src/levels/level_1/level.ts`) — 12 outbound dependencies
5. **preloadData.ts** (`src/ui/preloadData.ts`) — 12 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `handleWall` **(Many-Argument Workhorses)** (@ `src/classes/LevelMap/CollisionDetector/CollisionDetector.ts`) -> Impact: **69.7** | LOC: 97
- `getCharClassName` **(Compute Cores)** (@ `src/ui/components/Text/getCharClassName.ts`) -> Impact: **25.9** | LOC: 37
- `load` **(Defensive Guards)** (@ `src/classes/Level/Level.ts`) -> Impact: **24.6** | LOC: 96
- `setStatus` **(Stateful Encapsulated Methods)** (@ `src/classes/GameObjectLOD/GameObjectLOD.ts`) -> Impact: **19.8** | LOC: 14
- `logicUpdate` **(Stateful Encapsulated Methods)** (@ `src/classes/Enemy/Enemy.ts`) -> Impact: **16.4** | LOC: 28
- `attachKeyDown` **(Stateful Encapsulated Methods)** (@ `src/classes/Player/Control.ts`) -> Impact: **11.7** | LOC: 13
- `attachKeyUp` **(Stateful Encapsulated Methods)** (@ `src/classes/Player/Control.ts`) -> Impact: **11.7** | LOC: 13
- `update` **(I/O & Config Routines)** (@ `src/classes/Player/PlayerController.ts`) -> Impact: **10.7** | LOC: 33
- `render` **(Generic / Templated Code)** (@ `src/ui/UserInterface.tsx`) -> Impact: **10.0** | LOC: 20
- `addHP` **(Compute Cores)** (@ `src/classes/Player/Player.ts`) -> Impact: **9.2** | LOC: 15

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Generic / Templated Code**: generic / type-parameterized (templated) function
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/classes/Player` | 5 | 284.12 | 52.3% | 0.0% |
| `src/classes/LevelMap/CollisionDetector` | 3 | 130.36 | 24.98% | 0.0% |
| `src/classes/Player/Inventory/Weapon` | 5 | 121.38 | 15.58% | 0.0% |
| `src/utils/ResourceLoader/models` | 4 | 105.78 | 52.64% | 0.0% |
| `src/classes/Level` | 4 | 104.3 | 18.81% | 0.0% |
| `src/classes/Enemy` | 4 | 92.52 | 18.57% | 0.0% |
| `src/classes/Wall` | 6 | 87.71 | 10.49% | 0.0% |
| `src/classes/GameObjectLOD` | 2 | 85.14 | 30.17% | 0.0% |
| `src/classes/Scene` | 4 | 66.84 | 19.71% | 0.0% |
| `src/levels/level_1` | 4 | 64.2 | 7.62% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/helpers/index.ts` -> **99.9447%** Exposure
- `src/models/House/index.ts` -> **81.7574%** Exposure
- `src/ui/index.tsx` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/classes/Player/Control.ts` -> **100.0%** Exposure
- `src/classes/Settings/Settings.ts` -> **100.0%** Exposure
- `src/ui/screens/Game/HUD/HealthBar/Face/Face.tsx` -> **100.0%** Exposure
- `src/ui/screens/Game/HUD/HealthColorFilter/HealthColorFilter.tsx` -> **100.0%** Exposure
- `src/utils/ResourceLoader/models/AudioLoader.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/helpers/index.ts` -> **5** Orphaned Functions | **0** Duplicates
- `src/models/House/index.ts` -> **2** Orphaned Functions | **0** Duplicates
- `src/ui/index.tsx` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `5` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `296` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/classes/LevelMap/CollisionDetector/CollisionDetector.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.448)
- **Top Global Matches:** file_cluster_6: 7.448, file_cluster_8: 12.841, file_cluster_4: 13.492
- **Magnitude:** 116.62 | **LOC:** 150 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 4.392; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.8%), Guard Balance (formerly Safety Score) (58.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleWall` **(Many-Argument Workhorses)** (Impact: 69.7)
  * `getCollisionType` **(Stateful Encapsulated Methods)** (Impact: 5.7)
  * `handleCollision` **(Parameter Forwarders)** (Impact: 4.2)
  * `setCollision` **(Defensive Guards)** (Impact: 1.8)
  * `isCollidedByLocalPosition` **(Encapsulated Accessors)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.392
  * `Betweenness (structural):` 0.001729 | `Closeness (structural):` 0.07058
  * `Imports (Out-Degree: 5):` types, MapHandler, helpers, angle
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/classes/Player/Control.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.657)
- **Top Global Matches:** file_cluster_16: 7.657, file_cluster_15: 8.708, file_cluster_10: 9.49
- **Magnitude:** 92.06 | **LOC:** 102 | **CtrlFlow:** 41.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 2.77; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.8%), Guard Balance (formerly Safety Score) (68.5%), Connectivity (formerly Api Exposure) (33.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `attachKeyDown` **(Stateful Encapsulated Methods)** (Impact: 11.7)
  * `attachKeyUp` **(Stateful Encapsulated Methods)** (Impact: 11.7)
  * `isMoving` **(I/O & Config Routines)** (Impact: 8.6)
  * `attachMouseMove` **(Encapsulated Accessors)** (Impact: 3.6)
  * `attachShot` **(Encapsulated Accessors)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 14`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.77
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.081484
  * `Imports (Out-Degree: 1):` State, jquery, mobx
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/classes/Player/PlayerController.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.985)
- **Top Global Matches:** file_cluster_16: 6.985, file_cluster_13: 7.975, file_cluster_10: 8.075
- **Magnitude:** 79.04 | **LOC:** 132 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 6.587; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (85.6%), Complexity Load (formerly Cognitive Load) (78.2%), Guard Balance (formerly Safety Score) (62.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(I/O & Config Routines)** (Impact: 10.7)
  * `stepsEffect` **(Stateful Encapsulated Methods)** (Impact: 4.5)
  * `moveBy` **(Compute Cores)** (Impact: 4.0)
  * `constructor` **(I/O & Config Routines)** (Impact: 3.8)
  * `onMouseMove` **(Encapsulated Accessors)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 10 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 12`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.587
  * `Betweenness (structural):` 0.01792 | `Closeness (structural):` 0.098057
  * `Imports (Out-Degree: 6):` Scene, Camera, Control, State, mobx, steps
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/classes/Enemy/Enemy.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.441)
- **Top Global Matches:** file_cluster_16: 7.441, file_cluster_15: 8.153, file_cluster_10: 9.373
- **Magnitude:** 77.84 | **LOC:** 150 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 5.532; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Concurrency Surface (formerly Concurrency) (79.9%), Complexity Load (formerly Cognitive Load) (61.1%), Guard Balance (formerly Safety Score) (59.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `logicUpdate` **(Stateful Encapsulated Methods)** (Impact: 16.4)
  * `update` **(I/O & Config Routines)** (Impact: 6.5)
  * `setState` **(Compute Cores)** (Impact: 6.3)
  * `onDie` **(Encapsulated Accessors)** (Impact: 2.5)
  * `constructor` **(Parameter Forwarders)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 13`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 9`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.532
  * `Betweenness (structural):` 0.032935 | `Closeness (structural):` 0.076411
  * `Imports (Out-Degree: 12):` Sprite, style.scss, types, State, Item, Player, Scene, helpers...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/classes/GameObjectLOD/GameObjectLOD.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.995)
- **Top Global Matches:** file_cluster_16: 5.995, file_cluster_11: 7.464, file_cluster_15: 7.648
- **Magnitude:** 73.62 | **LOC:** 117 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 6.267; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.1%), Complexity Load (formerly Cognitive Load) (55.2%), Connectivity (formerly Api Exposure) (11.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setStatus` **(Stateful Encapsulated Methods)** (Impact: 19.8)
  * `darknessLevelUpdater` **(Stateful Encapsulated Methods)** (Impact: 5.2)
  * `getDistanceToPlayer` **(Compute Cores)** (Impact: 4.5)
  * `visionStatusUpdater` **(Stateful Encapsulated Methods)** (Impact: 3.7)
  * `update` **(Interface Declarations)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.267
  * `Betweenness (structural):` 0.012733 | `Closeness (structural):` 0.080995
  * `Imports (Out-Degree: 6):` State, GameObject, Player, helpers, jquery
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/classes/Level/Level.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 8.88)
- **Top Global Matches:** file_cluster_11: 8.88, file_cluster_16: 9.475, file_cluster_15: 9.598
- **Magnitude:** 72.9 | **LOC:** 128 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 6.682; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Complexity Load (formerly Cognitive Load) (57.1%), Guard Balance (formerly Safety Score) (47.3%), Connectivity (formerly Api Exposure) (36.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load` **(Defensive Guards)** (Impact: 24.6)
  * `method` **(I/O & Config Routines)** (Impact: 6.2)
  * `start` **(I/O & Config Routines)** (Impact: 3.5)
  * `update` **(I/O & Config Routines)** (Impact: 3.4)
  * `loadLevelData` **(Encapsulated Accessors)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Async & Concurrency (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.682
  * `Betweenness (structural):` 0.063545 | `Closeness (structural):` 0.07788
  * `Imports (Out-Degree: 18):` defaultAssets, types, State, BackgroundMusic, LevelMap, Player, Scene, SkyBox...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/classes/Player/Inventory/Weapon/Weapon.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.686)
- **Top Global Matches:** file_cluster_16: 7.686, file_cluster_11: 8.626, file_cluster_15: 8.87
- **Magnitude:** 71.64 | **LOC:** 137 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **10**; blast radius 8.465; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (96.3%), Mutation Surface (formerly State Flux) (96.0%), Guard Balance (formerly Safety Score) (56.8%), Complexity Load (formerly Cognitive Load) (56.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getShootingAngle` **(Stateful Encapsulated Methods)** (Impact: 8.9)
  * `getPotentiallyShootableEnemies` **(Callbacks & Closures)** (Impact: 6.5)
  * `shot` **(I/O & Config Routines)** (Impact: 6.0)
  * `addBullets` **(Compute Cores)** (Impact: 4.7)
  * `shootingStrategy` **(Encapsulated Accessors)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 8
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 10`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.465
  * `Betweenness (structural):` 0.02798 | `Closeness (structural):` 0.087092
  * `Imports (Out-Degree: 11):` types, State, Enemy, Player, Scene, Sound, helpers, lodash...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/classes/Player/Camera.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.379)
- **Top Global Matches:** file_cluster_16: 6.379, file_cluster_11: 6.758, file_cluster_15: 7.107
- **Magnitude:** 54.16 | **LOC:** 121 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 2.77; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.1%), Guard Balance (formerly Safety Score) (57.5%), Connectivity (formerly Api Exposure) (38.7%), Complexity Load (formerly Cognitive Load) (33.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rotate` **(Stateful Encapsulated Methods)** (Impact: 4.8)
  * `isObjectVisibleFromFov` **(Parameter Forwarders)** (Impact: 2.4)
  * `setPosition` **(State Mutators)** (Impact: 2.1)
  * `moveBy` **(Parameter Forwarders)** (Impact: 1.9)
  * `convertRealPositionToCameraPosition` **(Encapsulated Accessors)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 4`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.77
  * `Betweenness (structural):` 0.003928 | `Closeness (structural):` 0.08132
  * `Imports (Out-Degree: 3):` GameObject, angle, jquery, constants
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/classes/Player/Player.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.019)
- **Top Global Matches:** file_cluster_16: 7.019, file_cluster_11: 7.073, file_cluster_15: 7.552
- **Magnitude:** 47.34 | **LOC:** 67 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **4**; blast radius 22.354; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.2%), Complexity Load (formerly Cognitive Load) (60.8%), Connectivity (formerly Api Exposure) (59.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addHP` **(Compute Cores)** (Impact: 9.2)
  * `getInstance` **(Interface Declarations)** (Impact: 3.5)
  * `update` **(State Mutators)** (Impact: 3.2)
  * `onShot` **(Encapsulated Accessors)** (Impact: 2.2)
  * `constructor` **(Encapsulated Accessors)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 4`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 22.354
  * `Betweenness (structural):` 0.075064 | `Closeness (structural):` 0.124608
  * `Imports (Out-Degree: 4):` Inventory, PlayerController, State, mobx
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `src/classes/Scene/SceneController.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.217)
- **Top Global Matches:** file_cluster_16: 7.217, file_cluster_15: 7.412, file_cluster_11: 8.976
- **Magnitude:** 46.2 | **LOC:** 101 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 13.856; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (60.9%), Complexity Load (formerly Cognitive Load) (58.9%), Connectivity (formerly Api Exposure) (22.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(Stateful Encapsulated Methods)** (Impact: 4.8)
  * `init` **(Compute Cores)** (Impact: 3.4)
  * `updateFrame` **(Stateful Encapsulated Methods)** (Impact: 2.9)
  * `unSubscribeGameObject` **(Parameter Forwarders)** (Impact: 1.7)
  * `subscribeGameObject` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 7`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.856
  * `Betweenness (structural):` 0.035864 | `Closeness (structural):` 0.091006
  * `Imports (Out-Degree: 8):` UpdateStrategy, types, GameObject, LevelMap, Player, helpers, jquery
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/utils/ResourceLoader/models/AudioLoader.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.57)
- **Top Global Matches:** file_cluster_10: 5.57, file_cluster_2: 8.628, file_cluster_15: 8.741
- **Magnitude:** 42.78 | **LOC:** 41 | **CtrlFlow:** 13.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 6.214; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (56.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleUrl` **(Callbacks & Closures)** (Impact: 8.6)
  * `onEnd` **(Callbacks & Closures)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 18
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 1`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.214
  * `Betweenness (structural):` 0.001116 | `Closeness (structural):` 0.089324
  * `Imports (Out-Degree: 1):` UrlLoader
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/classes/Player/Inventory/Inventory.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.431)
- **Top Global Matches:** file_cluster_13: 8.431, file_cluster_15: 8.479, file_cluster_16: 9.259
- **Magnitude:** 42.42 | **LOC:** 65 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 12.186; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (86.8%), Mutation Surface (formerly State Flux) (76.9%), Guard Balance (formerly Safety Score) (53.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `clickHandler` **(Stateful Encapsulated Methods)** (Impact: 7.6)
  * `changeWeapon` **(Compute Cores)** (Impact: 5.1)
  * `getWeaponByType` **(Parameter Forwarders)** (Impact: 1.6)
  * `constructor` **(State Mutators)** (Impact: 1.1)
  * `weapon` **(Annotated & Test Methods)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 5
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 4`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.186
  * `Betweenness (structural):` 0.039202 | `Closeness (structural):` 0.098295
  * `Imports (Out-Degree: 6):` Weapon, types, mobx, sleep
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/classes/Wall/Wall.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 8.387)
- **Top Global Matches:** file_cluster_16: 8.387, file_cluster_10: 8.686, file_cluster_15: 9.243
- **Magnitude:** 42.1 | **LOC:** 114 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 5.106; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Guard Balance (formerly Safety Score) (52.4%), Mutation Surface (formerly State Flux) (43.0%), Complexity Load (formerly Cognitive Load) (38.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `start` **(I/O & Config Routines)** (Impact: 6.2)
  * `generateTextures` **(Callbacks & Closures)** (Impact: 3.8)
  * `constructor` **(State Mutators)** (Impact: 2.6)
  * `getFaces` **(Encapsulated Accessors)** (Impact: 2.4)
  * `getTextureData` **(Encapsulated Accessors)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 5
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 9`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.106
  * `Betweenness (structural):` 0.025776 | `Closeness (structural):` 0.074171
  * `Imports (Out-Degree: 10):` data, style.scss, textureData, types, State, MapHandler, Model, lodash...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/utils/ImageProcessor/ImageProcessor.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.579)
- **Top Global Matches:** file_cluster_16: 7.579, file_cluster_0: 8.133, file_cluster_10: 8.777
- **Magnitude:** 41.82 | **LOC:** 61 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 4.202; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (57.5%), Guard Balance (formerly Safety Score) (52.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `applyBrightness` **(Parameter Forwarders)** (Impact: 2.5)
  * `createImageElement` **(Stateful Encapsulated Methods)** (Impact: 2.1)
  * `createImageCanvasContext` **(Encapsulated Accessors)** (Impact: 1.9)
  * `getImageData` **(Encapsulated Accessors)** (Impact: 1.8)
  * `getUrlFromImageData` **(Encapsulated Accessors)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Async & Concurrency (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.202
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.066059
  * `Imports (Out-Degree: 0):` image-brightness, image-filter-core
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/classes/Settings/Settings.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.811)
- **Top Global Matches:** file_cluster_13: 5.811, file_cluster_2: 6.549, file_cluster_15: 7.456
- **Magnitude:** 36.42 | **LOC:** 43 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 8.318; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (81.9%), Guard Balance (formerly Safety Score) (63.2%), Complexity Load (formerly Cognitive Load) (39.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(I/O & Config Routines)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.318
  * `Betweenness (structural):` 0.057753 | `Closeness (structural):` 0.107137
  * `Imports (Out-Degree: 1):` Level, mobx
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/ui/screens/Game/HUD/HealthBar/Face/Face.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.469)
- **Top Global Matches:** file_cluster_11: 7.469, file_cluster_16: 7.811, file_cluster_0: 7.884
- **Magnitude:** 31.28 | **LOC:** 55 | **CtrlFlow:** 12.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 4.404; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (62.7%), Guard Balance (formerly Safety Score) (56.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getFaceState` **(Encapsulated Accessors)** (Impact: 3.6)
  * `startIteration` **(Encapsulated Accessors)** (Impact: 3.5)
  * `render` **(Interface Declarations)** (Impact: 1.2)
  * `componentDidMount` **(State Mutators)** (Impact: 1.1)
  * `componentWillUnmount` **(State Mutators)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 3`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.404
  * `Betweenness (structural):` 0.000506 | `Closeness (structural):` 0.016082
  * `Imports (Out-Degree: 2):` style.scss, types, react
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/classes/MapHandler/MapHandler.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.711)
- **Top Global Matches:** file_cluster_16: 5.711, file_cluster_15: 6.594, file_cluster_2: 6.928
- **Magnitude:** 28.4 | **LOC:** 85 | **CtrlFlow:** 4.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 8.321; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (79.1%), Guard Balance (formerly Safety Score) (51.6%), Connectivity (formerly Api Exposure) (32.2%), Complexity Load (formerly Cognitive Load) (15.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `forEach` **(Compute Cores)** (Impact: 6.3)
  * `getSymbolByLocalPosition` **(Encapsulated Accessors)** (Impact: 1.8)
  * `getLocalPosition` **(Encapsulated Accessors)** (Impact: 1.8)
  * `getRealPositionFromLocalPosition` **(Encapsulated Accessors)** (Impact: 1.7)
  * `normalizePosition` **(Encapsulated Accessors)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.321
  * `Betweenness (structural):` 0.000545 | `Closeness (structural):` 0.080822
  * `Imports (Out-Degree: 1):` types
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/utils/ResourceLoader/models/ImageLoader.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.883)
- **Top Global Matches:** file_cluster_10: 4.883, file_cluster_2: 8.153, file_cluster_15: 8.241
- **Magnitude:** 27.7 | **LOC:** 26 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 6.214; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.6%), Complexity Load (formerly Cognitive Load) (65.9%), Guard Balance (formerly Safety Score) (56.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleUrl` **(Callbacks & Closures)** (Impact: 6.1)
  * `onEnd` **(Callbacks & Closures)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.214
  * `Betweenness (structural):` 0.001116 | `Closeness (structural):` 0.089324
  * `Imports (Out-Degree: 1):` UrlLoader
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/ui/components/Text/getCharClassName.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.87)
- **Top Global Matches:** file_cluster_1: 5.87, file_cluster_3: 48.222, file_cluster_8: 70.049
- **Magnitude:** 27.62 | **LOC:** 40 | **CtrlFlow:** 47.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 4.125; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (20.1%), Complexity Load (formerly Cognitive Load) (16.2%), Test Surface (formerly Verification) (2.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getCharClassName` **(Compute Cores)** (Impact: 25.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.125
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.036252
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/classes/Sprite/Sprite.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 8.738)
- **Top Global Matches:** file_cluster_11: 8.738, file_cluster_16: 9.1, file_cluster_15: 9.406
- **Magnitude:** 26.12 | **LOC:** 74 | **CtrlFlow:** 9.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 4.849; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (87.1%), Guard Balance (formerly Safety Score) (54.9%), Connectivity (formerly Api Exposure) (28.8%), Complexity Load (formerly Cognitive Load) (28.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(I/O & Config Routines)** (Impact: 6.0)
  * `constructor` **(State Mutators)** (Impact: 1.7)
  * `onDarknessUpdate` **(Encapsulated Accessors)** (Impact: 1.6)
  * `start` **(Interface Declarations)** (Impact: 1.5)
  * `destroy` **(State Mutators)** (Impact: 1.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 6`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.849
  * `Betweenness (structural):` 0.008653 | `Closeness (structural):` 0.068408
  * `Imports (Out-Degree: 8):` style.scss, types, GameObjectLOD, Player, helpers, jquery
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/ui/screens/Menu/Menu.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 9.567)
- **Top Global Matches:** file_cluster_0: 9.567, file_cluster_11: 11.006, file_cluster_10: 11.433
- **Magnitude:** 24.96 | **LOC:** 97 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 4.053; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (72.9%), Guard Balance (formerly Safety Score) (53.1%), Concurrency Surface (formerly Concurrency) (44.9%), Complexity Load (formerly Cognitive Load) (19.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `render` **(Generic / Templated Code)** (Impact: 4.0)
  * `startMenu` **(Callbacks & Closures)** (Impact: 2.5)
  * `onMenuInit` **(Encapsulated Accessors)** (Impact: 1.4)
  * `onClick` **(Interface Declarations)** (Impact: 1.2)
  * `onClick` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 11`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.053
  * `Betweenness (structural):` 0.004026 | `Closeness (structural):` 0.013291
  * `Imports (Out-Degree: 14):` style.scss, State, BackgroundMusic, react, menu_music, start_menu, ButtonGroup, types...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/helpers/angle.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.395)
- **Top Global Matches:** file_cluster_10: 6.395, file_cluster_15: 6.789, file_cluster_11: 8.544
- **Magnitude:** 22.56 | **LOC:** 40 | **CtrlFlow:** 10.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 3.368; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (64.5%), Complexity Load (formerly Cognitive Load) (6.9%), Test Surface (formerly Verification) (2.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `isAngleBetween` **(Compute Cores)** (Impact: 6.5)
  * `getAngleBetween` **(Parameter Forwarders)** (Impact: 2.1)
  * `normalize` **(Parameter Forwarders)** (Impact: 1.7)
  * `normalize180` **(Parameter Forwarders)** (Impact: 1.7)
  * `toRad` **(Callbacks & Closures)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.368
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.082566
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/utils/ResourceLoader/ResourceLoader.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.802)
- **Top Global Matches:** file_cluster_10: 7.802, file_cluster_15: 8.148, file_cluster_16: 8.882
- **Magnitude:** 22.56 | **LOC:** 48 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 6.4; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (96.6%), Mutation Surface (formerly State Flux) (57.5%), Guard Balance (formerly Safety Score) (52.1%), Complexity Load (formerly Cognitive Load) (29.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load` **(Compute Cores)** (Impact: 8.6)
  * `handler` **(Callbacks & Closures)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 5`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.4
  * `Betweenness (structural):` 0.003265 | `Closeness (structural):` 0.091295
  * `Imports (Out-Degree: 5):` AudioLoader, ImageLoader, OperationHandler, types, sleep
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/State/Loader.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.247)
- **Top Global Matches:** file_cluster_13: 6.247, file_cluster_10: 6.754, file_cluster_15: 8.702
- **Magnitude:** 22.14 | **LOC:** 37 | **CtrlFlow:** 11.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 4.496; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (64.0%), Connectivity (formerly Api Exposure) (60.2%), Guard Balance (formerly Safety Score) (51.4%), Mutation Surface (formerly State Flux) (26.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadResources` **(Callbacks & Closures)** (Impact: 5.8)
  * `addLoadedItem` **(Annotated & Test Methods)** (Impact: 1.6)
  * `setLoadingStatus` **(Annotated & Test Methods)** (Impact: 1.6)
  * `onUpdate` **(Callbacks & Closures)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.496
  * `Betweenness (structural):` 0.003975 | `Closeness (structural):` 0.107209
  * `Imports (Out-Degree: 3):` ResourceLoader, types, mobx
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/ui/screens/Game/HUD/HealthColorFilter/HealthColorFilter.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.855)
- **Top Global Matches:** file_cluster_9: 6.855, file_cluster_16: 12.596, file_cluster_15: 12.617
- **Magnitude:** 21.32 | **LOC:** 31 | **CtrlFlow:** 28.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 4.475; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (58.5%), Complexity Load (formerly Cognitive Load) (39.0%), Connectivity (formerly Api Exposure) (34.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `render` **(I/O & Config Routines)** (Impact: 6.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.475
  * `Betweenness (structural):` 0.003773 | `Closeness (structural):` 0.015502
  * `Imports (Out-Degree: 3):` style.scss, Player, mobx-react, react
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `src/ui/components/BackButton/BackButton.tsx` (TYPESCRIPT) | Magnitude: 6.42 | Delta: **0.087** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Space Indentation (indent_spaces: 10), Imports & Includes (import: 6), UI Components (ui_framework: 5)
- `src/ui/screens/Game/HUD/WeaponBar/WeaponBar.tsx` (TYPESCRIPT) | Magnitude: 5.14 | Delta: **0.134** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Imports & Includes (import: 6), UI Components (ui_framework: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `src/ui/components/ButtonGroup/ButtonGroup.tsx` (TYPESCRIPT) | Magnitude: 4.52 | Delta: **0.147** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 5), Calls & Signatures With Arguments (args: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `src/State/State.ts` (TYPESCRIPT) | Magnitude: 13.6 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Public / Exported Surface (api: 7), Imports & Includes (import: 5)
- `src/classes/Player/Inventory/Inventory.ts` (TYPESCRIPT) | Magnitude: 42.42 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Branches & Conditionals (branch: 7), Public / Exported Surface (api: 7)
- `src/classes/Scene/UpdateStrategy/IntervalStrategy.ts` (TYPESCRIPT) | Magnitude: 12.42 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Public / Exported Surface (api: 3), Calls & Signatures With Arguments (args: 2)
- `src/models/House/index.ts` (TYPESCRIPT) | Magnitude: 10.84 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Imports & Includes (import: 4), Branches & Conditionals (branch: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/items/MedkitItem/MedkitItem.ts` (TYPESCRIPT) | Magnitude: 10.22 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Imports & Includes (import: 7), Calls & Signatures With Arguments (args: 3)
- `src/classes/Item/Item.ts` (TYPESCRIPT) | Magnitude: 10.28 | Delta: **0.171** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 7), Variable Declarations (core_var_decl: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `src/classes/Player/Player.ts` (TYPESCRIPT) | Magnitude: 47.34 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Branches & Conditionals (branch: 10), Public / Exported Surface (api: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/levels/level_1/level.ts` (TYPESCRIPT) | Magnitude: 19.78 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Imports & Includes (import: 12), Variable Declarations (core_var_decl: 8)
- `src/levels/level_2/level.ts` (TYPESCRIPT) | Magnitude: 19.7 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 10), Variable Declarations (core_var_decl: 8)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/classes/Player/Player.ts` -> **Severity: 7.506** (Bridge: 0.0751 * Flux: 99.9955%)
- `src/classes/Settings/Settings.ts` -> **Severity: 5.775** (Bridge: 0.0578 * Flux: 100.0%)
- `src/classes/Scene/SceneController.ts` -> **Severity: 3.585** (Bridge: 0.0359 * Flux: 99.9743%)
- `src/classes/Enemy/Enemy.ts` -> **Severity: 3.282** (Bridge: 0.0329 * Flux: 99.6439%)
- `src/classes/Player/Inventory/Inventory.ts` -> **Severity: 3.013** (Bridge: 0.0392 * Flux: 76.8525%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/classes/Sound/Sound.ts` -> **Severity: 7.994** (Embedded: 0.1436 * Error Risk: 55.6895%)
- `src/classes/Player/Player.ts` -> **Severity: 7.63** (Embedded: 0.1246 * Error Risk: 61.2336%)
- `src/State/State.ts` -> **Severity: 7.01** (Embedded: 0.1382 * Error Risk: 50.7142%)
- `src/classes/Settings/Settings.ts` -> **Severity: 6.776** (Embedded: 0.1071 * Error Risk: 63.2477%)
- `src/classes/Player/PlayerController.ts` -> **Severity: 6.16** (Embedded: 0.0981 * Error Risk: 62.822%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/classes/Sound/Sound.ts` -> **Severity: 3033.8** (Blast Radius: 30.338 * Doc Risk: 100.0%)
- `src/classes/Player/Player.ts` -> **Severity: 2235.4** (Blast Radius: 22.354 * Doc Risk: 100.0%)
- `src/classes/Scene/Scene.ts` -> **Severity: 1414.7** (Blast Radius: 14.147 * Doc Risk: 100.0%)
- `src/classes/Scene/SceneController.ts` -> **Severity: 1385.6** (Blast Radius: 13.856 * Doc Risk: 100.0%)
- `src/ui/components/Text/Text.tsx` -> **Severity: 1251.6** (Blast Radius: 12.516 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 484 call pairs -- scoped 52.9%, unique 0.0%, ambiguous 6.4%, external 40.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 478 | 53.6% | 0.0% | 6.5% | 40.0% |
| javascript | 6 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 75 source files by call graph, 0 headers by include count, 135 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/classes/Sound/Sound.ts` | 13 (+4 possible) | 0 | 0 |
| `src/helpers/index.ts` | 10 | 16 | 7 |
| `src/ui/components/Text/Text.tsx` | 8 | 6 | 1 |
| `src/utils/sleep.ts` | 8 | 8 | 5 |
| `src/State/State.ts` | 5 | 6 | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| react | 21 | 21 | 0 |
| jquery | 10 | 10 | 0 |
| mobx | 8 | 8 | 0 |
| mobx-react | 7 | 7 | 0 |
| classnames | 6 | 6 | 0 |
| lodash | 5 | 5 | 0 |
| clean-webpack-plugin | 1 | 1 | 0 |
| copy-webpack-plugin | 1 | 1 | 0 |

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
