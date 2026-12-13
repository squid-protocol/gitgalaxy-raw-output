# ARCHITECTURAL_BRIEF: normal_rp2040_doom
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/kilograham/rp2040-doom.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 683 analyzed artifact(s), 200363 LOC.
- **Load-bearing artifact:** `src/i_system.h` -- 151 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/strife/d_main.c` -- pulls in 47 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/whd_gen/lodepng.cpp` at magnitude 7892.44 (structural weight, not risk).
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
| Total Artifacts | 780 |
| Analyzed Artifacts (Scanned) | 683 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 97 |
| Total LOC | 200363 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 87.6% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5095 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1075 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 32.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.3734 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 26 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 578 | 181502 | 84.6% |
| PLAINTEXT | 22 | 0 | 3.2% |
| CPP | 19 | 15549 | 2.8% |
| MARKDOWN | 15 | 0 | 2.2% |
| M4 | 13 | 399 | 1.9% |
| MAKEFILE | 9 | 648 | 1.3% |
| OBJECTIVE-C | 8 | 859 | 1.2% |
| XML | 7 | 0 | 1.0% |
| PYTHON | 5 | 689 | 0.7% |
| SHELL | 4 | 58 | 0.6% |
| ASSEMBLY | 2 | 638 | 0.3% |
| YAML | 1 | 21 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 683 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 35%, Large Core Modules (3) 21%, Data / Markup / Trivial 11%, Compute Cores Files 9%, Encapsulated Accessors Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 646 | 94.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 37 | 5.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 97*

**Composition by Extension & Reason:**
- `no_extension`: 21x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Unsupported Format (.undeterminable), 1x Excluded (ignored directory: 3rdparty)
- `.png`: 16x Excluded (Explicitly Denied Extension: '.png')
- `.am`: 12x Excluded (Unsupported Extension: '.am')
- `.template`: 10x Excluded (Unsupported Extension: '.template')
- `.c`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Embedded Hex Payload: 16384 hex tokens in 2737 LOC), 1x Excluded (Machine-Generated Source Code Signature: 4694 LOC)
- `.h`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 1373 LOC), 1x Excluded (Machine-Generated Source Code Signature: 3621 LOC)
- `.ico`: 4x Excluded (Explicitly Denied Extension: '.ico')
- `.man`: 2x Excluded (Unsupported Extension: '.man')
- `.icns`: 2x Excluded (Unsupported Extension: '.icns')
- `.nib`: 2x Excluded (Unsupported Extension: '.nib')
- `.txt`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.sh`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cin`: 1x Excluded (Unsupported Extension: '.cin')
- `.whx`: 1x Excluded (Unsupported Extension: '.whx')
- `.ds_store`: 1x Excluded (Unsupported Extension: '.DS_Store')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 94.7 | 31.1 | 15.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 92.8 | 40.1 | 56.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 21.4 | 9.3 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 30.4 | 2.4 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 26.6 | 7.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 51.5 | 81.9 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 3.9 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 57.8 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1256 | 187 | 4 | `src/whd_gen/lodepng.cpp` |
| cleanup | 299 | 91 | 1 | `textscreen/txt_fileselect.c` |
| guards | 6593 | 398 | 26 | `src/whd_gen/whd_gen.cpp` |
| danger | 668 | 174 | 3 | `src/z_zone.c` |
| concurrency | 4 | 2 | 0 | `src/pd_render.cpp` |
| connectivity | 8474 | 556 | 25 | `src/hexen/h2def.h` |
| io | 265 | 76 | 1 | `pkg/osx/GNUmakefile` |
| crypto | 0 | 0 | 0 | - |
| ipc | 10 | 6 | 0 | `pkg/win32/cp-with-libs` |
| time | 2 | 1 | 0 | `src/net_sdl.c` |
| serialization | 0 | 0 | 0 | - |
| regex | 35 | 8 | 0 | `man/docgen` |
| events | 230 | 4 | 0 | `opl/slot_render.cpp` |
| tests | 4 | 2 | 0 | `src/midifile.c` |
| docs | 125 | 28 | 0 | `textscreen/txt_table.h` |
| debt | 1193 | 216 | 5 | `src/whd_gen/whd_gen.cpp` |
| mutation | 57833 | 404 | 297 | `src/whd_gen/lodepng.cpp` |
| dead_code | 3907 | 322 | 11 | `src/strife/p_saveg.c` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 23 | 15 | 0 | `textscreen/txt_spinctrl.c` |
| ui | 2 | 1 | 0 | `midiproc/main.c` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pkg/osx/GNUmakefile` (Hits: 23)
- `src/i_sdlsound.c` (Hits: 19)
- `textscreen/fonts/convert-font` (Hits: 13)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **i_system.h** (`src/i_system.h`) — 151 inbound connections
2. **z_native.c** (`src/z_native.c`) — 151 inbound connections
3. **doomtype.h** (`src/doomtype.h`) — 147 inbound connections
4. **i_system.c** (`src/i_system.c`) — 129 inbound connections
5. **m_misc.h** (`src/m_misc.h`) — 112 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **d_main.c** (`src/strife/d_main.c`) — 47 outbound dependencies
2. **d_main.c** (`src/doom/d_main.c`) — 46 outbound dependencies
3. **g_game.c** (`src/doom/g_game.c`) — 39 outbound dependencies
4. **i_video.c** (`src/pico/i_video.c`) — 38 outbound dependencies
5. **g_game.c** (`src/strife/g_game.c`) — 38 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `P_UseSpecialLine` **(Many-Argument Workhorses)** (@ `src/strife/p_switch.c`) -> Impact: **473.4** | LOC: 629
  * *Intent:* // // P_UseSpecialLine // Called when a thing uses a special line. // Only the front sides of lines are usable. //
- `P_CrossSpecialLine` **(Many-Argument Workhorses)** (@ `src/strife/p_spec.c`) -> Impact: **372.9** | LOC: 818
  * *Intent:* // // P_CrossSpecialLine - TRIGGER // Called every time a thing origin is about // to cross a line with a non 0 special. //
- `P_DamageMobj` **(Many-Argument Workhorses)** (@ `src/hexen/p_inter.c`) -> Impact: **318.0** | LOC: 367
  * *Intent:* */
- `P_ExecuteLineSpecial` **(Many-Argument Workhorses)** (@ `src/hexen/p_spec.c`) -> Impact: **276.2** | LOC: 332
  * *Intent:* */ //============================================================================ // // P_ExecuteLineSpecial // // Invoked when crossing a linedef. Th...
- `G_BuildTiccmd` **(Many-Argument Workhorses)** (@ `src/hexen/g_game.c`) -> Impact: **264.4** | LOC: 472
- `P_UseSpecialLine` **(Many-Argument Workhorses)** (@ `src/doom/p_switch.c`) -> Impact: **262.9** | LOC: 379
  * *Intent:* // // P_UseSpecialLine // Called when a thing uses a special line. // Only the front sides of lines are usable. //
- `MN_Responder` **(Compute Cores)** (@ `src/hexen/mn_menu.c`) -> Impact: **257.6** | LOC: 570
  * *Intent:* //--------------------------------------------------------------------------- // // FUNC MN_Responder // //-------------------------------------------...
- `P_DamageMobj` **(Many-Argument Workhorses)** (@ `src/strife/p_inter.c`) -> Impact: **253.9** | LOC: 337
  * *Intent:* // // P_DamageMobj // Damages both enemies and players // "inflictor" is the thing that caused the damage // creature or missile, can be NULL (slime, ...
- `M_Responder` **(Compute Cores)** (@ `src/strife/m_menu.c`) -> Impact: **249.0** | LOC: 568
  * *Intent:* // // CONTROL PANEL // // // M_Responder //
- `MN_Responder` **(Compute Cores)** (@ `src/heretic/mn_menu.c`) -> Impact: **244.8** | LOC: 541
  * *Intent:* //--------------------------------------------------------------------------- // // FUNC MN_Responder // //-------------------------------------------...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/hexen` | 61 | 38915.54 | 49.5% | 24.15% |
