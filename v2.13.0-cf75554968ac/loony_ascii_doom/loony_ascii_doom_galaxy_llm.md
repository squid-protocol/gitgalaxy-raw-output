# ARCHITECTURAL_BRIEF: loony_ascii_doom
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/wojciech-graj/doom-ascii.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 184 analyzed artifact(s), 37684 LOC.
- **Load-bearing artifact:** `src/doomtype.h` -- 49 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/d_main.c` -- pulls in 42 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/g_game.c` at magnitude 1841.84 (structural weight, not risk).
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
| Total Artifacts | 193 |
| Analyzed Artifacts (Scanned) | 184 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 9 |
| Total LOC | 37684 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 95.3% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3087 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2093 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 18.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.3793 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 14 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 178 | 37422 | 96.7% |
| YAML | 2 | 132 | 1.1% |
| MAKEFILE | 2 | 130 | 1.1% |
| MARKDOWN | 1 | 0 | 0.5% |
| XML | 1 | 0 | 0.5% |

## 4.1 SOURCE ENCODINGS
All 184 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 46%, Large Core Modules (3) 12%, Data / Markup / Trivial 11%, Compute Cores Files 9%, Large Core Modules 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 183 | 99.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1 | 0.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 9*

**Composition by Extension & Reason:**
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 2x Excluded (Explicitly Denied Extension: '.png')
- `.cfg`: 1x Unsupported Format (.cfg)
- `.desktop`: 1x Unsupported Format (.desktop)
- `.c`: 1x Excluded (Machine-Generated Source Code Signature: 4663 LOC)
- `.h`: 1x Excluded (Machine-Generated Source Code Signature: 1332 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 91.8 | 24.5 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 91.2 | 31.5 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 20.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 23.9 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 32.7 | 9.8 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 53.3 | 0.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 40.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 99.3 | 2.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 43.1 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 135 | 35 | 3 | `src/m_config.c` |
| cleanup | 35 | 15 | 0 | `src/d_iwad.c` |
| guards | 668 | 58 | 12 | `src/doomgeneric_ascii.c` |
| danger | 154 | 29 | 2 | `src/v_video.c` |
| concurrency | 3 | 2 | 0 | `.github/workflows/ci.yml` |
| connectivity | 2152 | 168 | 25 | `src/m_controls.h` |
| io | 51 | 14 | 0 | `src/m_misc.c` |
| crypto | 0 | 0 | 0 | - |
| ipc | 2 | 1 | 0 | `Makefile` |
| time | 5 | 1 | 0 | `src/doomgeneric_ascii.c` |
| serialization | 0 | 0 | 0 | - |
| regex | 1 | 1 | 0 | `Makefile` |
| events | 0 | 0 | 0 | - |
| tests | 0 | 0 | 0 | - |
| docs | 4 | 1 | 0 | `.github/workflows/ci.yml` |
| debt | 165 | 50 | 3 | `src/d_main.c` |
| mutation | 10847 | 91 | 240 | `src/g_game.c` |
| dead_code | 685 | 76 | 9 | `src/p_saveg.c` |
| credential | 1 | 1 | 0 | `src/doomgeneric_ascii.c` |
| threat | 8 | 1 | 0 | `src/doomgeneric_ascii.c` |
| ml_ai | 5 | 5 | 0 | `src/g_game.c` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `src/m_misc.c` (Hits: 11)
- `Makefile` (Hits: 10)
- `src/doomgeneric_ascii.c` (Hits: 7)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **doomtype.h** (`src/doomtype.h`) — 49 inbound connections
2. **doomdef.h** (`src/doomdef.h`) — 41 inbound connections
3. **i_system.h** (`src/i_system.h`) — 39 inbound connections
4. **z_zone.h** (`src/z_zone.h`) — 39 inbound connections
5. **doomstat.h** (`src/doomstat.h`) — 34 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **d_main.c** (`src/d_main.c`) — 42 outbound dependencies
2. **g_game.c** (`src/g_game.c`) — 36 outbound dependencies
3. **m_menu.c** (`src/m_menu.c`) — 25 outbound dependencies
4. **i_input.c** (`src/i_input.c`) — 24 outbound dependencies
5. **st_stuff.c** (`src/st_stuff.c`) — 24 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `P_UseSpecialLine` **(Many-Argument Workhorses)** (@ `src/p_switch.c`) -> Impact: **262.9** | LOC: 379
  * *Intent:* // // P_UseSpecialLine // Called when a thing uses a special line. // Only the front sides of lines are usable. //
- `M_Responder` **(Compute Cores)** (@ `src/m_menu.c`) -> Impact: **216.2** | LOC: 477
  * *Intent:* // // CONTROL PANEL // // // M_Responder //
- `P_CrossSpecialLine` **(Many-Argument Workhorses)** (@ `src/p_spec.c`) -> Impact: **211.0** | LOC: 460
  * *Intent:* // // EVENTS // Events are operations triggered by using, crossing, // or shooting special lines, or by timed thinkers. // // // P_CrossSpecialLine - ...
- `P_TouchSpecialThing` **(Many-Argument Workhorses)** (@ `src/p_inter.c`) -> Impact: **180.9** | LOC: 328
  * *Intent:* // // P_TouchSpecialThing //
- `G_BuildTiccmd` **(Many-Argument Workhorses)** (@ `src/g_game.c`) -> Impact: **145.4** | LOC: 276
  * *Intent:* // // G_BuildTiccmd // Builds a ticcmd from all of the available inputs // or reads it from the demo buffer. // If recording a demo, write it out //
- `R_StoreWallRange` **(Many-Argument Workhorses)** (@ `src/r_segs.c`) -> Impact: **136.4** | LOC: 372
  * *Intent:* // // R_StoreWallRange // A wall segment will be drawn // between start and stop pixels (inclusive). //
- `ST_Responder` **(Compute Cores)** (@ `src/st_stuff.c`) -> Impact: **108.8** | LOC: 224
  * *Intent:* // Respond to keyboard input events, // intercept cheats.
- `AM_Responder` **(Compute Cores)** (@ `src/am_map.c`) -> Impact: **94.8** | LOC: 143
  * *Intent:* // // Handle events (user inputs) in automap mode //
- `P_DamageMobj` **(Many-Argument Workhorses)** (@ `src/p_inter.c`) -> Impact: **94.4** | LOC: 144
  * *Intent:* // // P_DamageMobj // Damages both enemies and players // "inflictor" is the thing that caused the damage // creature or missile, can be NULL (slime, ...
- `D_DoomMain` **(I/O & Config Routines)** (@ `src/d_main.c`) -> Impact: **94.0** | LOC: 680
  * *Intent:* // // D_DoomMain //

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src` | 178 | 34230.24 | 24.8% | 20.61% |
| `__monolith__` | 4 | 77.46 | 18.7% | 0.0% |
| `src/AppDir/usr/share/metainfo` | 1 | 10.52 | 0.0% | 0.0% |
| `.github/workflows` | 1 | 8.72 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/p_tick.c` -> **99.9998%** Exposure
- `src/m_fixed.c` -> **99.9665%** Exposure
- `src/i_timer.c` -> **99.9447%** Exposure
- `src/i_sound.c` -> **99.9366%** Exposure
- `src/i_video.c` -> **99.779%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/am_map.c` -> **100.0%** Exposure
- `src/d_loop.c` -> **100.0%** Exposure
- `src/d_main.c` -> **100.0%** Exposure
- `src/d_net.c` -> **100.0%** Exposure
- `src/f_finale.c` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/p_enemy.c` -> **49** Orphaned Functions | **0** Duplicates
- `src/p_pspr.c` -> **24** Orphaned Functions | **0** Duplicates
- `src/i_sound.c` -> **20** Orphaned Functions | **0** Duplicates
- `src/i_video.c` -> **18** Orphaned Functions | **0** Duplicates
- `src/v_video.c` -> **17** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `920` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/g_game.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.859)
- **Top Global Matches:** file_cluster_6: 5.859, file_cluster_4: 9.155, file_cluster_8: 16.139
- **Magnitude:** 1841.84 | **LOC:** 2304 | **CtrlFlow:** 23.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **36**; blast radius 3.424; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `G_BuildTiccmd` **(Many-Argument Workhorses)** (Impact: 145.4)
    * *Intent:* // // G_BuildTiccmd // Builds a ticcmd from all of the available inputs // or reads it from the demo...
  * `G_InitNew` **(Many-Argument Workhorses)** (Impact: 82.2)
  * `G_Responder` **(Compute Cores)** (Impact: 65.1)
    * *Intent:* // // G_Responder // Get info needed to make ticcmd_ts for the players. //
  * `G_Ticker` **(I/O & Config Routines)** (Impact: 55.6)
    * *Intent:* // // G_Ticker // Make ticcmd_ts for the players. //
  * `G_DoCompleted` **(I/O & Config Routines)** (Impact: 49.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 334 instances
* *State Mutation (weighted view):* 1098
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 304`, Structural Keywords (return/def/void/export) `structural_boundaries: 278`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 39`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 430`, Commented-Out Code `dead_code: 4`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 49`, Imports & Includes `import: 36`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.424
  * `Betweenness (structural):` 0.032657 | `Closeness (structural):` 0.085069
  * `Imports (Out-Degree: 58):` am_map.h, d_main.h, deh_main.h, deh_misc.h, doomdef.h, doomkeys.h, doomstat.h, dstrings.h...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `src/p_enemy.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.345)
- **Top Global Matches:** file_cluster_4: 5.345, file_cluster_6: 8.356, file_cluster_15: 11.843
- **Magnitude:** 1413.82 | **LOC:** 2007 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 2.54; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.1%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (76.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `P_NewChaseDir` **(Compute Cores)** (Impact: 54.4)
  * `A_Chase` **(Compute Cores)** (Impact: 50.5)
    * *Intent:* // // A_Chase // Actor has a melee attack, // so it tries to close as fast as possible //
  * `A_BossDeath` **(Compute Cores)** (Impact: 43.1)
    * *Intent:* // // A_BossDeath // Possibly trigger special effects // if on first boss level //
  * `A_SpawnFly` **(Compute Cores)** (Impact: 35.3)
  * `A_Look` **(Compute Cores)** (Impact: 28.5)
    * *Intent:* // // ACTION ROUTINES // // // A_Look // Stay in state until a player is sighted. //
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 223 instances
* *State Mutation (weighted view):* 727
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 243`, Structural Keywords (return/def/void/export) `structural_boundaries: 224`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 281`, Unreferenced Definitions `unreferenced_by_name: 49`
* *Architecture:* Public / Exported Surface `api: 69`, Imports & Includes `import: 11`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.54
  * `Betweenness (structural):` 0.000866 | `Closeness (structural):` 0.039344
  * `Imports (Out-Degree: 24):` doomdef.h, doomstat.h, g_game.h, i_system.h, m_random.h, p_local.h, r_state.h, s_sound.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/i_scale.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.654)
- **Top Global Matches:** file_cluster_12: 6.654, file_cluster_16: 7.599, file_cluster_15: 8.52
- **Magnitude:** 1229.78 | **LOC:** 1453 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 2.39; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (59.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `I_Stretch5x` **(Many-Argument Workhorses)** (Impact: 21.1)
    * *Intent:* // 5x stretch (1600x1200)
  * `I_Stretch4x` **(Many-Argument Workhorses)** (Impact: 19.5)
    * *Intent:* // 4x stretch (1280x960)
  * `I_Stretch3x` **(Many-Argument Workhorses)** (Impact: 18.3)
    * *Intent:* // 3x stretch (960x720)
  * `I_Stretch2x` **(Many-Argument Workhorses)** (Impact: 17.1)
    * *Intent:* // 2x stretch (640x480)
  * `I_Stretch1x` **(Many-Argument Workhorses)** (Impact: 15.9)
    * *Intent:* // 1x stretch (320x240)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 236 instances
* *State Mutation (weighted view):* 906
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 34`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 434`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.39
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` doomtype.h, i_video.h, m_argv.h, stdio.h, stdlib.h, string.h, z_zone.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/m_menu.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.587)
- **Top Global Matches:** file_cluster_15: 6.587, file_cluster_16: 7.667, file_cluster_11: 8.013
- **Magnitude:** 1179.64 | **LOC:** 2126 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **25**; blast radius 2.478; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `M_Responder` **(Compute Cores)** (Impact: 216.2)
    * *Intent:* // // CONTROL PANEL // // // M_Responder //
  * `M_DrawReadThis1` **(I/O & Config Routines)** (Impact: 17.6)
    * *Intent:* // // Read This Menus // Had a "quick hack to fix romero bug" //
  * `M_WriteText` **(Many-Argument Workhorses)** (Impact: 16.1)
    * *Intent:* // // Write a string using the hu_font //
  * `M_Drawer` **(I/O & Config Routines)** (Impact: 15.2)
    * *Intent:* // // M_Drawer // Called after the view has been rendered, // but before it has been blitted. //
  * `M_Init` **(I/O & Config Routines)** (Impact: 10.4)
    * *Intent:* // // M_Init //
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 181 instances
* *State Mutation (weighted view):* 568
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 213`, Structural Keywords (return/def/void/export) `structural_boundaries: 292`, Calls & Signatures With Arguments `args: 176`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* State Mutation `state_mutation: 206`, Commented-Out Code `dead_code: 5`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 104`, Imports & Includes `import: 25`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.478
  * `Betweenness (structural):` 0.000103 | `Closeness (structural):` 0.054268
  * `Imports (Out-Degree: 34):` ctype.h, d_main.h, deh_main.h, doomdef.h, doomkeys.h, doomstat.h, dstrings.h, g_game.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/wi_stuff.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.224)
