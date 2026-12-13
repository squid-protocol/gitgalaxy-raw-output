# ARCHITECTURAL_BRIEF: port_csharp_manageddoom
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/sinshu/managed-doom.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 245 analyzed artifact(s), 41620 LOC.
- **Load-bearing artifact:** `ManagedDoom/src/Doom/Wad/Wad.cs` -- 40 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `README.md` -- pulls in 16 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `ManagedDoom/src/Video/ThreeDRenderer.cs` at magnitude 2232.04 (structural weight, not risk).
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
| Total Artifacts | 350 |
| Analyzed Artifacts (Scanned) | 245 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 105 |
| Total LOC | 41620 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 70.0% |
| Dominant Lang | CSHARP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5784 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2862 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 14.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.0629 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 22 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CSHARP | 243 | 41614 | 99.2% |
| MARKDOWN | 1 | 0 | 0.4% |
| BATCH | 1 | 6 | 0.4% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | bom | 243 |
| utf-8 | utf-8 | 2 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 38%, Large Core Modules (3) 21%, State Mutators Files 21%, Many-Argument Workhorses Files 6%, Compute Cores Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 244 | 99.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1 | 0.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 105*

**Composition by Extension & Reason:**
- `.lmp`: 48x Excluded (Unsupported Extension: '.lmp')
- `.wad`: 35x Excluded (Unsupported Extension: '.wad')
- `.txt`: 8x Excluded (ignored directory: licenses)
- `.png`: 8x Excluded (Explicitly Denied Extension: '.png')
- `.csproj`: 2x Excluded (Unsupported Extension: '.csproj')
- `.cs`: 1x Excluded (Embedded Array/Matrix Payload: 8705 commas in 999 LOC), 1x Excluded (Embedded Array/Matrix Payload: 16385 commas in 2086 LOC)
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.slnx`: 1x Excluded (Unsupported Extension: '.slnx')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 95.9 | 23.4 | 14.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.4 | 40.2 | 53.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 28.0 | 16.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 17.1 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 17.6 | 5.5 | 5.4 | 3.5 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 99.2 | 0.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 58.0 | 90.7 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 8.1 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 67.6 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 602 | 50 | 6 | `ManagedDoom/src/Doom/Game/SaveAndLoad.cs` |
| cleanup | 43 | 17 | 0 | `ManagedDoom/src/Silk/SilkDoom.cs` |
| guards | 2368 | 165 | 23 | `ManagedDoom/src/Doom/Info/DoomInfo.Strings.cs` |
| danger | 53 | 33 | 1 | `ManagedDoom/src/Doom/Wad/Wad.cs` |
| concurrency | 35 | 4 | 0 | `ManagedDoom/src/Silk/SilkMusic.cs` |
| connectivity | 2305 | 243 | 21 | `ManagedDoom/src/Doom/Info/DoomInfo.Strings.cs` |
| io | 18 | 9 | 0 | `ManagedDoom/src/ConfigUtilities.cs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 9 | 5 | 0 | `ManagedDoom/src/Silk/SilkDoom.Run.cs` |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 302 | 36 | 2 | `ManagedDoom/src/Video/ThreeDRenderer.cs` |
| tests | 996 | 28 | 10 | `ManagedDoomTest/src/UnitTests/NodeTest.cs` |
| docs | 457 | 19 | 0 | `ManagedDoom/src/Doom/World/ThingMovement.cs` |
| debt | 71 | 25 | 1 | `ManagedDoom/src/Doom/DeHackEd.cs` |
| mutation | 12203 | 195 | 140 | `ManagedDoom/src/Video/ThreeDRenderer.cs` |
| dead_code | 637 | 147 | 6 | `ManagedDoom/src/Doom/Info/DoomInfo.MobjActions.cs` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 434 | 43 | 2 | `ManagedDoomTest/src/UnitTests/GeometryTest.cs` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **2.5**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `ManagedDoom/src/ConfigUtilities.cs` (Hits: 3)
- `ManagedDoom/src/Doom/Wad/Wad.cs` (Hits: 3)
- `ManagedDoom/src/Config.cs` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Wad.cs** (`ManagedDoom/src/Doom/Wad/Wad.cs`) — 40 inbound connections
2. **Fixed.cs** (`ManagedDoom/src/Doom/Math/Fixed.cs`) — 30 inbound connections
3. **World.cs** (`ManagedDoom/src/Doom/World/World.cs`) — 20 inbound connections
4. **DoomGame.cs** (`ManagedDoom/src/Doom/Game/DoomGame.cs`) — 15 inbound connections
5. **GameContent.cs** (`ManagedDoom/src/Doom/Game/GameContent.cs`) — 14 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **README.md** (`README.md`) — 16 outbound dependencies
2. **SilkDoom.cs** (`ManagedDoom/src/Silk/SilkDoom.cs`) — 9 outbound dependencies
3. **SilkVideo.cs** (`ManagedDoom/src/Silk/SilkVideo.cs`) — 8 outbound dependencies
4. **DeHackEd.cs** (`ManagedDoom/src/Doom/DeHackEd.cs`) — 6 outbound dependencies
5. **SilkMusic.cs** (`ManagedDoom/src/Silk/SilkMusic.cs`) — 6 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `UseSpecialLine` **(Many-Argument Workhorses)** (@ `ManagedDoom/src/Doom/World/MapInteraction.cs`) -> Impact: **370.9** | LOC: 458
  * *Intent:* /// <summary> /// Called when a thing uses a special line. /// Only the front sides of lines are usable. /// </summary>
- `CrossSpecialLine` **(Many-Argument Workhorses)** (@ `ManagedDoom/src/Doom/World/MapInteraction.cs`) -> Impact: **358.6** | LOC: 452
  * *Intent:* //////////////////////////////////////////////////////////// // Line crossing //////////////////////////////////////////////////////////// /// <summar...
