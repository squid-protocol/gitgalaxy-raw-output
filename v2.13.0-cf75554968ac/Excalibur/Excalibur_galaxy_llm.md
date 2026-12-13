# ARCHITECTURAL_BRIEF: Excalibur
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/excaliburjs/Excalibur.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1003 analyzed artifact(s), 84505 LOC.
- **Load-bearing artifact:** `src/engine/math/vector.ts` -- 207 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/engine/index.ts` -- pulls in 65 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `.npmrc` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 1797 |
| Analyzed Artifacts (Scanned) | 1003 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 794 |
| Total LOC | 84505 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 55.8% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4446 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2292 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 19.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.3379 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 37 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 593 | 74175 | 59.1% |
| MARKDOWN | 178 | 0 | 17.7% |
| HTML | 119 | 1810 | 11.9% |
| JSON | 37 | 763 | 3.7% |
| GLSL | 19 | 459 | 1.9% |
| JAVASCRIPT | 15 | 6188 | 1.5% |
| CSS | 12 | 728 | 1.2% |
| XML | 11 | 3 | 1.1% |
| YAML | 10 | 321 | 1.0% |
| PLAINTEXT | 7 | 1 | 0.7% |
| PYTHON | 2 | 57 | 0.2% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 973 |
| utf-8 | bom | 29 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 40%, Declarative / Non-Code 21%, Large Core Modules (3) 12%, Callbacks & Closures Files 7%, State Mutators Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 815 | 81.3% |
| Unknown | 1 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 184 | 18.3% |
| Static: Minified & Vendor Opaque Mass | 3 | 0.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 794*

**Composition by Extension & Reason:**
- `.png`: 597x Excluded (Explicitly Denied Extension: '.png')
- `.gif`: 73x Excluded (Explicitly Denied Extension: '.gif')
- `.mp3`: 18x Excluded (Explicitly Denied Extension: '.mp3')
- `.jpg`: 13x Excluded (Explicitly Denied Extension: '.jpg')
- `.mp4`: 12x Excluded (Explicitly Denied Extension: '.mp4')
- `no_extension`: 11x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.woff2`: 9x Excluded (Explicitly Denied Extension: '.woff2')
- `.json`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: .vscode), 1x Excluded (Massive Static Asset Blob: 14105 LOC)
- `.ts`: 6x Excluded (ignored directory: debug)
- `.ico`: 5x Excluded (Explicitly Denied Extension: '.ico')
- `.wav`: 5x Excluded (Explicitly Denied Extension: '.wav')
- `.aseprite`: 3x Excluded (Binary Format Detected), 2x Excluded (Unsupported Extension: '.aseprite')
- `.patch`: 5x Excluded (Unsupported Extension: '.patch')
- `.ogg`: 4x Excluded (Explicitly Denied Extension: '.ogg')
- `.psd`: 3x Excluded (Explicitly Denied Extension: '.psd')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 14.9 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 93.5 | 36.9 | 50.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 4.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 9.9 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 20.4 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 14.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 27.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 2.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.2 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 32.6 | 1.1 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 35.7 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 81.7 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 210 | 68 | 0 | `sandbox/excalibur-dev-tools/dev-tools.js` |
| cleanup | 267 | 71 | 0 | `src/spec/vitest/engine-spec.ts` |
| guards | 2556 | 246 | 9 | `src/engine/tile-map/tile-map.ts` |
| danger | 1270 | 206 | 3 | `sandbox/excalibur-dev-tools/dev-tools.js` |
| concurrency | 1696 | 160 | 3 | `src/spec/vitest/coroutine-spec.ts` |
| connectivity | 4661 | 511 | 12 | `src/engine/events.ts` |
| io | 311 | 132 | 1 | `sandbox/index.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 2 | 1 | 0 | `scripts/apidocs.js` |
| time | 23 | 13 | 0 | `src/engine/entity-component-system/system-manager.ts` |
| serialization | 19 | 10 | 0 | `src/engine/util/serializer.ts` |
| regex | 71 | 26 | 0 | `sandbox/excalibur-dev-tools/dev-tools.js` |
| events | 1850 | 188 | 4 | `sandbox/excalibur-dev-tools/dev-tools.js` |
| tests | 7439 | 133 | 18 | `src/spec/vitest/action-spec.ts` |
| docs | 2691 | 355 | 6 | `src/engine/engine.ts` |
| debt | 595 | 146 | 1 | `sandbox/excalibur-dev-tools/dev-tools.js` |
| mutation | 22500 | 703 | 64 | `sandbox/excalibur-dev-tools/dev-tools.js` |
| dead_code | 367 | 102 | 1 | `sandbox/src/game.ts` |
| credential | 4 | 3 | 0 | `src/spec/vitest/image-source-spec.ts` |
| threat | 1 | 1 | 0 | `playground/src/main.ts` |
| ml_ai | 1035 | 163 | 2 | `src/spec/vitest/action-spec.ts` |
| ui | 313 | 52 | 0 | `sandbox/excalibur-dev-tools/dev-tools.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `sandbox/index.html` (Hits: 132)
- `playground/index.html` (Hits: 19)
- `src/spec/assets/images/graphics-text-spec/fonts.css` (Hits: 8)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **vector.ts** (`src/engine/math/vector.ts`) — 207 inbound connections
2. **index.ts** (`src/engine/index.ts`) — 179 inbound connections
3. **engine.ts** (`src/engine/engine.ts`) — 158 inbound connections
4. **actor.ts** (`src/engine/actor.ts`) — 92 inbound connections
5. **entity.ts** (`src/engine/entity-component-system/entity.ts`) — 91 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.ts** (`src/engine/index.ts`) — 65 outbound dependencies
2. **index.ts** (`src/engine/graphics/index.ts`) — 46 outbound dependencies
3. **index.ts** (`src/engine/collision/index.ts`) — 37 outbound dependencies
4. **engine.ts** (`src/engine/engine.ts`) — 37 outbound dependencies
5. **excalibur-graphics-context-webgl.ts** (`src/engine/graphics/context/excalibur-graphics-context-webgl.ts`) — 32 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `draw` **(Many-Argument Workhorses)** (@ `src/engine/graphics/context/material-renderer/material-renderer.ts`) -> Impact: **134.4** | LOC: 158
- `draw` **(Many-Argument Workhorses)** (@ `src/engine/graphics/context/image-renderer/image-renderer.ts`) -> Impact: **109.0** | LOC: 157
- `draw` **(Many-Argument Workhorses)** (@ `src/engine/graphics/context/image-renderer-v2/image-renderer-v2.ts`) -> Impact: **105.9** | LOC: 95
- `constructor` **(Many-Argument Workhorses)** (@ `src/engine/engine.ts`) -> Impact: **98.4** | LOC: 270
  * *Intent:* * height: 0, // the height of the canvas * enableCanvasTransparency: true, // the transparencySection of the canvas * canvasElementId: '', // the DOM ...
