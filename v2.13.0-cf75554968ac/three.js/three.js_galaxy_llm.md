# ARCHITECTURAL_BRIEF: three.js
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/mrdoob/three.js.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2770 analyzed artifact(s), 472023 LOC.
- **Load-bearing artifact:** `examples/main.css` -- 380 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `examples/jsm/Addons.js` -- pulls in 257 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `examples/jsm/libs/lottie_canvas.module.js` at magnitude 17517.2 (structural weight, not risk).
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
| Total Artifacts | 5861 |
| Analyzed Artifacts (Scanned) | 2770 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 3091 |
| Total LOC | 472023 |
| Volatility Index | 0.003 |
| % Scanned of codebase = | 47.3% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.7147 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3345 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.6828 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 62 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 1537 | 257225 | 55.5% |
| HTML | 1039 | 209167 | 37.5% |
| XML | 76 | 19 | 2.7% |
| PLAINTEXT | 36 | 6 | 1.3% |
| JSON | 28 | 2230 | 1.0% |
| MARKDOWN | 24 | 0 | 0.9% |
| CSS | 20 | 2841 | 0.7% |
| YAML | 10 | 535 | 0.4% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 2752 |
| utf-8 | bom | 12 |
| unknown | unknown | 6 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 47%, Declarative / Non-Code 16%, Large Core Modules (3) 13%, Parameter Forwarders Files 5%, State Mutators Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 2673 | 96.5% |
| Unknown | 6 | 0.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 54 | 1.9% |
| Static: Minified & Vendor Opaque Mass | 37 | 1.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 3091*

**Composition by Extension & Reason:**
- `.jpg`: 821x Excluded (Explicitly Denied Extension: '.jpg'), 7x Excluded (Explicitly Denied Extension: '.JPG')
- `.html`: 779x Excluded (ignored directory: docs), 2x Excluded (Saturation: Line 66 exceeds 500 chars), 1x Excluded (Saturation: Line 57 exceeds 500 chars)
- `.md`: 772x Excluded (ignored directory: docs), 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 204x Excluded (Explicitly Denied Extension: '.png'), 1x Excluded (Explicitly Denied Extension: '.PNG')
- `.glb`: 45x Excluded (Unsupported Extension: '.glb')
- `.js`: 13x Excluded (ignored directory: build), 9x Excluded (ignored directory: docs), 4x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.mtlx`: 20x Excluded (Unsupported Extension: '.mtlx')
- `.ktx2`: 19x Excluded (Unsupported Extension: '.ktx2')
- `.pdb`: 18x Excluded (Unsupported Extension: '.pdb')
- `.hdr`: 18x Excluded (Unsupported Extension: '.hdr')
- `.bin`: 15x Excluded (Unsupported Extension: '.bin'), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.gltf`: 16x Excluded (Explicitly Denied Extension: '.gltf')
- `.mpd`: 16x Excluded (Unsupported Extension: '.mpd')
- `.wrl`: 15x Excluded (Unsupported Extension: '.wrl')
- `.tmpl`: 15x Excluded (ignored directory: docs)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 25.5 | 15.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.9 | 47.3 | 57.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 1.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 6.6 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 19.3 | 12.3 | 20.1 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 3.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 23.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.7 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.9 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 4.6 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 44.6 | 22.2 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 97.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 227 | 87 | 0 | `examples/jsm/controls/ArcballControls.js` |
| cleanup | 1086 | 358 | 1 | `src/renderers/common/Renderer.js` |
| guards | 1908 | 719 | 2 | `examples/jsm/loaders/usd/USDComposer.js` |
| danger | 2507 | 656 | 3 | `examples/jsm/libs/ammo.wasm.js` |
| concurrency | 2152 | 507 | 2 | `examples/jsm/loaders/GLTFLoader.js` |
| connectivity | 14285 | 2532 | 7 | `examples/jsm/libs/ammo.wasm.js` |
| io | 18237 | 922 | 10 | `manual/ko/fundamentals.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 76 | 18 | 0 | `examples/jsm/libs/lottie_canvas.module.js` |
| time | 232 | 161 | 0 | `editor/js/libs/codemirror/codemirror.js` |
| serialization | 153 | 51 | 0 | `test/unit/src/math/Interpolant.tests.js` |
| regex | 2564 | 362 | 2 | `editor/js/libs/esprima.js` |
| events | 2414 | 841 | 2 | `examples/jsm/controls/ArcballControls.js` |
| tests | 4280 | 220 | 0 | `test/unit/src/math/Vector3.tests.js` |
| docs | 11372 | 1954 | 10 | `examples/jsm/libs/opentype.module.js` |
| debt | 1676 | 443 | 1 | `examples/jsm/libs/opentype.module.js` |
| mutation | 194217 | 2473 | 142 | `examples/jsm/libs/lottie_canvas.module.js` |
| dead_code | 862 | 195 | 0 | `examples/jsm/loaders/TDSLoader.js` |
| credential | 106 | 44 | 0 | `examples/jsm/libs/ammo.wasm.js` |
| threat | 708 | 309 | 1 | `editor/js/libs/esprima.js` |
| ml_ai | 936 | 383 | 1 | `examples/webgl_multiple_elements_text.html` |
| ui | 3343 | 876 | 4 | `files/main.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `manual/ko/fundamentals.html` (Hits: 193)
- `manual/en/game.html` (Hits: 167)
- `manual/zh/game.html` (Hits: 167)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **main.css** (`examples/main.css`) — 380 inbound connections
2. **lang.css** (`manual/resources/lang.css`) — 290 inbound connections
3. **lesson.css** (`manual/resources/lesson.css`) — 290 inbound connections
4. **lesson.js** (`manual/resources/lesson.js`) — 290 inbound connections
5. **prettify.js** (`manual/resources/prettify.js`) — 290 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **Addons.js** (`examples/jsm/Addons.js`) — 257 outbound dependencies
2. **three.source.unit.js** (`test/unit/three.source.unit.js`) — 231 outbound dependencies
3. **Three.Core.js** (`src/Three.Core.js`) — 161 outbound dependencies
4. **Nodes.js** (`src/nodes/Nodes.js`) — 139 outbound dependencies
5. **TSL.js** (`src/nodes/TSL.js`) — 136 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `WebGLTextures` **(Many-Argument Workhorses)** (@ `src/renderers/webgl/WebGLTextures.js`) -> Impact: **1592.7** | LOC: 2438
- `parse` **(Many-Argument Workhorses)** (@ `examples/jsm/loaders/VRMLLoader.js`) -> Impact: **991.8** | LOC: 3243
  * *Intent:* /** * Parses the given VRML data and returns the resulting scene. * */
- `constructor` **(Many-Argument Workhorses)** (@ `src/renderers/WebGLRenderer.js`) -> Impact: **891.9** | LOC: 3441
  * *Intent:* /** * Constructs a new WebGL renderer. * */