- `DrawPassWallRange` **(Many-Argument Workhorses)** (@ `ManagedDoom/src/Video/ThreeDRenderer.cs`) -> Impact: **274.4** | LOC: 491
- `TouchSpecialThing` **(Many-Argument Workhorses)** (@ `ManagedDoom/src/Doom/World/ItemPickup.cs`) -> Impact: **247.9** | LOC: 421
  * *Intent:* /// <summary> /// Check for item pickup. /// </summary>
- `ToString` **(Compute Cores)** (@ `ManagedDoom/src/UserInput/DoomKeyEx.cs`) -> Impact: **157.6** | LOC: 210
- `Parse` **(Compute Cores)** (@ `ManagedDoom/src/UserInput/DoomKeyEx.cs`) -> Impact: **157.6** | LOC: 210
- `SilkToDoom` **(Compute Cores)** (@ `ManagedDoom/src/Silk/SilkUserInput.cs`) -> Impact: **150.6** | LOC: 128
- `DoomToSilk` **(Compute Cores)** (@ `ManagedDoom/src/Silk/SilkUserInput.cs`) -> Impact: **145.4** | LOC: 108
- `DoLocalDoor` **(Many-Argument Workhorses)** (@ `ManagedDoom/src/Doom/World/SectorAction.cs`) -> Impact: **101.5** | LOC: 160
  * *Intent:* /// <summary> /// Open a door manually, no tag value. /// </summary>