- `rayCast` **(Many-Argument Workhorses)** (@ `src/engine/collision/detection/sparse-hash-grid-collision-processor.ts`) -> Impact: **71.8** | LOC: 119
- `glTypeToUniformTypeName` **(Compute Cores)** (@ `src/engine/graphics/context/shader.ts`) -> Impact: **71.4** | LOC: 112
  * *Intent:* /** * */
- `drawImage` **(Many-Argument Workhorses)** (@ `src/engine/graphics/context/excalibur-graphics-context-webgl.ts`) -> Impact: **68.4** | LOC: 39
- `constructor` **(Defensive Guards)** (@ `src/engine/graphics/font.ts`) -> Impact: **58.3** | LOC: 34
- `FindContactSeparation` **(Many-Argument Workhorses)** (@ `src/engine/collision/colliders/collision-jump-table.ts`) -> Impact: **58.0** | LOC: 86
- `buildSymbolLink` **(Many-Argument Workhorses)** (@ `site/docusaurus.config.ts`) -> Impact: **55.9** | LOC: 77

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/spec/vitest` | 127 | 13255.21 | 4.47% | 0.0% |
| `__monolith__` | 17 | 5170.32 | 2.65% | 7.38% |
| `src/engine` | 24 | 4488.76 | 25.31% | 12.85% |
| `src/engine/graphics` | 33 | 3527.34 | 31.91% | 3.07% |
| `sandbox/excalibur-dev-tools` | 2 | 3367.02 | 28.68% | 100.0% |
| `src/engine/graphics/context` | 19 | 2388.72 | 27.63% | 13.82% |
| `src/engine/math` | 19 | 2295.1 | 26.44% | 1.8% |
| `src/engine/util` | 28 | 1939.23 | 33.88% | 7.48% |
| `src/engine/actions/action` | 22 | 1834.62 | 45.04% | 0.0% |
| `src/engine/collision/detection` | 11 | 1687.32 | 28.39% | 6.96% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `sandbox/excalibur-dev-tools/dev-tools.js` -> **100.0%** Exposure
- `sandbox/excalibur-dev-tools/dev-tools.d.ts` -> **100.0%** Exposure
- `sandbox/tests/postprocessor/main.ts` -> **100.0%** Exposure
- `sandbox/tests/transition/index.ts` -> **100.0%** Exposure
- `src/engine/interfaces/lifecycle-events.ts` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `sandbox/stats/stats.js` -> **100.0%** Exposure
- `site/docs/00-tutorials/How-to's/00-ECS Primer/code/ecs-1.ts` -> **100.0%** Exposure
- `site/docs/00-tutorials/How-to's/03-Colliders Primer/code/usecase1.ts` -> **100.0%** Exposure
- `site/src/components/docs/StackblitzPlayground.tsx` -> **100.0%** Exposure
- `src/engine/camera.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `sandbox/excalibur-dev-tools/dev-tools.js` -> **0** Orphaned Functions | **103** Duplicates
- `src/engine/events.ts` -> **0** Orphaned Functions | **32** Duplicates
- `src/engine/interfaces/lifecycle-events.ts` -> **0** Orphaned Functions | **23** Duplicates
- `src/engine/input/gamepad.ts` -> **0** Orphaned Functions | **20** Duplicates
- `src/engine/tile-map/tile-map.ts` -> **0** Orphaned Functions | **10** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `site/docusaurus.config.ts` -> **81.6735%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `11` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `539` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `.npmrc` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.431
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sandbox/excalibur-dev-tools/dev-tools.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.44)
- **Top Global Matches:** file_cluster_12: 8.44, file_cluster_7: 10.612, file_cluster_10: 11.023
- **Magnitude:** 3366.64 | **LOC:** 5255 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 0.785; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (98.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_processPointerToEntity` **(Compute Cores)** (Impact: 32.5)
  * `createMonitor` **(Many-Argument Workhorses)** (Impact: 23.9)
  * `vn` **(Compute Cores)** (Impact: 23.2)
  * `rgb` **(Compute Cores)** (Impact: 23.2)
  * `S` **(Callbacks & Closures)** (Impact: 21.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 171 instances
* *State Mutation (weighted view):* 881
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 485`, Structural Keywords (return/def/void/export) `structural_boundaries: 1050`, Calls & Signatures With Arguments `args: 981`, Function Declarations `func_start: 708`, Class / Struct Declarations `class_start: 111`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 146`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 539`, Duplicated Logic `duplicate_logic: 103`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.785
  * `Betweenness (structural):` 0.000272 | `Closeness (structural):` 0.099739
  * `Imports (Out-Degree: 1):` excalibur
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/spec/vitest/excalibur-graphics-context-spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.264)
- **Top Global Matches:** file_cluster_10: 4.264, file_cluster_2: 5.528, file_cluster_17: 6.714
- **Magnitude:** 1964.3 | **LOC:** 1223 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.431; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (53.1%), Complexity Load (formerly Cognitive Load) (46.2%), Dead Code Surface (formerly Dead Code) (7.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 53 instances
* *Amplified Cascading Flux:* 16 instances
* *Async & Concurrency (weighted view):* 332
* *State Mutation (weighted view):* 192
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 31`
* *Risk/State:* State Mutation `state_mutation: 160`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 67`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 128`, Resource Cleanup (close/free/dispose) `cleanup: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.431
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` @excalibur
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/engine/engine.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.841)
- **Top Global Matches:** file_cluster_12: 7.841, file_cluster_5: 9.218, file_cluster_15: 9.3
- **Magnitude:** 882.54 | **LOC:** 1906 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **158** in-repo importer(s); it depends on **37**; blast radius 23.762; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.5%), Connectivity (formerly Api Exposure) (90.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 21.875% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Many-Argument Workhorses)** (Impact: 98.4)
    * *Intent:* * height: 0, // the height of the canvas * enableCanvasTransparency: true, // the transparencySectio...
  * `start` **(Defensive Guards)** (Impact: 17.2)
  * `_initialize` **(Stateful Encapsulated Methods)** (Impact: 17.1)
    * *Intent:* /** * Initializes the internal canvas, rendering context, display mode, and native event listeners *...
  * `_monitorPerformanceThresholdAndTriggerFallback` **(I/O & Config Routines)** (Impact: 14.6)
  * `useCanvas2DFallback` **(I/O & Config Routines)** (Impact: 12.1)
    * *Intent:* /** * Switches the engine's graphics context to the 2D Canvas. * @warning Some features of Excalibur...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 81 instances
* *Async & Concurrency (weighted view):* 92
* *State Mutation (weighted view):* 285
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 154`, Structural Keywords (return/def/void/export) `structural_boundaries: 198`, Calls & Signatures With Arguments `args: 113`, Function Declarations `func_start: 100`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 123`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 122`, Async & Concurrency `concurrency: 37`, Imports & Includes `import: 47`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 135`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 23.762
  * `Betweenness (structural):` 0.035822 | `Closeness (structural):` 0.22857
  * `Imports (Out-Degree: 39):` , actor, physics-config, color, context, debug-config, default-loader, director...
  * `Imported By (In-Degree: 158):` (Excluded from Brief to save tokens)

### `src/spec/vitest/sound-spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.066)
- **Top Global Matches:** file_cluster_10: 7.066, file_cluster_12: 8.18, file_cluster_7: 9.635
- **Magnitude:** 757.57 | **LOC:** 612 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.431; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (49.3%), Guard Balance (formerly Safety Score) (43.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (10.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 38 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 257
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 168`, Calls & Signatures With Arguments `args: 118`, Function Declarations `func_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 36`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 67`, Imports & Includes `import: 6`
* *Defense:* Test Assertions `test: 123`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.431
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` sound, util, web-audio, test-utils, @excalibur, context
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/engine/tile-map/tile-map.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.334)
- **Top Global Matches:** file_cluster_12: 7.334, file_cluster_5: 7.821, file_cluster_0: 9.837
- **Magnitude:** 719.98 | **LOC:** 1004 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **25**; blast radius 1.168; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (96.2%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (69.5%)
- **Documentation Coverage:** 63.125% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_updateColliders` **(I/O & Config Routines)** (Impact: 30.6)
    * *Intent:* /** * Tiles colliders based on the solid tiles in the tilemap. */
  * `debug` **(Many-Argument Workhorses)** (Impact: 30.6)
  * `draw` **(Compute Cores)** (Impact: 15.4)
    * *Intent:* /** * @param ctx ExcaliburGraphicsContext * @param elapsed The number of milliseconds since the last...
  * `constructor` **(Defensive Guards)** (Impact: 15.1)
    * *Intent:* /** * @param options */
  * `checkAndCombine` **(Compute Cores)** (Impact: 10.9)
    * *Intent:* /** * Potentially merges the current collider into a list of previous ones, mutating the list * If c...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 75 instances
* *State Mutation (weighted view):* 259
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 147`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 84`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 109`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 10`
* *Architecture:* Public / Exported Surface `api: 100`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 48`, Immutability (const/readonly/final) `immutability_locks: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.168
  * `Betweenness (structural):` 0.000472 | `Closeness (structural):` 0.126893
  * `Imports (Out-Degree: 27):` body-component, bounding-box, collider-component, collider, composite-collider, shape, collision-type, debug...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/engine/screen.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.853)
- **Top Global Matches:** file_cluster_12: 6.853, file_cluster_11: 7.226, file_cluster_15: 7.236
- **Magnitude:** 647.76 | **LOC:** 1232 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **10**; blast radius 3.193; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.4%), Connectivity (formerly Api Exposure) (59.6%)
- **Documentation Coverage:** 52.2059% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `enterFullscreen` **(Defensive Guards)** (Impact: 29.5)
    * *Intent:* /** * Requests to enter fullscreen using the browser fullscreen api, requires user interaction to be...
  * `_computeFitAndZoom` **(Many-Argument Workhorses)** (Impact: 18.4)
  * `_setResolutionAndViewportByDisplayMode` **(I/O & Config Routines)** (Impact: 15.4)
    * *Intent:* /** * Sets the resolution and viewport based on the selected display mode. */
  * `applyResolutionAndViewport` **(I/O & Config Routines)** (Impact: 15.2)
  * `_computeFitAndFill` **(Many-Argument Workhorses)** (Impact: 12.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 84 instances
* *State Mutation (weighted view):* 297
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 104`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 76`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 129`
* *Architecture:* Public / Exported Surface `api: 74`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 63`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.193
  * `Betweenness (structural):` 0.004857 | `Closeness (structural):` 0.19222
  * `Imports (Out-Degree: 11):` camera, index, event-emitter, excalibur-graphics-context, excalibur-graphics-context-2d-canvas, excalibur-graphics-context-webgl, vector, browser...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `src/engine/resources/gif.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.429)
- **Top Global Matches:** file_cluster_12: 7.429, file_cluster_7: 8.694, file_cluster_5: 9.091
- **Magnitude:** 631.3 | **LOC:** 635 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **6**; blast radius 7.614; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (93.2%), Guard Balance (formerly Safety Score) (80.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 74.0741% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseExt` **(Compute Cores)** (Impact: 39.0)
  * `arrayToImage` **(Defensive Guards)** (Impact: 28.1)
  * `lzwDecode` **(Many-Argument Workhorses)** (Impact: 26.0)
  * `parseImg` **(Compute Cores)** (Impact: 17.3)
  * `parseAppExt` **(Callbacks & Closures)** (Impact: 15.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 92 instances
* *Async & Concurrency (weighted view):* 30
* *State Mutation (weighted view):* 323
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 78`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 139`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 25`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.614
  * `Betweenness (structural):` 0.004838 | `Closeness (structural):` 0.11755
  * `Imports (Out-Degree: 6):` animation, image-source, sprite, sprite-sheet, index, resource
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `src/engine/camera.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.398)
- **Top Global Matches:** file_cluster_12: 7.398, file_cluster_5: 7.818, file_cluster_0: 8.597
- **Magnitude:** 609.34 | **LOC:** 901 | **CtrlFlow:** 9.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **17**; blast radius 2.619; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (97.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.1%)
- **Documentation Coverage:** 33.8028% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(Many-Argument Workhorses)** (Impact: 26.8)
  * `action` **(Many-Argument Workhorses)** (Impact: 23.7)
  * `move` **(Many-Argument Workhorses)** (Impact: 15.6)
    * *Intent:* /** * This moves the camera focal point to the specified position using specified easing function. C...
  * `zoomOverTime` **(Many-Argument Workhorses)** (Impact: 11.4)
    * *Intent:* /** * Zooms the camera in or out by the specified scale over the specified duration. * If no duratio...
  * `_initialize` **(I/O & Config Routines)** (Impact: 9.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 70 instances
* *Async & Concurrency (weighted view):* 40
* *State Mutation (weighted view):* 240
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 123`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 71`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 100`
* *Architecture:* Public / Exported Surface `api: 95`, Async & Concurrency `concurrency: 15`, Imports & Includes `import: 20`
* *Defense:* Documentation Blocks `doc: 51`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.619
  * `Betweenness (structural):` 0.002162 | `Closeness (structural):` 0.168061
  * `Imports (Out-Degree: 18):` actor, bounding-box, engine, event-emitter, events, graphics, excalibur-graphics-context, lifecycle-events...
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `src/engine/graphics/context/excalibur-graphics-context-webgl.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.56)
- **Top Global Matches:** file_cluster_4: 7.56, file_cluster_12: 8.536, file_cluster_5: 9.852
- **Magnitude:** 576.64 | **LOC:** 861 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **39** in-repo importer(s); it depends on **32**; blast radius 5.354; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.1%), Connectivity (formerly Api Exposure) (65.6%)
- **Documentation Coverage:** 86.4583% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `drawImage` **(Many-Argument Workhorses)** (Impact: 68.4)
  * `flush` **(I/O & Config Routines)** (Impact: 30.7)
    * *Intent:* /** * Flushes all batched rendering to the screen */
  * `constructor` **(Defensive Guards)** (Impact: 27.0)
  * `drawImage` **(Many-Argument Workhorses)** (Impact: 22.7)
  * `draw` **(Many-Argument Workhorses)** (Impact: 22.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 192
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 120`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 90`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 57`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 13`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.354
  * `Betweenness (structural):` 0.008935 | `Closeness (structural):` 0.172672
  * `Imports (Out-Degree: 32):` color, flags, garbage-collector, affine-matrix, matrix, vector, screen, log...
  * `Imported By (In-Degree: 39):` (Excluded from Brief to save tokens)

### `src/spec/vitest/coroutine-spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.228)
- **Top Global Matches:** file_cluster_10: 4.228, file_cluster_2: 6.878, file_cluster_13: 7.529
- **Magnitude:** 556.46 | **LOC:** 377 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.431; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (49.5%), Guard Balance (formerly Safety Score) (42.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 31 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 196
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 14`
* *Architecture:* Async & Concurrency `concurrency: 41`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 69`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.431
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` test-utils, @excalibur
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/engine/collision/detection/dynamic-tree.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.19)
- **Top Global Matches:** file_cluster_4: 8.19, file_cluster_6: 9.596, file_cluster_9: 13.532
- **Magnitude:** 507.66 | **LOC:** 503 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 0.58; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.2%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (53.3%)
- **Documentation Coverage:** 30.303% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_balance` **(Compute Cores)** (Impact: 32.5)
    * *Intent:* /** * Balances the tree about a node */
  * `_insert` **(Compute Cores)** (Impact: 30.9)
    * *Intent:* /** * Inserts a node into the dynamic tree */
  * `updateCollider` **(Compute Cores)** (Impact: 18.1)
    * *Intent:* /** * Updates the dynamic tree given the current bounds of each body being tracked */
  * `rayCastQuery` **(Compute Cores)** (Impact: 14.8)
    * *Intent:* /** * Queries the Dynamic Axis Aligned Tree for bodies that could be intersecting. By default the ra...
  * `query` **(Compute Cores)** (Impact: 14.7)
    * *Intent:* /** * Queries the Dynamic Axis Aligned Tree for bodies that could be colliding with the provided bod...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 91 instances
* *State Mutation (weighted view):* 288
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 106`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.58
  * `Betweenness (structural):` 0.000218 | `Closeness (structural):` 0.126443
  * `Imports (Out-Degree: 8):` .., entity, id, ray, log, body-component, bounding-box, physics-config
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/engine/collision/colliders/polygon-collider.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.563)
- **Top Global Matches:** file_cluster_15: 6.563, file_cluster_16: 7.499, file_cluster_11: 7.509
- **Magnitude:** 503.08 | **LOC:** 739 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **17**; blast radius 1.467; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.8%), Connectivity (formerly Api Exposure) (52.6%)
- **Documentation Coverage:** 18.9189% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `triangulate` **(I/O & Config Routines)** (Impact: 27.9)
    * *Intent:* /** * Triangulate the polygon collider using the "Ear Clipping" algorithm. */
  * `isConvex` **(I/O & Config Routines)** (Impact: 13.9)
    * *Intent:* /** * Returns if the polygon collider is convex, Excalibur does not handle non-convex collision shap...
  * `rayCast` **(Defensive Guards)** (Impact: 13.7)
    * *Intent:* /** * Casts a ray into the polygon and returns a vector representing the point of contact (in world ...
  * `findEarTip` **(I/O & Config Routines)** (Impact: 13.1)
    * *Intent:* /** * Calculate the area of the triangle */ // function triangleArea(a: Vector, b: Vector, c: Vector...
  * `getClosestLineBetween` **(Compute Cores)** (Impact: 10.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 77 instances
* *State Mutation (weighted view):* 244
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 81`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 90`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 38`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.467
  * `Betweenness (structural):` 0.001312 | `Closeness (structural):` 0.129348
  * `Imports (Out-Degree: 20):` .., color, line-segment, projection, ray, transform, vector, bounding-box...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `src/engine/actions/action-context.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.084)
- **Top Global Matches:** file_cluster_12: 6.084, file_cluster_15: 8.803, file_cluster_7: 9.039
- **Magnitude:** 485.76 | **LOC:** 575 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **26**; blast radius 2.322; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.0%), Connectivity (formerly Api Exposure) (81.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.0%)
- **Documentation Coverage:** 4.3478% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `moveBy` **(Compute Cores)** (Impact: 23.1)
  * `moveTo` **(Many-Argument Workhorses)** (Impact: 22.9)
  * `scaleTo` **(Many-Argument Workhorses)** (Impact: 21.8)
  * `meet` **(Compute Cores)** (Impact: 16.5)
    * *Intent:* /** * This method will cause the entity to move towards another until they * collide "meet" at a spe...
  * `scaleBy` **(Many-Argument Workhorses)** (Impact: 15.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 59 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 194
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 76`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 47`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 34`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.322
  * `Betweenness (structural):` 0.001729 | `Closeness (structural):` 0.11755
  * `Imports (Out-Degree: 26):` color, entity, math, easing-functions, action, action-queue, blink, call-method...
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `src/engine/actor.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.7)
- **Top Global Matches:** file_cluster_12: 7.7, file_cluster_15: 8.74, file_cluster_11: 8.996
- **Magnitude:** 445.46 | **LOC:** 1130 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **92** in-repo importer(s); it depends on **30**; blast radius 7.038; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.3%), Connectivity (formerly Api Exposure) (92.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.3%)
- **Documentation Coverage:** 28.3133% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Defensive Guards)** (Impact: 51.3)
    * *Intent:* // #endregion /** * * @param config */
  * `draggable` **(Compute Cores)** (Impact: 10.7)
  * `contains` **(Compute Cores)** (Impact: 9.1)
    * *Intent:* // #region Collision /** * Tests whether the x/y specified are contained in the actor * @param x X c...
  * `clone` **(I/O & Config Routines)** (Impact: 6.0)
  * `within` **(Compute Cores)** (Impact: 5.7)
    * *Intent:* /** * Returns true if the two actor.collider's surfaces are less than or equal to the distance speci...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 112
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 132`, Calls & Signatures With Arguments `args: 91`, Function Declarations `func_start: 86`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 46`
* *Architecture:* Public / Exported Surface `api: 95`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 94`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.038
  * `Betweenness (structural):` 0.011137 | `Closeness (structural):` 0.191704
  * `Imports (Out-Degree: 31):` actions-component, body-component, collider-component, shape, collision-type, index, color, engine...
  * `Imported By (In-Degree: 92):` (Excluded from Brief to save tokens)

### `src/spec/vitest/arcade-solver-spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 3.983)
- **Top Global Matches:** file_cluster_10: 3.983, file_cluster_2: 4.272, file_cluster_17: 5.708
- **Magnitude:** 437.52 | **LOC:** 369 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.431; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (80.3%), Guard Balance (formerly Safety Score) (49.7%), Complexity Load (formerly Cognitive Load) (8.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 14
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 15`
* *Architecture:* Async & Concurrency `concurrency: 4`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 31`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.431
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` physics-config, test-utils, @excalibur
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/engine/entity-component-system/entity.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.573)
- **Top Global Matches:** file_cluster_5: 7.573, file_cluster_12: 7.981, file_cluster_0: 8.172
- **Magnitude:** 430.74 | **LOC:** 709 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **91** in-repo importer(s); it depends on **9**; blast radius 19.68; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (64.4%)
- **Documentation Coverage:** 30.8943% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Compute Cores)** (Impact: 20.1)
  * `removeComponent` **(Generic / Templated Code)** (Impact: 15.6)
    * *Intent:* /** * Removes a component from the entity, by default removals are deferred to the end of entity upd...
  * `addComponent` **(Type Conversions)** (Impact: 15.4)
    * *Intent:* /** * Adds a component to the entity * @param component Component or Entity to add copy of component...
  * `hasChild` **(Compute Cores)** (Impact: 11.2)
    * *Intent:* /** * Check if a child entity exists on the parent entity * @param child entity to check for * @para...
  * `_getClassHierarchyRoot` **(Stateful Encapsulated Methods)** (Impact: 9.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 115
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 41`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 79`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 49`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 19.68
  * `Betweenness (structural):` 0.009329 | `Closeness (structural):` 0.185874
  * `Imports (Out-Degree: 9):` engine, event-emitter, events, lifecycle-events, scene, observable, util, component...
  * `Imported By (In-Degree: 91):` (Excluded from Brief to save tokens)

### `src/engine/math/graph.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.184)
- **Top Global Matches:** file_cluster_5: 9.184, file_cluster_0: 10.352, file_cluster_12: 10.546
- **Magnitude:** 428.88 | **LOC:** 775 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 1.024; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.7%), Complexity Load (formerly Cognitive Load) (45.4%)
- **Documentation Coverage:** 36.1702% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `aStar` **(Many-Argument Workhorses)** (Impact: 42.7)
    * *Intent:* * * This method calculates the shortest path from the specified start node to the * specified end no...
  * `dijkstra` **(Callbacks & Closures)** (Impact: 28.2)
    * *Intent:* * Finds the shortest path between two nodes in the graph using Dijkstra's algorithm. * * This method...
  * `addEdge` **(Many-Argument Workhorses)** (Impact: 21.8)
    * *Intent:* /** * Adds a new edge between two nodes in the graph. If the edge already exists, it does not add a ...
  * `constructor` **(Generic / Templated Code)** (Impact: 16.6)
  * `shortestPathDijkstra` **(Generic / Templated Code)** (Impact: 13.4)
    * *Intent:* /** * Finds the shortest path between two nodes in the graph using the Dijkstra method * * This meth...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 60 instances
* *State Mutation (weighted view):* 199
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 75`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 79`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 29`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.024
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.131739
  * `Imports (Out-Degree: 2):` random, vector
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/engine/director/director.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.018)
- **Top Global Matches:** file_cluster_12: 9.018, file_cluster_4: 9.112, file_cluster_5: 9.355
- **Magnitude:** 423.34 | **LOC:** 632 | **CtrlFlow:** 32.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **8**; blast radius 1.43; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.2%)
- **Documentation Coverage:** 35.4839% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `goToScene` **(Defensive Guards)** (Impact: 38.2)
    * *Intent:* /** * Go to a specific scene, and optionally override loaders and transitions * @param destinationSc...
  * `configureStart` **(Defensive Guards)** (Impact: 28.1)
    * *Intent:* /** * Configures the start scene, and optionally the transition & loader for the director * * Typica...
  * `getSceneName` **(Compute Cores)** (Impact: 19.7)
    * *Intent:* /** * Returns the name of the registered scene, null if none can be found * @param scene */
  * `remove` **(Compute Cores)** (Impact: 18.9)
  * `playTransition` **(Defensive Guards)** (Impact: 18.5)
    * *Intent:* /** * Plays a transition in the current scene and does book keeping for input. * @param transition *...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 35 instances
* *Async & Concurrency (weighted view):* 55
* *State Mutation (weighted view):* 112
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 42`
* *Architecture:* Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 20`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 39`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.43
  * `Betweenness (structural):` 0.000333 | `Closeness (structural):` 0.154918
  * `Imports (Out-Degree: 8):` engine, event-emitter, events, scene, log, default-loader, loader, transition
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `src/engine/graphics/graphics-component.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.306)
- **Top Global Matches:** file_cluster_15: 7.306, file_cluster_11: 7.98, file_cluster_4: 8.146
- **Magnitude:** 411.84 | **LOC:** 581 | **CtrlFlow:** 27.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **52** in-repo importer(s); it depends on **14**; blast radius 3.353; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (76.4%), Guard Balance (formerly Safety Score) (67.6%)
- **Documentation Coverage:** 16.3934% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Defensive Guards)** (Impact: 26.4)
  * `add` **(Compute Cores)** (Impact: 23.2)
  * `deserialize` **(Defensive Guards)** (Impact: 21.3)
    * *Intent:* /** * Custom deserialization * NOTE - This only restores the component's settings, it does NOT resto...
  * `use` **(Type Conversions)** (Impact: 13.2)
    * *Intent:* /** * * Optionally override the stored options * @param nameOrGraphic * @param options */
  * `recalculateBounds` **(Defensive Guards)** (Impact: 12.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 63 instances
* *State Mutation (weighted view):* 197
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 71`
* *Architecture:* Public / Exported Surface `api: 45`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 40`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.353
  * `Betweenness (structural):` 0.001923 | `Closeness (structural):` 0.1494
  * `Imports (Out-Degree: 15):` index, color, entity-component-system, component, graphics-group, vector, watch-vector, log...
  * `Imported By (In-Degree: 52):` (Excluded from Brief to save tokens)

### `src/engine/graphics/context/shader.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.376)
- **Top Global Matches:** file_cluster_4: 7.376, file_cluster_12: 7.409, file_cluster_15: 9.538
- **Magnitude:** 392.76 | **LOC:** 940 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **5**; blast radius 2.863; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (82.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.7%), Connectivity (formerly Api Exposure) (49.1%)
- **Documentation Coverage:** 23.8095% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `glTypeToUniformTypeName` **(Compute Cores)** (Impact: 71.4)
    * *Intent:* /** * */
  * `_setUniforms` **(I/O & Config Routines)** (Impact: 22.8)
  * `setUniform` **(Many-Argument Workhorses)** (Impact: 11.3)
    * *Intent:* /** * Set any available uniform type in webgl * * For example setUniform('uniformMatrix2fv', 'u_my2x...
  * `trySetUniform` **(Many-Argument Workhorses)** (Impact: 11.3)
    * *Intent:* /** * Set any available uniform type in webgl. Will try to set the uniform, will return false if the...
  * `constructor` **(Defensive Guards)** (Impact: 11.1)
    * *Intent:* /** * Create a shader program in excalibur * @param options specify shader vertex and fragment sourc...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 93
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 115`, Structural Keywords (return/def/void/export) `structural_boundaries: 127`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 37`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 44`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.863
  * `Betweenness (structural):` 0.002911 | `Closeness (structural):` 0.147444
  * `Imports (Out-Degree: 11):` .., matrix, watch, uniform-buffer, webgl-util
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `src/engine/resources/sound/sound.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.51)
- **Top Global Matches:** file_cluster_12: 7.51, file_cluster_5: 7.974, file_cluster_0: 9.382
- **Magnitude:** 385.26 | **LOC:** 555 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **11**; blast radius 1.311; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (67.7%)
- **Documentation Coverage:** 60.4396% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `play` **(Defensive Guards)** (Impact: 19.9)
    * *Intent:* /** * Play the sound, returns a promise that resolves when the sound is done playing * An optional v...
  * `constructor` **(Defensive Guards)** (Impact: 18.9)
  * `wireEngine` **(Callbacks & Closures)** (Impact: 9.9)
  * `load` **(Defensive Guards)** (Impact: 5.5)
  * `_resumePlayback` **(Stateful Encapsulated Methods)** (Impact: 5.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 30 instances
* *Async & Concurrency (weighted view):* 75
* *State Mutation (weighted view):* 102
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 42`
* *Architecture:* Public / Exported Surface `api: 51`, Async & Concurrency `concurrency: 30`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 27`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.311
  * `Betweenness (structural):` 0.00144 | `Closeness (structural):` 0.12727
  * `Imports (Out-Degree: 11):` engine, event-emitter, media-events, audio, audio-implementation, index, log, sound...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `src/engine/input/pointer-event-receiver.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.607)
- **Top Global Matches:** file_cluster_4: 7.607, file_cluster_12: 10.772, file_cluster_5: 11.722
- **Magnitude:** 369.24 | **LOC:** 583 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **14**; blast radius 2.524; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (94.9%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (73.4%), Guard Balance (formerly Safety Score) (61.1%)
- **Documentation Coverage:** 56.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init` **(Compute Cores)** (Impact: 30.2)
    * *Intent:* /** * Initializes the pointer event receiver so that it can start listening to native * browser even...
  * `_handle` **(Compute Cores)** (Impact: 29.9)
    * *Intent:* /** * Responsible for handling and parsing pointer events */
  * `_handleWheel` **(Stateful Encapsulated Methods)** (Impact: 24.6)
  * `update` **(I/O & Config Routines)** (Impact: 15.8)
    * *Intent:* /** * Called internally by excalibur * * Updates the current frame pointer info and emits raw pointe...
  * `_nativeButtonToPointerButton` **(Stateful Encapsulated Methods)** (Impact: 12.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 93
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 87`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 39`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 49`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 18`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.524
  * `Betweenness (structural):` 0.001229 | `Closeness (structural):` 0.171153
  * `Imports (Out-Degree: 14):` engine, event-emitter, global-coordinates, vector, iframe, util, native-pointer-button, pointer-abstraction...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/engine/graphics/context/excalibur-graphics-context-2d-canvas.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.241)
- **Top Global Matches:** file_cluster_12: 6.241, file_cluster_15: 7.019, file_cluster_11: 7.824
- **Magnitude:** 368.26 | **LOC:** 409 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **10**; blast radius 2.112; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (70.0%), Guard Balance (formerly Safety Score) (61.9%)
- **Documentation Coverage:** 73.0769% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `drawImage` **(Many-Argument Workhorses)** (Impact: 55.1)
  * `drawImage` **(Many-Argument Workhorses)** (Impact: 22.7)
    * *Intent:* /** * * Draw an image to the Excalibur Graphics context specifying the source image coordinates (sx,...
  * `drawCircle` **(Many-Argument Workhorses)** (Impact: 20.8)
  * `drawCircle` **(Many-Argument Workhorses)** (Impact: 20.8)
  * `drawLine` **(Defensive Guards)** (Impact: 14.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 85
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 37`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 13`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.112
  * `Betweenness (structural):` 0.000594 | `Closeness (structural):` 0.166103
  * `Imports (Out-Degree: 10):` color, affine-matrix, vector, screen, graphics-diagnostics, post-processor, debug-text, excalibur-graphics-context...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `src/spec/vitest/actor-spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.977)
- **Top Global Matches:** file_cluster_10: 5.977, file_cluster_15: 8.276, file_cluster_2: 8.723
- **Magnitude:** 364.06 | **LOC:** 1475 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.431; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (42.5%), Complexity Load (formerly Cognitive Load) (22.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onPostUpdate` **(Callbacks & Closures)** (Impact: 1.9)
  * `onPreUpdate` **(Callbacks & Closures)** (Impact: 1.9)
  * `move` **(Parameter Forwarders)** (Impact: 1.6)
  * `enter` **(Parameter Forwarders)** (Impact: 1.6)
  * `dragStart` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 24 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 151
* *State Mutation (weighted view):* 169
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 108`, Function Declarations `func_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 163`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Async & Concurrency `concurrency: 31`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 361`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.431
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 27):` physics-world, test-utils, @excalibur
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `src/engine/collision/detection/quad-tree.ts` (TYPESCRIPT) | Magnitude: 144.54 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 183), Branches & Conditionals (branch: 34), State Mutation (state_mutation: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `sandbox/tests/camera/lerp.ts` (TYPESCRIPT) | Magnitude: 27.16 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), UI Components (ui_framework: 12), Global State (globals: 12), Event Listeners & Handlers (listeners: 9)
- `sandbox/tests/parallax/index.ts` (TYPESCRIPT) | Magnitude: 25.8 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 5), State Mutation (state_mutation: 4), Variable Declarations (core_var_decl: 3)
- `sandbox/stats/stats.js` (JAVASCRIPT) | Magnitude: 86.14 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 104), State Mutation (state_mutation: 31), Variable Declarations (core_var_decl: 31), snake_case Names (design_snake_case: 31)
- `site/docs/00-tutorials/How-to's/03-Colliders Primer/code/usecase2.ts` (TYPESCRIPT) | Magnitude: 75.76 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 100), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 16), Calls & Signatures With Arguments (args: 13)
- `sandbox/tests/rotation/rotation.ts` (TYPESCRIPT) | Magnitude: 55.02 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 28), State Mutation (state_mutation: 28), Space Indentation (indent_spaces: 23), Variable Declarations (core_var_decl: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `src/engine/graphics/raster.ts` (TYPESCRIPT) | Magnitude: 180.82 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 167), Branches & Conditionals (branch: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 37), State Mutation (state_mutation: 34)
- `src/engine/graphics/sprite.ts` (TYPESCRIPT) | Magnitude: 102.24 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Branches & Conditionals (branch: 18), Public / Exported Surface (api: 16)
- `sandbox/tests/gotoscene/index.ts` (TYPESCRIPT) | Magnitude: 32.58 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Async & Concurrency (concurrency: 9), State Mutation (state_mutation: 6)
- `src/engine/graphics/graphic.ts` (TYPESCRIPT) | Magnitude: 161.04 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 162), Branches & Conditionals (branch: 34), State Mutation (state_mutation: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 28)
- `src/engine/graphics/post-processor/color-blindness-post-processor.ts` (TYPESCRIPT) | Magnitude: 38.02 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/engine/director/director.ts` (TYPESCRIPT) | Magnitude: 423.34 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 371), Branches & Conditionals (branch: 117), Structural Keywords (return/def/void/export) (structural_boundaries: 85), Variable Declarations (core_var_decl: 57)
- `src/engine/graphics/sprite-font.ts` (TYPESCRIPT) | Magnitude: 150.5 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 127), Branches & Conditionals (branch: 34), Variable Declarations (core_var_decl: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 29)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `src/spec/vitest/decorator-spec.ts` (TYPESCRIPT) | Magnitude: 27.0 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 93), Test Assertions (test: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Calls & Signatures With Arguments (args: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `src/engine/interfaces/lifecycle-events.ts` (TYPESCRIPT) | Magnitude: 181.94 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 214), Space Indentation (indent_spaces: 77), Calls & Signatures With Arguments (args: 72), Function Declarations (func_start: 72)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/engine/graphics/nine-slice.ts` (TYPESCRIPT) | Magnitude: 209.48 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 407), State Mutation (state_mutation: 47), Branches & Conditionals (branch: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 30)
- `src/engine/graphics/transform-interpolation.ts` (TYPESCRIPT) | Magnitude: 39.66 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Variable Declarations (core_var_decl: 23), camelCase Names (design_camel_case: 17), State Mutation (state_mutation: 15)
- `src/engine/math/line-segment.ts` (TYPESCRIPT) | Magnitude: 146.1 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 146), Variable Declarations (core_var_decl: 40), snake_case Names (design_snake_case: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 30)
- `site/docs/00-tutorials/How-to's/02-Actions Primer/code/custom.ts` (TYPESCRIPT) | Magnitude: 55.18 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 92), Structural Keywords (return/def/void/export) (structural_boundaries: 17), State Mutation (state_mutation: 15), Variable Declarations (core_var_decl: 15)
- `sandbox/tests/input/gamepad.ts` (TYPESCRIPT) | Magnitude: 74.22 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 108), Structural Keywords (return/def/void/export) (structural_boundaries: 25), State Mutation (state_mutation: 25), Variable Declarations (core_var_decl: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `src/engine/graphics/context/render-source.ts` (TYPESCRIPT) | Magnitude: 8.6 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Public / Exported Surface (api: 4), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/engine/collision/solver/contact-bias.ts` (TYPESCRIPT) | Magnitude: 21.42 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Variable Declarations (core_var_decl: 6), PascalCase Names (design_pascal_case: 6)
- `src/engine/director/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `src/engine/graphics/index.ts` (TYPESCRIPT) | Magnitude: 61.94 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 49), Public / Exported Surface (api: 46), Imports & Includes (import: 46), TODO / Stub Markers (planned_debt: 1)
- `src/engine/collision/index.ts` (TYPESCRIPT) | Magnitude: 53.76 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 42), Public / Exported Surface (api: 38), Imports & Includes (import: 38)
- `src/engine/interfaces/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 7), Imports & Includes (import: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `sandbox/tests/spritefontalign/index.html` (HTML) | Magnitude: 24.5 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Variable Declarations (core_var_decl: 4), snake_case Names (design_snake_case: 4)
- `src/engine/util/sound.ts` (TYPESCRIPT) | Magnitude: 12.62 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 6), Branches & Conditionals (branch: 4)
- `sandbox/tests/camera/zoom.ts` (TYPESCRIPT) | Magnitude: 25.48 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Variable Declarations (core_var_decl: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), State Mutation (state_mutation: 4)
- `site/docs/04-graphics/examples/screen-material.ts` (TYPESCRIPT) | Magnitude: 10.94 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Variable Declarations (core_var_decl: 44), snake_case Names (design_snake_case: 41), Tab Indentation (indent_tabs: 27)
- `src/stories/animations.stories.ts` (TYPESCRIPT) | Magnitude: 55.84 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 129), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 16), snake_case Names (design_snake_case: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/engine/graphics/context/shader.ts` (TYPESCRIPT) | Magnitude: 392.76 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 611), Structural Keywords (return/def/void/export) (structural_boundaries: 127), Branches & Conditionals (branch: 115), Variable Declarations (core_var_decl: 71)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `src/spec/vitest/debug-system-spec.ts` (TYPESCRIPT) | Magnitude: 321.41 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 187), State Mutation (state_mutation: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Test Assertions (test: 30)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/spec/vitest/sound-spec.ts` -> **Girts Silis** (100.0% isolated ownership) | Magnitude: 757.57
- `src/engine/graphics/context/excalibur-graphics-context-webgl.ts` -> **keasy9** (100.0% isolated ownership) | Magnitude: 576.64
- `src/engine/actor.ts` -> **Justin Young** (100.0% isolated ownership) | Magnitude: 445.46
- `src/engine/math/graph.ts` -> **THEVENOUX Jean-Philippe** (100.0% isolated ownership) | Magnitude: 428.88
- `src/engine/graphics/graphics-component.ts` -> **Justin Young** (100.0% isolated ownership) | Magnitude: 411.84

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/engine/engine.ts` -> **Severity: 3.582** (Bridge: 0.0358 * Flux: 99.9882%)
- `src/engine/actor.ts` -> **Severity: 1.106** (Bridge: 0.0111 * Flux: 99.2865%)
- `src/engine/scene.ts` -> **Severity: 0.987** (Bridge: 0.01 * Flux: 99.2333%)
- `src/engine/entity-component-system/entity.ts` -> **Severity: 0.933** (Bridge: 0.0093 * Flux: 99.9826%)
- `src/engine/util/log.ts` -> **Severity: 0.906** (Bridge: 0.0091 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/engine/util/log.ts` -> **Severity: 17.791** (Embedded: 0.2224 * Error Risk: 80.0%)
- `src/engine/math/vector.ts` -> **Severity: 16.342** (Embedded: 0.2762 * Error Risk: 59.1653%)
- `src/engine/event-emitter.ts` -> **Severity: 15.516** (Embedded: 0.2071 * Error Risk: 74.9209%)
- `src/engine/polyfill.ts` -> **Severity: 14.627** (Embedded: 0.1697 * Error Risk: 86.1832%)
- `src/engine/engine.ts` -> **Severity: 14.222** (Embedded: 0.2286 * Error Risk: 62.2225%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/engine/interfaces/clonable.ts` -> **Severity: 1312.6** (Blast Radius: 13.126 * Doc Risk: 100.0%)
- `src/engine/entity-component-system/entity.ts` -> **Severity: 608.0** (Blast Radius: 19.68 * Doc Risk: 30.8943%)
- `src/engine/resources/gif.ts` -> **Severity: 564.0** (Blast Radius: 7.614 * Doc Risk: 74.0741%)
- `src/engine/event-emitter.ts` -> **Severity: 563.2** (Blast Radius: 9.504 * Doc Risk: 59.2593%)
- `src/engine/util/future.ts` -> **Severity: 560.8** (Blast Radius: 5.608 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 216 literal sites + 1 sites through wrappers = 217
- **`panics_and_aborts`:** 160 literal sites + 1 sites through wrappers = 161

- `fail` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `src/engine/util/util.ts`
- `onDraw` (function, debug_prints, primitive): 1 call sites in 1 files -- `sandbox/tests/router/index.ts`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 13726 call pairs -- scoped 49.1%, unique 0.0%, ambiguous 17.5%, external 33.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 11897 | 49.5% | 0.0% | 16.3% | 34.2% |
| javascript | 1817 | 47.0% | 0.0% | 25.2% | 27.8% |
| python | 12 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 406 source files by call graph, 0 headers by include count, 597 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/engine/math/vector.ts` | 166 (+22 possible) | 203 | 195 |
| `sandbox/excalibur-dev-tools/dev-tools.js` | 145 (+64 possible) | 26 | 304 |
| `src/engine/util/log.ts` | 76 | 37 | 77 |
| `src/engine/engine.ts` | 68 (+104 possible) | 9 | 2 |
| `src/engine/actor.ts` | 64 (+54 possible) | 9 | 2 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @excalibur | 128 | 128 | 0 |
| excalibur | 31 | 31 | 0 |
| react | 12 | 12 | 0 |
| @storybook/html-vite | 8 | 8 | 0 |
| clsx | 6 | 6 | 0 |
| @theme/Layout | 5 | 5 | 0 |
| vite | 4 | 4 | 0 |
| @docusaurus/useDocusaurusContext | 2 | 2 | 0 |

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