- **Top Global Matches:** file_cluster_6: 7.224, file_cluster_4: 7.694, file_cluster_16: 15.042
- **Magnitude:** 1169.0 | **LOC:** 1830 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **15**; blast radius 2.478; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.4%), Complexity Load (formerly Cognitive Load) (70.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `WI_updateNetgameStats` **(I/O & Config Routines)** (Impact: 52.6)
  * `WI_loadUnloadData` **(Compute Cores)** (Impact: 40.0)
    * *Intent:* // Common load/unload function. Iterates over all the graphics // lumps to be loaded/unloaded into m...
  * `WI_updateDeathmatchStats` **(I/O & Config Routines)** (Impact: 34.0)
  * `WI_updateStats` **(I/O & Config Routines)** (Impact: 33.2)
  * `WI_drawOnLnode` **(Compute Cores)** (Impact: 24.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 224 instances
* *State Mutation (weighted view):* 692
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 239`, Structural Keywords (return/def/void/export) `structural_boundaries: 127`, Calls & Signatures With Arguments `args: 111`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 244`, Commented-Out Code `dead_code: 4`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 15`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.478
  * `Betweenness (structural):` 6.6e-05 | `Closeness (structural):` 0.054268
  * `Imports (Out-Degree: 21):` deh_main.h, doomstat.h, g_game.h, i_swap.h, i_system.h, m_misc.h, m_random.h, r_local.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/am_map.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.634)
- **Top Global Matches:** file_cluster_4: 6.634, file_cluster_6: 8.157, file_cluster_16: 13.484
- **Magnitude:** 1144.8 | **LOC:** 1356 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **17**; blast radius 2.603; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.8%), Guard Balance (formerly Safety Score) (80.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AM_Responder` **(Compute Cores)** (Impact: 94.8)
    * *Intent:* // // Handle events (user inputs) in automap mode //
  * `AM_clipMline` **(Many-Argument Workhorses)** (Impact: 58.5)
    * *Intent:* // // Automap clipping of lines. // // Based on Cohen-Sutherland clipping algorithm but with a sligh...
  * `AM_drawFline` **(Many-Argument Workhorses)** (Impact: 40.0)
    * *Intent:* // // Classic Bresenham w/ whatever optimizations needed for speed //
  * `AM_drawWalls` **(I/O & Config Routines)** (Impact: 24.4)
    * *Intent:* // // Determines visible lines, draws them. // This is LineDef based, not LineSeg based. //
  * `AM_drawLineCharacter` **(Many-Argument Workhorses)** (Impact: 19.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 222 instances
* *State Mutation (weighted view):* 708
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 189`, Structural Keywords (return/def/void/export) `structural_boundaries: 109`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 264`, Commented-Out Code `dead_code: 7`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 17`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.603
  * `Betweenness (structural):` 0.001085 | `Closeness (structural):` 0.059388
  * `Imports (Out-Degree: 22):` am_map.h, deh_main.h, doomdef.h, doomkeys.h, doomstat.h, dstrings.h, i_system.h, m_cheat.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/p_spec.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.292)
- **Top Global Matches:** file_cluster_6: 6.292, file_cluster_8: 10.763, file_cluster_4: 13.856
- **Magnitude:** 937.96 | **LOC:** 1490 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **16**; blast radius 4.412; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (73.5%), Complexity Load (formerly Cognitive Load) (35.5%), Connectivity (formerly Api Exposure) (7.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `P_CrossSpecialLine` **(Many-Argument Workhorses)** (Impact: 211.0)
    * *Intent:* // // EVENTS // Events are operations triggered by using, crossing, // or shooting special lines, or...
  * `P_SpawnSpecials` **(I/O & Config Routines)** (Impact: 30.8)
    * *Intent:* // Parses command line parameters.
  * `P_PlayerInSpecialSector` **(Compute Cores)** (Impact: 30.0)
    * *Intent:* // // P_PlayerInSpecialSector // Called every tic frame // that the player origin is in a special se...
  * `P_UpdateSpecials` **(I/O & Config Routines)** (Impact: 20.6)
  * `P_FindNextHighestFloor` **(Many-Argument Workhorses)** (Impact: 20.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 150 instances
* *State Mutation (weighted view):* 473
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 201`, Structural Keywords (return/def/void/export) `structural_boundaries: 177`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 173`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 16`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.412
  * `Betweenness (structural):` 0.018011 | `Closeness (structural):` 0.068425
  * `Imports (Out-Degree: 33):` deh_main.h, doomdef.h, doomstat.h, g_game.h, i_system.h, m_argv.h, m_misc.h, m_random.h...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/p_inter.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 9.152)
- **Top Global Matches:** file_cluster_3: 9.152, file_cluster_8: 14.867, file_cluster_6: 27.769
- **Magnitude:** 929.36 | **LOC:** 923 | **CtrlFlow:** 31.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **12**; blast radius 2.93; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `P_TouchSpecialThing` **(Many-Argument Workhorses)** (Impact: 180.9)
    * *Intent:* // // P_TouchSpecialThing //
  * `P_DamageMobj` **(Many-Argument Workhorses)** (Impact: 94.4)
    * *Intent:* // // P_DamageMobj // Damages both enemies and players // "inflictor" is the thing that caused the d...
  * `P_GiveAmmo` **(Many-Argument Workhorses)** (Impact: 58.4)
    * *Intent:* // // GET STUFF // // // P_GiveAmmo // Num is the number of clip loads, // not the individual count ...
  * `P_KillMobj` **(Many-Argument Workhorses)** (Impact: 46.5)
    * *Intent:* // // KillMobj //
  * `P_GiveWeapon` **(Many-Argument Workhorses)** (Impact: 32.8)
    * *Intent:* // // P_GiveWeapon // The weapon name may have a MF_DROPPED flag ored in. //
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 155 instances
* *State Mutation (weighted view):* 466
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 177`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 156`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 12`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.93
  * `Betweenness (structural):` 0.002214 | `Closeness (structural):` 0.065574
  * `Imports (Out-Degree: 20):` am_map.h, deh_main.h, deh_misc.h, doomdef.h, doomstat.h, dstrings.h, i_system.h, m_random.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/p_map.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.462)
- **Top Global Matches:** file_cluster_6: 5.462, file_cluster_8: 12.328, file_cluster_4: 12.412
- **Magnitude:** 904.46 | **LOC:** 1449 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **14**; blast radius 3.538; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.8%), Complexity Load (formerly Cognitive Load) (74.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PTR_ShootTraverse` **(Compute Cores)** (Impact: 39.2)
    * *Intent:* // // PTR_ShootTraverse //
  * `PIT_CheckThing` **(Compute Cores)** (Impact: 34.5)
    * *Intent:* // // PIT_CheckThing //
  * `P_TryMove` **(Many-Argument Workhorses)** (Impact: 31.4)
    * *Intent:* // // P_TryMove // Attempt to move to a new position, // crossing special lines unless MF_TELEPORT i...
  * `PTR_AimTraverse` **(Compute Cores)** (Impact: 28.1)
    * *Intent:* // // PTR_AimTraverse // Sets linetaget and aimslope when a target is aimed at. //
  * `PIT_CheckLine` **(Compute Cores)** (Impact: 25.9)
    * *Intent:* // // PIT_CheckLine // Adjusts tmfloorz and tmceilingz as lines are contacted //
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 156 instances
* *State Mutation (weighted view):* 532
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 140`, Structural Keywords (return/def/void/export) `structural_boundaries: 179`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 21`
* *Risk/State:* State Mutation `state_mutation: 220`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 14`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.538
  * `Betweenness (structural):` 0.003904 | `Closeness (structural):` 0.071535
  * `Imports (Out-Degree: 25):` deh_misc.h, doomdef.h, doomstat.h, i_system.h, m_argv.h, m_bbox.h, m_misc.h, m_random.h...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `src/p_saveg.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.658)
- **Top Global Matches:** file_cluster_16: 6.658, file_cluster_12: 7.34, file_cluster_15: 8.666
- **Magnitude:** 897.0 | **LOC:** 1892 | **CtrlFlow:** 8.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 2.54; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Dead Code Surface (formerly Dead Code) (99.3%), Complexity Load (formerly Cognitive Load) (83.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `P_UnArchiveSpecials` **(I/O & Config Routines)** (Impact: 18.9)
    * *Intent:* // // P_UnArchiveSpecials //
  * `P_ArchiveSpecials` **(I/O & Config Routines)** (Impact: 17.2)
    * *Intent:* // // Things to handle: // // T_MoveCeiling, (ceiling_t: sector_t * swizzle), - active list // T_Ver...
  * `saveg_read_player_t` **(I/O & Config Routines)** (Impact: 16.3)
    * *Intent:* // // player_t //
  * `saveg_write_player_t` **(I/O & Config Routines)** (Impact: 16.3)
  * `P_UnArchiveThinkers` **(I/O & Config Routines)** (Impact: 11.7)
    * *Intent:* // // P_UnArchiveThinkers //
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 165 instances
* *State Mutation (weighted view):* 629
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 299`, Commented-Out Code `dead_code: 158`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 15`, Imports & Includes `import: 12`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.54
  * `Betweenness (structural):` 0.001083 | `Closeness (structural):` 0.05522
  * `Imports (Out-Degree: 19):` deh_main.h, doomstat.h, dstrings.h, g_game.h, i_system.h, m_misc.h, p_local.h, p_saveg.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/p_mobj.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.748)
- **Top Global Matches:** file_cluster_6: 7.748, file_cluster_8: 8.12, file_cluster_4: 16.291
- **Magnitude:** 886.08 | **LOC:** 1050 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **11**; blast radius 4.07; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `P_XYMovement` **(Compute Cores)** (Impact: 68.6)
  * `P_ZMovement` **(Compute Cores)** (Impact: 50.6)
    * *Intent:* // // P_ZMovement //
  * `P_SpawnMapThing` **(Compute Cores)** (Impact: 43.1)
    * *Intent:* // // P_SpawnMapThing // The fields of the mapthing should // already be in host byte order. //
  * `P_MobjThinker` **(Compute Cores)** (Impact: 27.0)
    * *Intent:* // // P_MobjThinker //
  * `P_SpawnMobj` **(Many-Argument Workhorses)** (Impact: 16.2)
    * *Intent:* // // P_SpawnMobj //
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 172 instances
* *State Mutation (weighted view):* 536
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 129`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 192`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 11`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.07
  * `Betweenness (structural):` 0.010699 | `Closeness (structural):` 0.078689
  * `Imports (Out-Degree: 23):` doomdef.h, doomstat.h, hu_stuff.h, i_system.h, m_random.h, p_local.h, s_sound.h, sounds.h...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/d_main.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.707)
- **Top Global Matches:** file_cluster_6: 9.707, file_cluster_8: 9.821, file_cluster_4: 17.236
- **Magnitude:** 877.22 | **LOC:** 1841 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **42**; blast radius 3.104; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.6%), Complexity Load (formerly Cognitive Load) (69.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `D_DoomMain` **(I/O & Config Routines)** (Impact: 94.0)
    * *Intent:* // // D_DoomMain //
  * `D_Display` **(Stateful Encapsulated Methods)** (Impact: 52.0)
  * `InitGameVersion` **(I/O & Config Routines)** (Impact: 30.1)
    * *Intent:* // Initialize the game version
  * `D_DoAdvanceDemo` **(I/O & Config Routines)** (Impact: 27.1)
    * *Intent:* // // This cycles through the demo sequences. // FIXME - version dependend demo numbers? //
  * `D_SetGameDescription` **(I/O & Config Routines)** (Impact: 21.9)
    * *Intent:* // Set the gamedescription string
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 162 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 506
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 188`, Structural Keywords (return/def/void/export) `structural_boundaries: 135`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 21`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 182`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 42`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.104
  * `Betweenness (structural):` 0.018255 | `Closeness (structural):` 0.056206
  * `Imports (Out-Degree: 69):` am_map.h, config.h, ctype.h, d_iwad.h, d_main.h, deh_main.h, doomdef.h, doomfeatures.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/r_things.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.833)
- **Top Global Matches:** file_cluster_8: 5.833, file_cluster_6: 12.848, file_cluster_4: 21.59
- **Magnitude:** 866.2 | **LOC:** 980 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **10**; blast radius 3.118; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `R_DrawSprite` **(Compute Cores)** (Impact: 50.6)
  * `R_ProjectSprite` **(Compute Cores)** (Impact: 37.3)
    * *Intent:* // // R_ProjectSprite // Generates a vissprite for a thing // if it might be visible. //
  * `R_InitSpriteDefs` **(Compute Cores)** (Impact: 29.2)
    * *Intent:* // R_InitSpriteDefs // Pass a null terminated list of sprite names // (4 chars exactly) to be used. ...
  * `R_DrawPSprite` **(Compute Cores)** (Impact: 28.7)
    * *Intent:* // // R_DrawPSprite //
  * `R_InstallSpriteLump` **(Many-Argument Workhorses)** (Impact: 25.0)
    * *Intent:* // // R_InstallSpriteLump // Local function for R_InitSprites. //
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 194 instances
* *State Mutation (weighted view):* 600
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 118`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 212`, Commented-Out Code `dead_code: 3`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 10`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.118
  * `Betweenness (structural):` 0.001519 | `Closeness (structural):` 0.07267
  * `Imports (Out-Degree: 14):` deh_main.h, doomdef.h, doomstat.h, i_swap.h, i_system.h, r_local.h, stdio.h, stdlib.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/v_video.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.749)