- `parse` **(Many-Argument Workhorses)** (@ `examples/jsm/loaders/EXRLoader.js`) -> Impact: **741.5** | LOC: 3233
  * *Intent:* /** * Parses the given EXR texture data. * */
- `parse` **(Many-Argument Workhorses)** (@ `examples/jsm/loaders/SVGLoader.js`) -> Impact: **480.1** | LOC: 1852
  * *Intent:* /** * Parses the given SVG data and returns the resulting data. * * SVG XML document. */
- `WebGLProgram` **(Many-Argument Workhorses)** (@ `src/renderers/webgl/WebGLProgram.js`) -> Impact: **453.4** | LOC: 615
- `WebGLPrograms` **(Many-Argument Workhorses)** (@ `src/renderers/webgl/WebGLPrograms.js`) -> Impact: **432.3** | LOC: 655
- `setProgram` **(Many-Argument Workhorses)** (@ `src/renderers/WebGLRenderer.js`) -> Impact: **374.1** | LOC: 428
- `parse` **(Many-Argument Workhorses)** (@ `examples/jsm/loaders/VTKLoader.js`) -> Impact: **319.8** | LOC: 1192
  * *Intent:* /** * Parses the given VTK data and returns the resulting geometry. * */
- `pointsToStrokeWithBuffers` **(Many-Argument Workhorses)** (@ `examples/jsm/loaders/SVGLoader.js`) -> Impact: **313.6** | LOC: 752
  * *Intent:* /** * Creates a stroke from an array of points. * */

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `examples/jsm/libs` | 14 | 53674.04 | 71.0% | 0.0% |
| `examples` | 575 | 47244.77 | 42.45% | 0.0% |
| `examples/jsm/loaders` | 48 | 31440.92 | 52.62% | 0.0% |
| `manual/examples/resources/data/gpw` | 7 | 30001.0 | 0.0% | 0.0% |
| `manual/examples` | 177 | 14253.84 | 38.49% | 0.0% |
| `editor/js/libs/codemirror` | 2 | 14022.07 | 48.02% | 5.04% |
| `manual/en` | 59 | 13906.53 | 0.17% | 2.96% |
| `src/renderers/webgl` | 30 | 12343.06 | 64.05% | 2.05% |
| `manual/fr` | 54 | 9583.0 | 0.09% | 1.64% |
| `manual/zh` | 59 | 9217.74 | 0.17% | 2.52% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/renderers/common/nodes/NodeUniform.js` -> **100.0%** Exposure
- `editor/js/libs/ui.js` -> **99.8325%** Exposure
- `.github/workflows/ci.yml` -> **99.5664%** Exposure
- `.github/ISSUE_TEMPLATE/bug_report.yml` -> **98.5819%** Exposure
- `src/renderers/common/nodes/NodeBuilderState.js` -> **97.0688%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `manual/index.html` -> **100.0%** Exposure
- `editor/js/Animation.js` -> **100.0%** Exposure
- `editor/js/AnimationResizer.js` -> **100.0%** Exposure
- `editor/js/Editor.js` -> **100.0%** Exposure
- `editor/js/EditorControls.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `editor/js/libs/ui.js` -> **0** Orphaned Functions | **25** Duplicates
- `src/renderers/common/nodes/NodeUniform.js` -> **0** Orphaned Functions | **24** Duplicates
- `examples/jsm/libs/tween.module.js` -> **23** Orphaned Functions | **0** Duplicates
- `examples/jsm/libs/lottie_canvas.module.js` -> **0** Orphaned Functions | **21** Duplicates
- `examples/jsm/libs/ecsy.module.js` -> **14** Orphaned Functions | **6** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `examples/webgl_loader_3dtiles.html` -> **96.9895%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `75` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1259` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `examples/jsm/libs/lottie_canvas.module.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.218)
- **Top Global Matches:** file_cluster_4: 8.218, file_cluster_15: 12.016, file_cluster_12: 12.317
- **Magnitude:** 17517.2 | **LOC:** 14850 | **CtrlFlow:** 23.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.329; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (96.1%), Guard Balance (formerly Safety Score) (80.4%), Connectivity (formerly Api Exposure) (42.1%), Concurrency Surface (formerly Concurrency) (14.8%)
- **Documentation Coverage:** 98.8154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getMeasures` **(Many-Argument Workhorses)** (Impact: 307.4)
  * `workerStart` **(Compute Cores)** (Impact: 202.7)
  * `setupWorker` **(I/O & Config Routines)** (Impact: 156.6)
  * `initiateExpression` **(Many-Argument Workhorses)** (Impact: 147.4)
  * `dataFunctionManager` **(I/O & Config Routines)** (Impact: 127.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 2682 instances
* *Async & Concurrency (weighted view):* 57
* *State Mutation (weighted view):* 9226
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2403`, Structural Keywords (return/def/void/export) `structural_boundaries: 2629`, Calls & Signatures With Arguments `args: 957`, Function Declarations `func_start: 867`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 66`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 3862`, Commented-Out Code `dead_code: 65`, TODO / Stub Markers `planned_debt: 12`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 21`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 34`, Async & Concurrency `concurrency: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 13`, Locks & Synchronization `sync_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.329
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000482
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `editor/js/libs/codemirror/codemirror.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.852)
- **Top Global Matches:** file_cluster_4: 9.852, file_cluster_15: 13.749, file_cluster_12: 14.278
- **Magnitude:** 14021.56 | **LOC:** 9850 | **CtrlFlow:** 43.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.183; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.2%), Guard Balance (formerly Safety Score) (80.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addEditorMethods` **(Compute Cores)** (Impact: 252.0)
    * *Intent:* // The publicly visible API. Note that methodOp(f) means // 'wrap f in an operation, performed on it...
  * `findPosH` **(Many-Argument Workhorses)** (Impact: 120.8)
    * *Intent:* // Used for horizontal relative motion. Dir is -1 or 1 (left or // right), unit can be "codepoint", ...
  * `insertLineContent` **(Compute Cores)** (Impact: 119.7)
    * *Intent:* // Outputs a number of spans to make up a line, taking highlighting // and marked text into account.
  * `drawSelectionRange` **(Compute Cores)** (Impact: 116.5)
    * *Intent:* // Draws the given range as a highlighted selection
  * `markText` **(Many-Argument Workhorses)** (Impact: 113.7)
    * *Intent:* // Create a marker, wire it up to the right lines, and
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 22 instances
* *Amplified Cascading Flux:* 1755 instances
* *Async & Concurrency (weighted view):* 141
* *State Mutation (weighted view):* 5631
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2419`, Structural Keywords (return/def/void/export) `structural_boundaries: 2354`, Calls & Signatures With Arguments `args: 968`, Function Declarations `func_start: 735`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 2121`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 16`
* *Architecture:* Public / Exported Surface `api: 57`, Async & Concurrency `concurrency: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000361
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `examples/jsm/libs/ammo.wasm.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 17.277)
- **Top Global Matches:** file_cluster_7: 17.277, file_cluster_12: 17.952, file_cluster_5: 18.286
- **Magnitude:** 11435.08 | **LOC:** 823 | **CtrlFlow:** 283.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **2**; blast radius 0.63; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (99.9%), Concurrency Surface (formerly Concurrency) (59.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CreatePatchUV` **(Compute Cores)** (Impact: 66.4)
  * `xB` **(Compute Cores)** (Impact: 60.1)
  * `CreatePatch` **(Compute Cores)** (Impact: 60.1)
  * `CB` **(Compute Cores)** (Impact: 56.6)
  * `addSingleResult` **(Compute Cores)** (Impact: 42.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 288 instances
* *Async & Concurrency (weighted view):* 25
* *State Mutation (weighted view):* 2599
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 184`, Structural Keywords (return/def/void/export) `structural_boundaries: 2589`, Calls & Signatures With Arguments `args: 2735`, Function Declarations `func_start: 2701`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 81`, State Mutation `state_mutation: 2023`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 1512`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.63
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002167
  * `Imports (Out-Degree: 0):` fs, path
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `examples/jsm/libs/opentype.module.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.379)
- **Top Global Matches:** file_cluster_15: 9.379, file_cluster_4: 9.591, file_cluster_12: 10.629
- **Magnitude:** 10826.56 | **LOC:** 14507 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); blast radius 1.175; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (76.5%), Connectivity (formerly Api Exposure) (58.8%), Complexity Load (formerly Cognitive Load) (58.5%), Concurrency Surface (formerly Concurrency) (12.4%)
- **Documentation Coverage:** 55.7851% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseCFFCharstring` **(Many-Argument Workhorses)** (Impact: 182.9)
    * *Intent:* // Take in charstring code and return a Glyph object. // The encoding is described in the Type 2 Cha...
  * `parse` **(Compute Cores)** (Impact: 125.4)
  * `parseBuffer` **(Many-Argument Workhorses)** (Impact: 100.6)
    * *Intent:* // Public API /////////////////////////////////////////////////////////// /** * Parse the OpenType f...
  * `parseGlyph` **(Many-Argument Workhorses)** (Impact: 67.2)
    * *Intent:* // Parse a TrueType glyph.
  * `getPath` **(Many-Argument Workhorses)** (Impact: 61.4)
    * *Intent:* /** * Convert the glyph to a Path we can draw on a drawing context. */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 1740 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 5911
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1506`, Structural Keywords (return/def/void/export) `structural_boundaries: 2599`, Calls & Signatures With Arguments `args: 697`, Function Declarations `func_start: 635`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 2431`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 27`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 140`, Async & Concurrency `concurrency: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 284`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.175
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.007652
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `examples/jsm/libs/utif.module.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.118)
- **Top Global Matches:** file_cluster_6: 9.118, file_cluster_4: 11.905, file_cluster_8: 17.099
- **Magnitude:** 7880.32 | **LOC:** 1665 | **CtrlFlow:** 88.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.329; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (99.8%), Complexity Load (formerly Cognitive Load) (98.3%), Connectivity (formerly Api Exposure) (24.7%), Dead Code Surface (formerly Dead Code) (13.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `a7` **(Compute Cores)** (Impact: 258.9)
  * `ag` **(Compute Cores)** (Impact: 248.9)
    * *Intent:* // Following lines add a JPEG decoder to UTIF.JpegDecoder
  * `av` **(Compute Cores)** (Impact: 220.6)
  * `_decompress` **(Many-Argument Workhorses)** (Impact: 207.2)
  * `_readIFD` **(Many-Argument Workhorses)** (Impact: 186.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1374 instances
* *State Mutation (weighted view):* 4321
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1069`, Structural Keywords (return/def/void/export) `structural_boundaries: 847`, Calls & Signatures With Arguments `args: 159`, Function Declarations `func_start: 150`
* *Risk/State:* State Mutation `state_mutation: 1573`, Commented-Out Code `dead_code: 40`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.329
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000482
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `editor/js/libs/esprima.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.827)
- **Top Global Matches:** file_cluster_4: 6.827, file_cluster_6: 11.233, file_cluster_15: 11.65
- **Magnitude:** 5786.38 | **LOC:** 6401 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.183; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.5%)
- **Documentation Coverage:** 98.7768% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseForStatement` **(I/O & Config Routines)** (Impact: 55.3)
    * *Intent:* // ECMA-262 13.7.4 The for Statement // ECMA-262 13.7.5 The for-in and for-of Statements
  * `isKeyword` **(Compute Cores)** (Impact: 55.1)
    * *Intent:* // ECMA-262 11.6.2.1 Keywords
  * `scanPunctuator` **(Compute Cores)** (Impact: 54.0)
    * *Intent:* // ECMA-262 11.7 Punctuators
  * `parseClassElement` **(Compute Cores)** (Impact: 50.7)
    * *Intent:* // ECMA-262 14.5 Class Definitions
  * `parseObjectProperty` **(Compute Cores)** (Impact: 45.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 862 instances
* *State Mutation (weighted view):* 3196
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1015`, Structural Keywords (return/def/void/export) `structural_boundaries: 1214`, Calls & Signatures With Arguments `args: 407`, Function Declarations `func_start: 298`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 1472`, Commented-Out Code `dead_code: 6`
* *Architecture:* Public / Exported Surface `api: 115`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 32`, Test Assertions `test: 80`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000361
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `manual/examples/resources/data/gpw/gpw_v4_basic_demographic_characteristics_rev10_a000_014bt_2010_cntm_1_deg.asc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `manual/examples/resources/data/gpw/gpw_v4_basic_demographic_characteristics_rev10_a000_014bt_2010_dens_1_deg.asc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `manual/examples/resources/data/gpw/gpw_v4_basic_demographic_characteristics_rev10_a000_014ft_2010_cntm_1_deg.asc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `manual/examples/resources/data/gpw/gpw_v4_basic_demographic_characteristics_rev10_a000_014ft_2010_dens_1_deg.asc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `manual/examples/resources/data/gpw/gpw_v4_basic_demographic_characteristics_rev10_a000_014mt_2010_cntm_1_deg.asc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `manual/examples/resources/data/gpw/gpw_v4_basic_demographic_characteristics_rev10_a000_014mt_2010_dens_1_deg.asc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `editor/js/libs/acorn/acorn.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.715)
- **Top Global Matches:** file_cluster_4: 6.715, file_cluster_6: 10.505, file_cluster_15: 12.049
- **Magnitude:** 3579.26 | **LOC:** 3236 | **CtrlFlow:** 36.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 0.183; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.8%), Guard Balance (formerly Safety Score) (83.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseObj` **(Compute Cores)** (Impact: 77.2)
    * *Intent:* // Parse an object literal or binding pattern.
  * `getTokenFromCode` **(Compute Cores)** (Impact: 71.2)
  * `parseStatement` **(Compute Cores)** (Impact: 65.6)
    * *Intent:* // Parse a single statement. // // If expecting a statement and finding a slash operator, parse a //...
  * `parseClass` **(Compute Cores)** (Impact: 47.0)
    * *Intent:* // Parse a class declaration or literal (depending on the // `isStatement` parameter).
  * `checkLVal` **(Compute Cores)** (Impact: 43.9)
    * *Intent:* // Verify that a node is an lval — something that can be assigned // to.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 596 instances
* *State Mutation (weighted view):* 1893
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 651`, Structural Keywords (return/def/void/export) `structural_boundaries: 602`, Calls & Signatures With Arguments `args: 186`, Function Declarations `func_start: 167`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 701`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* Public / Exported Surface `api: 47`, Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 34`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000361
  * `Imports (Out-Degree: 0):` expression, identifier, location, lval, node, options, parseutil, state...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/renderers/webgl/WebGLTextures.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.823)