- `GetChar` **(Compute Cores)** (@ `ManagedDoom/src/UserInput/DoomKeyEx.cs`) -> Impact: **97.0** | LOC: 130

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `ManagedDoom/src/Doom/World` | 60 | 9951.06 | 22.61% | 19.55% |
| `ManagedDoom/src/Video` | 12 | 4105.2 | 41.49% | 33.87% |
| `ManagedDoom/src/Doom/Game` | 16 | 1859.68 | 20.61% | 14.71% |
| `ManagedDoom/src/Silk` | 8 | 1815.82 | 62.04% | 24.88% |
| `ManagedDoomTest/src/CompatibilityTests` | 11 | 1559.68 | 50.27% | 59.42% |
| `ManagedDoom/src/Doom/Intermission` | 9 | 1370.8 | 24.88% | 13.45% |
| `ManagedDoom/src/Doom` | 3 | 873.16 | 35.66% | 10.69% |
| `ManagedDoom/src/Doom/Info` | 16 | 849.36 | 0.0% | 12.5% |
| `ManagedDoom/src/Doom/Map` | 16 | 838.98 | 18.02% | 26.89% |
| `ManagedDoom/src/Doom/Graphics` | 20 | 821.98 | 20.05% | 16.9% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `ManagedDoom/src/Doom/Info/DoomInfo.MobjActions.cs` -> **100.0%** Exposure
- `ManagedDoom/src/Doom/Info/DoomInfo.PlayerActions.cs` -> **100.0%** Exposure
- `ManagedDoom/src/Doom/Math/Angle.cs` -> **99.9994%** Exposure
- `ManagedDoom/src/Doom/Math/Fixed.cs` -> **99.9988%** Exposure
- `ManagedDoom/src/Audio/ISound.cs` -> **99.9925%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `ManagedDoom/src/Doom/Common/DoomDebug.cs` -> **100.0%** Exposure
- `ManagedDoom/src/Doom/Common/DoomInterop.cs` -> **100.0%** Exposure
- `ManagedDoom/src/Doom/Common/DoomString.cs` -> **100.0%** Exposure
- `ManagedDoom/src/Doom/Doom.cs` -> **100.0%** Exposure
- `ManagedDoom/src/Doom/Game/Demo.cs` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `ManagedDoom/src/Doom/Info/DoomInfo.MobjActions.cs` -> **52** Orphaned Functions | **0** Duplicates
- `ManagedDoom/src/Doom/World/MonsterBehavior.cs` -> **41** Orphaned Functions | **0** Duplicates
- `ManagedDoom/src/Doom/Math/Fixed.cs` -> **30** Orphaned Functions | **0** Duplicates
- `ManagedDoomTest/src/UnitTests/GeometryTest.cs` -> **23** Orphaned Functions | **0** Duplicates
- `ManagedDoom/src/Doom/Info/DoomInfo.PlayerActions.cs` -> **22** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `512` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `ManagedDoom/src/Video/ThreeDRenderer.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.267)
- **Top Global Matches:** file_cluster_6: 7.267, file_cluster_4: 7.268, file_cluster_16: 14.26
- **Magnitude:** 2232.04 | **LOC:** 3058 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 2.619; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.4%), Guard Balance (formerly Safety Score) (74.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DrawPassWallRange` **(Many-Argument Workhorses)** (Impact: 274.4)
  * `DrawSprite` **(Compute Cores)** (Impact: 77.3)
  * `DrawSolidWallRange` **(Many-Argument Workhorses)** (Impact: 58.2)
  * `DrawPlayerSprite` **(Many-Argument Workhorses)** (Impact: 37.5)
  * `DrawCeilingColumn` **(Many-Argument Workhorses)** (Impact: 36.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 349 instances
* *State Mutation (weighted view):* 1224
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 326`, Structural Keywords (return/def/void/export) `structural_boundaries: 444`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 526`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 38`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 24`, Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.619
  * `Betweenness (structural):` 0.001743 | `Closeness (structural):` 0.007765
  * `Imports (Out-Degree: 10):` System, System.Collections.Generic
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ManagedDoom/src/Doom/World/SectorAction.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.354)
- **Top Global Matches:** file_cluster_8: 7.354, file_cluster_6: 8.94, file_cluster_4: 17.42
- **Magnitude:** 1671.2 | **LOC:** 1774 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **1**; blast radius 6.204; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.6%), Complexity Load (formerly Cognitive Load) (62.7%)
- **Documentation Coverage:** 77.0492% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DoLocalDoor` **(Many-Argument Workhorses)** (Impact: 101.5)
    * *Intent:* /// <summary> /// Open a door manually, no tag value. /// </summary>
  * `MovePlane` **(Many-Argument Workhorses)** (Impact: 94.6)
    * *Intent:* /// <summary> /// Move a plane (floor or ceiling) and check for crushing. /// </summary>
  * `DoFloor` **(Many-Argument Workhorses)** (Impact: 88.4)
  * `DoPlatform` **(Many-Argument Workhorses)** (Impact: 53.4)
  * `DoCeiling` **(Compute Cores)** (Impact: 45.5)
    * *Intent:* //////////////////////////////////////////////////////////// // Ceiling ////////////////////////////...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 270 instances
* *State Mutation (weighted view):* 856
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 331`, Structural Keywords (return/def/void/export) `structural_boundaries: 197`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 316`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 20`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.204
  * `Betweenness (structural):` 0.005936 | `Closeness (structural):` 0.058947
  * `Imports (Out-Degree: 15):` System
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `ManagedDoom/src/Doom/World/MonsterBehavior.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.424)
- **Top Global Matches:** file_cluster_4: 5.424, file_cluster_6: 9.691, file_cluster_15: 11.429
- **Magnitude:** 1075.86 | **LOC:** 2015 | **CtrlFlow:** 21.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 3.49; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (64.7%), Guard Balance (formerly Safety Score) (62.5%)
- **Documentation Coverage:** 90.2655% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BossDeath` **(Compute Cores)** (Impact: 86.4)
  * `NewChaseDir` **(Compute Cores)** (Impact: 58.3)
  * `Chase` **(Compute Cores)** (Impact: 51.5)
  * `SpawnFly` **(Compute Cores)** (Impact: 38.2)
  * `Look` **(Compute Cores)** (Impact: 33.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 110 instances
* *State Mutation (weighted view):* 386
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 267`, Structural Keywords (return/def/void/export) `structural_boundaries: 224`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 166`, Unreferenced Definitions `unreferenced_by_name: 41`
* *Architecture:* Public / Exported Surface `api: 52`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 20`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.49
  * `Betweenness (structural):` 0.00186 | `Closeness (structural):` 0.071961
  * `Imports (Out-Degree: 12):` System
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `ManagedDoom/src/Doom/World/MapInteraction.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.311)
- **Top Global Matches:** file_cluster_8: 6.311, file_cluster_6: 12.77, file_cluster_4: 21.327
- **Magnitude:** 916.1 | **LOC:** 1081 | **CtrlFlow:** 49.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **1**; blast radius 4.542; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.3%), Complexity Load (formerly Cognitive Load) (43.0%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `UseSpecialLine` **(Many-Argument Workhorses)** (Impact: 370.9)
    * *Intent:* /// <summary> /// Called when a thing uses a special line. /// Only the front sides of lines are usa...
  * `CrossSpecialLine` **(Many-Argument Workhorses)** (Impact: 358.6)
    * *Intent:* //////////////////////////////////////////////////////////// // Line crossing //////////////////////...
  * `ShootSpecialLine` **(Compute Cores)** (Impact: 24.8)
    * *Intent:* //////////////////////////////////////////////////////////// // Line shoot /////////////////////////...
  * `UseTraverse` **(Stateful Encapsulated Methods)** (Impact: 7.2)
  * `UseLines` **(Parameter Forwarders)** (Impact: 2.2)
    * *Intent:* /// <summary> /// Looks for special lines in front of the player to activate. /// </summary>
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 129
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 355`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 45`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 20`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.542
  * `Betweenness (structural):` 0.002321 | `Closeness (structural):` 0.07388
  * `Imports (Out-Degree: 8):` System
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `ManagedDoom/src/Doom/Game/SaveAndLoad.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.826)
- **Top Global Matches:** file_cluster_4: 5.826, file_cluster_6: 9.831, file_cluster_16: 11.19
- **Magnitude:** 776.66 | **LOC:** 1013 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 3.697; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.0%), Guard Balance (formerly Safety Score) (74.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ArchiveSpecials` **(Many-Argument Workhorses)** (Impact: 40.9)
  * `ArchivePlayer` **(Many-Argument Workhorses)** (Impact: 35.4)
  * `UnArchiveSpecials` **(Compute Cores)** (Impact: 33.9)
  * `UnArchivePlayer` **(Many-Argument Workhorses)** (Impact: 21.3)
  * `UnArchiveThinkers` **(Compute Cores)** (Impact: 18.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 111 instances
* *State Mutation (weighted view):* 486
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 264`, Commented-Out Code `dead_code: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 8`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.697
  * `Betweenness (structural):` 0.000812 | `Closeness (structural):` 0.040927
  * `Imports (Out-Degree: 6):` System, System.IO
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ManagedDoom/src/Doom/World/ThingMovement.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.563)
- **Top Global Matches:** file_cluster_6: 5.563, file_cluster_4: 10.505, file_cluster_8: 14.766
- **Magnitude:** 689.26 | **LOC:** 1179 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **1**; blast radius 6.097; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.2%), Complexity Load (formerly Cognitive Load) (35.3%)
- **Documentation Coverage:** 53.8462% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `XYMovement` **(Compute Cores)** (Impact: 69.4)
  * `ZMovement` **(Compute Cores)** (Impact: 49.8)
  * `CheckThing` **(Compute Cores)** (Impact: 34.7)
  * `TryMove` **(Many-Argument Workhorses)** (Impact: 31.8)
    * *Intent:* /// <summary> /// Attempt to move to a new position, crossing special lines unless /// MobjFlags.Tel...
  * `CheckLine` **(Compute Cores)** (Impact: 25.1)
    * *Intent:* /// <summary> /// Adjusts currentFloorZ and currentCeilingZ as lines are contacted. /// </summary>
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 93 instances
* *State Mutation (weighted view):* 321
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 132`, Structural Keywords (return/def/void/export) `structural_boundaries: 118`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 135`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 55`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.097
  * `Betweenness (structural):` 0.002454 | `Closeness (structural):` 0.074376
  * `Imports (Out-Degree: 13):` System
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `ManagedDoom/src/Doom/Intermission/Intermission.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.006)
- **Top Global Matches:** file_cluster_6: 9.006, file_cluster_8: 9.673, file_cluster_4: 16.662
- **Magnitude:** 605.98 | **LOC:** 859 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 2.217; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.6%), Complexity Load (formerly Cognitive Load) (63.3%)
- **Documentation Coverage:** 73.6842% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `UpdateNetGameStats` **(I/O & Config Routines)** (Impact: 60.6)
  * `UpdateDeathmatchStats` **(I/O & Config Routines)** (Impact: 34.9)
  * `UpdateSinglePlayerStats` **(I/O & Config Routines)** (Impact: 33.9)
  * `Update` **(I/O & Config Routines)** (Impact: 22.1)
    * *Intent:* //////////////////////////////////////////////////////////// // Update /////////////////////////////...
  * `Intermission` **(Compute Cores)** (Impact: 12.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 109 instances
* *State Mutation (weighted view):* 357
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 152`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 139`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 8`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.217
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` System, System.Collections.Generic
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ManagedDoom/src/Doom/World/ItemPickup.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.979)
- **Top Global Matches:** file_cluster_8: 7.979, file_cluster_6: 9.866, file_cluster_4: 18.128
- **Magnitude:** 595.08 | **LOC:** 762 | **CtrlFlow:** 31.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 3.26; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.1%), Complexity Load (formerly Cognitive Load) (46.0%)
- **Documentation Coverage:** 16.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TouchSpecialThing` **(Many-Argument Workhorses)** (Impact: 247.9)
    * *Intent:* /// <summary> /// Check for item pickup. /// </summary>
  * `GiveAmmo` **(Many-Argument Workhorses)** (Impact: 71.2)
    * *Intent:* /// <summary> /// Give the player the ammo. /// </summary> /// <param name="amount"> /// The number ...
  * `GiveWeapon` **(Many-Argument Workhorses)** (Impact: 33.2)
    * *Intent:* /// <summary> /// Give the weapon to the player. /// </summary> /// <param name="dropped"> /// True ...
  * `GivePower` **(Stateful Encapsulated Methods)** (Impact: 14.3)
    * *Intent:* /// <summary> /// Give the power up to the player. /// </summary> /// <returns> /// False if the pow...
  * `GiveHealth` **(Stateful Encapsulated Methods)** (Impact: 6.0)
    * *Intent:* /// <summary> /// Give the health point to the player. /// </summary> /// <returns> /// False if the...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 64 instances
* *State Mutation (weighted view):* 196
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 178`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 68`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 39`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.26
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.071961
  * `Imports (Out-Degree: 3):` System
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `ManagedDoom/src/Silk/SilkUserInput.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.067)
- **Top Global Matches:** file_cluster_8: 6.067, file_cluster_6: 14.102, file_cluster_4: 22.76
- **Magnitude:** 568.92 | **LOC:** 581 | **CtrlFlow:** 48.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 2.956; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SilkToDoom` **(Compute Cores)** (Impact: 150.6)
  * `DoomToSilk` **(Compute Cores)** (Impact: 145.4)
  * `BuildTicCmd` **(Compute Cores)** (Impact: 51.2)
  * `IsPressed` **(Stateful Encapsulated Methods)** (Impact: 11.5)
  * `SilkUserInput` **(Many-Argument Workhorses)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 165
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 243`, Structural Keywords (return/def/void/export) `structural_boundaries: 234`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 71`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.956
  * `Betweenness (structural):` 5.1e-05 | `Closeness (structural):` 0.006148
  * `Imports (Out-Degree: 2):` ManagedDoom.UserInput, Silk.NET.Input, Silk.NET.Windowing, System, System.Numerics, System.Runtime.ExceptionServices
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ManagedDoom/src/Doom/Intermission/Finale.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.888)
- **Top Global Matches:** file_cluster_8: 9.888, file_cluster_3: 16.553, file_cluster_6: 21.343
- **Magnitude:** 530.38 | **LOC:** 567 | **CtrlFlow:** 29.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 2.217; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.8%), Complexity Load (formerly Cognitive Load) (76.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `UpdateCast` **(I/O & Config Routines)** (Impact: 73.8)
  * `Finale` **(Compute Cores)** (Impact: 67.1)
  * `Update` **(I/O & Config Routines)** (Impact: 20.1)
  * `BunnyScroll` **(I/O & Config Routines)** (Impact: 8.8)
  * `DoEvent` **(Type Conversions)** (Impact: 8.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 102 instances
* *State Mutation (weighted view):* 319
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 126`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 115`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.217
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` System
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ManagedDoom/src/Video/DrawScreen.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.882)
- **Top Global Matches:** file_cluster_4: 6.882, file_cluster_9: 9.283, file_cluster_16: 11.191
- **Magnitude:** 493.24 | **LOC:** 535 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **2**; blast radius 11.932; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.7%), Complexity Load (formerly Cognitive Load) (70.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DrawLine` **(Many-Argument Workhorses)** (Impact: 50.0)
  * `Bresenham` **(Many-Argument Workhorses)** (Impact: 34.8)
  * `DrawText` **(Many-Argument Workhorses)** (Impact: 24.1)
  * `DrawText` **(Many-Argument Workhorses)** (Impact: 24.1)
  * `MeasureText` **(Compute Cores)** (Impact: 19.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 69 instances
* *State Mutation (weighted view):* 210
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 90`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 72`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.932
  * `Betweenness (structural):` 0.000379 | `Closeness (structural):` 0.026639
  * `Imports (Out-Degree: 2):` System, System.Collections.Generic
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `ManagedDoom/src/Silk/SilkMusic.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.435)
- **Top Global Matches:** file_cluster_4: 6.435, file_cluster_6: 8.644, file_cluster_16: 12.731
- **Magnitude:** 483.8 | **LOC:** 646 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 3.474; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.2%), Complexity Load (formerly Cognitive Load) (86.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SendEvents` **(Compute Cores)** (Impact: 56.1)
  * `ReadSingleEvent` **(I/O & Config Routines)** (Impact: 27.4)
  * `OnGetData` **(Stateful Encapsulated Methods)** (Impact: 14.7)
  * `ReadData` **(Stateful Encapsulated Methods)** (Impact: 13.7)
  * `ReadSingleEventGroup` **(Stateful Encapsulated Methods)** (Impact: 10.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 67 instances
* *Async & Concurrency (weighted view):* 45
* *State Mutation (weighted view):* 231
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 97`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 20`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.474
  * `Betweenness (structural):` 5.1e-05 | `Closeness (structural):` 0.007881
  * `Imports (Out-Degree: 1):` DrippyAL, ManagedDoom.Audio, MeltySynth, System, System.IO, System.Runtime.ExceptionServices
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ManagedDoom/src/Doom/World/ThingAllocation.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.634)
- **Top Global Matches:** file_cluster_6: 6.634, file_cluster_4: 7.623, file_cluster_16: 14.827
- **Magnitude:** 458.64 | **LOC:** 727 | **CtrlFlow:** 19.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **2**; blast radius 9.22; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.0%), Debt Markers (formerly Tech Debt) (37.3%)
- **Documentation Coverage:** 16.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SpawnMapThing` **(Compute Cores)** (Impact: 49.2)
    * *Intent:* /// <summary> /// Spawn a mobj at the mapthing. /// </summary>
  * `CheckSpot` **(Many-Argument Workhorses)** (Impact: 44.2)
    * *Intent:* /// <summary> /// Returns false if the player cannot be respawned at the given /// mapthing spot bec...
  * `SpawnMobj` **(Many-Argument Workhorses)** (Impact: 16.1)
    * *Intent:* //////////////////////////////////////////////////////////// // Thing spawn functions for the middle...
  * `GetMissileSpeed` **(Stateful Encapsulated Methods)** (Impact: 13.7)
    * *Intent:* /// <summary> /// Get the speed of the given missile type. /// Some missiles have different speeds a...
  * `SpawnPlayer` **(Compute Cores)** (Impact: 13.0)
    * *Intent:* /// <summary> /// Called when a player is spawned on the level. /// Most of the player structure sta...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 65 instances
* *State Mutation (weighted view):* 239
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 109`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 47`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.22
  * `Betweenness (structural):` 0.00428 | `Closeness (structural):` 0.094718
  * `Imports (Out-Degree: 12):` System, System.Collections.Generic
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `ManagedDoom/src/Silk/SilkSound.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.308)
- **Top Global Matches:** file_cluster_16: 7.308, file_cluster_15: 7.741, file_cluster_9: 8.098
- **Magnitude:** 456.68 | **LOC:** 586 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 2.956; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.4%), Complexity Load (formerly Cognitive Load) (65.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `StartSound` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `SilkSound` **(Many-Argument Workhorses)** (Impact: 17.1)
  * `GetPitch` **(Stateful Encapsulated Methods)** (Impact: 16.7)
  * `Update` **(I/O & Config Routines)** (Impact: 16.4)
  * `SetParam` **(Stateful Encapsulated Methods)** (Impact: 15.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 73 instances
* *State Mutation (weighted view):* 250
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 104`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.956
  * `Betweenness (structural):` 0.000337 | `Closeness (structural):` 0.008197
  * `Imports (Out-Degree: 3):` DrippyAL, ManagedDoom.Audio, System, System.Numerics, System.Runtime.ExceptionServices
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ManagedDoom/src/Doom/World/PlayerBehavior.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.235)
- **Top Global Matches:** file_cluster_6: 6.235, file_cluster_4: 9.574, file_cluster_8: 16.189
- **Magnitude:** 451.28 | **LOC:** 660 | **CtrlFlow:** 25.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **1**; blast radius 5.243; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.7%), Complexity Load (formerly Cognitive Load) (36.9%)
- **Documentation Coverage:** 8.6957% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PlayerThink` **(Many-Argument Workhorses)** (Impact: 72.6)
    * *Intent:* //////////////////////////////////////////////////////////// // Player movement ////////////////////...
  * `PlayerInSpecialSector` **(Compute Cores)** (Impact: 37.6)
    * *Intent:* /// <summary> /// Called every tic frame that the player origin is in a special sector. /// </summar...
  * `DeathThink` **(Compute Cores)** (Impact: 22.6)
    * *Intent:* /// <summary> /// Fall on your face when dying. /// Decrease POV height to floor height. /// </summa...
  * `CalcHeight` **(Compute Cores)** (Impact: 20.4)
    * *Intent:* /// <summary> /// Calculate the walking / running height adjustment. /// </summary>
  * `SetPlayerSprite` **(Many-Argument Workhorses)** (Impact: 20.0)
    * *Intent:* /// <summary> /// Change the player's weapon sprite. /// </summary>
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 68 instances
* *State Mutation (weighted view):* 213
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 77`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 43`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.243
  * `Betweenness (structural):` 0.000336 | `Closeness (structural):` 0.074376
  * `Imports (Out-Degree: 7):` System
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `ManagedDoom/src/Doom/Game/DoomGame.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.175)
- **Top Global Matches:** file_cluster_4: 7.175, file_cluster_6: 7.741, file_cluster_16: 13.685
- **Magnitude:** 450.68 | **LOC:** 621 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **2**; blast radius 10.447; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.6%), Complexity Load (formerly Cognitive Load) (47.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Update` **(Compute Cores)** (Impact: 91.5)
    * *Intent:* /// <summary> /// Advance the game one frame. /// </summary>
  * `DoCompleted` **(I/O & Config Routines)** (Impact: 52.0)
  * `InitNew` **(Many-Argument Workhorses)** (Impact: 17.8)
    * *Intent:* //////////////////////////////////////////////////////////// // Miscellaneous things ///////////////...
  * `DoReborn` **(Stateful Encapsulated Methods)** (Impact: 12.4)
  * `DoEvent` **(Compute Cores)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 64 instances
* *State Mutation (weighted view):* 224
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 96`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 25`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.447
  * `Betweenness (structural):` 0.02137 | `Closeness (structural):` 0.063568
  * `Imports (Out-Degree: 6):` System, System.IO
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `ManagedDoom/src/Doom/DeHackEd.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.17)
- **Top Global Matches:** file_cluster_4: 6.17, file_cluster_16: 7.631, file_cluster_15: 9.304
- **Magnitude:** 434.1 | **LOC:** 788 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 4.87; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.5%), Complexity Load (formerly Cognitive Load) (34.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ProcessBlock` **(Many-Argument Workhorses)** (Impact: 54.5)
  * `GetBlockType` **(Compute Cores)** (Impact: 38.1)
  * `ProcessBexParsBlock` **(Stateful Encapsulated Methods)** (Impact: 20.2)
  * `ProcessLines` **(Stateful Encapsulated Methods)** (Impact: 14.9)
  * `ProcessBexStringsBlock` **(Stateful Encapsulated Methods)** (Impact: 14.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 132
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 125`, Structural Keywords (return/def/void/export) `structural_boundaries: 134`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 82`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 2`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.87
  * `Betweenness (structural):` 0.000253 | `Closeness (structural):` 0.031798
  * `Imports (Out-Degree: 2):` System, System.Collections.Generic, System.IO, System.Linq, System.Runtime.ExceptionServices, System.Text
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ManagedDoom/src/UserInput/DoomKeyEx.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.883)
- **Top Global Matches:** file_cluster_1: 5.883, file_cluster_3: 48.232, file_cluster_8: 70.061
- **Magnitude:** 427.34 | **LOC:** 578 | **CtrlFlow:** 48.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 6.239; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (25.6%), Debt Markers (formerly Tech Debt) (12.3%), Connectivity (formerly Api Exposure) (5.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ToString` **(Compute Cores)** (Impact: 157.6)
  * `Parse` **(Compute Cores)** (Impact: 157.6)
  * `GetChar` **(Compute Cores)** (Impact: 97.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 269`, Structural Keywords (return/def/void/export) `structural_boundaries: 269`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.239
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.007765
  * `Imports (Out-Degree: 0):` System
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ManagedDoom/src/Doom/Doom.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.262)
- **Top Global Matches:** file_cluster_6: 6.262, file_cluster_4: 12.188, file_cluster_8: 13.27
- **Magnitude:** 422.84 | **LOC:** 557 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **5**; blast radius 6.283; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.9%), Guard Balance (formerly Safety Score) (69.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CheckFunctionKey` **(Compute Cores)** (Impact: 59.7)
  * `Update` **(I/O & Config Routines)** (Impact: 28.5)
  * `Doom` **(Many-Argument Workhorses)** (Impact: 19.5)
  * `DoEvents` **(I/O & Config Routines)** (Impact: 18.1)
  * `CheckGameArgs` **(I/O & Config Routines)** (Impact: 16.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 60 instances
* *State Mutation (weighted view):* 208
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 98`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 88`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.283
  * `Betweenness (structural):` 0.012096 | `Closeness (structural):` 0.029508
  * `Imports (Out-Degree: 6):` ManagedDoom.Audio, ManagedDoom.UserInput, ManagedDoom.Video, System, System.Collections.Generic
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `ManagedDoom/src/Doom/World/WeaponBehavior.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.706)
- **Top Global Matches:** file_cluster_16: 7.706, file_cluster_15: 7.968, file_cluster_4: 8.11
- **Magnitude:** 397.88 | **LOC:** 698 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 5.374; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (85.7%), Complexity Load (formerly Cognitive Load) (80.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CheckAmmo` **(Compute Cores)** (Impact: 52.5)
  * `RecursiveSound` **(Many-Argument Workhorses)** (Impact: 31.8)
  * `WeaponReady` **(Many-Argument Workhorses)** (Impact: 23.4)
  * `Saw` **(Compute Cores)** (Impact: 14.1)
  * `BFGSpray` **(Compute Cores)** (Impact: 8.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 150
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 60`, Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.374
  * `Betweenness (structural):` 0.001036 | `Closeness (structural):` 0.072908
  * `Imports (Out-Degree: 10):` System
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `ManagedDoom/src/Doom/Math/Geometry.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.54)
- **Top Global Matches:** file_cluster_8: 5.54, file_cluster_6: 16.995, file_cluster_3: 19.439
- **Magnitude:** 383.68 | **LOC:** 626 | **CtrlFlow:** 28.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **1**; blast radius 10.522; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.2%), Guard Balance (formerly Safety Score) (55.7%), Debt Markers (formerly Tech Debt) (28.4%), Complexity Load (formerly Cognitive Load) (16.4%)
- **Documentation Coverage:** 4.3478% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PointToAngle` **(Many-Argument Workhorses)** (Impact: 42.1)
    * *Intent:* /// <summary> /// Calculate the angle of the line passing through the two points. /// </summary>
  * `BoxOnLineSide` **(Compute Cores)** (Impact: 35.4)
    * *Intent:* /// <summary> /// Calculate on which side of the line the box is. /// </summary> /// <returns> /// 0...
  * `PointOnSegSide` **(Many-Argument Workhorses)** (Impact: 35.1)
    * *Intent:* /// <summary> /// Calculate on which side of the line the point is. /// </summary> /// <returns> ///...
  * `PointOnDivLineSide` **(Many-Argument Workhorses)** (Impact: 34.9)
    * *Intent:* /// <summary> /// Calculate on which side of the line the point is. /// </summary> /// <returns> ///...
  * `PointOnSide` **(Many-Argument Workhorses)** (Impact: 32.8)
    * *Intent:* /// <summary> /// Calculate on which side of the node the point is. /// </summary> /// <returns> ///...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 124`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 22`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 54`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.522
  * `Betweenness (structural):` 0.000902 | `Closeness (structural):` 0.083205
  * `Imports (Out-Degree: 4):` System
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `ManagedDoom/src/Video/IntermissionRenderer.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.648)
- **Top Global Matches:** file_cluster_16: 5.648, file_cluster_15: 7.917, file_cluster_9: 8.497
- **Magnitude:** 341.66 | **LOC:** 720 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 2.619; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.2%), Complexity Load (formerly Cognitive Load) (41.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DrawSuitablePatch` **(Stateful Encapsulated Methods)** (Impact: 25.7)
  * `DrawNumber` **(Many-Argument Workhorses)** (Impact: 22.7)
  * `Render` **(Compute Cores)** (Impact: 18.4)
  * `DrawTime` **(Stateful Encapsulated Methods)** (Impact: 17.6)
  * `DrawDeathmatchStats` **(Compute Cores)** (Impact: 17.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 43 instances
* *State Mutation (weighted view):* 140
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 54`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 21`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.619
  * `Betweenness (structural):` 0.000101 | `Closeness (structural):` 0.007765
  * `Imports (Out-Degree: 3):` System, System.Collections.Generic
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ManagedDoomTest/src/CompatibilityTests/Monsters.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.754)
- **Top Global Matches:** file_cluster_13: 5.754, file_cluster_10: 6.597, file_cluster_2: 7.558
- **Magnitude:** 339.28 | **LOC:** 645 | **CtrlFlow:** 11.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 2.217; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (80.2%), Guard Balance (formerly Safety Score) (61.2%), Complexity Load (formerly Cognitive Load) (57.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `NightmareTest` **(Annotated & Test Methods)** (Impact: 5.5)
  * `BarrelTest` **(Annotated & Test Methods)** (Impact: 5.5)
  * `ZombiemanTest` **(Annotated & Test Methods)** (Impact: 5.5)
  * `ZombiemanTest2` **(Annotated & Test Methods)** (Impact: 5.5)
  * `ShotgunguyTest` **(Annotated & Test Methods)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 63 instances
* *State Mutation (weighted view):* 191
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 154`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 65`, Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 64`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.217
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` ManagedDoom, Microsoft.VisualStudio.TestTools.UnitTesting, System, System.Collections.Generic, System.Linq
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ManagedDoom/src/Doom/World/ThingInteraction.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.128)
- **Top Global Matches:** file_cluster_8: 6.128, file_cluster_6: 12.646, file_cluster_4: 21.228
- **Magnitude:** 329.72 | **LOC:** 403 | **CtrlFlow:** 27.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **1**; blast radius 6.814; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.5%), Complexity Load (formerly Cognitive Load) (37.4%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DamageMobj` **(Many-Argument Workhorses)** (Impact: 90.2)
    * *Intent:* /// <summary> /// Damages both enemies and players. /// "inflictor" is the thing that caused the dam...
  * `KillMobj` **(Many-Argument Workhorses)** (Impact: 49.7)
    * *Intent:* /// <summary> /// Called when the target is killed. /// </summary>
  * `DoRadiusAttack` **(Stateful Encapsulated Methods)** (Impact: 13.2)
    * *Intent:* /// <summary> /// "bombSource" is the creature that caused the explosion at "bombSpot". /// </summar...
  * `RadiusAttack` **(Compute Cores)** (Impact: 7.2)
    * *Intent:* /// <summary> /// Source is the creature that caused the explosion at spot. /// </summary>
  * `ExplodeMissile` **(I/O & Config Routines)** (Impact: 5.2)
    * *Intent:* /// <summary> /// Called when the missile hits something (wall or thing). /// </summary>
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 49 instances
* *State Mutation (weighted view):* 150
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 52`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 22`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.814
  * `Betweenness (structural):` 0.001006 | `Closeness (structural):` 0.076958
  * `Imports (Out-Degree: 9):` System
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `ManagedDoom/src/Video/StatusBarRenderer.cs` (CSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.872)
- **Top Global Matches:** file_cluster_6: 6.872, file_cluster_4: 11.107, file_cluster_8: 15.409
- **Magnitude:** 320.4 | **LOC:** 480 | **CtrlFlow:** 8.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 2.619; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.8%), Complexity Load (formerly Cognitive Load) (58.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Render` **(Many-Argument Workhorses)** (Impact: 31.8)
  * `DrawNumber` **(Many-Argument Workhorses)** (Impact: 24.1)
  * `Patches` **(Compute Cores)** (Impact: 12.5)
  * `StatusBarRenderer` **(Many-Argument Workhorses)** (Impact: 6.0)
  * `DrawPercent` **(Stateful Encapsulated Methods)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 40 instances
* *State Mutation (weighted view):* 210
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 130`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 54`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.619
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.007765
  * `Imports (Out-Degree: 2):` System
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `ManagedDoom/src/Doom/Menu/TextInput.cs` (CSHARP) | Magnitude: 40.6 | Delta: **0.087** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 11), State Mutation (state_mutation: 9), Variable Declarations (core_var_decl: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `ManagedDoom/src/Doom/Map/ThingFlags.cs` (CSHARP) | Magnitude: 17.24 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Variable Declarations (core_var_decl: 4), PascalCase Names (design_pascal_case: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `ManagedDoom/src/Doom/Map/LineDef.cs` (CSHARP) | Magnitude: 113.88 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 140), Variable Declarations (core_var_decl: 45), Calls & Signatures With Arguments (args: 25), snake_case Names (design_snake_case: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `ManagedDoom/src/Doom/Info/DoomInfo.Strings.cs` (CSHARP) | Magnitude: 283.0 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 496), Public / Exported Surface (api: 258), Global State (globals: 256), Immutability (const/readonly/final) (immutability_locks: 256)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `ManagedDoom/src/Doom/Intermission/IntermissionInfo.cs` (CSHARP) | Magnitude: 24.88 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Variable Declarations (core_var_decl: 21), snake_case Names (design_snake_case: 21), Calls & Signatures With Arguments (args: 20)
- `ManagedDoom/src/Doom/Wad/LumpInfo.cs` (CSHARP) | Magnitude: 14.08 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Public / Exported Surface (api: 7), Calls & Signatures With Arguments (args: 5), Variable Declarations (core_var_decl: 5)
- `ManagedDoom/src/Doom/Menu/SliderMenuItem.cs` (CSHARP) | Magnitude: 42.94 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Public / Exported Surface (api: 12), Calls & Signatures With Arguments (args: 11), State Mutation (state_mutation: 10)
- `ManagedDoom/src/Audio/ISound.cs` (CSHARP) | Magnitude: 25.56 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Public / Exported Surface (api: 12), Calls & Signatures With Arguments (args: 9), Function Declarations (func_start: 9)
- `ManagedDoom/src/Doom/Graphics/ColorMap.cs` (CSHARP) | Magnitude: 25.58 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `ManagedDoom/src/Video/ThreeDRenderer.cs` (CSHARP) | Magnitude: 2232.04 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2277), Variable Declarations (core_var_decl: 621), State Mutation (state_mutation: 526), Structural Keywords (return/def/void/export) (structural_boundaries: 444)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `ManagedDoom/src/Video/Renderer.cs` (CSHARP) | Magnitude: 219.18 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 304), Variable Declarations (core_var_decl: 55), Branches & Conditionals (branch: 43), State Mutation (state_mutation: 39)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `ManagedDoom/src/Doom/World/World.cs` -> **Severity: 2.632** (Bridge: 0.0263 * Flux: 99.9993%)
- `ManagedDoom/src/Doom/Game/DoomGame.cs` -> **Severity: 2.137** (Bridge: 0.0214 * Flux: 100.0%)
- `ManagedDoom/src/Doom/Doom.cs` -> **Severity: 1.21** (Bridge: 0.0121 * Flux: 100.0%)
- `ManagedDoom/src/Doom/Menu/DoomMenu.cs` -> **Severity: 0.611** (Bridge: 0.0068 * Flux: 89.3082%)
- `ManagedDoom/src/Doom/World/SectorAction.cs` -> **Severity: 0.594** (Bridge: 0.0059 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `ManagedDoom/src/Doom/Wad/Wad.cs` -> **Severity: 11.933** (Embedded: 0.2111 * Error Risk: 56.5161%)
- `ManagedDoom/src/Doom/Common/DoomInterop.cs` -> **Severity: 9.644** (Embedded: 0.1593 * Error Risk: 60.5532%)
- `ManagedDoom/src/Doom/Math/Fixed.cs` -> **Severity: 8.297** (Embedded: 0.1652 * Error Risk: 50.211%)
- `ManagedDoom/src/Doom/Wad/LumpInfo.cs` -> **Severity: 7.512** (Embedded: 0.1421 * Error Risk: 52.854%)
- `ManagedDoom/src/Doom/World/World.cs` -> **Severity: 6.958** (Embedded: 0.1055 * Error Risk: 65.9301%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `ManagedDoom/src/Doom/Wad/Wad.cs` -> **Severity: 6120.3** (Blast Radius: 61.203 * Doc Risk: 100.0%)
- `ManagedDoom/src/Doom/Math/Fixed.cs` -> **Severity: 3595.7** (Blast Radius: 35.957 * Doc Risk: 100.0%)
- `ManagedDoom/src/Doom/Common/DoomInterop.cs` -> **Severity: 3349.7** (Blast Radius: 33.497 * Doc Risk: 100.0%)
- `ManagedDoom/src/Doom/Wad/LumpInfo.cs` -> **Severity: 2822.8** (Blast Radius: 28.228 * Doc Risk: 100.0%)
- `ManagedDoom/src/Doom/Math/Angle.cs` -> **Severity: 1733.5** (Blast Radius: 17.335 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 4129 call pairs -- scoped 50.0%, unique 2.3%, ambiguous 23.4%, external 24.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| csharp | 4129 | 50.0% | 2.3% | 23.4% | 24.4% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 175 source files by call graph, 0 headers by include count, 70 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `ManagedDoom/src/Doom/Math/Fixed.cs` | 47 | 179 | 200 |
| `ManagedDoom/src/Doom/Wad/Wad.cs` | 40 | 82 | 128 |
| `ManagedDoom/src/Doom/Common/DoomRandom.cs` | 19 | 59 | 67 |
| `ManagedDoom/src/Doom/Game/DoomGame.cs` | 16 | 85 | 10 |
| `ManagedDoom/src/Doom/Game/SaveAndLoad.cs` | 16 | 18 | 47 |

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