- **Top Global Matches:** file_cluster_12: 6.749, file_cluster_7: 9.209, file_cluster_15: 9.659
- **Magnitude:** 841.24 | **LOC:** 933 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **15**; blast radius 3.754; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (89.3%), Guard Balance (formerly Safety Score) (86.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `V_CopyRect` **(Many-Argument Workhorses)** (Impact: 29.9)
    * *Intent:* // // V_CopyRect //
  * `V_DrawPatch` **(Many-Argument Workhorses)** (Impact: 22.9)
    * *Intent:* // // V_DrawPatch // Masks a column based masked pic to the screen. //
  * `V_DrawPatchFlipped` **(Many-Argument Workhorses)** (Impact: 22.9)
    * *Intent:* // // V_DrawPatchFlipped // Masks a column based masked pic to the screen. // Flips horizontally, e....
  * `WritePNGfile` **(Many-Argument Workhorses)** (Impact: 20.3)
  * `V_DrawShadowedPatch` **(Many-Argument Workhorses)** (Impact: 18.4)
    * *Intent:* // // V_DrawShadowedPatch // // Masks a column based masked pic to the screen. //
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 169 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 534
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 196`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 28`, Imports & Includes `import: 15`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.754
  * `Betweenness (structural):` 0.003475 | `Closeness (structural):` 0.095909
  * `Imports (Out-Degree: 17):` config.h, deh_str.h, doomtype.h, i_swap.h, i_system.h, i_video.h, m_bbox.h, m_misc.h...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `src/p_setup.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.009)
- **Top Global Matches:** file_cluster_6: 7.009, file_cluster_4: 8.026, file_cluster_12: 15.065
- **Magnitude:** 826.94 | **LOC:** 853 | **CtrlFlow:** 13.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 2.478; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `P_SetupLevel` **(Many-Argument Workhorses)** (Impact: 27.3)
    * *Intent:* // // P_SetupLevel //
  * `P_LoadLineDefs` **(Compute Cores)** (Impact: 26.4)
    * *Intent:* // // P_LoadLineDefs // Also counts secret lines for intermissions. //
  * `P_LoadThings` **(Compute Cores)** (Impact: 23.8)
    * *Intent:* // // P_LoadThings //
  * `P_GroupLines` **(I/O & Config Routines)** (Impact: 21.6)
    * *Intent:* // // P_GroupLines // Builds sector line lists and subsector sector numbers. // Finds block bounding...
  * `PadRejectArray` **(Many-Argument Workhorses)** (Impact: 12.9)
    * *Intent:* // Pad the REJECT lump with extra data when the lump is too small, // to simulate a REJECT buffer ov...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 200 instances
* *State Mutation (weighted view):* 639
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 239`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 13`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.478
  * `Betweenness (structural):` 0.001395 | `Closeness (structural):` 0.054268
  * `Imports (Out-Degree: 26):` deh_main.h, doomdef.h, doomstat.h, g_game.h, i_swap.h, i_system.h, m_argv.h, m_bbox.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/st_stuff.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.352)
- **Top Global Matches:** file_cluster_4: 8.352, file_cluster_6: 8.376, file_cluster_16: 14.714
- **Magnitude:** 818.16 | **LOC:** 1417 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **24**; blast radius 2.729; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ST_Responder` **(Compute Cores)** (Impact: 108.8)
    * *Intent:* // Respond to keyboard input events, // intercept cheats.
  * `ST_updateFaceWidget` **(I/O & Config Routines)** (Impact: 42.5)
    * *Intent:* // // This is a not-very-pretty routine which handles // the face states and their timing. // the pr...
  * `ST_doPaletteStuff` **(I/O & Config Routines)** (Impact: 19.2)
  * `ST_updateWidgets` **(I/O & Config Routines)** (Impact: 15.2)
  * `ST_loadUnloadGraphics` **(I/O & Config Routines)** (Impact: 12.5)
    * *Intent:* // Iterates through all graphics to be loaded or unloaded, along with // the variable they use, invo...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 167 instances
* *State Mutation (weighted view):* 525
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 123`, Structural Keywords (return/def/void/export) `structural_boundaries: 93`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 191`, Commented-Out Code `dead_code: 7`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 24`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.729
  * `Betweenness (structural):` 0.006363 | `Closeness (structural):` 0.064236
  * `Imports (Out-Degree: 35):` am_map.h, deh_main.h, deh_misc.h, doomdef.h, doomkeys.h, doomstat.h, dstrings.h, g_game.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/r_segs.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.233)
- **Top Global Matches:** file_cluster_1: 5.233, file_cluster_3: 48.15, file_cluster_8: 69.991
- **Magnitude:** 772.14 | **LOC:** 744 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 2.753; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `R_StoreWallRange` **(Many-Argument Workhorses)** (Impact: 136.4)
    * *Intent:* // // R_StoreWallRange // A wall segment will be drawn // between start and stop pixels (inclusive)....
  * `R_RenderMaskedSegRange` **(Many-Argument Workhorses)** (Impact: 38.5)
    * *Intent:* // // R_RenderMaskedSegRange //
  * `R_RenderSegLoop` **(I/O & Config Routines)** (Impact: 36.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 177 instances
* *State Mutation (weighted view):* 548
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 194`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.753
  * `Betweenness (structural):` 0.000165 | `Closeness (structural):` 0.052296
  * `Imports (Out-Degree: 11):` doomdef.h, doomstat.h, i_system.h, r_local.h, r_sky.h, stdio.h, stdlib.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/p_maputl.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.682)