- **Top Global Matches:** file_cluster_8: 6.823, file_cluster_6: 11.632, file_cluster_4: 20.034
- **Magnitude:** 3356.84 | **LOC:** 2447 | **CtrlFlow:** 40.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 0.204; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `WebGLTextures` **(Many-Argument Workhorses)** (Impact: 1592.7)
  * `uploadTexture` **(Many-Argument Workhorses)** (Impact: 220.0)
  * `getInternalFormat` **(Many-Argument Workhorses)** (Impact: 202.0)
  * `uploadCubeTexture` **(Many-Argument Workhorses)** (Impact: 117.8)
  * `setupRenderTarget` **(Compute Cores)** (Impact: 75.4)
    * *Intent:* // Set up GL resources for the render target
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 175 instances
* *State Mutation (weighted view):* 568
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 414`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 44`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 218`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.204
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.001406
  * `Imports (Out-Degree: 5):` constants.js, TextureUtils.js, ColorManagement.js, Vector2.js, utils.js
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `examples/jsm/loaders/EXRLoader.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.195)
- **Top Global Matches:** file_cluster_4: 6.195, file_cluster_6: 10.78, file_cluster_15: 11.461
- **Magnitude:** 3342.08 | **LOC:** 3434 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 80.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 0.418; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (88.7%), Guard Balance (formerly Safety Score) (81.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (53.3%), Connectivity (formerly Api Exposure) (31.2%)
- **Documentation Coverage:** 84.375% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 741.5)
    * *Intent:* /** * Parses the given EXR texture data. * */
  * `setupDecoder` **(Many-Argument Workhorses)** (Impact: 235.2)
  * `parseValue` **(Many-Argument Workhorses)** (Impact: 89.3)
  * `lossyDctDecode` **(Many-Argument Workhorses)** (Impact: 63.6)
  * `uncompressB44` **(Compute Cores)** (Impact: 55.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 423 instances
* *State Mutation (weighted view):* 1445
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 389`, Structural Keywords (return/def/void/export) `structural_boundaries: 290`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 80`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 599`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.418
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.003104
  * `Imports (Out-Degree: 3):` fflate.module.js, three
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/renderers/WebGLRenderer.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.327)
- **Top Global Matches:** file_cluster_4: 8.327, file_cluster_6: 8.521, file_cluster_15: 15.205
- **Magnitude:** 3164.26 | **LOC:** 3639 | **CtrlFlow:** 31.2% | **Authorship Centralization:** 42.1%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **37**; blast radius 0.197; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (89.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.5%)
- **Documentation Coverage:** 29.3578% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Many-Argument Workhorses)** (Impact: 891.9)
    * *Intent:* /** * Constructs a new WebGL renderer. * */
  * `setProgram` **(Many-Argument Workhorses)** (Impact: 374.1)
  * `copyTextureToTexture` **(Many-Argument Workhorses)** (Impact: 141.4)
    * *Intent:* /** * Copies data of the given source texture into a destination texture. * * When using render targ...
  * `renderBufferDirect` **(Many-Argument Workhorses)** (Impact: 108.5)
    * *Intent:* // Buffer rendering
  * `render` **(Many-Argument Workhorses)** (Impact: 94.2)
    * *Intent:* /** * Renders the given scene (or other type of 3D object) using the given camera. * * or to the can...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 225 instances
* *Async & Concurrency (weighted view):* 10
* *State Mutation (weighted view):* 828
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 372`, Structural Keywords (return/def/void/export) `structural_boundaries: 153`, Calls & Signatures With Arguments `args: 83`, Function Declarations `func_start: 77`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 378`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 31`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 78`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.197
  * `Betweenness (structural):` 1.5e-05 | `Closeness (structural):` 0.000542
  * `Imports (Out-Degree: 37):` constants.js, Color.js, ColorManagement.js, Frustum.js, Matrix4.js, Vector3.js, Vector4.js, utils.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `examples/jsm/loaders/VRMLLoader.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.325)
