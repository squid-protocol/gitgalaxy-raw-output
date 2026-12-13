# ARCHITECTURAL_BRIEF: Much-Assembly-Required
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/simon987/Much-Assembly-Required.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 402 analyzed artifact(s), 92185 LOC.
- **Load-bearing artifact:** `Server/src/main/java/net/simon987/server/assembly/Status.java` -- 93 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `Server/src/main/resources/static/js/ace/ace.js` -- pulls in 87 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `Server/src/main/resources/static/js/phaser.js` at magnitude 54681.4 (structural weight, not risk).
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
| Total Artifacts | 451 |
| Analyzed Artifacts (Scanned) | 402 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 49 |
| Total LOC | 92185 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 89.1% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5218 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2048 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 14.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.2477 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 15 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVA | 324 | 13001 | 80.6% |
| JAVASCRIPT | 44 | 70145 | 10.9% |
| TYPESCRIPT | 10 | 8647 | 2.5% |
| XML | 8 | 0 | 2.0% |
| PLAINTEXT | 7 | 0 | 1.7% |
| MARKDOWN | 2 | 0 | 0.5% |
| JSON | 2 | 82 | 0.5% |
| DOCKERFILE | 1 | 6 | 0.2% |
| CSS | 1 | 261 | 0.2% |
| RUBY | 1 | 5 | 0.2% |
| SHELL | 1 | 11 | 0.2% |
| YAML | 1 | 27 | 0.2% |

## 4.1 SOURCE ENCODINGS
All 402 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 20%, State Mutators Files 17%, Declarative / Non-Code 15%, Type Conversions Files 13%, Large Core Modules (3) 11%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 393 | 97.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 9 | 2.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 49*

**Composition by Extension & Reason:**
- `.java`: 13x Excluded (ignored directory: debug)
- `.png`: 9x Excluded (Explicitly Denied Extension: '.png')
- `.vm`: 7x Unsupported Format (.vm)
- `.iml`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.js`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.css`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ttf`: 2x Excluded (Explicitly Denied Extension: '.ttf')
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')
- `.json`: 1x Excluded (Massive Static Asset Blob: 12161 LOC)
- `.woff`: 1x Excluded (Explicitly Denied Extension: '.woff')
- `.woff2`: 1x Excluded (Explicitly Denied Extension: '.woff2')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 13.0 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 87.9 | 42.7 | 52.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 20.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 7.4 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 17.4 | 7.5 | 5.6 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 8.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 38.8 | 19.9 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.9 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 60.3 | 76.1 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 394 | 116 | 3 | `Server/src/main/java/net/simon987/server/assembly/instruction/SetccInstruction.java` |
| cleanup | 362 | 58 | 2 | `Server/src/main/resources/static/js/phaser.js` |
| guards | 1212 | 215 | 7 | `Server/src/main/resources/static/js/phaser.js` |
| danger | 1385 | 131 | 3 | `Server/src/main/typescript/phaser.d.ts` |
| concurrency | 268 | 42 | 1 | `Server/src/main/resources/static/js/ace/ace.js` |
| connectivity | 3588 | 372 | 11 | `Server/src/main/typescript/phaser.d.ts` |
| io | 32 | 13 | 0 | `Server/src/main/resources/static/js/phaser.js` |
| crypto | 0 | 0 | 0 | - |
| ipc | 13 | 3 | 0 | `Server/src/main/resources/static/js/ace/ace.js` |
| time | 34 | 7 | 0 | `Server/src/main/resources/static/js/ace/ace.js` |
| serialization | 28 | 3 | 0 | `Server/src/main/resources/static/js/phaser.js` |
| regex | 361 | 15 | 0 | `Server/src/main/resources/static/js/ace/ace.js` |
| events | 427 | 24 | 0 | `Server/src/main/resources/static/js/phaser.js` |
| tests | 288 | 37 | 0 | `Server/src/test/java/net/simon987/server/assembly/OperandTest.java` |
| docs | 6411 | 191 | 4 | `Server/src/main/resources/static/js/phaser.js` |
| debt | 1164 | 52 | 1 | `Server/src/main/typescript/phaser.d.ts` |
| mutation | 33894 | 302 | 27 | `Server/src/main/resources/static/js/phaser.js` |
| dead_code | 1148 | 155 | 3 | `Server/src/main/resources/static/js/phaser.js` |
| credential | 28 | 12 | 0 | `Server/src/main/resources/static/js/ace/ace.js` |
| threat | 5 | 2 | 0 | `Server/src/main/resources/static/js/ace/ace.js` |
| ml_ai | 136 | 27 | 0 | `Server/src/main/resources/static/js/phaser.js` |
| ui | 121 | 17 | 0 | `Server/src/main/resources/static/js/phaser.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.4365**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `Server/src/main/resources/static/js/phaser.js` (Hits: 9)
- `Server/src/main/typescript/phaser.d.ts` (Hits: 5)
- `Server/src/main/resources/static/css/mar.css` (Hits: 4)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Status.java** (`Server/src/main/java/net/simon987/server/assembly/Status.java`) — 93 inbound connections
2. **GameServer.java** (`Server/src/main/java/net/simon987/server/GameServer.java`) — 67 inbound connections
3. **RegisterSet.java** (`Server/src/main/java/net/simon987/server/assembly/RegisterSet.java`) — 58 inbound connections
4. **CPU.java** (`Server/src/main/java/net/simon987/server/assembly/CPU.java`) — 53 inbound connections
5. **Register.java** (`Server/src/main/java/net/simon987/server/assembly/Register.java`) — 53 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **ace.js** (`Server/src/main/resources/static/js/ace/ace.js`) — 87 outbound dependencies
2. **GameServer.java** (`Server/src/main/java/net/simon987/server/GameServer.java`) — 23 outbound dependencies
3. **Cubot.java** (`Plugin Cubot/src/main/java/net/simon987/cubotplugin/Cubot.java`) — 19 outbound dependencies
4. **UserCreationListener.java** (`Plugin Cubot/src/main/java/net/simon987/cubotplugin/event/UserCreationListener.java`) — 16 outbound dependencies
5. **HackedNPC.java** (`Plugin NPC/src/main/java/net/simon987/npcplugin/HackedNPC.java`) — 16 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `Folding` **(Compute Cores)** (@ `Server/src/main/resources/static/js/ace/ace.js`) -> Impact: **247.9** | LOC: 718
- `TextInput` **(Many-Argument Workhorses)** (@ `Server/src/main/resources/static/js/ace/ace.js`) -> Impact: **247.0** | LOC: 471
- `copy` **(Many-Argument Workhorses)** (@ `Server/src/main/resources/static/js/phaser.js`) -> Impact: **229.6** | LOC: 180
  * *Intent:* */
- `_initialize` **(I/O & Config Routines)** (@ `Server/src/main/resources/static/js/phaser.js`) -> Impact: **205.6** | LOC: 552
  * *Intent:* /** * Internal method to initialize the capability checks. * This function is removed from Phaser.Device once the device is initialized. * */