| `src/strife` | 104 | 30562.72 | 30.76% | 22.7% |
| `src/doom` | 104 | 28609.58 | 31.47% | 21.05% |
| `src/heretic` | 63 | 26934.14 | 43.2% | 22.15% |
| `src` | 146 | 22620.18 | 25.06% | 22.98% |
| `src/whd_gen` | 17 | 14045.62 | 35.96% | 13.63% |
| `textscreen` | 45 | 5410.08 | 22.11% | 21.66% |
| `opl` | 23 | 5254.98 | 28.54% | 18.13% |
| `src/pico` | 16 | 3589.58 | 33.79% | 27.1% |
| `src/setup` | 31 | 2489.9 | 10.67% | 10.59% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/i_cdmus.c` -> **100.0%** Exposure
- `src/strife/p_tick.c` -> **99.9996%** Exposure
- `src/pico/i_timer.c` -> **99.9983%** Exposure
- `src/m_fixed.c` -> **99.9665%** Exposure
- `pkg/osx/AppController.m` -> **99.9608%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `man/docgen` -> **100.0%** Exposure
- `man/simplecpp` -> **100.0%** Exposure
- `pkg/win32/cp-with-libs` -> **100.0%** Exposure
- `textscreen/fonts/convert-font` -> **100.0%** Exposure
- `midiproc/buffer.c` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/hexen/p_enemy.c` -> **120** Orphaned Functions | **0** Duplicates
- `src/strife/p_enemy.c` -> **85** Orphaned Functions | **0** Duplicates
- `src/heretic/p_enemy.c` -> **80** Orphaned Functions | **0** Duplicates
- `src/heretic/p_pspr.c` -> **52** Orphaned Functions | **0** Duplicates
- `src/doom/p_enemy.c` -> **49** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `3` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3787` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/whd_gen/lodepng.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.896)
- **Top Global Matches:** file_cluster_4: 5.896, file_cluster_6: 9.434, file_cluster_15: 12.184
- **Magnitude:** 7892.44 | **LOC:** 6256 | **CtrlFlow:** 28.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 0.881; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.7%), Guard Balance (formerly Safety Score) (83.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lodepng_get_color_profile` **(Many-Argument Workhorses)** (Impact: 227.2)
    * *Intent:* /*profile must already have been inited with mode. It's ok to set some parameters of profile to done...
  * `encodeLZ77` **(Many-Argument Workhorses)** (Impact: 223.8)
    * *Intent:* */
  * `decodeGeneric` **(Many-Argument Workhorses)** (Impact: 208.4)
    * *Intent:* /*read a PNG, the result will be in the same color type as the PNG (hence "generic")*/
  * `deflateDynamic` **(Many-Argument Workhorses)** (Impact: 183.2)
    * *Intent:* /*Deflate for a block of type "dynamic", that is, with freely, optimally, created huffman trees*/
  * `lodepng_encode` **(Many-Argument Workhorses)** (Impact: 165.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1211 instances
* *State Mutation (weighted view):* 3795
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1183`, Structural Keywords (return/def/void/export) `structural_boundaries: 476`, Calls & Signatures With Arguments `args: 244`, Function Declarations `func_start: 229`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 1373`, Commented-Out Code `dead_code: 8`, TODO / Stub Markers `planned_debt: 9`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* File & Network I/O `io: 5`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Immutability (const/readonly/final) `immutability_locks: 237`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.881
  * `Betweenness (structural):` 5.9e-05 | `Closeness (structural):` 0.044452
  * `Imports (Out-Degree: 2):` limits.h, lodepng.h, stdio.h, stdlib.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/whd_gen/whd_gen.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.712)