- **Top Global Matches:** file_cluster_6: 6.325, file_cluster_4: 12.385, file_cluster_8: 13.042
- **Magnitude:** 3156.34 | **LOC:** 3647 | **CtrlFlow:** 23.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 0.184; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (90.3%), Guard Balance (formerly Safety Score) (74.1%), Connectivity (formerly Api Exposure) (9.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (6.9%)
- **Documentation Coverage:** 92.0635% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 991.8)
    * *Intent:* /** * Parses the given VRML data and returns the resulting scene. * */
  * `buildNode` **(Compute Cores)** (Impact: 95.1)
    * *Intent:* // node builder
  * `buildIndexedFaceSetNode` **(Compute Cores)** (Impact: 80.9)
  * `buildElevationGridNode` **(Compute Cores)** (Impact: 77.6)
  * `buildExtrusionNode` **(Compute Cores)** (Impact: 70.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 356 instances
* *State Mutation (weighted view):* 1100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 458`, Structural Keywords (return/def/void/export) `structural_boundaries: 365`, Calls & Signatures With Arguments `args: 100`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 388`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.184
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000813
  * `Imports (Out-Degree: 2):` chevrotain.module.min.js, three
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `examples/jsm/libs/fflate.module.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.121)
- **Top Global Matches:** file_cluster_4: 7.121, file_cluster_15: 10.184, file_cluster_10: 10.65
- **Magnitude:** 3148.36 | **LOC:** 2673 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); blast radius 1.428; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (77.8%), Connectivity (formerly Api Exposure) (73.8%), Complexity Load (formerly Cognitive Load) (67.8%), Concurrency Surface (formerly Concurrency) (49.2%)
- **Documentation Coverage:** 53.6481% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `inflt` **(Many-Argument Workhorses)** (Impact: 136.5)
    * *Intent:* // expands raw DEFLATE data
  * `dflt` **(Many-Argument Workhorses)** (Impact: 104.2)
    * *Intent:* // compresses data into a raw DEFLATE buffer
  * `push` **(Compute Cores)** (Impact: 89.2)
    * *Intent:* /** * Pushes a chunk to be unzipped */
  * `wblk` **(Many-Argument Workhorses)** (Impact: 69.1)
    * *Intent:* // writes a block
  * `unzip` **(Many-Argument Workhorses)** (Impact: 60.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 436 instances
* *Async & Concurrency (weighted view):* 54
* *State Mutation (weighted view):* 1403
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 457`, Structural Keywords (return/def/void/export) `structural_boundaries: 657`, Calls & Signatures With Arguments `args: 238`, Function Declarations `func_start: 171`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 531`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 48`, Async & Concurrency `concurrency: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 67`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.428
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00588
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `examples/jsm/loaders/usd/USDComposer.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.378)
- **Top Global Matches:** file_cluster_8: 6.378, file_cluster_6: 11.676, file_cluster_4: 20.252
- **Magnitude:** 3005.46 | **LOC:** 4595 | **CtrlFlow:** 31.8% | **Authorship Centralization:** 48.1%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 0.255; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Complexity Load (formerly Cognitive Load) (70.8%), Guard Balance (formerly Safety Score) (69.1%), Connectivity (formerly Api Exposure) (24.2%)
- **Documentation Coverage:** 61.1111% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_buildGeometryWithSubsets` **(Many-Argument Workhorses)** (Impact: 184.6)
  * `applyTransform` **(Many-Argument Workhorses)** (Impact: 125.8)
    * *Intent:* /** * Apply USD transforms to a Three.js object. * Handles xformOpOrder with proper matrix compositi...
  * `_buildGeometry` **(Many-Argument Workhorses)** (Impact: 111.2)
  * `_buildHierarchy` **(Many-Argument Workhorses)** (Impact: 95.6)
    * *Intent:* /** * Build the scene hierarchy recursively. * Uses childrenByPath index for O(1) child lookup inste...
  * `_applyOpenPBRSurface` **(Many-Argument Workhorses)** (Impact: 73.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 384 instances
* *State Mutation (weighted view):* 1196
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 605`, Structural Keywords (return/def/void/export) `structural_boundaries: 282`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 428`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 75`, Documentation Blocks `doc: 25`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.255
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.00118
  * `Imports (Out-Degree: 1):` three
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `examples/jsm/loaders/GLTFLoader.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.23)
- **Top Global Matches:** file_cluster_4: 6.23, file_cluster_6: 10.185, file_cluster_15: 11.647
- **Magnitude:** 2866.06 | **LOC:** 4861 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 30.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **3**; blast radius 0.526; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (72.3%), Guard Balance (formerly Safety Score) (70.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (56.7%)
- **Documentation Coverage:** 54.6099% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 64.2)
    * *Intent:* /** * Parses the given glTF data and returns the resulting group. * */
  * `_createAnimationTracks` **(Many-Argument Workhorses)** (Impact: 56.6)
  * `loadMaterial` **(Compute Cores)** (Impact: 50.1)
    * *Intent:* /** * Specification: https://github.com/KhronosGroup/glTF/blob/master/specification/2.0/README.md#ma...
  * `loadMesh` **(Compute Cores)** (Impact: 49.5)
    * *Intent:* /** * Specification: https://github.com/KhronosGroup/glTF/blob/master/specification/2.0/README.md#me...
  * `getDependency` **(Compute Cores)** (Impact: 46.6)
    * *Intent:* /** * Requests the specified dependency asynchronously, with caching. * */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 61 instances
* *Amplified Cascading Flux:* 316 instances
* *Async & Concurrency (weighted view):* 400
* *State Mutation (weighted view):* 1061
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 440`, Structural Keywords (return/def/void/export) `structural_boundaries: 344`, Calls & Signatures With Arguments `args: 207`, Function Declarations `func_start: 129`, Class / Struct Declarations `class_start: 26`
* *Risk/State:* State Mutation `state_mutation: 429`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 12`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 95`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 58`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.526
  * `Betweenness (structural):` 1.1e-05 | `Closeness (structural):` 0.003302
  * `Imports (Out-Degree: 5):` BufferGeometryUtils.js, SkeletonUtils.js, three
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `examples/jsm/loaders/SVGLoader.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.044)
- **Top Global Matches:** file_cluster_6: 6.044, file_cluster_4: 11.644, file_cluster_8: 13.722
- **Magnitude:** 2862.08 | **LOC:** 3268 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 0.184; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (87.1%), Guard Balance (formerly Safety Score) (74.3%), Connectivity (formerly Api Exposure) (27.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (20.8%)
- **Documentation Coverage:** 76.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 480.1)
    * *Intent:* /** * Parses the given SVG data and returns the resulting data. * * SVG XML document. */
  * `pointsToStrokeWithBuffers` **(Many-Argument Workhorses)** (Impact: 313.6)
    * *Intent:* /** * Creates a stroke from an array of points. * */
  * `parsePathNode` **(Compute Cores)** (Impact: 146.9)
  * `createShapes` **(Compute Cores)** (Impact: 121.0)
    * *Intent:* /** * Creates from the given shape path and array of shapes. * */
  * `parseFloats` **(Many-Argument Workhorses)** (Impact: 96.2)
    * *Intent:* // from https://github.com/ppvg/svg-numbers (MIT License)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 318 instances
* *State Mutation (weighted view):* 993
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 354`, Structural Keywords (return/def/void/export) `structural_boundaries: 231`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 357`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.184
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000813
  * `Imports (Out-Degree: 1):` three
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `examples/jsm/loaders/FBXLoader.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.908)
- **Top Global Matches:** file_cluster_4: 5.908, file_cluster_6: 10.339, file_cluster_15: 11.554
- **Magnitude:** 2809.2 | **LOC:** 4463 | **CtrlFlow:** 24.9% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 0.184; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (74.8%), Complexity Load (formerly Cognitive Load) (72.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (41.6%), Connectivity (formerly Api Exposure) (14.9%)
- **Documentation Coverage:** 97.3684% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseParameters` **(Many-Argument Workhorses)** (Impact: 106.8)
    * *Intent:* // Parse FBX material and return parameters suitable for a three.js material // Also parse the textu...
  * `parseSubNode` **(Many-Argument Workhorses)** (Impact: 67.8)
  * `genFace` **(Many-Argument Workhorses)** (Impact: 54.3)
    * *Intent:* // Generate data for a single face in a geometry. If the face is a quad then split it into 2 tris
  * `parseProperty` **(Compute Cores)** (Impact: 50.2)
  * `createLight` **(Compute Cores)** (Impact: 38.6)
    * *Intent:* // Create a DirectionalLight, PointLight or SpotLight
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 413 instances
* *State Mutation (weighted view):* 1338
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 538`, Structural Keywords (return/def/void/export) `structural_boundaries: 296`, Calls & Signatures With Arguments `args: 163`, Function Declarations `func_start: 112`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 512`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.184
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.000813
  * `Imports (Out-Degree: 5):` NURBSCurve.js, fflate.module.js, three
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `examples/jsm/exporters/GLTFExporter.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.492)
- **Top Global Matches:** file_cluster_4: 6.492, file_cluster_6: 8.816, file_cluster_15: 13.104
- **Magnitude:** 2537.52 | **LOC:** 3739 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 0.202; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (75.3%), Complexity Load (formerly Cognitive Load) (68.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (37.5%)
- **Documentation Coverage:** 37.2093% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processMeshAsync` **(Compute Cores)** (Impact: 117.3)
    * *Intent:* /** * Process mesh */
  * `processBufferView` **(Many-Argument Workhorses)** (Impact: 98.0)
    * *Intent:* /** * Process and generate a BufferView */
  * `processImage` **(Many-Argument Workhorses)** (Impact: 59.3)
    * *Intent:* /** * Process image */
  * `processAccessor` **(Many-Argument Workhorses)** (Impact: 55.9)
    * *Intent:* /** * Process attribute to generate an accessor */
  * `processMaterialAsync` **(Compute Cores)** (Impact: 45.3)
    * *Intent:* /** * Process material */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 48 instances
* *Amplified Cascading Flux:* 307 instances
* *Async & Concurrency (weighted view):* 318
* *State Mutation (weighted view):* 1078
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 375`, Structural Keywords (return/def/void/export) `structural_boundaries: 233`, Calls & Signatures With Arguments `args: 109`, Function Declarations `func_start: 82`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* State Mutation `state_mutation: 464`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 78`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 58`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.202
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.000813
  * `Imports (Out-Degree: 2):` three
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `editor/js/libs/ternjs/infer.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.014)
- **Top Global Matches:** file_cluster_15: 8.014, file_cluster_10: 8.446, file_cluster_11: 9.276
- **Magnitude:** 2068.64 | **LOC:** 1636 | **CtrlFlow:** 37.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 0.339; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `similarType` **(Compute Cores)** (Impact: 55.5)
  * `canonicalType` **(Compute Cores)** (Impact: 42.6)
  * `maybeTagAsGeneric` **(Compute Cores)** (Impact: 28.8)
  * `makePredicate` **(Defensive Guards)** (Impact: 26.6)
  * `addType` **(Compute Cores)** (Impact: 23.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 232 instances
* *State Mutation (weighted view):* 759
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 414`, Structural Keywords (return/def/void/export) `structural_boundaries: 514`, Calls & Signatures With Arguments `args: 233`, Function Declarations `func_start: 195`
* *Risk/State:* State Mutation `state_mutation: 295`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 52`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Test Assertions `test: 4`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.339
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001083
  * `Imports (Out-Degree: 2):` def, signal, acorn, acorn_loose, walk
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `examples/jsm/loaders/collada/ColladaComposer.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.707)
- **Top Global Matches:** file_cluster_4: 5.707, file_cluster_6: 9.232, file_cluster_15: 11.934
- **Magnitude:** 1998.42 | **LOC:** 3045 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 0.233; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (77.1%), Guard Balance (formerly Safety Score) (72.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (34.8%), Connectivity (formerly Api Exposure) (25.4%)
- **Documentation Coverage:** 98.1481% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `buildMaterial` **(Compute Cores)** (Impact: 108.0)
  * `buildGeometryType` **(Many-Argument Workhorses)** (Impact: 94.0)
  * `buildGeometryData` **(Many-Argument Workhorses)** (Impact: 70.5)
  * `setJointValue` **(Many-Argument Workhorses)** (Impact: 40.9)
  * `buildObjects` **(Many-Argument Workhorses)** (Impact: 39.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 272 instances
* *State Mutation (weighted view):* 865
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 376`, Structural Keywords (return/def/void/export) `structural_boundaries: 255`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 80`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 321`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000903
  * `Imports (Out-Degree: 2):` ColladaParser.js, three
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `examples/webgpu_lines_fat_raycasting.html` (HTML) | Magnitude: 154.32 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 238), State Mutation (state_mutation: 77), Variable Declarations (core_var_decl: 51), snake_case Names (design_snake_case: 40)
- `examples/webxr_ar_hittest.html` (HTML) | Magnitude: 73.24 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 104), Variable Declarations (core_var_decl: 29), State Mutation (state_mutation: 27), snake_case Names (design_snake_case: 21)
- `examples/webgpu_water.html` (HTML) | Magnitude: 67.28 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 170), State Mutation (state_mutation: 48), Variable Declarations (core_var_decl: 39), snake_case Names (design_snake_case: 25)
- `editor/js/Sidebar.Geometry.ShapeGeometry.js` (JAVASCRIPT) | Magnitude: 21.22 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 35), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 5)
- `examples/webgl_geometry_extrude_splines.html` (HTML) | Magnitude: 72.56 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 220), Variable Declarations (core_var_decl: 46), State Mutation (state_mutation: 45), snake_case Names (design_snake_case: 34)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `.github/workflows/report-size.yml` (YAML) | Magnitude: 17.02 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 222), Global State (globals: 157), Print / Console Output (debug_prints: 61), Variable Declarations (core_var_decl: 53)
- `editor/js/commands/RemoveScriptCommand.js` (JAVASCRIPT) | Magnitude: 49.32 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 37), State Mutation (state_mutation: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 6)
- `editor/js/commands/SetScriptValueCommand.js` (JAVASCRIPT) | Magnitude: 54.66 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 39), State Mutation (state_mutation: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 7)
- `editor/js/Config.js` (JAVASCRIPT) | Magnitude: 32.46 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 45), Global State (globals: 6), Variable Declarations (core_var_decl: 6), Branches & Conditionals (branch: 5)
- `editor/js/commands/SetValueCommand.js` (JAVASCRIPT) | Magnitude: 49.0 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 36), State Mutation (state_mutation: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `manual/zh/transparency.html` (HTML) | Magnitude: 131.48 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 137), Decorators, Annotations & Attributes (decorators: 123), Variable Declarations (core_var_decl: 113), snake_case Names (design_snake_case: 112)
- `manual/ru/responsive.html` (HTML) | Magnitude: 73.4 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Decorators, Annotations & Attributes (decorators: 99), Structural Keywords (return/def/void/export) (structural_boundaries: 84), Variable Declarations (core_var_decl: 76), snake_case Names (design_snake_case: 73)
- `examples/webgl_postprocessing_smaa.html` (HTML) | Magnitude: 40.12 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 93), Variable Declarations (core_var_decl: 31), snake_case Names (design_snake_case: 27), State Mutation (state_mutation: 22)
- `examples/webgl_materials_texture_filters.html` (HTML) | Magnitude: 72.42 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 158), State Mutation (state_mutation: 56), Variable Declarations (core_var_decl: 54), snake_case Names (design_snake_case: 32)
- `manual/ru/scenegraph.html` (HTML) | Magnitude: 100.31 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Decorators, Annotations & Attributes (decorators: 182), Variable Declarations (core_var_decl: 128), snake_case Names (design_snake_case: 113), Structural Keywords (return/def/void/export) (structural_boundaries: 99)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `examples/webgpu_tsl_galaxy.html` (HTML) | Magnitude: 30.32 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 98), Variable Declarations (core_var_decl: 30), snake_case Names (design_snake_case: 24), State Mutation (state_mutation: 22)
- `examples/webgpu_backdrop.html` (HTML) | Magnitude: 45.7 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 112), Variable Declarations (core_var_decl: 31), snake_case Names (design_snake_case: 30), State Mutation (state_mutation: 29)
- `examples/webgl_multiple_scenes_comparison.html` (HTML) | Magnitude: 49.16 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 110), Variable Declarations (core_var_decl: 23), State Mutation (state_mutation: 21), Global State (globals: 21)
- `examples/webgpu_volume_perlin.html` (HTML) | Magnitude: 51.86 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 105), Variable Declarations (core_var_decl: 32), snake_case Names (design_snake_case: 29), State Mutation (state_mutation: 28)
- `examples/webgpu_mrt_mask.html` (HTML) | Magnitude: 44.62 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 118), Variable Declarations (core_var_decl: 35), snake_case Names (design_snake_case: 30), State Mutation (state_mutation: 28)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/textures/CompressedArrayTexture.js` (JAVASCRIPT) | Magnitude: 17.76 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 13), Documentation Blocks (doc: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6), State Mutation (state_mutation: 6)
- `examples/webxr_vr_handinput_cubes.html` (HTML) | Magnitude: 108.38 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 191), State Mutation (state_mutation: 60), Variable Declarations (core_var_decl: 56), snake_case Names (design_snake_case: 40)
- `src/nodes/display/ScreenNode.js` (JAVASCRIPT) | Magnitude: 111.94 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Branches & Conditionals (branch: 21), Variable Declarations (core_var_decl: 21)
- `examples/webgl_geometry_terrain.html` (HTML) | Magnitude: 118.78 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 146), State Mutation (state_mutation: 52), Variable Declarations (core_var_decl: 44), snake_case Names (design_snake_case: 40)
- `src/helpers/AxesHelper.js` (JAVASCRIPT) | Magnitude: 17.0 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/renderers/webgpu/nodes/StandardNodeLibrary.js` (JAVASCRIPT) | Magnitude: 5.4 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Imports & Includes (import: 26), Commented-Out Code (dead_code: 4)
- `src/Three.WebGPU.js` (JAVASCRIPT) | Magnitude: 49.72 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 36), Public / Exported Surface (api: 34), Imports & Includes (import: 34), Branches & Conditionals (branch: 28)
- `src/renderers/webgpu/nodes/BasicNodeLibrary.js` (JAVASCRIPT) | Magnitude: 4.88 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Imports & Includes (import: 13), Public / Exported Surface (api: 2)
- `src/nodes/functions/BSDF/BRDF_GGX.js` (JAVASCRIPT) | Magnitude: 30.74 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 25), Variable Declarations (core_var_decl: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 14), camelCase Names (design_camel_case: 11)
- `src/Three.WebGPU.Nodes.js` (JAVASCRIPT) | Magnitude: 43.6 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 30), Public / Exported Surface (api: 28), Imports & Includes (import: 28), Branches & Conditionals (branch: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `examples/webgl_geometry_spline_editor.html` (HTML) | Magnitude: 177.0 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 272), State Mutation (state_mutation: 85), Variable Declarations (core_var_decl: 55), snake_case Names (design_snake_case: 46)
- `examples/webgl_postprocessing_glitch.html` (HTML) | Magnitude: 41.78 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 101), Variable Declarations (core_var_decl: 30), snake_case Names (design_snake_case: 26), State Mutation (state_mutation: 23)
- `examples/jsm/effects/ParallaxBarrierEffect.js` (JAVASCRIPT) | Magnitude: 33.38 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 68), Variable Declarations (core_var_decl: 13), Public / Exported Surface (api: 5), State Mutation (state_mutation: 5)
- `examples/jsm/postprocessing/MaskPass.js` (JAVASCRIPT) | Magnitude: 46.34 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 51), State Mutation (state_mutation: 12), Documentation Blocks (doc: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 9)
- `examples/webgl_loader_stl.html` (HTML) | Magnitude: 75.8 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 132), State Mutation (state_mutation: 56), Variable Declarations (core_var_decl: 29), snake_case Names (design_snake_case: 25)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `examples/jsm/inspector/RendererInspector.js` (JAVASCRIPT) | Magnitude: 306.56 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 224), State Mutation (state_mutation: 73), Branches & Conditionals (branch: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 34)
- `examples/physics_rapier_vehicle_controller.html` (HTML) | Magnitude: 197.98 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 238), State Mutation (state_mutation: 70), Variable Declarations (core_var_decl: 60), snake_case Names (design_snake_case: 35)
- `editor/js/Sidebar.Material.MapProperty.js` (JAVASCRIPT) | Magnitude: 182.72 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 126), State Mutation (state_mutation: 28), Variable Declarations (core_var_decl: 26), Branches & Conditionals (branch: 24)
- `editor/js/libs/codemirror/addon/tern.js` (JAVASCRIPT) | Magnitude: 988.42 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 603), Structural Keywords (return/def/void/export) (structural_boundaries: 171), Branches & Conditionals (branch: 164), Variable Declarations (core_var_decl: 142)
- `src/renderers/webgl/WebGLClipping.js` (JAVASCRIPT) | Magnitude: 183.48 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 89), State Mutation (state_mutation: 38), Variable Declarations (core_var_decl: 30), camelCase Names (design_camel_case: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `test/e2e/puppeteer.js` (JAVASCRIPT) | Magnitude: 314.28 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 298), Structural Keywords (return/def/void/export) (structural_boundaries: 74), Variable Declarations (core_var_decl: 64), Async & Concurrency (concurrency: 53)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `manual/ko/responsive.html` (HTML) | Magnitude: 73.36 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Decorators, Annotations & Attributes (decorators: 107), Variable Declarations (core_var_decl: 81), Structural Keywords (return/def/void/export) (structural_boundaries: 80), snake_case Names (design_snake_case: 78)
- `manual/fr/responsive.html` (HTML) | Magnitude: 80.14 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Decorators, Annotations & Attributes (decorators: 101), Structural Keywords (return/def/void/export) (structural_boundaries: 80), Variable Declarations (core_var_decl: 75), snake_case Names (design_snake_case: 72)
- `manual/zh/scenegraph.html` (HTML) | Magnitude: 106.26 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Decorators, Annotations & Attributes (decorators: 254), Variable Declarations (core_var_decl: 132), Structural Keywords (return/def/void/export) (structural_boundaries: 116), snake_case Names (design_snake_case: 114)
- `manual/zh/responsive.html` (HTML) | Magnitude: 73.24 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 207), Decorators, Annotations & Attributes (decorators: 91), Variable Declarations (core_var_decl: 85), snake_case Names (design_snake_case: 82)
- `manual/examples/offscreencanvas.html` (HTML) | Magnitude: 15.04 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Tab Indentation (indent_tabs: 18), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `utils/server.js` (JAVASCRIPT) | Magnitude: 32.84 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 143), Variable Declarations (core_var_decl: 42), snake_case Names (design_snake_case: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 19)
- `examples/jsm/math/Octree.js` (JAVASCRIPT) | Magnitude: 413.34 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 344), Variable Declarations (core_var_decl: 113), snake_case Names (design_snake_case: 99), State Mutation (state_mutation: 83)
- `src/renderers/webgpu/utils/WebGPUTimestampQueryPool.js` (JAVASCRIPT) | Magnitude: 115.6 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 150), State Mutation (state_mutation: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Branches & Conditionals (branch: 20)
- `src/renderers/common/RenderList.js` (JAVASCRIPT) | Magnitude: 232.54 | Delta: **0.131** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 122), State Mutation (state_mutation: 52), Branches & Conditionals (branch: 27), Documentation Blocks (doc: 24)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `examples/jsm/loaders/usd/USDComposer.js` -> Churn: **100.0%** | Cog Load: 70.7525% | Debt: 0.0%
- `src/renderers/common/Renderer.js` -> Churn: **94.1%** | Cog Load: 50.8141% | Debt: 8.434%
- `src/renderers/WebGLRenderer.js` -> Churn: **89.9%** | Cog Load: 50.2415% | Debt: 7.8039%
- `src/renderers/webgpu/utils/WebGPUTextureUtils.js` -> Churn: **69.1%** | Cog Load: 63.3495% | Debt: 8.8445%
- `src/loaders/ObjectLoader.js` -> Churn: **62.4%** | Cog Load: 87.1923% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `examples/jsm/loaders/VRMLLoader.js` -> **Michael Herzog** (100.0% isolated ownership) | Magnitude: 3156.34
- `examples/jsm/loaders/SVGLoader.js` -> **georgpukk** (100.0% isolated ownership) | Magnitude: 2862.08
- `examples/jsm/inspector/ui/Profiler.js` -> **sunag** (100.0% isolated ownership) | Magnitude: 1508.92
- `examples/jsm/loaders/VTKLoader.js` -> **mrdoob** (100.0% isolated ownership) | Magnitude: 1324.62
- `examples/jsm/loaders/3MFLoader.js` -> **mrdoob** (100.0% isolated ownership) | Magnitude: 1184.78

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/loaders/ObjectLoader.js` -> **Severity: 0.052** (Bridge: 0.0005 * Flux: 100.0%)
- `test/unit/utils/qunit-utils.js` -> **Severity: 0.043** (Bridge: 0.0004 * Flux: 100.0%)
- `src/nodes/tsl/TSLCore.js` -> **Severity: 0.04** (Bridge: 0.0004 * Flux: 100.0%)
- `src/materials/nodes/NodeMaterial.js` -> **Severity: 0.03** (Bridge: 0.0003 * Flux: 100.0%)
- `src/core/BufferGeometry.js` -> **Severity: 0.024** (Bridge: 0.0002 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/utils.js` -> **Severity: 9.05** (Embedded: 0.1416 * Error Risk: 63.9164%)
- `manual/resources/prettify.js` -> **Severity: 7.572** (Embedded: 0.1047 * Error Risk: 72.3017%)
- `src/math/Matrix4.js` -> **Severity: 7.136** (Embedded: 0.0849 * Error Risk: 84.019%)
- `manual/resources/lesson.js` -> **Severity: 6.898** (Embedded: 0.1047 * Error Risk: 65.8618%)
- `src/math/Quaternion.js` -> **Severity: 6.776** (Embedded: 0.0816 * Error Risk: 83.0372%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/nodes/tsl/TSLCore.js` -> **Severity: 881.657** (Blast Radius: 9.324 * Doc Risk: 94.5578%)
- `src/nodes/tsl/TSLBase.js` -> **Severity: 537.0** (Blast Radius: 5.37 * Doc Risk: 100.0%)
- `editor/js/libs/ui.js` -> **Severity: 508.8** (Blast Radius: 5.088 * Doc Risk: 100.0%)
- `manual/resources/prettify.js` -> **Severity: 481.962** (Blast Radius: 10.01 * Doc Risk: 48.1481%)
- `editor/js/Command.js` -> **Severity: 420.467** (Blast Radius: 6.307 * Doc Risk: 66.6667%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 833 literal sites + 5 sites through wrappers = 838
- **`panics_and_aborts`:** 563 literal sites + 7 sites through wrappers = 570

- `throwSyntaxError` (function, panics_and_aborts, primitive): 6 call sites in 1 files -- `examples/jsm/loaders/SVGLoader.js`
- `fail` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `examples/jsm/libs/opentype.module.js`
- `printBuffer` (function, debug_prints, primitive): 1 call sites in 1 files -- `examples/jsm/loaders/lwo/IFFParser.js`
- `warn` (function, debug_prints, primitive): 1 call sites in 1 files -- `examples/jsm/tsl/lighting/data/DirectionalLightDataNode.js`
- `warn` (function, debug_prints, primitive): 1 call sites in 1 files -- `examples/jsm/tsl/lighting/data/HemisphereLightDataNode.js`
- `warn` (function, debug_prints, primitive): 1 call sites in 1 files -- `examples/jsm/tsl/lighting/data/PointLightDataNode.js`
- `warn` (function, debug_prints, primitive): 1 call sites in 1 files -- `examples/jsm/tsl/lighting/data/SpotLightDataNode.js`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 81170 call pairs -- scoped 22.3%, unique 0.0%, ambiguous 19.1%, external 58.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 49070 | 32.0% | 0.0% | 31.6% | 36.4% |
| html | 32100 | 7.6% | 0.0% | 0.0% | 92.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1825 source files by call graph, 0 headers by include count, 945 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/math/Vector3.js` | 212 (+3 possible) | 214 | 198 |
| `src/core/BufferGeometry.js` | 142 (+11 possible) | 252 | 211 |
| `src/math/Color.js` | 138 (+2 possible) | 170 | 167 |
| `src/math/Vector2.js` | 134 (+4 possible) | 114 | 105 |
| `src/nodes/tsl/TSLCore.js` | 133 (+96 possible) | 98 | 226 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| https: | 6 | 7 | 0 |
| ws | 2 | 2 | 0 |
| @eslint/js | 1 | 1 | 0 |
| @rollup/plugin-node-resolve | 1 | 1 | 0 |
| @rollup/plugin-terser | 1 | 1 | 0 |
| eslint-config-mdcs | 1 | 1 | 0 |
| eslint-plugin-compat | 1 | 1 | 0 |
| eslint-plugin-html | 1 | 1 | 0 |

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