- `fire` **(Many-Argument Workhorses)** (@ `Server/src/main/resources/static/js/phaser.js`) -> Impact: **151.6** | LOC: 191
  * *Intent:* * calculated based on Weapon properties like `bulletSpeed`. * * If you wish to fire multiple bullets in a single game update, then set `Weapon.multiFi...
- `play` **(Many-Argument Workhorses)** (@ `Server/src/main/resources/static/js/phaser.js`) -> Impact: **143.1** | LOC: 167
  * *Intent:* /** * Play this sound, or a marked section of it. * */
- `separateCircle` **(Many-Argument Workhorses)** (@ `Server/src/main/resources/static/js/phaser.js`) -> Impact: **140.8** | LOC: 136
  * *Intent:* /** * The core separation function to separate two circular physics bodies. * */
- `runNarrowphase` **(Many-Argument Workhorses)** (@ `Server/src/main/resources/static/js/phaser.js`) -> Impact: **130.1** | LOC: 108
  * *Intent:* /** * Runs narrowphase for the shape pair i and j. */
- `setProperty` **(Many-Argument Workhorses)** (@ `Server/src/main/resources/static/js/phaser.js`) -> Impact: **123.9** | LOC: 77
  * *Intent:* * - 0: set the existing value to the given value; if force is `true` a new property will be created if needed * - 1: will add the given value to the v...
- `jumpToMatching` **(Many-Argument Workhorses)** (@ `Server/src/main/resources/static/js/ace/ace.js`) -> Impact: **118.6** | LOC: 154

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `Server/src/main/resources/static/js` | 4 | 59733.22 | 71.85% | 41.25% |
| `Server/src/main/resources/static/js/ace` | 40 | 21495.48 | 4.1% | 1.07% |
| `Server/src/main/typescript` | 11 | 2209.29 | 30.57% | 65.57% |
| `Plugin NPC/src/main/java/net/simon987/npcplugin` | 21 | 1648.74 | 43.41% | 60.58% |
| `Server/src/main/java/net/simon987/server/assembly` | 18 | 1620.94 | 20.56% | 5.52% |
| `Server/src/main/java/net/simon987/server/assembly/instruction` | 76 | 1426.64 | 9.72% | 7.03% |
| `Server/src/test/java/net/simon987/server/assembly/instruction` | 31 | 1112.02 | 0.63% | 0.0% |
| `Plugin Cubot/src/main/java/net/simon987/cubotplugin` | 17 | 1098.5 | 40.43% | 63.58% |
| `Server/src/main/java/net/simon987/server/game/world` | 13 | 573.1 | 10.83% | 35.37% |
| `Server/src/main/java/net/simon987/server/game/objects` | 15 | 476.42 | 10.26% | 6.66% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `Plugin Cubot/src/main/java/net/simon987/cubotplugin/CubotBattery.java` -> **100.0%** Exposure
- `plugin-contruction/src/main/java/net/simon987/constructionplugin/ConstructionSite.java` -> **100.0%** Exposure
- `Server/src/main/typescript/phaser.d.ts` -> **100.0%** Exposure
- `Server/src/main/typescript/pixi.d.ts` -> **100.0%** Exposure
- `Plugin NPC/src/main/java/net/simon987/npcplugin/Obstacle.java` -> **99.9999%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `Plugin Cubot/src/main/java/net/simon987/cubotplugin/CubotLidar.java` -> **100.0%** Exposure
- `Plugin NPC/src/main/java/net/simon987/npcplugin/HarvestTask.java` -> **100.0%** Exposure
- `Plugin NPC/src/main/java/net/simon987/npcplugin/Settlement.java` -> **100.0%** Exposure
- `Plugin NPC/src/main/java/net/simon987/npcplugin/VaultDimension.java` -> **100.0%** Exposure
- `Plugin NPC/src/main/java/net/simon987/npcplugin/VaultWorldGenerator.java` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `Server/src/main/resources/static/js/phaser.js` -> **484** Orphaned Functions | **128** Duplicates
- `Server/src/main/typescript/phaser.d.ts` -> **0** Orphaned Functions | **469** Duplicates
- `Server/src/main/resources/static/js/ace/ace.js` -> **117** Orphaned Functions | **31** Duplicates
- `Server/src/main/typescript/pixi.d.ts` -> **0** Orphaned Functions | **109** Duplicates
- `Server/src/main/resources/static/js/mar.js` -> **28** Orphaned Functions | **12** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `18` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1258` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `Server/src/main/resources/static/js/phaser.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 16.146)
- **Top Global Matches:** file_cluster_4: 16.146, file_cluster_15: 17.377, file_cluster_16: 18.011
- **Magnitude:** 54681.4 | **LOC:** 105225 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.3%), Debt Markers (formerly Tech Debt) (60.0%)
- **Documentation Coverage:** 11.105% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `copy` **(Many-Argument Workhorses)** (Impact: 229.6)
    * *Intent:* */
  * `_initialize` **(I/O & Config Routines)** (Impact: 205.6)
    * *Intent:* /** * Internal method to initialize the capability checks. * This function is removed from Phaser.De...
  * `fire` **(Many-Argument Workhorses)** (Impact: 151.6)
    * *Intent:* * calculated based on Weapon properties like `bulletSpeed`. * * If you wish to fire multiple bullets...
  * `play` **(Many-Argument Workhorses)** (Impact: 143.1)
    * *Intent:* /** * Play this sound, or a marked section of it. * */
  * `separateCircle` **(Many-Argument Workhorses)** (Impact: 140.8)
    * *Intent:* /** * The core separation function to separate two circular physics bodies. * */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 7314 instances
* *Async & Concurrency (weighted view):* 95
* *State Mutation (weighted view):* 28334
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7448`, Structural Keywords (return/def/void/export) `structural_boundaries: 6760`, Calls & Signatures With Arguments `args: 3410`, Function Declarations `func_start: 3309`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 13706`, Commented-Out Code `dead_code: 76`, TODO / Stub Markers `planned_debt: 58`, FIXME / HACK Markers `fragile_debt: 16`, Duplicated Logic `duplicate_logic: 128`, Unreferenced Definitions `unreferenced_by_name: 484`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 68`, Async & Concurrency `concurrency: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 81`, Documentation Blocks `doc: 5606`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 188`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.038
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Server/src/main/resources/static/js/ace/ace.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 13.343)
- **Top Global Matches:** file_cluster_4: 13.343, file_cluster_15: 14.82, file_cluster_12: 15.568
- **Magnitude:** 20335.54 | **LOC:** 19384 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **87**; blast radius 1.038; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.4%)
- **Documentation Coverage:** 99.7022% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Folding` **(Compute Cores)** (Impact: 247.9)
  * `TextInput` **(Many-Argument Workhorses)** (Impact: 247.0)
  * `jumpToMatching` **(Many-Argument Workhorses)** (Impact: 118.6)
  * `DragdropHandler` **(Compute Cores)** (Impact: 104.6)
  * `CstyleBehaviour` **(Compute Cores)** (Impact: 99.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 36 instances
* *Amplified Cascading Flux:* 2761 instances
* *Async & Concurrency (weighted view):* 229
* *State Mutation (weighted view):* 9514
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3005`, Structural Keywords (return/def/void/export) `structural_boundaries: 3495`, Calls & Signatures With Arguments `args: 1668`, Function Declarations `func_start: 1408`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 11`, State Mutation `state_mutation: 3992`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 19`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 31`, Unreferenced Definitions `unreferenced_by_name: 117`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 222`, Async & Concurrency `concurrency: 49`, Imports & Includes `import: 202`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 40`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.038
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` lang, oop, range, token_iterator, behaviour, config, hash_handler, dom...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Server/src/main/resources/static/js/phaser-plugin-isometric.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.482)
- **Top Global Matches:** file_cluster_4: 7.482, file_cluster_15: 9.451, file_cluster_11: 10.383
- **Magnitude:** 2778.14 | **LOC:** 4447 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (54.2%)
- **Documentation Coverage:** 11.9048% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `separateZ` **(Many-Argument Workhorses)** (Impact: 68.8)
    * *Intent:* /** * The core separation function to separate two physics bodies on the z axis. * */
  * `separateX` **(Many-Argument Workhorses)** (Impact: 64.2)
    * *Intent:* /** * The core separation function to separate two physics bodies on the x axis. * */
  * `separateY` **(Many-Argument Workhorses)** (Impact: 64.2)
    * *Intent:* /** * The core separation function to separate two physics bodies on the x axis. * */
  * `computeVelocity` **(Many-Argument Workhorses)** (Impact: 54.7)
    * *Intent:* /** * A tween-like function that takes a starting velocity and some other factors and returns an alt...
  * `topologicalSort` **(Many-Argument Workhorses)** (Impact: 47.6)
    * *Intent:* /** * Perform a volume-based topological sort on all IsoSprites in the passed group or array. Will u...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 367 instances
* *State Mutation (weighted view):* 1450
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 325`, Structural Keywords (return/def/void/export) `structural_boundaries: 213`, Calls & Signatures With Arguments `args: 178`, Function Declarations `func_start: 159`
* *Risk/State:* State Mutation `state_mutation: 716`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 256`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.038
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Server/src/main/resources/static/js/mar.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.645)
- **Top Global Matches:** file_cluster_15: 7.645, file_cluster_10: 7.931, file_cluster_11: 8.768
- **Magnitude:** 1903.9 | **LOC:** 1946 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `initialiseAnimations` **(I/O & Config Routines)** (Impact: 27.2)
  * `handle` **(Compute Cores)** (Impact: 26.5)
  * `createTile` **(Compute Cores)** (Impact: 25.1)
  * `MarGame` **(I/O & Config Routines)** (Impact: 24.6)
  * `handleObjectsUpdate` **(Compute Cores)** (Impact: 21.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 239 instances
* *Async & Concurrency (weighted view):* 9
* *State Mutation (weighted view):* 1110
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 230`, Structural Keywords (return/def/void/export) `structural_boundaries: 291`, Calls & Signatures With Arguments `args: 236`, Function Declarations `func_start: 174`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 632`, Duplicated Logic `duplicate_logic: 12`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* File & Network I/O `io: 2`, Async & Concurrency `concurrency: 4`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.038
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Server/src/main/java/net/simon987/server/assembly/CPU.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.384)
- **Top Global Matches:** file_cluster_4: 7.384, file_cluster_15: 8.255, file_cluster_12: 8.333
- **Magnitude:** 538.82 | **LOC:** 470 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **53** in-repo importer(s); it depends on **11**; blast radius 12.035; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (78.2%), Guard Balance (formerly Safety Score) (75.3%)
- **Documentation Coverage:** 95.3488% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `executeInstruction` **(Many-Argument Workhorses)** (Impact: 66.0)
  * `executeImmediateValue` **(Stateful Encapsulated Methods)** (Impact: 23.7)
  * `executeSourceIsRegister` **(Stateful Encapsulated Methods)** (Impact: 23.6)
  * `executeImmediateValueMem` **(Stateful Encapsulated Methods)** (Impact: 23.6)
  * `execute` **(I/O & Config Routines)** (Impact: 8.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 26 instances
* *Amplified Cascading Flux:* 33 instances
* *Async & Concurrency (weighted view):* 156
* *State Mutation (weighted view):* 180
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 114`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 26`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.035
  * `Betweenness (structural):` 0.02327 | `Closeness (structural):` 0.151146
  * `Imports (Out-Degree: 16):` net.simon987.server.GameServer, net.simon987.server.IServerConfiguration, net.simon987.server.assembly.exception.CancelledException, net.simon987.server.assembly.instruction.*, net.simon987.server.event.CpuInitialisationEvent, net.simon987.server.event.GameEvent, net.simon987.server.game.objects.ControllableUnit, net.simon987.server.game.objects.HardwareHost...
  * `Imported By (In-Degree: 53):` (Excluded from Brief to save tokens)

### `Server/src/main/typescript/GameObject.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.319)
- **Top Global Matches:** file_cluster_15: 6.319, file_cluster_16: 6.638, file_cluster_11: 7.209
- **Magnitude:** 533.76 | **LOC:** 889 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 1.615; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.8%)
- **Documentation Coverage:** 85.8824% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `updateObject` **(Compute Cores)** (Impact: 20.1)
  * `createObject` **(Compute Cores)** (Impact: 19.7)
    * *Intent:* /** * Factory method for GameObjects */
  * `updateHologram` **(Stateful Encapsulated Methods)** (Impact: 19.6)
  * `walkAnimation` **(Compute Cores)** (Impact: 11.9)
  * `walk` **(I/O & Config Routines)** (Impact: 11.8)
    * *Intent:* /** * Initiate the walk animation. Handles multiple calls of this function even if the previous anim...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 50 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 262
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 74`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 162`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 12`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 34`, Async & Concurrency `concurrency: 2`
* *Defense:* Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.615
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004988
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `Server/src/main/typescript/phaser.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 10.331)
- **Top Global Matches:** file_cluster_7: 10.331, file_cluster_14: 11.322, file_cluster_12: 11.778
- **Magnitude:** 419.62 | **LOC:** 7686 | **CtrlFlow:** 33.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 1.321; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Connectivity (formerly Api Exposure) (86.9%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `copy` **(Compute Cores)** (Impact: 76.4)
  * `button` **(Compute Cores)** (Impact: 36.5)
  * `constructor` **(Compute Cores)** (Impact: 33.2)
  * `button` **(Compute Cores)** (Impact: 31.7)
  * `setSounds` **(Compute Cores)** (Impact: 27.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1711`, Structural Keywords (return/def/void/export) `structural_boundaries: 1140`, Calls & Signatures With Arguments `args: 2072`, Function Declarations `func_start: 2044`, Class / Struct Declarations `class_start: 181`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 731`, State Mutation `state_mutation: 2`, Duplicated Logic `duplicate_logic: 469`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 923`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.321
  * `Betweenness (structural):` 2.5e-05 | `Closeness (structural):` 0.003325
  * `Imports (Out-Degree: 2):` p2.d.ts, pixi.d.ts
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Server/src/main/resources/static/js/editor.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.415)
- **Top Global Matches:** file_cluster_6: 6.415, file_cluster_4: 11.41, file_cluster_8: 14.379
- **Magnitude:** 369.78 | **LOC:** 572 | **CtrlFlow:** 24.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 1.921; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.6%), Guard Balance (formerly Safety Score) (68.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getOperandType` **(Many-Argument Workhorses)** (Impact: 45.7)
  * `parseInstruction` **(Many-Argument Workhorses)** (Impact: 44.5)
  * `parseDWInstruction` **(Many-Argument Workhorses)** (Impact: 34.9)
  * `checkForORGInstruction` **(Many-Argument Workhorses)** (Impact: 17.6)
  * `checkForEQUInstruction` **(Compute Cores)** (Impact: 17.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 148
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 73`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 17`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 58`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 5`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.921
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002494
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Server/src/main/typescript/MarGame.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.493)
- **Top Global Matches:** file_cluster_6: 7.493, file_cluster_4: 11.086, file_cluster_8: 15.863
- **Magnitude:** 367.6 | **LOC:** 346 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (61.7%)
- **Documentation Coverage:** 92.3077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `initialiseAnimations` **(I/O & Config Routines)** (Impact: 28.0)
  * `constructor` **(I/O & Config Routines)** (Impact: 26.7)
  * `update` **(I/O & Config Routines)** (Impact: 17.9)
  * `preload` **(I/O & Config Routines)** (Impact: 6.0)
  * `getMessage` **(I/O & Config Routines)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 75 instances
* *State Mutation (weighted view):* 260
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 110`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 6`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.038
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Plugin Cubot/src/main/java/net/simon987/cubotplugin/Cubot.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.742)
- **Top Global Matches:** file_cluster_5: 6.742, file_cluster_12: 7.73, file_cluster_7: 8.464
- **Magnitude:** 323.48 | **LOC:** 606 | **CtrlFlow:** 7.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **19**; blast radius 3.645; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (70.9%), Connectivity (formerly Api Exposure) (66.0%), Complexity Load (formerly Cognitive Load) (42.6%)
- **Documentation Coverage:** 93.6937% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(I/O & Config Routines)** (Impact: 9.0)
  * `hardwareInterrupt` **(Compute Cores)** (Impact: 5.7)
  * `jsonSerialise` **(I/O & Config Routines)** (Impact: 5.2)
  * `spendEnergy` **(Type Conversions)** (Impact: 4.8)
  * `chargeShield` **(Compute Cores)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 69`
* *Architecture:* Public / Exported Surface `api: 57`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 22`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.645
  * `Betweenness (structural):` 0.003965 | `Closeness (structural):` 0.047382
  * `Imports (Out-Degree: 20):` java.awt.*, java.util.*, java.util.List, net.simon987.cubotplugin.event.CubotWalkEvent, net.simon987.cubotplugin.event.DeathEvent, net.simon987.server.GameServer, net.simon987.server.IServerConfiguration, net.simon987.server.assembly.CPU...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `Plugin NPC/src/main/java/net/simon987/npcplugin/VaultWorldGenerator.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.826)
- **Top Global Matches:** file_cluster_8: 7.826, file_cluster_6: 17.574, file_cluster_3: 20.546
- **Magnitude:** 279.64 | **LOC:** 266 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 1.115; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.3%), Complexity Load (formerly Cognitive Load) (81.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generateVaultWorld` **(Many-Argument Workhorses)** (Impact: 109.7)
  * `hasTileAdjacent` **(Stateful Encapsulated Methods)** (Impact: 9.6)
  * `compare` **(Annotated & Test Methods)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 48 instances
* *State Mutation (weighted view):* 152
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 56`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.115
  * `Betweenness (structural):` 9.5e-05 | `Closeness (structural):` 0.00905
  * `Imports (Out-Degree: 4):` java.awt.*, java.util.ArrayList, java.util.Comparator, java.util.Random, net.simon987.server.game.objects.Direction, net.simon987.server.game.world.TileMap, net.simon987.server.game.world.TileVoid, net.simon987.server.game.world.World
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Server/src/main/java/net/simon987/server/assembly/Assembler.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.488)
- **Top Global Matches:** file_cluster_4: 8.488, file_cluster_12: 8.725, file_cluster_5: 9.96
- **Magnitude:** 275.02 | **LOC:** 607 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **11**; blast radius 2.594; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.7%), Complexity Load (formerly Cognitive Load) (27.4%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseInstruction` **(Many-Argument Workhorses)** (Impact: 41.1)
    * *Intent:* /** * Parse an instruction and encode it * */
  * `parseDWInstruction` **(Many-Argument Workhorses)** (Impact: 40.2)
    * *Intent:* /** * Parse the DW instruction (Define word). Handles DUP operator * */
  * `parseDUPOperator16` **(Stateful Encapsulated Methods)** (Impact: 16.1)
    * *Intent:* /** * Parse the dup operator * */
  * `checkForEQUInstruction` **(Stateful Encapsulated Methods)** (Impact: 11.2)
    * *Intent:* /** * Check for and handle the EQU instruction * */
  * `parse` **(Defensive Guards)** (Impact: 11.0)
    * *Intent:* /** * Parses a text and assembles it. The assembler splits the text in * lines and parses them one b...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 88
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 36`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 15`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.594
  * `Betweenness (structural):` 0.001298 | `Closeness (structural):` 0.092485
  * `Imports (Out-Degree: 6):` java.io.ByteArrayOutputStream, java.io.DataOutputStream, java.io.IOException, java.nio.charset.StandardCharsets, java.util.HashMap, java.util.regex.Matcher, java.util.regex.Pattern, net.simon987.server.IServerConfiguration...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `Server/src/main/typescript/GameClient.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.378)
- **Top Global Matches:** file_cluster_12: 7.378, file_cluster_15: 7.864, file_cluster_11: 8.331
- **Magnitude:** 266.92 | **LOC:** 499 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (79.6%), Guard Balance (formerly Safety Score) (62.6%)
- **Documentation Coverage:** 77.0833% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle` **(I/O & Config Routines)** (Impact: 27.5)
  * `onDownCallback` **(Compute Cores)** (Impact: 12.1)
    * *Intent:* //Handle keypresses
  * `connectToGameServer` **(I/O & Config Routines)** (Impact: 11.9)
    * *Intent:* /** * Connect to the game server * @param info JSON fetched from /getServerInfo.php */
  * `handle` **(Compute Cores)** (Impact: 10.7)
  * `initGame` **(I/O & Config Routines)** (Impact: 10.5)
    * *Intent:* /** * Called after the connection has been made to the server */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 78
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 36`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 1`
* *Defense:* Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.038
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Server/src/main/typescript/World.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.572)
- **Top Global Matches:** file_cluster_16: 6.572, file_cluster_15: 6.598, file_cluster_2: 7.544
- **Magnitude:** 264.04 | **LOC:** 484 | **CtrlFlow:** 10.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 1.332; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.0%), Complexity Load (formerly Cognitive Load) (56.7%)
- **Documentation Coverage:** 63.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createTile` **(Compute Cores)** (Impact: 25.2)
    * *Intent:* /** * Factory method to create a Tile */
  * `handleObjectsUpdate` **(I/O & Config Routines)** (Impact: 22.5)
    * *Intent:* /** * Update, create or delete the current objects based on a list received from the server * @param...
  * `setTerrain` **(Stateful Encapsulated Methods)** (Impact: 8.5)
    * *Intent:* /** * Load terrain data from array and create Tiles * @param terrain * @param size Size of a side of...
  * `updateTerrain` **(State Mutators)** (Impact: 5.9)
    * *Intent:* /** * Delete current ojects and tiles and replace them with provided terrain * @param terrain * @par...
  * `getObject` **(Stateful Encapsulated Methods)** (Impact: 4.7)
    * *Intent:* /** * Get object by id */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 134
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 100`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 12`
* *Defense:* Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.332
  * `Betweenness (structural):` 2.5e-05 | `Closeness (structural):` 0.002494
  * `Imports (Out-Degree: 4):` phaser.d.ts, phaser.plugin.isometric.d.ts
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Server/src/main/java/net/simon987/server/game/world/World.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 5.822)
- **Top Global Matches:** file_cluster_5: 5.822, file_cluster_12: 7.044, file_cluster_7: 8.538
- **Magnitude:** 236.32 | **LOC:** 443 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **33** in-repo importer(s); it depends on **16**; blast radius 16.697; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.7%), Connectivity (formerly Api Exposure) (68.7%)
- **Documentation Coverage:** 65.625% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getRandomTileWithAdjacent` **(Compute Cores)** (Impact: 15.3)
    * *Intent:* /** * Get a random tile with N adjacent non-blocked tile * */
  * `update` **(Defensive Guards)** (Impact: 9.1)
    * *Intent:* /** * Update this World and its GameObjects * <br> * The update is handled by plugins first */
  * `getNeighbouringLoadedWorlds` **(Stateful Encapsulated Methods)** (Impact: 7.1)
  * `getRandomPassableTile` **(I/O & Config Routines)** (Impact: 6.2)
    * *Intent:* /** * Get a random tile that is empty and passable * The function ensures that a object spawned ther...
  * `getMapInfo` **(I/O & Config Routines)** (Impact: 6.1)
    * *Intent:* /** * Get a binary representation of the map as an array of 16-bit bit fields, one word for each * t...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 93
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 47`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.697
  * `Betweenness (structural):` 0.011493 | `Closeness (structural):` 0.190251
  * `Imports (Out-Degree: 10):` java.awt.*, java.util.ArrayList, java.util.Collection, java.util.List, java.util.Random, java.util.concurrent.ConcurrentHashMap, net.simon987.server.GameServer, net.simon987.server.event.GameEvent...
  * `Imported By (In-Degree: 33):` (Excluded from Brief to save tokens)

### `Server/src/main/java/net/simon987/server/assembly/instruction/SetccInstruction.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.822)
- **Top Global Matches:** file_cluster_16: 7.822, file_cluster_4: 8.03, file_cluster_15: 9.38
- **Magnitude:** 226.48 | **LOC:** 342 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **52** in-repo importer(s); it depends on **12**; blast radius 32.441; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (63.7%), Complexity Load (formerly Cognitive Load) (30.4%), Debt Markers (formerly Tech Debt) (24.4%)
- **Documentation Coverage:** 22.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setcc` **(Stateful Encapsulated Methods)** (Impact: 39.7)
    * *Intent:* * 0x02 SETAE,SETNB,SETNC Above or Equal, Not Below, No Carry CF=0 * 0x03 SETBE, SETNA Below or Equal...
  * `encode` **(Many-Argument Workhorses)** (Impact: 15.6)
    * *Intent:* /** * Encodes the instruction. Writes the result in the outputStream. * Needs one operand of Operand...
  * `seta` **(Stateful Encapsulated Methods)** (Impact: 6.3)
    * *Intent:* /** * SETA, SETNBE Above, Not Below or Equal CF=0 AND ZF=0 */
  * `setbe` **(Stateful Encapsulated Methods)** (Impact: 6.3)
    * *Intent:* /** * SETBE, SETNA Below or Equal, Not Above CF=1 OR ZF=1 */
  * `setg` **(Stateful Encapsulated Methods)** (Impact: 6.3)
    * *Intent:* /** * SETG, SETNLE Greater, Not Less or Equal SF=OF AND ZF=0 */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 68
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 40`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 20`, Immutability (const/readonly/final) `immutability_locks: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 32.441
  * `Betweenness (structural):` 0.004211 | `Closeness (structural):` 0.129676
  * `Imports (Out-Degree: 9):` java.io.ByteArrayOutputStream, java.util.HashMap, java.util.Map, net.simon987.server.assembly.Instruction, net.simon987.server.assembly.MachineCode, net.simon987.server.assembly.Operand, net.simon987.server.assembly.OperandType, net.simon987.server.assembly.Status...
  * `Imported By (In-Degree: 52):` (Excluded from Brief to save tokens)

### `Server/src/main/resources/static/js/ace/ext-searchbox.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.231)
- **Top Global Matches:** file_cluster_10: 6.231, file_cluster_15: 7.131, file_cluster_11: 7.521
- **Magnitude:** 215.06 | **LOC:** 511 | **CtrlFlow:** 7.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.038; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.9%), Guard Balance (formerly Safety Score) (62.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init` **(Callbacks & Closures)** (Impact: 12.3)
  * `updateCounter` **(I/O & Config Routines)** (Impact: 11.6)
  * `setSearchRange` **(State Mutators)** (Impact: 6.1)
  * `find` **(Parameter Forwarders)** (Impact: 4.8)
  * `syncOptions` **(State Mutators)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 117
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 26`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 67`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.038
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` hash_handler, dom, event, keys, lang
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Server/src/main/java/net/simon987/server/assembly/Operand.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.686)
- **Top Global Matches:** file_cluster_12: 6.686, file_cluster_5: 7.95, file_cluster_7: 8.671
- **Magnitude:** 214.32 | **LOC:** 277 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **2**; blast radius 9.15; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (76.7%), Complexity Load (formerly Cognitive Load) (50.0%), Connectivity (formerly Api Exposure) (28.9%)
- **Documentation Coverage:** 44.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Operand` **(Many-Argument Workhorses)** (Impact: 35.5)
    * *Intent:* /** * Creates an Operand from text. If labels is not null, it will be used to parse the * operand. *...
  * `parseRegExpr` **(Many-Argument Workhorses)** (Impact: 27.9)
    * *Intent:* /** * Attempt to parse a register followed by an expression. * The expression has to follow this for...
  * `parseLabel` **(Stateful Encapsulated Methods)** (Impact: 9.4)
    * *Intent:* /** * Attempt to parse a user-defined label * */
  * `parseReg` **(Stateful Encapsulated Methods)** (Impact: 5.8)
    * *Intent:* /** * Attempt to parse a register * */
  * `parseImmediate` **(Stateful Encapsulated Methods)** (Impact: 4.1)
    * *Intent:* /** * Attempt to parse an integer * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 109
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 41`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 11`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.15
  * `Betweenness (structural):` 0.002865 | `Closeness (structural):` 0.183027
  * `Imports (Out-Degree: 2):` java.util.HashMap, net.simon987.server.assembly.exception.InvalidOperandException
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `Plugin NPC/src/main/java/net/simon987/npcplugin/HackedNPC.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.341)
- **Top Global Matches:** file_cluster_5: 7.341, file_cluster_7: 8.588, file_cluster_12: 9.992
- **Magnitude:** 184.5 | **LOC:** 340 | **CtrlFlow:** 8.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **16**; blast radius 1.659; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `spendEnergy` **(Type Conversions)** (Impact: 6.4)
  * `hardwareInterrupt` **(Compute Cores)** (Impact: 5.7)
  * `jsonSerialise` **(Type Conversions)** (Impact: 5.0)
  * `detachHardware` **(Generic / Templated Code)** (Impact: 4.8)
  * `hardwareQuery` **(Annotated & Test Methods)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 38`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 15`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.659
  * `Betweenness (structural):` 0.002031 | `Closeness (structural):` 0.017456
  * `Imports (Out-Degree: 19):` java.util.ArrayList, java.util.HashMap, java.util.List, java.util.Map, net.simon987.server.GameServer, net.simon987.server.assembly.*, net.simon987.server.event.ObjectDeathEvent, net.simon987.server.game.item.Item...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `Plugin NPC/src/main/java/net/simon987/npcplugin/Settlement.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 12.16)
- **Top Global Matches:** file_cluster_5: 12.16, file_cluster_7: 12.358, file_cluster_12: 13.234
- **Magnitude:** 180.76 | **LOC:** 223 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **10**; blast radius 1.759; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Settlement` **(Compute Cores)** (Impact: 39.0)
  * `Settlement` **(Type Conversions)** (Impact: 8.5)
  * `mongoSerialise` **(I/O & Config Routines)** (Impact: 5.2)
  * `addNpc` **(Parameter Forwarders)** (Impact: 1.6)
  * `DifficultyLevel` **(State Mutators)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 102
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 42`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 9`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.759
  * `Betweenness (structural):` 0.001904 | `Closeness (structural):` 0.019551
  * `Imports (Out-Degree: 11):` java.awt.*, java.util.ArrayList, java.util.List, net.simon987.server.GameServer, net.simon987.server.game.world.TilePlain, net.simon987.server.game.world.World, net.simon987.server.game.world.WorldGenerationException, net.simon987.server.io.MongoSerializable...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `Server/src/main/java/net/simon987/server/game/GameUniverse.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.137)
- **Top Global Matches:** file_cluster_5: 7.137, file_cluster_7: 8.112, file_cluster_12: 8.796
- **Magnitude:** 155.96 | **LOC:** 293 | **CtrlFlow:** 9.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **16**; blast radius 3.721; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (52.5%)
- **Documentation Coverage:** 76.087% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getWorld` **(Many-Argument Workhorses)** (Impact: 12.8)
    * *Intent:* /** * Get a world by coordinates, attempts to load from mongoDB if not found. * * */
  * `getOrCreateUser` **(Defensive Guards)** (Impact: 10.2)
  * `loadWorld` **(Stateful Encapsulated Methods)** (Impact: 6.8)
    * *Intent:* /** * Attempts loading a world from mongoDB by coordinates * * */
  * `getObject` **(Compute Cores)** (Impact: 4.9)
    * *Intent:* /** * Get an object by id * <br> * ConcurrentModificationException risk when inside game loop * */
  * `removeWorld` **(Parameter Forwarders)** (Impact: 4.3)
    * *Intent:* /** * Removes the world with given coordinates from the universe. * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 56
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.721
  * `Betweenness (structural):` 0.004984 | `Closeness (structural):` 0.157323
  * `Imports (Out-Degree: 8):` com.mongodb.client.MongoClient, com.mongodb.client.MongoCollection, com.mongodb.client.MongoCursor, com.mongodb.client.MongoDatabase, java.util.Collection, java.util.concurrent.ConcurrentHashMap, net.simon987.server.GameServer, net.simon987.server.IServerConfiguration...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `Server/src/main/java/net/simon987/server/GameServer.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.61)
- **Top Global Matches:** file_cluster_12: 6.61, file_cluster_5: 7.204, file_cluster_7: 8.219
- **Magnitude:** 148.56 | **LOC:** 351 | **CtrlFlow:** 8.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **67** in-repo importer(s); it depends on **23**; blast radius 26.743; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.7%), Guard Balance (formerly Safety Score) (66.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `save` **(I/O & Config Routines)** (Impact: 11.4)
  * `tick` **(I/O & Config Routines)** (Impact: 9.1)
  * `load` **(I/O & Config Routines)** (Impact: 7.1)
  * `GameServer` **(I/O & Config Routines)** (Impact: 6.2)
  * `run` **(I/O & Config Routines)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 82`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 44`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 26.743
  * `Betweenness (structural):` 0.052067 | `Closeness (structural):` 0.23973
  * `Imports (Out-Degree: 18):` com.mongodb.MongoClientException, com.mongodb.client.*, com.mongodb.client.model.ReplaceOptions, java.util.ArrayList, net.simon987.server.crypto.CryptoProvider, net.simon987.server.crypto.SecretKeyGenerator, net.simon987.server.event.GameEvent, net.simon987.server.event.GameEventDispatcher...
  * `Imported By (In-Degree: 67):` (Excluded from Brief to save tokens)

### `Plugin NPC/src/main/java/net/simon987/npcplugin/VaultDimension.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.514)
- **Top Global Matches:** file_cluster_6: 8.514, file_cluster_4: 9.816, file_cluster_12: 15.881
- **Magnitude:** 148.24 | **LOC:** 262 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 1.181; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.7%), Complexity Load (formerly Cognitive Load) (65.6%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `VaultDimension` **(Compute Cores)** (Impact: 31.7)
  * `attachWorld` **(Compute Cores)** (Impact: 11.4)
    * *Intent:* /** * Update the blueprint's openings to allow traveling to the newly attached world * */
  * `worldExists` **(Encapsulated Accessors)** (Impact: 2.0)
  * `coordinatesOf` **(Parameter Forwarders)** (Impact: 1.7)
    * *Intent:* /** * Get the coordinates of a world that would be attached to this world * */
  * `getHomeWorld` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 37`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.181
  * `Betweenness (structural):` 0.000813 | `Closeness (structural):` 0.0104
  * `Imports (Out-Degree: 13):` java.awt.*, java.util.ArrayList, java.util.Collection, java.util.HashMap, java.util.Random, net.simon987.npcplugin.world.TileVaultFloor, net.simon987.server.GameServer, net.simon987.server.IServerConfiguration...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Server/src/main/typescript/Console.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.148)
- **Top Global Matches:** file_cluster_15: 6.148, file_cluster_10: 7.371, file_cluster_16: 7.946
- **Magnitude:** 145.24 | **LOC:** 209 | **CtrlFlow:** 9.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (79.2%), Complexity Load (formerly Cognitive Load) (47.2%), Debt Markers (formerly Tech Debt) (31.1%)
- **Documentation Coverage:** 55.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleConsoleBufferUpdate` **(Compute Cores)** (Impact: 19.5)
    * *Intent:* /** * Handles a consoleBuffer update * @param {string[]} consoleBuffer A Cubot's internal buffer, as...
  * `toggleColor` **(Compute Cores)** (Impact: 5.4)
    * *Intent:* /** * Toggle dark/light theme */
  * `toggleScrolling` **(Compute Cores)** (Impact: 5.1)
    * *Intent:* /** * Toggle auto scrolling. Also initially scrolls to bottom on click */
  * `constructor` **(Many-Argument Workhorses)** (Impact: 3.8)
  * `constructor` **(State Mutators)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 87
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 45`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 7`
* *Defense:* Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.038
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Server/src/main/java/net/simon987/server/game/world/WorldGenerator.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.753)
- **Top Global Matches:** file_cluster_6: 8.753, file_cluster_8: 13.712, file_cluster_4: 14.402
- **Magnitude:** 134.32 | **LOC:** 207 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 1.434; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.1%), Complexity Load (formerly Cognitive Load) (51.4%)
- **Documentation Coverage:** 14.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generateWorld` **(Many-Argument Workhorses)** (Impact: 55.4)
    * *Intent:* /** * Create a randomly generated World */
  * `getClosestCenterPointTile` **(Stateful Encapsulated Methods)** (Impact: 6.0)
  * `distanceBetween` **(Encapsulated Accessors)** (Impact: 2.4)
    * *Intent:* /** * Distance between 2 points rounded to int */
  * `generateEmptyWorld` **(Encapsulated Accessors)** (Impact: 2.2)
    * *Intent:* /** * Generates an empty World */
  * `WorldGenerator` **(State Mutators)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 8`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.434
  * `Betweenness (structural):` 0.002991 | `Closeness (structural):` 0.113622
  * `Imports (Out-Degree: 9):` java.awt.*, java.util.HashMap, java.util.Random, net.simon987.server.GameServer, net.simon987.server.IServerConfiguration, net.simon987.server.assembly.exception.CancelledException, net.simon987.server.event.GameEvent, net.simon987.server.event.WorldGenerationEvent
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `Server/src/main/java/net/simon987/server/game/pathfinding/SortedArrayList.java` (JAVA) | Magnitude: 6.18 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Documentation Blocks (doc: 3), Calls & Signatures With Arguments (args: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `Server/src/main/java/net/simon987/server/assembly/Register.java` (JAVA) | Magnitude: 15.12 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Public / Exported Surface (api: 6), Calls & Signatures With Arguments (args: 5)
- `Server/src/main/java/net/simon987/server/assembly/Status.java` (JAVA) | Magnitude: 72.46 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Public / Exported Surface (api: 17), Calls & Signatures With Arguments (args: 16)
- `Server/src/test/java/net/simon987/server/assembly/instruction/SetaInstructionTest.java` (JAVA) | Magnitude: 45.28 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), State Mutation (state_mutation: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Test Assertions (test: 5)
- `Server/src/test/java/net/simon987/server/assembly/instruction/SetbeInstructionTest.java` (JAVA) | Magnitude: 45.28 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), State Mutation (state_mutation: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Test Assertions (test: 5)
- `Server/src/test/java/net/simon987/server/assembly/instruction/SetgeInstructionTest.java` (JAVA) | Magnitude: 45.28 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), State Mutation (state_mutation: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Test Assertions (test: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `plugin-contruction/src/main/java/net/simon987/constructionplugin/ConstructionSite.java` (JAVA) | Magnitude: 38.9 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Public / Exported Surface (api: 12), Calls & Signatures With Arguments (args: 9)
- `Server/src/main/java/net/simon987/server/game/objects/Direction.java` (JAVA) | Magnitude: 67.9 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Branches & Conditionals (branch: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Documentation Blocks (doc: 7)
- `Plugin Cubot/src/main/java/net/simon987/cubotplugin/event/CpuInitialisationListener.java` (JAVA) | Magnitude: 22.0 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 14), State Mutation (state_mutation: 13)
- `Server/src/main/java/net/simon987/server/game/world/DayNightCycle.java` (JAVA) | Magnitude: 12.68 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Public / Exported Surface (api: 5), Calls & Signatures With Arguments (args: 4)
- `Server/src/main/typescript/pixi.d.ts` (TYPESCRIPT) | Magnitude: 30.43 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 655), Structural Keywords (return/def/void/export) (structural_boundaries: 306), Calls & Signatures With Arguments (args: 243), Function Declarations (func_start: 240)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `Server/src/main/java/net/simon987/server/assembly/instruction/NotInstruction.java` (JAVA) | Magnitude: 8.7 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 4), Imports & Includes (import: 3)
- `Server/src/test/java/net/simon987/server/assembly/instruction/SetaeInstructionTest.java` (JAVA) | Magnitude: 26.58 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 12), State Mutation (state_mutation: 8), Imports & Includes (import: 4)
- `Server/src/test/java/net/simon987/server/assembly/instruction/SetbInstructionTest.java` (JAVA) | Magnitude: 26.58 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 12), State Mutation (state_mutation: 8), Imports & Includes (import: 4)
- `Server/src/test/java/net/simon987/server/assembly/instruction/SetcInstructionTest.java` (JAVA) | Magnitude: 26.58 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 12), State Mutation (state_mutation: 8), Imports & Includes (import: 4)
- `Server/src/test/java/net/simon987/server/assembly/instruction/SeteInstructionTest.java` (JAVA) | Magnitude: 26.58 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 12), State Mutation (state_mutation: 8), Imports & Includes (import: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `Plugin Cubot/src/main/java/net/simon987/cubotplugin/event/ChargeShieldCommandListener.java` (JAVA) | Magnitude: 14.76 | Delta: **0.207** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 7), Imports & Includes (import: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `Server/src/main/java/net/simon987/server/assembly/instruction/PushInstruction.java` (JAVA) | Magnitude: 16.88 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Public / Exported Surface (api: 5), State Mutation (state_mutation: 5)
- `Server/src/main/java/net/simon987/server/assembly/instruction/PopInstruction.java` (JAVA) | Magnitude: 11.48 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 4), Imports & Includes (import: 4)
- `Server/src/main/java/net/simon987/server/crypto/RandomStringGenerator.java` (JAVA) | Magnitude: 0.38 | Delta: **0.149** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Public / Exported Surface (api: 7), Math & Scientific Calls (scientific: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `Server/src/main/typescript/World.ts` (TYPESCRIPT) | Magnitude: 264.04 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 289), State Mutation (state_mutation: 100), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Branches & Conditionals (branch: 33)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `Server/src/main/java/net/simon987/server/io/JSONSerializable.java` (JAVA) | Magnitude: 5.32 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 3), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)
- `Server/src/main/java/net/simon987/server/io/MongoSerializable.java` (JAVA) | Magnitude: 3.2 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `Server/src/main/java/net/simon987/server/assembly/exception/IllegalOperandException.java` (JAVA) | Magnitude: 4.02 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `Server/src/main/java/net/simon987/server/assembly/exception/InvalidMnemonicException.java` (JAVA) | Magnitude: 4.02 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `Server/src/main/java/net/simon987/server/assembly/exception/InvalidOperandException.java` (JAVA) | Magnitude: 4.02 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Documentation Blocks (doc: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `Plugin NPC/src/main/java/net/simon987/npcplugin/event/VaultWorldUpdateListener.java` (JAVA) | Magnitude: 29.0 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Imports & Includes (import: 10), Variable Declarations (core_var_decl: 8)
- `Plugin NPC/src/main/java/net/simon987/npcplugin/Settlement.java` (JAVA) | Magnitude: 180.76 | Delta: **0.198** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 150), State Mutation (state_mutation: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Variable Declarations (core_var_decl: 27)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `Server/src/main/java/net/simon987/server/user/UserStats.java` (JAVA) | Magnitude: 54.82 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 22), State Mutation (state_mutation: 12), Calls & Signatures With Arguments (args: 11)
- `Plugin Radioactive Cloud/src/main/java/net/simon987/pluginradioactivecloud/RadioactiveObstacle.java` (JAVA) | Magnitude: 7.82 | Delta: **0.146** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 5), Public / Exported Surface (api: 3)
- `Plugin Cubot/src/main/java/net/simon987/cubotplugin/CubotCore.java` (JAVA) | Magnitude: 26.04 | Delta: **0.177** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 7), Variable Declarations (core_var_decl: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `Server/src/main/java/net/simon987/server/GameServer.java` -> **Severity: 5.206** (Bridge: 0.0521 * Flux: 99.9831%)
- `Server/src/main/java/net/simon987/server/assembly/CPU.java` -> **Severity: 2.327** (Bridge: 0.0233 * Flux: 100.0%)
- `Server/src/main/java/net/simon987/server/websocket/SocketServer.java` -> **Severity: 1.773** (Bridge: 0.0185 * Flux: 95.9453%)
- `Server/src/main/java/net/simon987/server/game/world/World.java` -> **Severity: 1.149** (Bridge: 0.0115 * Flux: 99.9991%)
- `Server/src/main/java/net/simon987/server/game/objects/GameObject.java` -> **Severity: 0.812** (Bridge: 0.0083 * Flux: 97.5094%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `Server/src/main/java/net/simon987/server/GameServer.java` -> **Severity: 15.892** (Embedded: 0.2397 * Error Risk: 66.2903%)
- `Server/src/main/java/net/simon987/server/logging/LogManager.java` -> **Severity: 15.268** (Embedded: 0.2912 * Error Risk: 52.4267%)
- `Server/src/main/java/net/simon987/server/assembly/RegisterSet.java` -> **Severity: 14.873** (Embedded: 0.2086 * Error Risk: 71.2844%)
- `Server/src/main/java/net/simon987/server/assembly/Operand.java` -> **Severity: 14.036** (Embedded: 0.183 * Error Risk: 76.6904%)
- `Server/src/main/java/net/simon987/server/assembly/Status.java` -> **Severity: 13.574** (Embedded: 0.2214 * Error Risk: 61.3065%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `Server/src/main/java/net/simon987/server/GameServer.java` -> **Severity: 2674.3** (Blast Radius: 26.743 * Doc Risk: 100.0%)
- `Server/src/main/java/net/simon987/server/ServerConfiguration.java` -> **Severity: 2615.3** (Blast Radius: 26.153 * Doc Risk: 100.0%)
- `Server/src/main/java/net/simon987/server/logging/LogManager.java` -> **Severity: 2544.4** (Blast Radius: 50.888 * Doc Risk: 50.0%)
- `Server/src/main/java/net/simon987/server/io/MongoSerializable.java` -> **Severity: 2408.7** (Blast Radius: 24.087 * Doc Risk: 100.0%)
- `Server/src/main/java/net/simon987/server/assembly/exception/AssemblyException.java` -> **Severity: 1402.95** (Blast Radius: 28.059 * Doc Risk: 50.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 247 literal sites + 10 sites through wrappers = 257
- **`panics_and_aborts`:** 123 literal sites + 7 sites through wrappers = 130

- `throwDeltaError` (function, debug_prints, primitive): 6 call sites in 1 files -- `Server/src/main/resources/static/js/ace/ace.js`
- `throwDeltaError` (function, panics_and_aborts, primitive): 6 call sites in 1 files -- `Server/src/main/resources/static/js/ace/ace.js`
- `sendString` (function, debug_prints, primitive): 4 call sites in 1 files -- `Server/src/main/java/net/simon987/server/websocket/SocketServer.java`
- `SecretKeyGenerator` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `Server/src/main/java/net/simon987/server/crypto/SecretKeyGenerator.java`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 14938 call pairs -- scoped 17.3%, unique 0.9%, ambiguous 6.4%, external 75.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 10543 | 3.8% | 0.0% | 2.6% | 93.6% |
| java | 3987 | 51.9% | 3.4% | 15.9% | 28.8% |
| typescript | 397 | 28.5% | 0.0% | 11.8% | 59.7% |
| shell | 6 | 0.0% | 0.0% | 0.0% | 100.0% |
| ruby | 5 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 336 source files by call graph, 0 headers by include count, 66 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `Server/src/main/java/net/simon987/server/assembly/Status.java` | 69 | 114 | 2 |
| `Server/src/main/java/net/simon987/server/assembly/Instruction.java` | 50 (+2 possible) | 54 | 37 |
| `Server/src/main/java/net/simon987/server/assembly/Register.java` | 50 (+3 possible) | 60 | 5 |
| `Server/src/main/java/net/simon987/server/assembly/RegisterSet.java` | 49 (+25 possible) | 55 | 32 |
| `Server/src/main/java/net/simon987/server/assembly/CPU.java` | 48 (+2 possible) | 75 | 4 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| org.bson | 70 | 75 | 0 |
| org.junit | 37 | 75 | 0 |
| org.json | 33 | 40 | 0 |
| spark.Request | 11 | 11 | 0 |
| spark.Response | 11 | 11 | 0 |
| spark.ModelAndView | 8 | 8 | 0 |
| spark.Route | 7 | 7 | 0 |
| com.mongodb | 4 | 9 | 0 |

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