- **Top Global Matches:** file_cluster_4: 6.682, file_cluster_9: 8.173, file_cluster_16: 10.691
- **Magnitude:** 751.52 | **LOC:** 1002 | **CtrlFlow:** 16.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 2.864; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `P_PathTraverse` **(Many-Argument Workhorses)** (Impact: 62.5)
    * *Intent:* // // P_PathTraverse // Traces a line from x1,y1 to x2,y2, // calling the traverser function for eac...
  * `P_UnsetThingPosition` **(Compute Cores)** (Impact: 20.4)
    * *Intent:* // // THING POSITION SETTING // // // P_UnsetThingPosition // Unlinks a thing from block map and sec...
  * `P_PointOnDivlineSide` **(Many-Argument Workhorses)** (Impact: 18.2)
    * *Intent:* // // P_PointOnDivlineSide // Returns 0 or 1. //
  * `PIT_AddLineIntercepts` **(Compute Cores)** (Impact: 18.1)
    * *Intent:* // // PIT_AddLineIntercepts. // Looks for lines in the given block // that intercept the given trace...
  * `P_BoxOnLineSide` **(Compute Cores)** (Impact: 17.8)
    * *Intent:* // // P_BoxOnLineSide // Considers the line to be infinite // Returns side 0 or 1, -1 if box crosses...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 149 instances