- **Top Global Matches:** file_cluster_8: 6.712, file_cluster_6: 11.112, file_cluster_4: 19.596
- **Magnitude:** 4464.36 | **LOC:** 5332 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **26**; blast radius 0.623; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.2%), Guard Balance (formerly Safety Score) (70.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Many-Argument Workhorses)** (Impact: 211.9)
  * `convert_textures` **(Many-Argument Workhorses)** (Impact: 201.8)
  * `convert_vpatch` **(Many-Argument Workhorses)** (Impact: 193.5)
    * *Intent:* // use_runs = true to do runs of pixels, false to use 0 as transparent color
  * `optimize_column` **(Many-Argument Workhorses)** (Impact: 171.1)
  * `convert_sidedefs` **(Many-Argument Workhorses)** (Impact: 151.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 712 instances
* *State Mutation (weighted view):* 2282
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 781`, Structural Keywords (return/def/void/export) `structural_boundaries: 316`, Calls & Signatures With Arguments `args: 140`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 858`, Commented-Out Code `dead_code: 52`, TODO / Stub Markers `planned_debt: 23`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 121`, Immutability (const/readonly/final) `immutability_locks: 133`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.623
  * `Betweenness (structural):` 0.006077 | `Closeness (structural):` 0.050928
  * `Imports (Out-Degree: 18):` normal.h, adpcm-lib.h, algorithm, array, cassert, cmath, compress_mus.h, cstdarg...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/hexen/p_enemy.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.091)
- **Top Global Matches:** file_cluster_4: 5.091, file_cluster_15: 9.279, file_cluster_16: 10.411
- **Magnitude:** 4124.88 | **LOC:** 5444 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **6**; blast radius 0.807; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.2%), Complexity Load (formerly Cognitive Load) (69.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DragonSeek` **(Many-Argument Workhorses)** (Impact: 60.1)
    * *Intent:* //============================================================================ // // DragonSeek // /...
  * `A_SorcBallOrbit` **(Compute Cores)** (Impact: 57.6)
    * *Intent:* // // A_SorcBallOrbit() ========================================== //
  * `A_Chase` **(Compute Cores)** (Impact: 57.4)
    * *Intent:* */
  * `P_NewChaseDir` **(Compute Cores)** (Impact: 55.2)
  * `A_FastChase` **(Compute Cores)** (Impact: 50.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 680 instances
* *State Mutation (weighted view):* 2270
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 682`, Structural Keywords (return/def/void/export) `structural_boundaries: 502`, Calls & Signatures With Arguments `args: 231`, Function Declarations `func_start: 172`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 910`, Commented-Out Code `dead_code: 8`, Unreferenced Definitions `unreferenced_by_name: 120`
* *Architecture:* Public / Exported Surface `api: 199`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.807
  * `Betweenness (structural):` 0.000243 | `Closeness (structural):` 0.024861
  * `Imports (Out-Degree: 22):` h2def.h, i_swap.h, i_system.h, m_random.h, p_local.h, s_sound.h
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `src/pd_render.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.929)
- **Top Global Matches:** file_cluster_8: 7.929, file_cluster_6: 10.171, file_cluster_4: 18.32
- **Magnitude:** 2915.86 | **LOC:** 3116 | **CtrlFlow:** 23.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **30**; blast radius 5.022; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pd_end_frame` **(Many-Argument Workhorses)** (Impact: 179.6)
  * `draw_composite_columns` **(Many-Argument Workhorses)** (Impact: 149.0)
  * `draw_patch_columns` **(Many-Argument Workhorses)** (Impact: 100.7)
  * `push_down_x_guts` **(Many-Argument Workhorses)** (Impact: 80.9)
    * *Intent:* // new_index can be a (non overlapping) linked list (in ascending y order)
  * `push_down_x_fuzzy` **(Many-Argument Workhorses)** (Impact: 74.7)
    * *Intent:* // new_index can be a (non overlapping) linked list (in ascending y order) // for fuzzy columns we'r...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 502 instances
* *State Mutation (weighted view):* 1634
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 532`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 630`, Commented-Out Code `dead_code: 75`, TODO / Stub Markers `planned_debt: 34`, FIXME / HACK Markers `fragile_debt: 10`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 94`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 54`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.022
  * `Betweenness (structural):` 0.026473 | `Closeness (structural):` 0.06366
  * `Imports (Out-Degree: 44):` statsomizer.h, algorithm, am_map.h, d_main.h, doomstat.h, f_finale.h, f_wipe.h, hu_stuff.h...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `src/hexen/p_mobj.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.055)
- **Top Global Matches:** file_cluster_8: 7.055, file_cluster_6: 8.911, file_cluster_4: 17.523
- **Magnitude:** 2192.06 | **LOC:** 2471 | **CtrlFlow:** 25.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **6**; blast radius 1.084; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.2%), Complexity Load (formerly Cognitive Load) (74.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `P_XYMovement` **(Compute Cores)** (Impact: 162.2)
  * `P_ZMovement` **(Compute Cores)** (Impact: 118.2)
    * *Intent:* */
  * `P_SpawnMapThing` **(Compute Cores)** (Impact: 98.1)
    * *Intent:* //========================================================================== // // P_SpawnMapThing /...
  * `P_FloorBounceMissile` **(Compute Cores)** (Impact: 44.1)
    * *Intent:* //---------------------------------------------------------------------------- // // PROC P_FloorBou...
  * `P_MobjThinker` **(Compute Cores)** (Impact: 43.5)
    * *Intent:* //---------------------------------------------------------------------------- // // PROC P_MobjThin...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 368 instances
* *State Mutation (weighted view):* 1196
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 416`, Structural Keywords (return/def/void/export) `structural_boundaries: 164`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 460`, Commented-Out Code `dead_code: 20`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.084
  * `Betweenness (structural):` 0.000833 | `Closeness (structural):` 0.0293
  * `Imports (Out-Degree: 22):` h2def.h, i_system.h, m_random.h, p_local.h, s_sound.h, sounds.h
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `src/strife/p_enemy.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.266)
- **Top Global Matches:** file_cluster_4: 5.266, file_cluster_15: 8.361, file_cluster_16: 9.582
- **Magnitude:** 2106.12 | **LOC:** 3373 | **CtrlFlow:** 22.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **18**; blast radius 0.708; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `A_BossDeath` **(Compute Cores)** (Impact: 71.0)
    * *Intent:* // // A_BossDeath // // Possibly trigger special effects // if on first boss level // // haleyjd 09/...
  * `P_NewChaseDir` **(Compute Cores)** (Impact: 54.7)
    * *Intent:* // // P_NewChaseDir //
  * `P_LookForPlayers` **(Many-Argument Workhorses)** (Impact: 54.5)
    * *Intent:* // // P_LookForPlayers // // If allaround is false, only look 180 degrees in front. // Returns true ...
  * `A_Chase` **(Compute Cores)** (Impact: 51.0)
    * *Intent:* // // A_Chase // Actor has a melee attack, // so it tries to close as fast as possible // // haleyjd...
  * `P_DoPunchAlert` **(Compute Cores)** (Impact: 31.7)
    * *Intent:* // // P_DoPunchAlert // // villsa [STRIFE] New function (by Quasar ;) // Wake up buddies nearby when...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 303 instances
* *State Mutation (weighted view):* 1060
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 351`, Structural Keywords (return/def/void/export) `structural_boundaries: 270`, Calls & Signatures With Arguments `args: 121`, Function Declarations `func_start: 108`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 454`, Commented-Out Code `dead_code: 4`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 85`
* *Architecture:* Public / Exported Surface `api: 119`, Imports & Includes `import: 18`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.708
  * `Betweenness (structural):` 0.000493 | `Closeness (structural):` 0.018302
  * `Imports (Out-Degree: 37):` deh_str.h, doomdef.h, doomstat.h, f_finale.h, g_game.h, i_system.h, m_misc.h, m_random.h...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/doom/g_game.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.983)
- **Top Global Matches:** file_cluster_6: 5.983, file_cluster_4: 8.898, file_cluster_8: 16.492
- **Magnitude:** 1976.04 | **LOC:** 2651 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **39**; blast radius 0.787; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.0%), Complexity Load (formerly Cognitive Load) (71.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `G_BuildTiccmd` **(Many-Argument Workhorses)** (Impact: 149.3)
    * *Intent:* // // G_BuildTiccmd // Builds a ticcmd from all of the available inputs // or reads it from the demo...
  * `G_InitNew` **(Many-Argument Workhorses)** (Impact: 84.3)
  * `G_Responder` **(Compute Cores)** (Impact: 67.0)
    * *Intent:* // // G_Responder // Get info needed to make ticcmd_ts for the players. //
  * `G_Ticker` **(I/O & Config Routines)** (Impact: 66.8)
    * *Intent:* // // G_Ticker // Make ticcmd_ts for the players. //
  * `G_DoCompleted` **(I/O & Config Routines)** (Impact: 53.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 357 instances
* *State Mutation (weighted view):* 1171
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 332`, Structural Keywords (return/def/void/export) `structural_boundaries: 261`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 457`, Commented-Out Code `dead_code: 4`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 48`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 14`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.787
  * `Betweenness (structural):` 0.01116 | `Closeness (structural):` 0.05315
  * `Imports (Out-Degree: 66):` am_map.h, d_main.h, deh_main.h, deh_misc.h, doomdef.h, doomkeys.h, doomstat.h, dstrings.h...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `opl/emu8950.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.793)