* *State Mutation (weighted view):* 458
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 88`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 160`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.864
  * `Betweenness (structural):` 0.000225 | `Closeness (structural):` 0.058884
  * `Imports (Out-Degree: 7):` doomdef.h, doomstat.h, m_bbox.h, p_local.h, r_state.h, stdlib.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/r_data.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.555)
- **Top Global Matches:** file_cluster_4: 6.555, file_cluster_12: 9.66, file_cluster_15: 10.732
- **Magnitude:** 657.06 | **LOC:** 910 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **13**; blast radius 3.468; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (61.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `R_InitTextures` **(I/O & Config Routines)** (Impact: 25.8)
    * *Intent:* // // R_InitTextures // Initializes the texture list // with the textures from the world map. //
  * `R_PrecacheLevel` **(I/O & Config Routines)** (Impact: 20.4)
  * `R_GenerateLookup` **(Compute Cores)** (Impact: 18.2)
    * *Intent:* // // R_GenerateLookup //
  * `R_GenerateComposite` **(Compute Cores)** (Impact: 13.0)
    * *Intent:* // // R_GenerateComposite // Using the texture definition, // the composite texture is created from ...
  * `R_DrawColumnInCache` **(Many-Argument Workhorses)** (Impact: 12.8)
    * *Intent:* // for a column directory and any new columns. // The directory will simply point inside other patch...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 157 instances
* *State Mutation (weighted view):* 504
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 190`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 13`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.468
  * `Betweenness (structural):` 0.001829 | `Closeness (structural):` 0.095711
  * `Imports (Out-Degree: 16):` deh_main.h, doomdef.h, doomstat.h, i_swap.h, i_system.h, m_misc.h, p_local.h, r_data.h...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `src/p_floor.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.008)
- **Top Global Matches:** file_cluster_3: 6.008, file_cluster_8: 20.775, file_cluster_6: 33.755
- **Magnitude:** 641.68 | **LOC:** 547 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **7**; blast radius 3.224; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `T_MovePlane` **(Many-Argument Workhorses)** (Impact: 79.2)
    * *Intent:* // // FLOORS // // // Move a plane (floor or ceiling) and check for crushing //
  * `EV_DoFloor` **(Many-Argument Workhorses)** (Impact: 63.0)
    * *Intent:* // // HANDLE FLOOR TYPES //
  * `EV_BuildStairs` **(Many-Argument Workhorses)** (Impact: 27.7)
    * *Intent:* // // BUILD A STAIRCASE! //
  * `T_MoveFloor` **(Compute Cores)** (Impact: 19.2)
    * *Intent:* // // MOVE A FLOOR TO IT'S DESTINATION (UP OR DOWN) //
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 146 instances
* *State Mutation (weighted view):* 440
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 148`, Commented-Out Code `dead_code: 4`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.224
  * `Betweenness (structural):` 0.000441 | `Closeness (structural):` 0.053348
  * `Imports (Out-Degree: 12):` doomdef.h, doomstat.h, p_local.h, r_state.h, s_sound.h, sounds.h, z_zone.h
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/r_main.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.173)
- **Top Global Matches:** file_cluster_4: 6.173, file_cluster_15: 8.516, file_cluster_16: 9.604
- **Magnitude:** 597.32 | **LOC:** 892 | **CtrlFlow:** 13.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **8**; blast radius 4.606; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.9%), Complexity Load (formerly Cognitive Load) (63.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `R_PointToAngle` **(Many-Argument Workhorses)** (Impact: 33.6)
    * *Intent:* // // R_PointToAngle // To get a global angle from cartesian coordinates, // the coordinates are fli...
  * `R_PointOnSegSide` **(Many-Argument Workhorses)** (Impact: 19.1)
  * `R_PointOnSide` **(Many-Argument Workhorses)** (Impact: 18.6)
    * *Intent:* // // R_PointOnSide // Traverse BSP (sub) tree, // check point against partition plane. // Returns s...
  * `R_InitTextureMapping` **(I/O & Config Routines)** (Impact: 18.0)
    * *Intent:* // // R_InitTextureMapping //
  * `R_ExecuteSetViewSize` **(I/O & Config Routines)** (Impact: 16.6)
    * *Intent:* // // R_ExecuteSetViewSize //
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 127 instances
* *State Mutation (weighted view):* 397
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 75`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 17`
* *Risk/State:* State Mutation `state_mutation: 143`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.606
  * `Betweenness (structural):` 0.016921 | `Closeness (structural):` 0.111913
  * `Imports (Out-Degree: 15):` d_loop.h, doomdef.h, m_bbox.h, m_menu.h, math.h, r_local.h, r_sky.h, stdlib.h
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `src/p_pspr.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.914)
- **Top Global Matches:** file_cluster_15: 5.914, file_cluster_4: 7.284, file_cluster_16: 7.504
- **Magnitude:** 539.14 | **LOC:** 889 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **9**; blast radius 2.998; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.0%), Debt Markers (formerly Tech Debt) (87.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `P_CheckAmmo` **(Compute Cores)** (Impact: 52.1)
    * *Intent:* // // P_CheckAmmo // Returns true if there is enough ammo to shoot. // If not, selects the next weap...
  * `A_WeaponReady` **(Compute Cores)** (Impact: 23.5)
    * *Intent:* // // A_WeaponReady // The player can fire the weapon // or change to another weapon at this time. /...
  * `P_SetPsprite` **(Many-Argument Workhorses)** (Impact: 16.2)
    * *Intent:* // // P_SetPsprite //
  * `A_Saw` **(Many-Argument Workhorses)** (Impact: 16.0)
    * *Intent:* // // A_Saw //
  * `A_ReFire` **(Compute Cores)** (Impact: 9.7)
    * *Intent:* // // A_ReFire // The player can re-fire the weapon // without lowering it entirely. //
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 88 instances
* *State Mutation (weighted view):* 278
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`
* *Risk/State:* State Mutation `state_mutation: 102`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 9`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.998
  * `Betweenness (structural):` 0.001366 | `Closeness (structural):` 0.05522
  * `Imports (Out-Degree: 17):` d_event.h, deh_misc.h, doomdef.h, doomstat.h, m_random.h, p_local.h, p_pspr.h, s_sound.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/r_draw.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.107)
- **Top Global Matches:** file_cluster_9: 6.107, file_cluster_15: 8.723, file_cluster_16: 9.437
- **Magnitude:** 533.48 | **LOC:** 976 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 2.976; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.2%), Complexity Load (formerly Cognitive Load) (63.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `R_FillBackScreen` **(I/O & Config Routines)** (Impact: 18.1)
    * *Intent:* // // R_FillBackScreen // Fills the back screen with a pattern // for variable screen sizes // Also ...
  * `R_DrawFuzzColumnLow` **(I/O & Config Routines)** (Impact: 13.2)
    * *Intent:* // low detail mode version
  * `R_DrawFuzzColumn` **(I/O & Config Routines)** (Impact: 12.8)
    * *Intent:* // // Framebuffer postprocessing. // Creates a fuzzy image by copying pixels // from adjacent ones t...
  * `R_InitBuffer` **(Compute Cores)** (Impact: 10.0)
    * *Intent:* // // R_InitBuffer // Creats lookup tables that avoid // multiplies and other hazzles // for getting...
  * `R_DrawTranslatedColumnLow` **(I/O & Config Routines)** (Impact: 9.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 124 instances
* *State Mutation (weighted view):* 384
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 136`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.976
  * `Betweenness (structural):` 0.001401 | `Closeness (structural):` 0.086533
  * `Imports (Out-Degree: 12):` deh_main.h, doomdef.h, doomstat.h, i_system.h, r_local.h, v_video.h, w_wad.h, z_zone.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/f_finale.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.906)