- **Top Global Matches:** file_cluster_4: 5.793, file_cluster_6: 9.109, file_cluster_16: 11.781
- **Magnitude:** 1881.46 | **LOC:** 2028 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 0.662; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.0%), Guard Balance (formerly Safety Score) (80.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `OPL_writeReg` **(Many-Argument Workhorses)** (Impact: 96.8)
  * `OPL_calc_buffer_linear` **(Many-Argument Workhorses)** (Impact: 60.2)
    * *Intent:* // this produces stereo
  * `calc_envelope` **(Stateful Encapsulated Methods)** (Impact: 38.0)
  * `commit_slot_update` **(Stateful Encapsulated Methods)** (Impact: 32.8)
  * `update_output` **(Compute Cores)** (Impact: 29.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 383 instances
* *State Mutation (weighted view):* 1200
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 317`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 434`, Commented-Out Code `dead_code: 30`, TODO / Stub Markers `planned_debt: 17`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 17`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.662
  * `Betweenness (structural):` 1.1e-05 | `Closeness (structural):` 0.002928
  * `Imports (Out-Degree: 3):` assert.h, emu8950.h, gpio.h, math.h, stdio.h, stdlib.h, string.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/hexen/p_inter.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.084)
- **Top Global Matches:** file_cluster_8: 5.084, file_cluster_6: 12.392, file_cluster_4: 21.21
- **Magnitude:** 1874.6 | **LOC:** 2235 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **6**; blast radius 1.191; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.3%), Guard Balance (formerly Safety Score) (68.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `P_DamageMobj` **(Many-Argument Workhorses)** (Impact: 318.0)
    * *Intent:* */
  * `P_TouchSpecialThing` **(Many-Argument Workhorses)** (Impact: 174.9)
    * *Intent:* //--------------------------------------------------------------------------- // // PROC P_TouchSpec...
  * `P_KillMobj` **(Many-Argument Workhorses)** (Impact: 142.7)
    * *Intent:* //--------------------------------------------------------------------------- // // PROC P_KillMobj ...
  * `TryPickupWeapon` **(Many-Argument Workhorses)** (Impact: 73.8)
    * *Intent:* //========================================================================== // // TryPickupWeapon /...
  * `TryPickupWeaponPiece` **(Many-Argument Workhorses)** (Impact: 57.3)
    * *Intent:* */ //========================================================================== // // TryPickupWeapo...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 223 instances
* *State Mutation (weighted view):* 702
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 393`, Structural Keywords (return/def/void/export) `structural_boundaries: 282`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 256`, Commented-Out Code `dead_code: 3`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 6`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.191
  * `Betweenness (structural):` 0.001391 | `Closeness (structural):` 0.026752
  * `Imports (Out-Degree: 19):` h2def.h, i_system.h, m_misc.h, m_random.h, p_local.h, s_sound.h
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `src/hexen/g_game.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.884)
- **Top Global Matches:** file_cluster_4: 5.884, file_cluster_6: 8.975, file_cluster_15: 12.462
- **Magnitude:** 1781.34 | **LOC:** 2192 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **14**; blast radius 0.894; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.1%), Guard Balance (formerly Safety Score) (81.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `G_BuildTiccmd` **(Many-Argument Workhorses)** (Impact: 264.4)
  * `G_Responder` **(Compute Cores)** (Impact: 68.3)
    * *Intent:* */
  * `G_Ticker` **(I/O & Config Routines)** (Impact: 55.8)
    * *Intent:* //========================================================================== // // G_Ticker // //===...
  * `G_DoReborn` **(Compute Cores)** (Impact: 28.7)
    * *Intent:* //========================================================================== // // G_DoReborn // //=...
  * `G_InitNew` **(Many-Argument Workhorses)** (Impact: 19.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 330 instances
* *State Mutation (weighted view):* 1093
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 250`, Structural Keywords (return/def/void/export) `structural_boundaries: 208`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 38`
* *Risk/State:* State Mutation `state_mutation: 433`, Commented-Out Code `dead_code: 11`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 58`, Imports & Includes `import: 14`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.894
  * `Betweenness (structural):` 0.004974 | `Closeness (structural):` 0.027347
  * `Imports (Out-Degree: 41):` doomkeys.h, h2def.h, i_input.h, i_system.h, i_timer.h, i_video.h, m_argv.h, m_controls.h...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/strife/g_game.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.641)
- **Top Global Matches:** file_cluster_4: 5.641, file_cluster_6: 9.376, file_cluster_15: 12.185
- **Magnitude:** 1760.0 | **LOC:** 2468 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **38**; blast radius 0.735; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.9%), Guard Balance (formerly Safety Score) (81.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `G_BuildTiccmd` **(Many-Argument Workhorses)** (Impact: 176.0)
    * *Intent:* // // G_BuildTiccmd // Builds a ticcmd from all of the available inputs // or reads it from the demo...
  * `G_Responder` **(Compute Cores)** (Impact: 69.5)
    * *Intent:* // // G_Responder // Get info needed to make ticcmd_ts for the players. //
  * `G_InitNew` **(Many-Argument Workhorses)** (Impact: 62.8)
    * *Intent:* // // G_InitNew // // haleyjd 20100824: [STRIFE]: // * Added riftdest initialization // * Removed ep...
  * `G_Ticker` **(I/O & Config Routines)** (Impact: 54.2)
    * *Intent:* // // G_Ticker // Make ticcmd_ts for the players. //
  * `G_CheckSpot` **(Many-Argument Workhorses)** (Impact: 16.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 324 instances
* *State Mutation (weighted view):* 1078
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 250`, Structural Keywords (return/def/void/export) `structural_boundaries: 211`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 41`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 430`, Commented-Out Code `dead_code: 14`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 50`, Imports & Includes `import: 39`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.735
  * `Betweenness (structural):` 0.008183 | `Closeness (structural):` 0.025622
  * `Imports (Out-Degree: 61):` am_map.h, d_main.h, deh_main.h, deh_misc.h, doomdef.h, doomkeys.h, doomstat.h, dstrings.h...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/hexen/sv_save.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.205)
- **Top Global Matches:** file_cluster_16: 6.205, file_cluster_15: 8.466, file_cluster_4: 8.728
- **Magnitude:** 1743.64 | **LOC:** 3458 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.592; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Dead Code Surface (formerly Dead Code) (96.2%), Complexity Load (formerly Cognitive Load) (84.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SV_MapTeleport` **(Many-Argument Workhorses)** (Impact: 62.3)
    * *Intent:* //========================================================================== // // SV_MapTeleport //...
  * `StreamOutMobjSpecials` **(Compute Cores)** (Impact: 34.7)
  * `StreamInMobjSpecials` **(Stateful Encapsulated Methods)** (Impact: 21.8)
    * *Intent:* // // mobj_t //
  * `CopyFile` **(Many-Argument Workhorses)** (Impact: 18.7)
    * *Intent:* //========================================================================== // // CopyFile // // Th...
  * `StreamIn_player_t` **(I/O & Config Routines)** (Impact: 18.2)
    * *Intent:* // // player_t //
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 332 instances
* *State Mutation (weighted view):* 1188
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 187`, Structural Keywords (return/def/void/export) `structural_boundaries: 228`, Calls & Signatures With Arguments `args: 183`, Function Declarations `func_start: 89`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 524`, Commented-Out Code `dead_code: 224`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 15`, Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.592
  * `Betweenness (structural):` 1.6e-05 | `Closeness (structural):` 0.018932
  * `Imports (Out-Degree: 23):` h2def.h, i_swap.h, i_system.h, m_misc.h, p_local.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/hexen/p_map.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.624)
- **Top Global Matches:** file_cluster_6: 7.624, file_cluster_8: 9.344, file_cluster_4: 15.696
- **Magnitude:** 1726.8 | **LOC:** 2314 | **CtrlFlow:** 25.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **6**; blast radius 0.999; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.3%), Guard Balance (formerly Safety Score) (75.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PIT_CheckThing` **(Compute Cores)** (Impact: 190.3)
    * *Intent:* //--------------------------------------------------------------------------- // // FUNC PIT_CheckTh...
  * `P_TryMove` **(Many-Argument Workhorses)** (Impact: 99.8)
    * *Intent:* */
  * `P_FakeZMovement` **(Compute Cores)** (Impact: 46.0)
    * *Intent:* //============================================================================= // // P_FakeZMovemen...
  * `PTR_ShootTraverse` **(Compute Cores)** (Impact: 40.4)
    * *Intent:* */
  * `PTR_UseTraverse` **(Compute Cores)** (Impact: 31.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 266 instances
* *State Mutation (weighted view):* 906
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 312`, Structural Keywords (return/def/void/export) `structural_boundaries: 267`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 31`
* *Risk/State:* State Mutation `state_mutation: 374`, Commented-Out Code `dead_code: 5`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.999
  * `Betweenness (structural):` 0.000379 | `Closeness (structural):` 0.023665
  * `Imports (Out-Degree: 17):` h2def.h, i_system.h, m_bbox.h, m_random.h, p_local.h, s_sound.h
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `src/hexen/p_pspr.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.734)
- **Top Global Matches:** file_cluster_4: 5.734, file_cluster_15: 7.32, file_cluster_16: 8.223
- **Magnitude:** 1701.54 | **LOC:** 2482 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **4**; blast radius 0.76; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.9%), Complexity Load (formerly Cognitive Load) (65.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CHolySeekerMissile` **(Many-Argument Workhorses)** (Impact: 35.6)
    * *Intent:* //============================================================================ // // CHolySeekerMiss...
  * `P_CheckMana` **(Compute Cores)** (Impact: 29.4)
    * *Intent:* //--------------------------------------------------------------------------- // // FUNC P_CheckMana...
  * `A_ShedShard` **(Compute Cores)** (Impact: 29.3)
  * `A_FAxeAttack` **(Many-Argument Workhorses)** (Impact: 22.8)
  * `A_LightningClip` **(Compute Cores)** (Impact: 22.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 320 instances
* *State Mutation (weighted view):* 1050
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 198`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 90`, Function Declarations `func_start: 65`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 410`, Unreferenced Definitions `unreferenced_by_name: 48`
* *Architecture:* Public / Exported Surface `api: 63`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.76
  * `Betweenness (structural):` 5e-05 | `Closeness (structural):` 0.022173
  * `Imports (Out-Degree: 17):` h2def.h, m_random.h, p_local.h, s_sound.h
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/heretic/p_enemy.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.096)
- **Top Global Matches:** file_cluster_15: 6.096, file_cluster_4: 7.04, file_cluster_16: 7.552
- **Magnitude:** 1691.14 | **LOC:** 2716 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **8**; blast radius 0.74; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (86.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `P_NewChaseDir` **(Compute Cores)** (Impact: 55.2)
  * `A_Chase` **(Compute Cores)** (Impact: 54.3)
    * *Intent:* */
  * `P_LookForPlayers` **(Compute Cores)** (Impact: 32.4)
    * *Intent:* */
  * `A_NoBlocking` **(Compute Cores)** (Impact: 23.3)
    * *Intent:* //---------------------------------------------------------------------------- // // PROC A_NoBlocki...
  * `P_RecursiveSound` **(Compute Cores)** (Impact: 21.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 250 instances
* *State Mutation (weighted view):* 864
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 284`, Structural Keywords (return/def/void/export) `structural_boundaries: 261`, Calls & Signatures With Arguments `args: 108`, Function Declarations `func_start: 96`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 364`, Commented-Out Code `dead_code: 6`, Unreferenced Definitions `unreferenced_by_name: 80`
* *Architecture:* Public / Exported Surface `api: 99`, Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.74
  * `Betweenness (structural):` 9.6e-05 | `Closeness (structural):` 0.017271
  * `Imports (Out-Degree: 19):` doomdef.h, i_system.h, i_timer.h, m_random.h, p_local.h, s_sound.h, stdlib.h, v_video.h
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/heretic/g_game.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.234)
- **Top Global Matches:** file_cluster_4: 5.234, file_cluster_6: 10.319, file_cluster_15: 11.129
- **Magnitude:** 1687.56 | **LOC:** 2075 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **16**; blast radius 0.928; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.7%), Guard Balance (formerly Safety Score) (81.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `G_BuildTiccmd` **(Many-Argument Workhorses)** (Impact: 200.5)
  * `G_Responder` **(Compute Cores)** (Impact: 68.3)
    * *Intent:* */
  * `G_Ticker` **(I/O & Config Routines)** (Impact: 52.2)
    * *Intent:* */
  * `G_InitNew` **(Many-Argument Workhorses)** (Impact: 32.1)
  * `G_RecordDemo` **(Many-Argument Workhorses)** (Impact: 18.6)
    * *Intent:* */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 324 instances
* *State Mutation (weighted view):* 1062
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 239`, Structural Keywords (return/def/void/export) `structural_boundaries: 194`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 414`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 50`, Imports & Includes `import: 16`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.928
  * `Betweenness (structural):` 0.004253 | `Closeness (structural):` 0.02227
  * `Imports (Out-Degree: 40):` deh_str.h, doomdef.h, doomkeys.h, i_input.h, i_system.h, i_timer.h, m_argv.h, m_controls.h...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/hexen/po_man.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.41)
- **Top Global Matches:** file_cluster_6: 8.41, file_cluster_8: 9.52, file_cluster_4: 16.432
- **Magnitude:** 1590.7 | **LOC:** 1503 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 0.702; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SpawnPolyobj` **(Many-Argument Workhorses)** (Impact: 56.0)
    * *Intent:* //========================================================================== // // SpawnPolyobj // /...
  * `EV_RotatePoly` **(Many-Argument Workhorses)** (Impact: 46.9)
    * *Intent:* //========================================================================== // // EV_RotatePoly // ...
  * `T_PolyDoor` **(Compute Cores)** (Impact: 42.7)
    * *Intent:* //========================================================================== // // T_PolyDoor // //=...
  * `CheckMobjBlocking` **(Many-Argument Workhorses)** (Impact: 35.9)
    * *Intent:* //========================================================================== // // CheckMobjBlocking...
  * `PO_MovePolyobj` **(Many-Argument Workhorses)** (Impact: 34.8)
    * *Intent:* //========================================================================== // // PO_MovePolyobj //...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 331 instances
* *State Mutation (weighted view):* 1059
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 195`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 397`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.702
  * `Betweenness (structural):` 7.9e-05 | `Closeness (structural):` 0.024129
  * `Imports (Out-Degree: 19):` h2def.h, i_swap.h, i_system.h, m_bbox.h, p_local.h, r_local.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/hexen/p_user.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.607)
- **Top Global Matches:** file_cluster_8: 7.607, file_cluster_3: 16.543, file_cluster_6: 19.854
- **Magnitude:** 1537.72 | **LOC:** 1646 | **CtrlFlow:** 26.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **5**; blast radius 0.858; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.8%), Complexity Load (formerly Cognitive Load) (74.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `P_PlayerThink` **(Compute Cores)** (Impact: 166.4)
    * *Intent:* //---------------------------------------------------------------------------- // // PROC P_PlayerTh...
  * `P_UseArtifact` **(Many-Argument Workhorses)** (Impact: 109.7)
    * *Intent:* //========================================================================== // // P_UseArtifact // ...
  * `P_MovePlayer` **(Compute Cores)** (Impact: 55.3)
    * *Intent:* */
  * `P_DeathThink` **(Compute Cores)** (Impact: 52.6)
    * *Intent:* //========================================================================== // // P_DeathThink // /...
  * `P_BlastMobj` **(Many-Argument Workhorses)** (Impact: 42.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 265 instances
* *State Mutation (weighted view):* 830
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 313`, Structural Keywords (return/def/void/export) `structural_boundaries: 123`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 300`, Commented-Out Code `dead_code: 7`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 5`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.858
  * `Betweenness (structural):` 0.000178 | `Closeness (structural):` 0.02344
  * `Imports (Out-Degree: 20):` h2def.h, i_system.h, m_random.h, p_local.h, s_sound.h
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/hexen/am_map.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.945)
- **Top Global Matches:** file_cluster_6: 5.945, file_cluster_4: 12.521, file_cluster_8: 12.522
- **Magnitude:** 1499.18 | **LOC:** 1552 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 0.629; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AM_Responder` **(Compute Cores)** (Impact: 97.3)
  * `AM_clipMline` **(Many-Argument Workhorses)** (Impact: 55.3)
    * *Intent:* // Based on Cohen-Sutherland clipping algorithm but with a slightly // faster reject and precalculat...
  * `DrawWuLine` **(Many-Argument Workhorses)** (Impact: 54.8)
  * `AM_drawFline` **(Compute Cores)** (Impact: 49.1)
    * *Intent:* // Classic Bresenham w/ whatever optimizations I need for speed
  * `PUTDOT` **(Stateful Encapsulated Methods)** (Impact: 37.9)
    * *Intent:* /* Wu antialiased line drawer. * (X0,Y0),(X1,Y1) = line to draw * BaseColor = color # of first color...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 296 instances
* *State Mutation (weighted view):* 944
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 239`, Structural Keywords (return/def/void/export) `structural_boundaries: 113`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 352`, Commented-Out Code `dead_code: 20`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 12`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.629
  * `Betweenness (structural):` 0.000194 | `Closeness (structural):` 0.019533
  * `Imports (Out-Degree: 18):` am_data.h, am_map.h, doomkeys.h, h2def.h, i_swap.h, i_timer.h, i_video.h, m_controls.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/heretic/p_mobj.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.043)
- **Top Global Matches:** file_cluster_6: 5.043, file_cluster_4: 11.763, file_cluster_8: 12.778
- **Magnitude:** 1461.9 | **LOC:** 1628 | **CtrlFlow:** 24.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **6**; blast radius 0.952; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.4%), Complexity Load (formerly Cognitive Load) (72.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `P_XYMovement` **(Compute Cores)** (Impact: 110.0)
  * `P_SpawnMapThing` **(Compute Cores)** (Impact: 73.6)
    * *Intent:* //---------------------------------------------------------------------------- // // PROC P_SpawnMap...
  * `P_ZMovement` **(Compute Cores)** (Impact: 70.1)
    * *Intent:* */
  * `P_MobjThinker` **(Compute Cores)** (Impact: 47.5)
    * *Intent:* //---------------------------------------------------------------------------- // // PROC P_MobjThin...
  * `P_SpawnMobj` **(Many-Argument Workhorses)** (Impact: 35.3)
    * *Intent:* */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 255 instances
* *State Mutation (weighted view):* 825
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 254`, Structural Keywords (return/def/void/export) `structural_boundaries: 113`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 27`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 315`, Commented-Out Code `dead_code: 5`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.952
  * `Betweenness (structural):` 0.0008 | `Closeness (structural):` 0.019912
  * `Imports (Out-Degree: 20):` doomdef.h, i_system.h, m_random.h, p_local.h, s_sound.h, sounds.h
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/heretic/am_map.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.775)
- **Top Global Matches:** file_cluster_6: 5.775, file_cluster_4: 12.442, file_cluster_8: 12.459
- **Magnitude:** 1454.14 | **LOC:** 1543 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **11**; blast radius 0.632; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AM_Responder` **(Compute Cores)** (Impact: 96.5)
  * `AM_clipMline` **(Many-Argument Workhorses)** (Impact: 55.3)
    * *Intent:* // Based on Cohen-Sutherland clipping algorithm but with a slightly // faster reject and precalculat...
  * `DrawWuLine` **(Many-Argument Workhorses)** (Impact: 54.8)
  * `AM_drawFline` **(Many-Argument Workhorses)** (Impact: 49.1)
    * *Intent:* // Classic Bresenham w/ whatever optimizations I need for speed
  * `PUTDOT` **(Stateful Encapsulated Methods)** (Impact: 37.9)
    * *Intent:* /* Wu antialiased line drawer. * (X0,Y0),(X1,Y1) = line to draw * BaseColor = color # of first color...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 284 instances
* *State Mutation (weighted view):* 900
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 240`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 332`, Commented-Out Code `dead_code: 21`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 11`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.632
  * `Betweenness (structural):` 0.000166 | `Closeness (structural):` 0.017631
  * `Imports (Out-Degree: 16):` am_data.h, am_map.h, deh_str.h, doomdef.h, doomkeys.h, i_timer.h, i_video.h, m_controls.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/doom/m_menu.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.76)
- **Top Global Matches:** file_cluster_4: 6.76, file_cluster_15: 8.475, file_cluster_16: 8.611
- **Magnitude:** 1368.46 | **LOC:** 2634 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **29**; blast radius 0.712; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `M_Responder` **(Compute Cores)** (Impact: 236.9)
    * *Intent:* // // CONTROL PANEL // // // M_Responder //
  * `M_Drawer` **(I/O & Config Routines)** (Impact: 25.5)
    * *Intent:* // // M_Drawer // Called after the view has been rendered, // but before it has been blitted. //
  * `M_DrawNetFoyer` **(I/O & Config Routines)** (Impact: 19.2)
  * `M_WriteText` **(Many-Argument Workhorses)** (Impact: 16.1)
    * *Intent:* // // Write a string using the hu_font //
  * `M_Init` **(I/O & Config Routines)** (Impact: 11.2)
    * *Intent:* // // M_Init //
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 217 instances
* *State Mutation (weighted view):* 690
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 262`, Structural Keywords (return/def/void/export) `structural_boundaries: 319`, Calls & Signatures With Arguments `args: 203`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 256`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 69`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 28`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.712
  * `Betweenness (structural):` 0.007278 | `Closeness (structural):` 0.054359
  * `Imports (Out-Degree: 45):` ctype.h, d_main.h, deh_main.h, doomdef.h, doomkeys.h, doomstat.h, dstrings.h, g_game.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/doom/p_saveg.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.619)
- **Top Global Matches:** file_cluster_4: 6.619, file_cluster_16: 8.374, file_cluster_12: 9.82
- **Magnitude:** 1357.26 | **LOC:** 2825 | **CtrlFlow:** 11.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **18**; blast radius 0.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Dead Code Surface (formerly Dead Code) (95.8%), Complexity Load (formerly Cognitive Load) (86.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `saveg_write_mobj_t` **(Many-Argument Workhorses)** (Impact: 47.8)
  * `saveg_read_mobj_t` **(I/O & Config Routines)** (Impact: 35.5)
    * *Intent:* // // mobj_t //
  * `P_SaveGameWriteFlashSlot` **(Many-Argument Workhorses)** (Impact: 33.2)
  * `P_UnArchiveWorld` **(I/O & Config Routines)** (Impact: 24.8)
    * *Intent:* // // P_UnArchiveWorld //
  * `P_SaveGameGetExistingFlashSlotAddresses` **(Compute Cores)** (Impact: 24.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 240 instances
* *State Mutation (weighted view):* 843
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 194`, Structural Keywords (return/def/void/export) `structural_boundaries: 161`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 363`, Commented-Out Code `dead_code: 180`, TODO / Stub Markers `planned_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 23`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.651
  * `Betweenness (structural):` 0.009269 | `Closeness (structural):` 0.052124
  * `Imports (Out-Degree: 30):` deh_main.h, doomstat.h, dstrings.h, g_game.h, address_mapped.h, sync.h, timer.h, i_system.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `opl/opl3.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.24)
- **Top Global Matches:** file_cluster_6: 6.24, file_cluster_4: 7.544, file_cluster_16: 14.711
- **Magnitude:** 1352.4 | **LOC:** 1378 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 0.662; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.3%), Complexity Load (formerly Cognitive Load) (68.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `OPL3_WriteReg` **(Many-Argument Workhorses)** (Impact: 76.9)
  * `OPL3_EnvelopeCalc` **(Compute Cores)** (Impact: 75.2)
  * `OPL3_Generate` **(Many-Argument Workhorses)** (Impact: 48.1)
  * `OPL3_ChannelUpdateRhythm` **(Many-Argument Workhorses)** (Impact: 30.5)
  * `OPL3_ChannelSetupAlg` **(Compute Cores)** (Impact: 30.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 254 instances
* *State Mutation (weighted view):* 829
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 208`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 321`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 4`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.662
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002928
  * `Imports (Out-Degree: 1):` opl3.h, stdio.h, stdlib.h, string.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/v_video.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.638)
- **Top Global Matches:** file_cluster_12: 7.638, file_cluster_4: 8.312, file_cluster_15: 9.559
- **Magnitude:** 1348.48 | **LOC:** 1290 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **41** in-repo importer(s); it depends on **18**; blast radius 1.76; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.6%), Guard Balance (formerly Safety Score) (87.4%), Debt Markers (formerly Tech Debt) (82.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `V_DrawPatchList` **(Many-Argument Workhorses)** (Impact: 93.8)
  * `WritePNGfile` **(Many-Argument Workhorses)** (Impact: 34.4)
  * `V_DrawPatchN` **(Many-Argument Workhorses)** (Impact: 32.7)
  * `V_CopyRect` **(Many-Argument Workhorses)** (Impact: 29.8)
    * *Intent:* // // V_CopyRect //
  * `V_DrawMouseSpeedBox` **(Compute Cores)** (Impact: 26.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 284 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 891
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 133`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 32`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 323`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 33`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Immutability (const/readonly/final) `immutability_locks: 12`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.76
  * `Betweenness (structural):` 0.014505 | `Closeness (structural):` 0.112354
  * `Imports (Out-Degree: 22):` config.h, deh_str.h, r_data.h, doomtype.h, i_input.h, i_swap.h, i_system.h, i_video.h...
  * `Imported By (In-Degree: 41):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `src/hexen/st_start.c` (C) | Magnitude: 59.9 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 102), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Calls & Signatures With Arguments (args: 16), Variable Declarations (core_var_decl: 15)
- `src/whd_gen/statsomizer.h` (CPP) | Magnitude: 20.42 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), State Mutation (state_mutation: 8), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 8)
- `opl/examples/droplay.c` (C) | Magnitude: 102.34 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 105), Branches & Conditionals (branch: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 18), State Mutation (state_mutation: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/doom/d_think.h` (C) | Magnitude: 17.3 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Preprocessor Directives & Macros (macros: 13), Pointers & Addressing (pointers: 12)
- `src/heretic/deh_ammo.c` (C) | Magnitude: 54.14 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Pointers & Addressing (pointers: 13), Branches & Conditionals (branch: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9)
- `src/doom/p_mobj.h` (C) | Magnitude: 37.48 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 85), Preprocessor Directives & Macros (macros: 78), Pointers & Addressing (pointers: 43), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 31)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/whd_gen/huff_sink.h` (CPP) | Magnitude: 64.66 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 52), Calls & Signatures With Arguments (args: 19), Pointers & Addressing (pointers: 19)
- `opl/slot_render_pico.S` (ASSEMBLY) | Magnitude: 115.64 | Delta: **0.103** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 415), Structural Keywords (return/def/void/export) (structural_boundaries: 170), Calls & Signatures With Arguments (args: 67), Function Declarations (func_start: 31)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `src/w_file_posix.c` (C) | Magnitude: 82.28 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Pointers & Addressing (pointers: 35), State Mutation (state_mutation: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 17)
- `src/i_input.c` (C) | Magnitude: 237.54 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 246), Branches & Conditionals (branch: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 47), State Mutation (state_mutation: 37)
- `src/doom/deh_bexstr.c` (C) | Magnitude: 28.38 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 311), Pointers & Addressing (pointers: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Imports & Includes (import: 6)
- `textscreen/txt_gui.c` (C) | Magnitude: 396.36 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 278), State Mutation (state_mutation: 76), Pointers & Addressing (pointers: 66), Branches & Conditionals (branch: 52)
- `src/pico/i_glob.c` (C) | Magnitude: 253.2 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 218), Pointers & Addressing (pointers: 93), State Mutation (state_mutation: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 41)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/v_diskicon.h` (C) | Magnitude: 10.02 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Calls & Signatures With Arguments (args: 8), Preprocessor Directives & Macros (macros: 7), Function Declarations (func_start: 4)
- `src/m_controls.h` (C) | Magnitude: 136.48 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Public / Exported Surface (api: 119), Global State (globals: 110), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Calls & Signatures With Arguments (args: 9)
- `src/strife/f_wipe.h` (C) | Magnitude: 18.58 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Calls & Signatures With Arguments (args: 3), Public / Exported Surface (api: 3), Preprocessor Directives & Macros (macros: 2)
- `src/m_argv.h` (C) | Magnitude: 12.56 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 7), Public / Exported Surface (api: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Immutability (const/readonly/final) (immutability_locks: 6)
- `src/strife/doomstat.h` (C) | Magnitude: 86.6 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Public / Exported Surface (api: 70), Global State (globals: 70), Imports & Includes (import: 5), Preprocessor Directives & Macros (macros: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/strife/wi_stuff.h` (C) | Magnitude: 15.32 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 4), Variable Declarations (core_var_decl: 1), PascalCase Names (design_pascal_case: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `textscreen/txt_scrollpane.c` (C) | Magnitude: 397.68 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 360), Pointers & Addressing (pointers: 178), Branches & Conditionals (branch: 80), State Mutation (state_mutation: 67)
- `src/m_config.c` (C) | Magnitude: 413.26 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 607), Pointers & Addressing (pointers: 152), State Mutation (state_mutation: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 71)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `src/pico/i_video.c` (C) | Magnitude: 1179.0 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 825), Pointers & Addressing (pointers: 317), State Mutation (state_mutation: 297), Variable Declarations (core_var_decl: 162)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `pkg/osx/GNUmakefile` (MAKEFILE) | Magnitude: 14.8 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 46), File & Network I/O (io: 23), Variable Declarations (core_var_decl: 14), UPPER_CASE Names (design_upper_case: 14)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/d_loop.c` -> **Severity: 2.73** (Bridge: 0.0273 * Flux: 100.0%)
- `src/pd_render.cpp` -> **Severity: 2.647** (Bridge: 0.0265 * Flux: 100.0%)
- `src/doom/r_main.c` -> **Severity: 2.073** (Bridge: 0.0207 * Flux: 99.9999%)
- `src/tiny_huff.h` -> **Severity: 1.78** (Bridge: 0.0178 * Flux: 100.0%)
- `src/i_oplmusic.c` -> **Severity: 1.64** (Bridge: 0.0164 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/z_native.c` -> **Severity: 20.338** (Embedded: 0.281 * Error Risk: 72.3813%)
- `src/doomtype.h` -> **Severity: 18.537** (Embedded: 0.3728 * Error Risk: 49.7283%)
- `src/i_system.c` -> **Severity: 18.438** (Embedded: 0.2601 * Error Risk: 70.8985%)
- `src/z_zone.c` -> **Severity: 16.539** (Embedded: 0.2174 * Error Risk: 76.0778%)
- `src/m_misc.c` -> **Severity: 16.251** (Embedded: 0.2274 * Error Risk: 71.4747%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/doomtype.h` -> **Severity: 10572.6** (Blast Radius: 105.726 * Doc Risk: 100.0%)
- `src/z_native.c` -> **Severity: 1058.4** (Blast Radius: 10.584 * Doc Risk: 100.0%)
- `src/i_system.c` -> **Severity: 942.4** (Blast Radius: 9.424 * Doc Risk: 100.0%)
- `src/m_fixed.h` -> **Severity: 876.9** (Blast Radius: 8.769 * Doc Risk: 100.0%)
- `src/z_zone.c` -> **Severity: 602.4** (Blast Radius: 6.024 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 680 literal sites + 37 sites through wrappers = 717
- **`memory_alloc`:** 138 literal sites + 356 sites through wrappers = 494
- **`panics_and_aborts`:** 62 literal sites + 4 sites through wrappers = 66

- `AddKeyControl` (function, memory_alloc, via TXT_NewKeyInput): 95 call sites in 1 files -- `src/setup/keyboard.c`
- `lodepng_malloc` (function, memory_alloc, primitive): 43 call sites in 1 files -- `src/whd_gen/lodepng.cpp`
- `TXT_NewStrut` (function, memory_alloc, primitive): 28 call sites in 12 files -- `textscreen/txt_strut.c`
- `TXT_NewButton2` (function, memory_alloc, via TXT_NewButton): 27 call sites in 7 files -- `textscreen/txt_button.c`
- `ST_Message` (function, debug_prints, primitive): 23 call sites in 3 files -- `src/hexen/st_start.c`
- `TXT_NewButton` (function, memory_alloc, primitive): 18 call sites in 5 files -- `textscreen/txt_button.c`
- `TXT_NewWindowAction` (function, memory_alloc, primitive): 17 call sites in 8 files -- `textscreen/txt_window_action.c`
- `TXT_NewTable` (function, memory_alloc, primitive): 16 call sites in 8 files -- `textscreen/txt_table.c`
- `lodepng_realloc` (function, memory_alloc, primitive): 13 call sites in 1 files -- `src/whd_gen/lodepng.cpp`
- `AddMouseControl` (function, memory_alloc, via TXT_NewMouseInput): 10 call sites in 1 files -- `src/setup/mouse.c`
- `AddNumberButton` (function, memory_alloc, primitive): 10 call sites in 1 files -- `textscreen/examples/calculator.c`
- `addBitsToStream` (function, memory_alloc, via addBitToStream): 9 call sites in 1 files -- `src/whd_gen/lodepng.cpp`
*(+35 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 20360 call pairs -- scoped 58.3%, unique 12.1%, ambiguous 0.7%, external 29.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 18108 | 59.8% | 13.4% | 0.1% | 26.8% |
| cpp | 1863 | 51.8% | 0.6% | 5.5% | 42.1% |
| python | 194 | 22.7% | 0.0% | 5.2% | 72.2% |
| objective-c | 180 | 17.8% | 10.0% | 6.1% | 66.1% |
| shell | 14 | 21.4% | 0.0% | 0.0% | 78.6% |
| m4 | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 353 source files by call graph, 250 headers by include count, 80 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/z_native.c` | 151 | 412 | 613 |
| `src/m_misc.c` | 108 | 265 | 355 |
| `src/w_wad.c` | 87 | 297 | 323 |
| `src/z_zone.c` | 87 (+10 possible) | 216 | 332 |
| `src/m_fixed.c` | 71 | 310 | 57 |

| Header | Files that include it |
|---|---|
| `src/i_system.h` | 151 |
| `src/doomtype.h` | 128 |
| `src/m_misc.h` | 112 |
| `src/z_zone.h` | 99 |
| `src/deh_main.h` | 72 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| icon.c | 1 | 1 | 0 |
| setup_icon.c | 1 | 1 | 0 |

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