- **Top Global Matches:** file_cluster_4: 5.906, file_cluster_9: 10.352, file_cluster_6: 10.973
- **Magnitude:** 524.06 | **LOC:** 719 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **15**; blast radius 2.478; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.6%), Complexity Load (formerly Cognitive Load) (71.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `F_CastTicker` **(Compute Cores)** (Impact: 52.0)
    * *Intent:* // // F_CastTicker //
  * `F_Ticker` **(I/O & Config Routines)** (Impact: 15.2)
    * *Intent:* // // F_Ticker //
  * `F_CastPrint` **(Compute Cores)** (Impact: 15.2)
  * `F_TextWrite` **(I/O & Config Routines)** (Impact: 14.3)
  * `F_BunnyScroll` **(I/O & Config Routines)** (Impact: 12.7)
    * *Intent:* // // F_BunnyScroll //
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 104 instances
* *State Mutation (weighted view):* 331
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 104`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 123`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 15`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.478
  * `Betweenness (structural):` 5.4e-05 | `Closeness (structural):` 0.056922
  * `Imports (Out-Degree: 16):` ctype.h, d_main.h, deh_main.h, doomstat.h, dstrings.h, hu_stuff.h, i_swap.h, i_system.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/p_doors.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 4.995)
- **Top Global Matches:** file_cluster_3: 4.995, file_cluster_8: 20.119, file_cluster_6: 33.178
- **Magnitude:** 488.82 | **LOC:** 779 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 2.719; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.0%), Complexity Load (formerly Cognitive Load) (69.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `EV_VerticalDoor` **(Many-Argument Workhorses)** (Impact: 92.0)
    * *Intent:* // // EV_VerticalDoor : open a door manually, no tag value //
  * `T_VerticalDoor` **(Compute Cores)** (Impact: 60.2)
    * *Intent:* // // VERTICAL DOORS // // // T_VerticalDoor //
  * `EV_DoLockedDoor` **(Many-Argument Workhorses)** (Impact: 38.8)
    * *Intent:* // // EV_DoLockedDoor // Move a locked door up/down //
  * `EV_DoDoor` **(Many-Argument Workhorses)** (Impact: 28.2)
  * `P_SpawnDoorRaiseIn5Mins` **(Compute Cores)** (Impact: 2.9)
    * *Intent:* // // Spawn a door that opens after 5 minutes //
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 74 instances
* *State Mutation (weighted view):* 247
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 108`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 99`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 9`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.719
  * `Betweenness (structural):` 0.000232 | `Closeness (structural):` 0.04918
  * `Imports (Out-Degree: 14):` deh_main.h, doomdef.h, doomstat.h, dstrings.h, p_local.h, r_state.h, s_sound.h, sounds.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/z_zone.c` (C) | Magnitude: 332.56 | Delta: **0.163** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 171), Pointers & Addressing (pointers: 158), State Mutation (state_mutation: 81), Branches & Conditionals (branch: 41)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/f_wipe.h` (C) | Magnitude: 18.58 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Calls & Signatures With Arguments (args: 3), Public / Exported Surface (api: 3), Preprocessor Directives & Macros (macros: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/st_lib.h` (C) | Magnitude: 29.82 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Public / Exported Surface (api: 13), Calls & Signatures With Arguments (args: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/st_stuff.c` (C) | Magnitude: 818.16 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 294), Pointers & Addressing (pointers: 221), State Mutation (state_mutation: 191), Tab Indentation (indent_tabs: 154)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `src/d_main.c` (C) | Magnitude: 877.22 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 761), Branches & Conditionals (branch: 188), State Mutation (state_mutation: 182), Variable Declarations (core_var_decl: 153)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/g_game.c` -> **Severity: 3.266** (Bridge: 0.0327 * Flux: 100.0%)
- `src/d_main.c` -> **Severity: 1.826** (Bridge: 0.0183 * Flux: 100.0%)
- `src/p_spec.c` -> **Severity: 1.801** (Bridge: 0.018 * Flux: 100.0%)
- `src/r_main.c` -> **Severity: 1.692** (Bridge: 0.0169 * Flux: 100.0%)
- `src/i_system.c` -> **Severity: 1.149** (Bridge: 0.0115 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/doomtype.h` -> **Severity: 21.584** (Embedded: 0.4256 * Error Risk: 50.7142%)
- `src/i_system.c` -> **Severity: 16.916** (Embedded: 0.2284 * Error Risk: 74.0669%)
- `src/z_zone.c` -> **Severity: 16.821** (Embedded: 0.1998 * Error Risk: 84.1728%)
- `src/m_argv.c` -> **Severity: 14.857** (Embedded: 0.1865 * Error Risk: 79.6523%)
- `src/m_misc.c` -> **Severity: 14.566** (Embedded: 0.2035 * Error Risk: 71.5845%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/i_system.c` -> **Severity: 1077.9** (Blast Radius: 10.779 * Doc Risk: 100.0%)
- `src/z_zone.c` -> **Severity: 875.8** (Blast Radius: 8.758 * Doc Risk: 100.0%)
- `src/m_misc.c` -> **Severity: 760.2** (Blast Radius: 7.602 * Doc Risk: 100.0%)
- `src/m_argv.c` -> **Severity: 720.7** (Blast Radius: 7.207 * Doc Risk: 100.0%)
- `src/w_wad.c` -> **Severity: 542.5** (Blast Radius: 5.425 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 113 literal sites + 1 sites through wrappers = 114
- **`memory_alloc`:** 21 literal sites + 8 sites through wrappers = 29

- `I_AtExit` (function, memory_alloc, primitive): 7 call sites in 4 files -- `src/i_system.c`
- `DG_SetWindowTitle` (function, debug_prints, primitive): 1 call sites in 1 files -- `src/doomgeneric_ascii.c`
- `GetDefaultConfigDir` (function, memory_alloc, primitive): 1 call sites in 1 files -- `src/m_config.c`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2736 call pairs -- scoped 66.3%, unique 6.4%, ambiguous 0.0%, external 27.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 2734 | 66.3% | 6.4% | 0.0% | 27.2% |
| makefile | 2 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 80 source files by call graph, 95 headers by include count, 9 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/i_system.c` | 31 | 103 | 330 |
| `src/z_zone.c` | 27 | 71 | 124 |
| `src/m_misc.c` | 23 | 48 | 157 |
| `src/s_sound.c` | 20 | 89 | 130 |
| `src/w_wad.c` | 20 | 79 | 118 |

| Header | Files that include it |
|---|---|
| `src/doomtype.h` | 49 |
| `src/doomdef.h` | 41 |
| `src/i_system.h` | 39 |
| `src/z_zone.h` | 39 |
| `src/doomstat.h` | 34 |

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
