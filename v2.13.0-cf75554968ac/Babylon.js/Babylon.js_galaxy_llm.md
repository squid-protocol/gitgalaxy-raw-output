# ARCHITECTURAL_BRIEF: Babylon.js
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/BabylonJS/Babylon.js.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 4618 analyzed artifact(s), 579008 LOC.
- **Load-bearing artifact:** `packages/dev/core/src/types.ts` -- 1035 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `packages/tools/nodeEditor/src/blockTools.ts` -- pulls in 117 dependencies, the widest assembly point in the scan.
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
| Total Artifacts | 6919 |
| Analyzed Artifacts (Scanned) | 4618 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 2301 |
| Total LOC | 579008 |
| Volatility Index | 0.009 |
| % Scanned of codebase = | 66.7% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5645 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1393 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 38.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 6.2063 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 324 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 3434 | 514759 | 74.4% |
| XML | 413 | 92 | 8.9% |
| JSON | 212 | 3743 | 4.6% |
| MARKDOWN | 170 | 0 | 3.7% |
| CSS | 142 | 18752 | 3.1% |
| JAVASCRIPT | 137 | 39717 | 3.0% |
| PLAINTEXT | 78 | 1 | 1.7% |
| HTML | 30 | 1906 | 0.6% |
| YAML | 2 | 38 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 4605 |
| utf-8 | bom | 12 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 28%, Large Core Modules (3) 20%, Declarative / Non-Code 11%, State Mutators Files 10%, Callbacks & Closures Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 4267 | 92.4% |
| Unknown | 1 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 247 | 5.3% |
| Static: Minified & Vendor Opaque Mass | 103 | 2.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 2301*

**Composition by Extension & Reason:**
- `.png`: 916x Excluded (Explicitly Denied Extension: '.png'), 1x Excluded (Explicitly Denied Extension: '.PNG')
- `.fx`: 721x Unsupported Format (.fx)
- `.ts`: 181x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 9x Excluded (ignored directory: Debug), 8x Excluded (ignored directory: OBJ)
- `.jpg`: 86x Excluded (Explicitly Denied Extension: '.jpg'), 1x Excluded (Explicitly Denied Extension: '.JPG')
- `.json`: 34x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Excluded (ignored directory: .vscode), 1x Excluded (Massive Static Asset Blob: 25562 LOC)
- `.ktx`: 38x Excluded (Binary Format Detected)
- `.dds`: 31x Excluded (Binary Format Detected)
- `no_extension`: 23x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable), 1x Excluded (ignored directory: logs)
- `.tsx`: 23x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: debug)
- `.wasm`: 23x Excluded (Binary Format Detected), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 21x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 10166 LOC)
- `.js`: 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 5x Excluded (Saturation: Line 1 exceeds 500 chars), 3x Excluded (Saturation: Line 2 exceeds 500 chars)
- `.gltf`: 13x Excluded (Explicitly Denied Extension: '.gltf')
- `.glsl`: 12x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yml`: 10x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 1153 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 19.2 | 7.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.9 | 37.6 | 52.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 2.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 16.3 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 32.7 | 33.1 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 14.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 44.9 | 19.6 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.9 | 0.1 | 0.1 | 0.1 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 98.5 | 17.7 | 22.4 | 22.4 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 30.9 | 3.3 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 3750 | 996 | 2 | `packages/dev/core/src/FlowGraph/Blocks/Data/Math/flowGraphMathBlocks.ts` |
| cleanup | 2531 | 749 | 2 | `packages/tools/viewer/src/viewer.ts` |
| guards | 22772 | 2067 | 13 | `packages/tools/viewer/src/viewer.ts` |
| danger | 10355 | 1729 | 6 | `packages/tools/babylonServer/public/gltf_validator.js` |
| concurrency | 10291 | 993 | 4 | `packages/tools/flowGraphEditor/test/playwright/flowGraphEditor.test.ts` |
| connectivity | 40930 | 3398 | 20 | `packages/dev/core/src/Maths/math.vector.ts` |
| io | 607 | 133 | 0 | `packages/dev/buildTools/src/generateDeclaration.ts` |
| crypto | 2 | 2 | 0 | `packages/tools/babylonServer/public/basis_encoder.js` |
| ipc | 104 | 22 | 0 | `packages/dev/core/src/Meshes/Compression/dracoCompressionWorker.ts` |
| time | 185 | 80 | 0 | `packages/tools/babylonServer/public/basis_encoder.js` |
| serialization | 475 | 145 | 0 | `packages/dev/serializers/test/integration/glTFSerializer.test.ts` |
| regex | 1693 | 298 | 0 | `packages/dev/buildTools/src/generateDeclaration.ts` |
| events | 733 | 253 | 0 | `packages/dev/sharedUiComponents/src/nodeGraphSystem/graphFrame.ts` |
| tests | 5931 | 132 | 0 | `packages/dev/core/test/unit/Math/babylon.math.vector.test.ts` |
| docs | 37581 | 2517 | 20 | `packages/tools/babylonServer/public/cannon.js` |
| debt | 1188 | 288 | 0 | `packages/tools/babylonServer/public/gltf_validator.js` |
| mutation | 166474 | 3108 | 84 | `packages/tools/babylonServer/public/gltf_validator.js` |
| dead_code | 2564 | 243 | 0 | `packages/tools/babylonServer/public/ammo.wasm.js` |
| credential | 135 | 14 | 0 | `packages/tools/babylonServer/public/ammo.wasm.js` |
| threat | 32 | 22 | 0 | `scripts/generateChangelog.js` |
| ml_ai | 4249 | 599 | 1 | `packages/dev/loaders/test/unit/Interactivity/interactivity.math nodes.test.ts` |
| ui | 21681 | 915 | 12 | `packages/dev/inspector/src/components/actionTabs/tabs/propertyGrids/materials/pbrMaterialPropertyGridComponent.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `packages/dev/buildTools/src/generateDeclaration.ts` (Hits: 22)
- `packages/tools/babylonServer/public/empty.html` (Hits: 21)
- `packages/tools/babylonServer/public/empty-preview.html` (Hits: 20)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **types.ts** (`packages/dev/core/src/types.ts`) — 1035 inbound connections
2. **scene.ts** (`packages/dev/core/src/scene.ts`) — 755 inbound connections
3. **math.vector.ts** (`packages/dev/core/src/Maths/math.vector.ts`) — 700 inbound connections
4. **observable.ts** (`packages/dev/core/src/Misc/observable.ts`) — 595 inbound connections
5. **typeStore.ts** (`packages/dev/core/src/Misc/typeStore.ts`) — 532 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **blockTools.ts** (`packages/tools/nodeEditor/src/blockTools.ts`) — 117 outbound dependencies
2. **propertyGridTabComponent.tsx** (`packages/dev/inspector/src/components/actionTabs/tabs/propertyGridTabComponent.tsx`) — 116 outbound dependencies
3. **index.ts** (`packages/dev/core/src/PostProcesses/index.ts`) — 102 outbound dependencies
4. **index.ts** (`packages/dev/inspector-v2/src/index.ts`) — 97 outbound dependencies
5. **index.ts** (`packages/dev/core/src/Misc/index.ts`) — 89 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `dartProgram` **(Compute Cores)** (@ `packages/tools/babylonServer/public/gltf_validator.js`) -> Impact: **4690.8** | LOC: 10996
- `LoadAssetContainer` **(Many-Argument Workhorses)** (@ `packages/dev/core/src/Loading/Plugins/babylonFileLoader.ts`) -> Impact: **457.2** | LOC: 620
- `attachControl` **(Many-Argument Workhorses)** (@ `packages/dev/core/src/Inputs/scene.inputManager.ts`) -> Impact: **434.3** | LOC: 546
  * *Intent:* /** * Attach events to the canvas (To handle actionManagers triggers and raise onPointerMove, onPointerDown and onPointerUp * @param attachUp - define...
- `_mergeCoroutine` **(Many-Argument Workhorses)** (@ `packages/dev/core/src/Meshes/mesh.vertexData.ts`) -> Impact: **429.1** | LOC: 436
  * *Intent:* /** * @internal */
- `GetBlockFromString` **(Many-Argument Workhorses)** (@ `packages/tools/nodeEditor/src/blockTools.ts`) -> Impact: **410.4** | LOC: 609
- `CreateV2Runner` **(Many-Argument Workhorses)** (@ `packages/tools/playground/src/tools/monaco/run/runner.ts`) -> Impact: **397.7** | LOC: 594
  * *Intent:* /** * @param manifest * @param opts * @param pipeline * @returns */
- `importMesh` **(Many-Argument Workhorses)** (@ `packages/dev/core/src/Loading/Plugins/babylonFileLoader.ts`) -> Impact: **381.3** | LOC: 366
- `CreateDecal` **(Many-Argument Workhorses)** (@ `packages/dev/core/src/Meshes/Builders/decalBuilder.ts`) -> Impact: **370.2** | LOC: 484
  * *Intent:* * * The parameter `normal` (Vector3, default `Vector3.Up`) sets the normal of the mesh where the decal is applied onto in World coordinates * * The pa...
- `ShowPickerDialogAsync` **(Many-Argument Workhorses)** (@ `packages/dev/gui/src/2D/controls/colorpicker.ts`) -> Impact: **353.5** | LOC: 1042
  * *Intent:* * This function expands the color picker by creating a color picker dialog with manual * color value input and the ability to save colors into an arra...
- `_createTextureBase` **(Many-Argument Workhorses)** (@ `packages/dev/core/src/Engines/abstractEngine.ts`) -> Impact: **296.4** | LOC: 239

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `packages/dev/core/src/Meshes` | 31 | 17937.1 | 34.56% | 0.26% |
| `packages/dev/core/src/Misc` | 83 | 15191.32 | 35.68% | 1.91% |
| `packages/dev/core/src/Engines` | 25 | 13961.32 | 20.59% | 6.1% |
| `packages/dev/core/src/Materials` | 46 | 11848.36 | 29.89% | 0.93% |
| `packages/dev/gui/src/2D/controls` | 26 | 10903.66 | 43.84% | 3.13% |
| `packages/dev/core/src/Particles` | 22 | 9629.28 | 32.93% | 3.68% |
| `packages/dev/core/src/Meshes/Builders` | 26 | 7758.78 | 51.71% | 0.43% |
| `packages/dev/core/src/Rendering` | 27 | 7471.28 | 31.7% | 2.7% |
| `packages/dev/core/src/Engines/WebGPU` | 31 | 7318.6 | 48.21% | 4.34% |
| `packages/dev/core/src/Maths` | 24 | 6951.76 | 17.83% | 7.9% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `packages/tools/babylonServer/public/ammo.wasm.js` -> **100.0%** Exposure
- `packages/dev/core/src/Actions/directAudioActions.ts` -> **100.0%** Exposure
- `packages/dev/core/src/Engines/ICanvas.ts` -> **100.0%** Exposure
- `packages/dev/core/src/LibDeclarations/webgl2.d.ts` -> **100.0%** Exposure
- `packages/dev/core/src/LibDeclarations/webgpu.d.ts` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `packages/tools/babylonServer/public/ammo.wasm.js` -> **100.0%** Exposure
- `packages/tools/babylonServer/public/audiov2-test.js` -> **100.0%** Exposure
- `packages/tools/babylonServer/public/cannon.js` -> **100.0%** Exposure
- `packages/tools/babylonServer/public/glslang/glslang.js` -> **100.0%** Exposure
- `packages/tools/babylonServer/public/gltf_validator.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `packages/tools/babylonServer/public/ammo.wasm.js` -> **1593** Orphaned Functions | **0** Duplicates
- `packages/tools/babylonServer/public/gltf_validator.js` -> **42** Orphaned Functions | **136** Duplicates
- `packages/dev/core/src/LibDeclarations/webgpu.d.ts` -> **50** Orphaned Functions | **54** Duplicates
- `packages/dev/loaders/src/glTF/2.0/Extensions/objectModelMapping.ts` -> **0** Orphaned Functions | **51** Duplicates
- `packages/dev/core/src/LibDeclarations/webxr.d.ts` -> **38** Orphaned Functions | **10** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `66` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `10885` packages imported that bypass the dependency whitelist.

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.085
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/dev/core/src/Meshes/mesh.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.821)
- **Top Global Matches:** file_cluster_4: 6.821, file_cluster_6: 9.92, file_cluster_12: 12.893
- **Magnitude:** 4753.56 | **LOC:** 5919 | **CtrlFlow:** 29.8% | **Authorship Centralization:** 37.5%
- **Blast Radius:** changing it is visible to **265** in-repo importer(s); it depends on **43**; blast radius 4.275; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.1%)
- **Documentation Coverage:** 4.5213% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Parse` **(Many-Argument Workhorses)** (Impact: 249.1)
    * *Intent:* /** * Returns a new Mesh object parsed from the source provided. * @param parsedMesh is the source *...
  * `render` **(Many-Argument Workhorses)** (Impact: 162.3)
    * *Intent:* /** * Triggers the draw call for the mesh. Usually, you don't need to call this method by your own b...
  * `_updateInstancedBuffers` **(Many-Argument Workhorses)** (Impact: 148.9)
    * *Intent:* /** * This method will also draw the instances if fillMode and effect are passed * @internal */
  * `_MergeMeshesCoroutine` **(Many-Argument Workhorses)** (Impact: 124.8)
  * `_copySource` **(Many-Argument Workhorses)** (Impact: 92.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 520 instances
* *Async & Concurrency (weighted view):* 80
* *State Mutation (weighted view):* 1688
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 902`, Structural Keywords (return/def/void/export) `structural_boundaries: 410`, Calls & Signatures With Arguments `args: 209`, Function Declarations `func_start: 195`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 42`, State Mutation `state_mutation: 648`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 284`, Async & Concurrency `concurrency: 20`, Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 282`, Immutability (const/readonly/final) `immutability_locks: 20`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.275
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.232186
  * `Imports (Out-Degree: 43):` animatable.interface, skeleton, buffer, camera, boundingSphere, constants, sceneLoaderFlags, drawWrapper...
  * `Imported By (In-Degree: 265):` (Excluded from Brief to save tokens)

### `packages/dev/core/src/Maths/math.vector.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.464)
- **Top Global Matches:** file_cluster_0: 8.464, file_cluster_15: 10.484, file_cluster_11: 11.025
- **Magnitude:** 3863.7 | **LOC:** 8881 | **CtrlFlow:** 8.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **700** in-repo importer(s); it depends on **13**; blast radius 17.006; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.5%)
- **Documentation Coverage:** 6.2128% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decompose` **(Many-Argument Workhorses)** (Impact: 65.0)
    * *Intent:* /** * Decomposes the current Matrix into a translation, rotation and scaling components * Example Pl...
  * `ProjectOnTriangleToRef` **(Many-Argument Workhorses)** (Impact: 41.4)
    * *Intent:* /** * Projects "vector" on the triangle determined by its extremities "p0", "p1" and "p2", stores th...
  * `PerspectiveFovRHToRef` **(Many-Argument Workhorses)** (Impact: 36.5)
    * *Intent:* /** * Stores a right-handed perspective projection into a given matrix * Example Playground - https:...
  * `PerspectiveFovLHToRef` **(Many-Argument Workhorses)** (Impact: 36.3)
    * *Intent:* /** * Stores a left-handed perspective projection into a given matrix * Example Playground - https:/...
  * `equals` **(Compute Cores)** (Impact: 32.8)
    * *Intent:* /** * Check equality between this matrix and a second one * @param value defines the second matrix t...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 223 instances
* *State Mutation (weighted view):* 1297
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 223`, Structural Keywords (return/def/void/export) `structural_boundaries: 828`, Calls & Signatures With Arguments `args: 594`, Function Declarations `func_start: 594`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 851`, Commented-Out Code `dead_code: 2`, Duplicated Logic `duplicate_logic: 44`
* *Architecture:* Public / Exported Surface `api: 622`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 590`, Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 17.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.284446
  * `Imports (Out-Degree: 13):` engineStore, performanceConfigurator, transformNode, arrayTools, typeStore, types, thinMath.matrix.functions, math.constants...
  * `Imported By (In-Degree: 700):` (Excluded from Brief to save tokens)

### `packages/dev/core/src/Engines/thinEngine.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.194)
- **Top Global Matches:** file_cluster_4: 6.194, file_cluster_12: 10.701, file_cluster_16: 11.766
- **Magnitude:** 3837.82 | **LOC:** 4665 | **CtrlFlow:** 29.9% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **38** in-repo importer(s); it depends on **40**; blast radius 0.694; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (78.6%), Guard Balance (formerly Safety Score) (68.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (58.0%)
- **Documentation Coverage:** 14.5658% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_getRGBABufferInternalSizedFormat` **(Many-Argument Workhorses)** (Impact: 205.1)
    * *Intent:* /** * @internal */
  * `_createInternalTexture` **(Many-Argument Workhorses)** (Impact: 142.2)
    * *Intent:* /** * Creates an internal texture without binding it to a framebuffer * @internal * @param size defi...
  * `constructor` **(Many-Argument Workhorses)** (Impact: 112.6)
    * *Intent:* /** * Creates a new engine * @param canvasOrContext defines the canvas or WebGL context to use for r...
  * `_initGLContext` **(I/O & Config Routines)** (Impact: 111.0)
  * `bindFramebuffer` **(Many-Argument Workhorses)** (Impact: 108.8)
    * *Intent:* /** * Binds the frame buffer to the specified texture. * @param rtWrapper The render target wrapper ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 374 instances
* *State Mutation (weighted view):* 1233
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 786`, Structural Keywords (return/def/void/export) `structural_boundaries: 545`, Calls & Signatures With Arguments `args: 189`, Function Declarations `func_start: 184`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, State Mutation `state_mutation: 485`, Commented-Out Code `dead_code: 7`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 174`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 179`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.694
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.173479
  * `Imports (Out-Degree: 40):` buffer, dataBuffer, hardwareTextureWrapper, internalTexture, renderTargetTexture, textureCreationOptions, thinTexture, videoTexture...
  * `Imported By (In-Degree: 38):` (Excluded from Brief to save tokens)

### `packages/dev/core/src/scene.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.742)
- **Top Global Matches:** file_cluster_0: 8.742, file_cluster_12: 9.404, file_cluster_4: 9.584
- **Magnitude:** 3829.24 | **LOC:** 6733 | **CtrlFlow:** 22.6% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **755** in-repo importer(s); it depends on **83**; blast radius 16.036; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (65.7%), Guard Balance (formerly Safety Score) (63.9%)
- **Documentation Coverage:** 5.5389% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_renderForCamera` **(Many-Argument Workhorses)** (Impact: 123.3)
    * *Intent:* /** * @internal */
  * `isReady` **(Compute Cores)** (Impact: 90.4)
    * *Intent:* /** * This function will check if the scene can be rendered (textures are loaded, shaders are compil...
  * `render` **(Many-Argument Workhorses)** (Impact: 86.4)
    * *Intent:* /** * Render the scene * @param updateCameras defines a boolean indicating if cameras must update ac...
  * `_renderWithFrameGraph` **(Many-Argument Workhorses)** (Impact: 80.3)
  * `freezeActiveMeshes` **(Many-Argument Workhorses)** (Impact: 71.5)
    * *Intent:* /** * Use this function to stop evaluating active meshes. The current list will be keep alive betwee...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 329 instances
* *Async & Concurrency (weighted view):* 120
* *State Mutation (weighted view):* 1143
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 688`, Structural Keywords (return/def/void/export) `structural_boundaries: 750`, Calls & Signatures With Arguments `args: 408`, Function Declarations `func_start: 348`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 485`
* *Architecture:* Public / Exported Surface `api: 541`, Async & Concurrency `concurrency: 90`, Imports & Includes `import: 83`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 550`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.036
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.302183
  * `Imports (Out-Degree: 83):` abstractActionManager, action, actionEvent, animatable.core, animatable.interface, animation, animationGroup, animationPropertiesOverride...
  * `Imported By (In-Degree: 755):` (Excluded from Brief to save tokens)

### `packages/dev/core/src/Engines/webgpuEngine.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.31)
- **Top Global Matches:** file_cluster_4: 8.31, file_cluster_12: 9.854, file_cluster_5: 10.679
- **Magnitude:** 3193.96 | **LOC:** 4190 | **CtrlFlow:** 27.3% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **34** in-repo importer(s); it depends on **83**; blast radius 0.589; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (77.6%), Connectivity (formerly Api Exposure) (68.4%)
- **Documentation Coverage:** 13.2308% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_startRenderTargetRenderPass` **(Many-Argument Workhorses)** (Impact: 207.1)
    * *Intent:* //------------------------------------------------------------------------------ // Render Pass //--...
  * `_draw` **(Many-Argument Workhorses)** (Impact: 117.0)
  * `createEffect` **(Many-Argument Workhorses)** (Impact: 96.2)
    * *Intent:* * Create a new effect (used to store vertex/fragment shaders) * @param baseName defines the base nam...
  * `_createInternalTexture` **(Many-Argument Workhorses)** (Impact: 78.1)
    * *Intent:* /** * Creates an internal texture without binding it to a framebuffer * @internal * @param size defi...
  * `createTexture` **(Many-Argument Workhorses)** (Impact: 77.0)
    * *Intent:* * @param scene needed for loading to the correct scene * @param samplingMode mode with should be use...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 271 instances
* *Async & Concurrency (weighted view):* 75
* *State Mutation (weighted view):* 935
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 617`, Structural Keywords (return/def/void/export) `structural_boundaries: 402`, Calls & Signatures With Arguments `args: 204`, Function Declarations `func_start: 179`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 86`, State Mutation `state_mutation: 393`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 170`, Async & Concurrency `concurrency: 30`, Imports & Includes `import: 83`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 102`, Documentation Blocks `doc: 206`, Immutability (const/readonly/final) `immutability_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.589
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.149392
  * `Imports (Out-Degree: 84):` audioEngine, buffer, buffer.align, dataBuffer, storageBuffer, computeEffect, baseTexture, externalTexture...
  * `Imported By (In-Degree: 34):` (Excluded from Brief to save tokens)

### `packages/dev/loaders/src/glTF/2.0/glTFLoader.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.032)
- **Top Global Matches:** file_cluster_4: 7.032, file_cluster_12: 10.176, file_cluster_16: 10.399
- **Magnitude:** 2489.0 | **LOC:** 3155 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **45** in-repo importer(s); it depends on **48**; blast radius 0.73; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (66.3%)
- **Documentation Coverage:** 38.0117% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_loadAsync` **(Many-Argument Workhorses)** (Impact: 74.1)
  * `loadNodeAsync` **(Many-Argument Workhorses)** (Impact: 58.2)
    * *Intent:* /** * Loads a glTF node. * @param context The context when loading the asset * @param node The glTF ...
  * `_loadAnimationChannelAsync` **(Many-Argument Workhorses)** (Impact: 54.8)
    * *Intent:* /** * @hidden * Loads a glTF animation channel. * @param context The context when loading the asset ...
  * `_loadMeshPrimitiveAsync` **(Many-Argument Workhorses)** (Impact: 44.3)
    * *Intent:* /** * @internal Define this method to modify the default behavior when loading data for mesh primiti...
  * `_loadAccessorAsync` **(Many-Argument Workhorses)** (Impact: 42.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 43 instances
* *Amplified Cascading Flux:* 207 instances
* *Async & Concurrency (weighted view):* 349
* *State Mutation (weighted view):* 732
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 400`, Structural Keywords (return/def/void/export) `structural_boundaries: 602`, Calls & Signatures With Arguments `args: 235`, Function Declarations `func_start: 119`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 318`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 64`, Async & Concurrency `concurrency: 134`, Imports & Includes `import: 50`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 77`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.73
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.015259
  * `Imports (Out-Degree: 47):` glTFFileLoader, objectModelMapping, glTFLoaderAnimation, glTFLoaderExtension, glTFLoaderExtensionRegistry, glTFLoaderInterfaces, materialLoadingAdapter, openpbrMaterialLoadingAdapter...
  * `Imported By (In-Degree: 45):` (Excluded from Brief to save tokens)

### `packages/dev/core/src/Meshes/mesh.vertexData.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.714)
- **Top Global Matches:** file_cluster_6: 9.714, file_cluster_8: 11.972, file_cluster_4: 16.526
- **Magnitude:** 2157.26 | **LOC:** 2429 | **CtrlFlow:** 36.0% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **71** in-repo importer(s); it depends on **13**; blast radius 1.186; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (86.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.0%)
- **Documentation Coverage:** 10.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_mergeCoroutine` **(Many-Argument Workhorses)** (Impact: 429.1)
    * *Intent:* /** * @internal */
  * `ComputeNormals` **(Many-Argument Workhorses)** (Impact: 119.6)
    * *Intent:* * @param normals an array of vertex normals, [...., x, y, z, ......] * @param options an object used...
  * `_applyToCoroutine` **(Many-Argument Workhorses)** (Impact: 86.2)
    * *Intent:* /** * @internal */
  * `_ComputeSides` **(Many-Argument Workhorses)** (Impact: 51.6)
    * *Intent:* /** * @internal */
  * `_ExtractFrom` **(Many-Argument Workhorses)** (Impact: 50.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 237 instances
* *State Mutation (weighted view):* 777
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 489`, Structural Keywords (return/def/void/export) `structural_boundaries: 116`, Calls & Signatures With Arguments `args: 83`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 54`, State Mutation `state_mutation: 303`, Commented-Out Code `dead_code: 2`
* *Architecture:* Public / Exported Surface `api: 68`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 94`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.186
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.18968
  * `Imports (Out-Degree: 13):` buffer, math.color, math.vector, geometry, mesh, coroutine, decorators, devTools...
  * `Imported By (In-Degree: 71):` (Excluded from Brief to save tokens)

### `packages/dev/loaders/src/glTF/1.0/glTFLoader.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.989)
- **Top Global Matches:** file_cluster_4: 6.989, file_cluster_6: 8.536, file_cluster_12: 13.486
- **Magnitude:** 1932.74 | **LOC:** 2355 | **CtrlFlow:** 26.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **34**; blast radius 0.16; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.4%), Guard Balance (formerly Safety Score) (70.2%)
- **Documentation Coverage:** 55.7692% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LoadMaterialAsync` **(Many-Argument Workhorses)** (Impact: 148.0)
    * *Intent:* // eslint-disable-next-line no-restricted-syntax
  * `ImportNode` **(Many-Argument Workhorses)** (Impact: 132.0)
    * *Intent:* /** * Imports a node * @param gltfRuntime * @param node * @param id * @returns the newly imported no...
  * `ImportMesh` **(Many-Argument Workhorses)** (Impact: 106.5)
    * *Intent:* /** * Imports a mesh and its geometries * @param gltfRuntime * @param node * @param meshes * @param ...
  * `OnBindShaderMaterial` **(Many-Argument Workhorses)** (Impact: 76.1)
    * *Intent:* /** * onBind shaderrs callback to set uniforms and matrices * @param mesh * @param gltfRuntime * @pa...
  * `ImportSkeleton` **(Many-Argument Workhorses)** (Impact: 62.0)
    * *Intent:* /** * Imports a skeleton * @param gltfRuntime * @param skins * @param mesh * @param newSkeleton * @r...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 212 instances
* *State Mutation (weighted view):* 664
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 343`, Structural Keywords (return/def/void/export) `structural_boundaries: 408`, Calls & Signatures With Arguments `args: 117`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 240`
* *Architecture:* Public / Exported Surface `api: 40`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 34`
* *Defense:* Documentation Blocks `doc: 43`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.16
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.008286
  * `Imports (Out-Degree: 35):` glTFFileLoader, glTFLoaderInterfaces, glTFLoaderUtils, animation, bone, skeleton, buffer, bufferUtils...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `packages/dev/core/src/Loading/Plugins/babylonFileLoader.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.997)
- **Top Global Matches:** file_cluster_6: 6.997, file_cluster_8: 12.247, file_cluster_4: 13.797
- **Magnitude:** 1920.0 | **LOC:** 1302 | **CtrlFlow:** 35.8% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **39**; blast radius 0.156; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (96.7%), Guard Balance (formerly Safety Score) (80.4%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LoadAssetContainer` **(Many-Argument Workhorses)** (Impact: 457.2)
  * `importMesh` **(Many-Argument Workhorses)** (Impact: 381.3)
  * `load` **(Many-Argument Workhorses)** (Impact: 135.8)
  * `LoadDetailLevels` **(Compute Cores)** (Impact: 22.5)
  * `getNodeById` **(Compute Cores)** (Impact: 20.3)
    * *Intent:* // Helper to get nodes by id more efficiently, building the nodeMap only on first access.
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 225 instances
* *Async & Concurrency (weighted view):* 73
* *State Mutation (weighted view):* 727
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 290`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 277`
* *Architecture:* Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.156
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.09735
  * `Imports (Out-Degree: 39):` actionManager, animationGroup, skeleton, camera, constants, sceneHelpers, light, sceneLoader...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/dev/gui/src/2D/controls/control.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.477)
- **Top Global Matches:** file_cluster_12: 7.477, file_cluster_15: 7.722, file_cluster_16: 8.252
- **Magnitude:** 1892.06 | **LOC:** 2895 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **57** in-repo importer(s); it depends on **26**; blast radius 0.809; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (85.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.6%)
- **Documentation Coverage:** 20.6897% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_processObservables` **(Many-Argument Workhorses)** (Impact: 62.8)
    * *Intent:* /** * @internal */
  * `_computeAlignment` **(Many-Argument Workhorses)** (Impact: 42.1)
    * *Intent:* /** * @internal */
  * `_onPointerUp` **(Many-Argument Workhorses)** (Impact: 38.4)
    * *Intent:* /** * @internal */
  * `_parseFromContent` **(Many-Argument Workhorses)** (Impact: 34.5)
    * *Intent:* /** * @internal */
  * `_onPointerPick` **(Many-Argument Workhorses)** (Impact: 27.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 179 instances
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 584
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 291`, Structural Keywords (return/def/void/export) `structural_boundaries: 310`, Calls & Signatures With Arguments `args: 218`, Function Declarations `func_start: 212`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 226`
* *Architecture:* Public / Exported Surface `api: 244`, Async & Concurrency `concurrency: 19`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 211`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.809
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.070552
  * `Imports (Out-Degree: 26):` advancedDynamicTexture, math2D, measure, style, valueAndUnit, container, focusableControl, BaseGradient...
  * `Imported By (In-Degree: 57):` (Excluded from Brief to save tokens)

### `packages/dev/core/src/Engines/abstractEngine.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.789)
- **Top Global Matches:** file_cluster_12: 8.789, file_cluster_5: 9.352, file_cluster_0: 10.619
- **Magnitude:** 1890.16 | **LOC:** 2848 | **CtrlFlow:** 26.1% | **Authorship Centralization:** 90.0%
- **Blast Radius:** changing it is visible to **222** in-repo importer(s); it depends on **52**; blast radius 6.993; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (98.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 5.8659% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_createTextureBase` **(Many-Argument Workhorses)** (Impact: 296.4)
  * `constructor` **(Defensive Guards)** (Impact: 52.2)
    * *Intent:* /** * Creates a new engine * @param antialias defines whether anti-aliasing should be enabled. If un...
  * `createTexture` **(Many-Argument Workhorses)** (Impact: 48.9)
    * *Intent:* * @param scene needed for loading to the correct scene * @param samplingMode mode with should be use...
  * `createEffect` **(Many-Argument Workhorses)** (Impact: 38.8)
    * *Intent:* * Create a new effect (used to store vertex/fragment shaders) * @param baseName defines the base nam...
  * `resize` **(Defensive Guards)** (Impact: 29.7)
    * *Intent:* /** * Resize the view according to the canvas' size * @param forceSetSize true to force setting the ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 106 instances
* *Async & Concurrency (weighted view):* 45
* *State Mutation (weighted view):* 353
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 303`, Structural Keywords (return/def/void/export) `structural_boundaries: 368`, Calls & Signatures With Arguments `args: 214`, Function Declarations `func_start: 189`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 141`
* *Architecture:* Public / Exported Surface `api: 257`, Async & Concurrency `concurrency: 35`, Imports & Includes `import: 52`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 299`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.993
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.240628
  * `Imports (Out-Degree: 52):` IAudioEngine, IAudioEngineOptions, dataBuffer, storageBuffer, loadingScreen, internalTextureLoader, hardwareTextureWrapper, internalTexture...
  * `Imported By (In-Degree: 222):` (Excluded from Brief to save tokens)

### `packages/dev/core/src/Engines/thinNativeEngine.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.763)
- **Top Global Matches:** file_cluster_12: 7.763, file_cluster_5: 9.218, file_cluster_4: 9.63
- **Magnitude:** 1851.32 | **LOC:** 2613 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **41**; blast radius 0.308; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (72.2%), Guard Balance (formerly Safety Score) (62.2%)
- **Documentation Coverage:** 56.2682% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createTexture` **(Many-Argument Workhorses)** (Impact: 216.1)
    * *Intent:* * @param scene needed for loading to the correct scene * @param samplingMode mode with should be use...
  * `_readTexturePixels` **(Many-Argument Workhorses)** (Impact: 71.6)
    * *Intent:* // eslint-disable-next-line @typescript-eslint/promise-function-async
  * `_createInternalTexture` **(Many-Argument Workhorses)** (Impact: 55.0)
    * *Intent:* /** @internal */
  * `_setTexture` **(Many-Argument Workhorses)** (Impact: 45.4)
    * *Intent:* // TODO: Refactor to share more logic with base Engine implementation. /** * @internal */
  * `_initializeNativeEngine` **(Compute Cores)** (Impact: 32.7)
    * *Intent:* ////////////////////////////////////////////////////////////////////// /** * Keeps as a separate fun...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 103 instances
* *Async & Concurrency (weighted view):* 34
* *State Mutation (weighted view):* 425
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 303`, Structural Keywords (return/def/void/export) `structural_boundaries: 341`, Calls & Signatures With Arguments `args: 187`, Function Declarations `func_start: 175`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 45`, State Mutation `state_mutation: 219`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 12`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 157`, Async & Concurrency `concurrency: 19`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 78`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.308
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.122282
  * `Imports (Out-Degree: 41):` buffer, buffer.align, buffer.nonFloatVertexBuffers, dataBuffer, timeToken, baseTexture, hardwareTextureWrapper, internalTexture...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `packages/dev/core/src/Materials/PBR/pbrBaseMaterial.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.442)
- **Top Global Matches:** file_cluster_6: 7.442, file_cluster_8: 10.573, file_cluster_4: 14.878
- **Magnitude:** 1830.1 | **LOC:** 2535 | **CtrlFlow:** 28.2% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **32** in-repo importer(s); it depends on **45**; blast radius 0.38; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.9%)
- **Documentation Coverage:** 8.6207% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bindForSubMesh` **(Many-Argument Workhorses)** (Impact: 229.6)
    * *Intent:* /** * Binds the submesh data. * @param world - The world matrix. * @param mesh - The BJS mesh. * @pa...
  * `_prepareDefines` **(Many-Argument Workhorses)** (Impact: 221.9)
  * `isReadyForSubMesh` **(Many-Argument Workhorses)** (Impact: 172.3)
    * *Intent:* /** * Specifies that the submesh is ready to be used. * @param mesh - BJS mesh. * @param subMesh - A...
  * `_prepareEffect` **(Many-Argument Workhorses)** (Impact: 125.3)
  * `getAnimatables` **(Compute Cores)** (Impact: 47.0)
    * *Intent:* /** * Returns the animatable textures. * If material have animatable metallic texture, then reflecti...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 153 instances
* *Async & Concurrency (weighted view):* 15
* *State Mutation (weighted view):* 510
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 303`, Structural Keywords (return/def/void/export) `structural_boundaries: 162`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 204`
* *Architecture:* Public / Exported Surface `api: 289`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 45`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 118`, Immutability (const/readonly/final) `immutability_locks: 15`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.38
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.113023
  * `Imports (Out-Degree: 41):` animatable.interface, buffer, constants, baseTexture, baseTexture.polynomial, renderTargetTexture, effect, imageProcessingConfiguration...
  * `Imported By (In-Degree: 32):` (Excluded from Brief to save tokens)

### `packages/dev/core/src/Meshes/abstractMesh.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.097)
- **Top Global Matches:** file_cluster_12: 8.097, file_cluster_0: 8.203, file_cluster_15: 8.299
- **Magnitude:** 1793.32 | **LOC:** 2829 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **271** in-repo importer(s); it depends on **42**; blast radius 5.478; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.8%)
- **Documentation Coverage:** 5.3672% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `intersects` **(Many-Argument Workhorses)** (Impact: 106.4)
    * *Intent:* /** * Checks if the passed Ray intersects with the mesh. A mesh triangle can be picked both from its...
  * `dispose` **(Many-Argument Workhorses)** (Impact: 66.0)
    * *Intent:* /** * Releases resources associated with this abstract mesh. * @param doNotRecurse Set to true to no...
  * `_getData` **(Many-Argument Workhorses)** (Impact: 59.4)
    * *Intent:* /** @internal */
  * `getClosestFacetAtLocalCoordinates` **(Many-Argument Workhorses)** (Impact: 37.2)
    * *Intent:* /** * Returns the closest mesh facet index at (x,y,z) local coordinates, null if not found * @param ...
  * `updateFacetData` **(I/O & Config Routines)** (Impact: 34.6)
    * *Intent:* /** * Updates the mesh facetData arrays and the internal partitioning when the mesh is morphed or up...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 164 instances
* *Async & Concurrency (weighted view):* 23
* *State Mutation (weighted view):* 554
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 265`, Structural Keywords (return/def/void/export) `structural_boundaries: 300`, Calls & Signatures With Arguments `args: 192`, Function Declarations `func_start: 183`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 226`
* *Architecture:* Public / Exported Surface `api: 275`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 228`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 5.478
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.24151
  * `Imports (Out-Degree: 43):` abstractActionManager, bakedVertexAnimationManager, skeleton, buffer, camera, collider, intersectionInfo, meshCollisionData...
  * `Imported By (In-Degree: 271):` (Excluded from Brief to save tokens)

### `packages/dev/core/src/Meshes/GaussianSplatting/gaussianSplattingMeshBase.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.181)
- **Top Global Matches:** file_cluster_4: 6.181, file_cluster_12: 10.351, file_cluster_6: 11.397
- **Magnitude:** 1743.3 | **LOC:** 2398 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **23**; blast radius 0.119; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.7%), Concurrency Surface (formerly Concurrency) (62.2%)
- **Documentation Coverage:** 23.4783% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_ValueNameToEnum` **(Compute Cores)** (Impact: 136.2)
  * `_GetSplat` **(Many-Argument Workhorses)** (Impact: 104.8)
  * `_updateData` **(Many-Argument Workhorses)** (Impact: 83.3)
  * `_postToWorker` **(Compute Cores)** (Impact: 50.6)
    * *Intent:* /** @internal */
  * `_GetCompressedChunks` **(Many-Argument Workhorses)** (Impact: 49.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 187 instances
* *Async & Concurrency (weighted view):* 55
* *State Mutation (weighted view):* 658
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 373`, Structural Keywords (return/def/void/export) `structural_boundaries: 322`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 76`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, State Mutation `state_mutation: 284`
* *Architecture:* Public / Exported Surface `api: 48`, Async & Concurrency `concurrency: 25`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 74`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.119
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.117183
  * `Imports (Out-Degree: 24):` abstractMesh, mesh, mesh.vertexData, subMesh, camera, nativeInterfaces, constants, engineStore...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `packages/dev/core/src/Particles/thinParticleSystem.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.62)
- **Top Global Matches:** file_cluster_4: 5.62, file_cluster_12: 9.08, file_cluster_15: 9.618
- **Magnitude:** 1726.68 | **LOC:** 2435 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **35**; blast radius 0.533; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (71.2%), Guard Balance (formerly Safety Score) (70.5%)
- **Documentation Coverage:** 8.2418% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_appendParticleVertex` **(Many-Argument Workhorses)** (Impact: 62.1)
    * *Intent:* /** * @internal (for internal use only) */
  * `constructor` **(Many-Argument Workhorses)** (Impact: 61.7)
    * *Intent:* /** * Instantiates a particle system. * Particles are often small sprites used to simulate hard-to-r...
  * `_render` **(Many-Argument Workhorses)** (Impact: 58.8)
  * `animate` **(Compute Cores)** (Impact: 43.6)
    * *Intent:* /** * Animates the particle system for the current frame by emitting new particles and or animating ...
  * `fillDefines` **(Many-Argument Workhorses)** (Impact: 40.5)
    * *Intent:* /** * Fill the defines array according to the current settings of the particle system * @param defin...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 223 instances
* *Async & Concurrency (weighted view):* 59
* *State Mutation (weighted view):* 739
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 280`, Structural Keywords (return/def/void/export) `structural_boundaries: 202`, Calls & Signatures With Arguments `args: 117`, Function Declarations `func_start: 100`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 293`
* *Architecture:* Public / Exported Surface `api: 120`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 119`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.533
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.104461
  * `Imports (Out-Degree: 32):` animatable.interface, buffer, dataBuffer, engine.alpha, abstractEngine, constants, engineStore, thinEngine...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `packages/dev/core/src/Particles/solidParticleSystem.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.099)
- **Top Global Matches:** file_cluster_4: 7.099, file_cluster_12: 11.13, file_cluster_6: 11.188
- **Magnitude:** 1709.66 | **LOC:** 2184 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **21**; blast radius 0.128; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (52.1%)
- **Documentation Coverage:** 3.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setParticles` **(Many-Argument Workhorses)** (Impact: 223.3)
    * *Intent:* /** * Sets all the particles : this method actually really updates the mesh according to the particl...
  * `_meshBuilder` **(Many-Argument Workhorses)** (Impact: 122.2)
    * *Intent:* * @param indices the indices array to be updated * @param meshUV the shape uv array * @param uvs the...
  * `constructor` **(Many-Argument Workhorses)** (Impact: 78.5)
    * *Intent:* * @param options.updatable * @param options.isPickable * @param options.enableDepthSort * @param opt...
  * `digest` **(Many-Argument Workhorses)** (Impact: 62.2)
    * *Intent:* * Thus the particles generated from `digest()` have their property `position` set yet. * @param mesh...
  * `_insertNewParticle` **(Many-Argument Workhorses)** (Impact: 41.5)
    * *Intent:* * @param idx particle index in the particles array * @param i particle index in its shape * @param m...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 231 instances
* *State Mutation (weighted view):* 784
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 270`, Structural Keywords (return/def/void/export) `structural_boundaries: 107`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 36`, State Mutation `state_mutation: 322`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 66`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 79`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.128
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.145073
  * `Imports (Out-Degree: 21):` buffer, targetCamera, pickingInfo, boundingInfo, engineStore, pbrMaterial, material, multiMaterial...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `packages/dev/core/src/Materials/PBR/openpbrMaterial.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.292)
- **Top Global Matches:** file_cluster_4: 7.292, file_cluster_6: 10.901, file_cluster_12: 12.232
- **Magnitude:** 1665.78 | **LOC:** 3075 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **30** in-repo importer(s); it depends on **44**; blast radius 0.353; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (70.5%), Guard Balance (formerly Safety Score) (63.0%)
- **Documentation Coverage:** 13.1313% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_prepareDefines` **(Many-Argument Workhorses)** (Impact: 168.8)
  * `_prepareEffect` **(Many-Argument Workhorses)** (Impact: 131.8)
  * `isReadyForSubMesh` **(Many-Argument Workhorses)** (Impact: 118.0)
    * *Intent:* /** * Specifies that the submesh is ready to be used. * @param mesh - BJS mesh. * @param subMesh - A...
  * `bindForSubMesh` **(Many-Argument Workhorses)** (Impact: 109.9)
    * *Intent:* /** * Binds the submesh data. * @param world - The world matrix. * @param mesh - The BJS mesh. * @pa...
  * `constructor` **(Many-Argument Workhorses)** (Impact: 59.7)
    * *Intent:* /** * Instantiates a new OpenPBRMaterial instance. * * @param name The material name * @param scene ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 137 instances
* *Async & Concurrency (weighted view):* 15
* *State Mutation (weighted view):* 485
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 229`, Structural Keywords (return/def/void/export) `structural_boundaries: 170`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 211`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 348`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 260`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.353
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.120573
  * `Imports (Out-Degree: 39):` animatable.interface, buffer, constants, engine, baseTexture, effect, material, uniformBuffer...
  * `Imported By (In-Degree: 30):` (Excluded from Brief to save tokens)

### `packages/dev/core/src/Physics/v2/Plugins/havokPlugin.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.24)
- **Top Global Matches:** file_cluster_4: 7.24, file_cluster_12: 7.673, file_cluster_15: 9.901
- **Magnitude:** 1657.9 | **LOC:** 3046 | **CtrlFlow:** 25.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **23**; blast radius 0.175; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.9%), Connectivity (formerly Api Exposure) (52.9%)
- **Documentation Coverage:** 11.6379% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `initConstraint` **(Many-Argument Workhorses)** (Impact: 113.9)
    * *Intent:* // constraint /** * Initializes a physics constraint with the given parameters. * * @param constrain...
  * `initShape` **(Many-Argument Workhorses)** (Impact: 77.3)
    * *Intent:* /** * Initializes a physics shape with the given type and parameters. * @param shape - The physics s...
  * `raycast` **(Many-Argument Workhorses)** (Impact: 54.5)
    * *Intent:* /** * Performs a raycast from a given start point to a given end point and stores the result in a gi...
  * `setPhysicsBodyTransformation` **(Many-Argument Workhorses)** (Impact: 34.4)
    * *Intent:* /** * Sets the transformation of the given physics body to the given transform node. * @param body T...
  * `executeStep` **(Compute Cores)** (Impact: 29.9)
    * *Intent:* /** * Executes a single step of the physics engine. * * @param delta The time delta in seconds since...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 94 instances
* *Async & Concurrency (weighted view):* 20
* *State Mutation (weighted view):* 344
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 414`, Structural Keywords (return/def/void/export) `structural_boundaries: 312`, Calls & Signatures With Arguments `args: 147`, Function Declarations `func_start: 133`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 36`, State Mutation `state_mutation: 156`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 121`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Documentation Blocks `doc: 131`, Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.175
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0844
  * `Imports (Out-Degree: 23):` buffer, boundingBox, floatingOriginMatrixOverrides, math.vector, instancedMesh, mesh, transformNode, arrayTools...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `packages/dev/core/src/Particles/gpuParticleSystem.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.321)
- **Top Global Matches:** file_cluster_4: 7.321, file_cluster_12: 9.395, file_cluster_5: 10.446
- **Magnitude:** 1647.72 | **LOC:** 2310 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **39**; blast radius 0.229; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.5%), Concurrency Surface (formerly Concurrency) (58.4%)
- **Documentation Coverage:** 11.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `render` **(Many-Argument Workhorses)** (Impact: 69.5)
    * *Intent:* /** * Renders the particle system in its current state * @param preWarm defines if the system should...
  * `_initialize` **(Many-Argument Workhorses)** (Impact: 55.0)
  * `_render` **(Many-Argument Workhorses)** (Impact: 52.6)
  * `constructor` **(Many-Argument Workhorses)** (Impact: 42.8)
    * *Intent:* /** * Instantiates a GPU particle system. * Particles are often small sprites used to simulate hard-...
  * `fillDefines` **(Many-Argument Workhorses)** (Impact: 40.8)
    * *Intent:* /** * Fill the defines array according to the current settings of the particle system * @param defin...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 227 instances
* *Async & Concurrency (weighted view):* 44
* *State Mutation (weighted view):* 770
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 246`, Structural Keywords (return/def/void/export) `structural_boundaries: 178`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 96`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 316`
* *Architecture:* Public / Exported Surface `api: 100`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 97`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.229
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.117035
  * `Imports (Out-Degree: 38):` animatable.interface, buffer, dataBuffer, engine.transformFeedback, abstractEngine, constants, engine, engineStore...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `packages/dev/core/src/Lights/Shadows/shadowGenerator.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.202)
- **Top Global Matches:** file_cluster_4: 6.202, file_cluster_12: 9.541, file_cluster_16: 10.847
- **Magnitude:** 1628.2 | **LOC:** 2326 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **38**; blast radius 0.332; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.6%), Connectivity (formerly Api Exposure) (55.7%)
- **Documentation Coverage:** 9.0395% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `isReady` **(Many-Argument Workhorses)** (Impact: 136.8)
    * *Intent:* /** * Determine whether the shadow generator is ready or not (mainly all effects and related post pr...
  * `_renderSubMeshForShadowMap` **(Many-Argument Workhorses)** (Impact: 87.5)
  * `Parse` **(Many-Argument Workhorses)** (Impact: 82.9)
    * *Intent:* /** * Parses a serialized ShadowGenerator and returns a new ShadowGenerator. * @param parsedShadowGe...
  * `_initializeShadowMap` **(I/O & Config Routines)** (Impact: 42.1)
  * `prepareDefines` **(Compute Cores)** (Impact: 38.3)
    * *Intent:* /** * Prepare all the defines in a material relying on a shadow map at the specified light index. * ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 189 instances
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 616
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 313`, Structural Keywords (return/def/void/export) `structural_boundaries: 204`, Calls & Signatures With Arguments `args: 114`, Function Declarations `func_start: 102`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 238`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 103`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 115`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.332
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.162173
  * `Imports (Out-Degree: 30):` buffer, camera, constants, light, shadowLight, baseTexture, renderTargetTexture, texture...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `packages/dev/core/src/Materials/materialHelper.functions.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.74)
- **Top Global Matches:** file_cluster_6: 6.74, file_cluster_4: 12.612, file_cluster_8: 13.732
- **Magnitude:** 1611.26 | **LOC:** 1570 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **57** in-repo importer(s); it depends on **25**; blast radius 0.583; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (84.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.8%)
- **Documentation Coverage:** 1.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PrepareDefinesForIBL` **(Many-Argument Workhorses)** (Impact: 88.4)
    * *Intent:* /** * Prepare defines relating to IBL logic. * @param scene The scene * @param reflectionTexture The...
  * `PrepareDefinesAndAttributesForMorphTargets` **(Many-Argument Workhorses)** (Impact: 76.6)
    * *Intent:* /** * Prepares the list of attributes and defines required for morph targets. * @param morphTargetMa...
  * `BindIBLParameters` **(Many-Argument Workhorses)** (Impact: 72.2)
    * *Intent:* * Update parameters for IBL * @param scene The scene * @param defines The list of shader defines for...
  * `PrepareDefinesForAttributes` **(Many-Argument Workhorses)** (Impact: 59.1)
    * *Intent:* /** * Prepares the defines used in the shader depending on the attributes data available in the mesh...
  * `PrepareDefinesForLight` **(Many-Argument Workhorses)** (Impact: 58.4)
    * *Intent:* * Prepares the defines related to the light information passed in parameter * @param scene The scene...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 186 instances
* *State Mutation (weighted view):* 673
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 199`, Structural Keywords (return/def/void/export) `structural_boundaries: 146`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 38`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, State Mutation `state_mutation: 301`
* *Architecture:* Public / Exported Surface `api: 38`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 38`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.583
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.181014
  * `Imports (Out-Degree: 25):` abstractEngine, constants, engineStore, light, lightConstants, abstractMesh, mesh, logger...
  * `Imported By (In-Degree: 57):` (Excluded from Brief to save tokens)

### `packages/dev/core/src/Materials/Node/nodeMaterial.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.247)
- **Top Global Matches:** file_cluster_4: 7.247, file_cluster_12: 7.399, file_cluster_15: 9.093
- **Magnitude:** 1583.52 | **LOC:** 2676 | **CtrlFlow:** 21.0% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **63** in-repo importer(s); it depends on **71**; blast radius 0.766; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (87.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.7%)
- **Documentation Coverage:** 9.9338% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseSerializedObject` **(Many-Argument Workhorses)** (Impact: 67.8)
    * *Intent:* /** * Clear the current graph and load a new one from a serialization object * @param source defines...
  * `isReadyForSubMesh` **(Many-Argument Workhorses)** (Impact: 57.9)
    * *Intent:* /** * Get if the submesh is ready to be used and all its information available. * Child classes can ...
  * `ParseFromSnippetAsync` **(Many-Argument Workhorses)** (Impact: 39.4)
    * *Intent:* /** * Creates a node material from a snippet saved by the node material editor * @param snippetId de...
  * `_createEffectForParticles` **(Many-Argument Workhorses)** (Impact: 38.6)
  * `_processDefines` **(Many-Argument Workhorses)** (Impact: 38.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 132 instances
* *Async & Concurrency (weighted view):* 52
* *State Mutation (weighted view):* 481
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 300`, Structural Keywords (return/def/void/export) `structural_boundaries: 270`, Calls & Signatures With Arguments `args: 114`, Function Declarations `func_start: 84`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 217`
* *Architecture:* Public / Exported Surface `api: 128`, Async & Concurrency `concurrency: 22`, Imports & Includes `import: 71`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 139`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.766
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.168754
  * `Imports (Out-Degree: 72):` buffer, camera, abstractEngine, constants, engineStore, baseTexture, materialDefines, math.color...
  * `Imported By (In-Degree: 63):` (Excluded from Brief to save tokens)

### `packages/dev/core/src/Loading/sceneLoader.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.78)
- **Top Global Matches:** file_cluster_12: 8.78, file_cluster_5: 9.001, file_cluster_4: 10.661
- **Magnitude:** 1543.04 | **LOC:** 1983 | **CtrlFlow:** 27.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **44** in-repo importer(s); it depends on **24**; blast radius 0.826; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (83.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (77.0%)
- **Documentation Coverage:** 29.5652% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadDataAsync` **(Many-Argument Workhorses)** (Impact: 192.3)
  * `importAnimationsImplAsync` **(Many-Argument Workhorses)** (Impact: 72.5)
    * *Intent:* // This is the core implementation of import animations
  * `ImportAnimations` **(Many-Argument Workhorses)** (Impact: 53.4)
    * *Intent:* * Import animations from a file into a scene * @param rootUrl a string that defines the root url for...
  * `appendSceneImplAsync` **(Many-Argument Workhorses)** (Impact: 52.8)
    * *Intent:* // This is the core implementation of append scene
  * `loadAssetContainerImplAsync` **(Many-Argument Workhorses)** (Impact: 52.5)
    * *Intent:* // This is the core implementation of load asset container
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 42 instances
* *Async & Concurrency (weighted view):* 150
* *State Mutation (weighted view):* 135
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 306`, Structural Keywords (return/def/void/export) `structural_boundaries: 396`, Calls & Signatures With Arguments `args: 123`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, State Mutation `state_mutation: 51`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 57`, Async & Concurrency `concurrency: 90`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 61`, Documentation Blocks `doc: 124`, Immutability (const/readonly/final) `immutability_locks: 29`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.826
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.126245
  * `Imports (Out-Degree: 24):` animationGroup, skeleton, abstractEngine, constants, engineStore, light, abstractMesh, geometry...
  * `Imported By (In-Degree: 44):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `packages/dev/inspector-v2/src/components/curveEditor/sideBar/editAnimationPanel.tsx` (TYPESCRIPT) | Magnitude: 30.24 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 94), UI Components (ui_framework: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 23)
- `packages/dev/sharedUiComponents/src/fluent/primitives/slider.tsx` (TYPESCRIPT) | Magnitude: 46.48 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), UI Components (ui_framework: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 20)
- `packages/dev/core/src/Materials/Textures/Loaders/textureLoaderManager.ts` (TYPESCRIPT) | Magnitude: 70.74 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 67), Space Indentation (indent_spaces: 37), Calls & Signatures With Arguments (args: 22), Async & Concurrency (concurrency: 22)
- `packages/dev/core/src/Misc/pressureObserverWrapper.ts` (TYPESCRIPT) | Magnitude: 43.24 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Defensive Checks (assert/try/guards) (safety: 8), Calls & Signatures With Arguments (args: 7)
- `packages/dev/core/src/FlowGraph/Blocks/Execution/Physics/flowGraphSetAngularVelocityBlock.ts` (TYPESCRIPT) | Magnitude: 20.86 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 22), Space Indentation (indent_spaces: 20), Imports & Includes (import: 10), Public / Exported Surface (api: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `packages/dev/core/src/Particles/Node/Blocks/particleConverterBlock.ts` (TYPESCRIPT) | Magnitude: 172.18 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 199), Structural Keywords (return/def/void/export) (structural_boundaries: 61), Variable Declarations (core_var_decl: 38), Calls & Signatures With Arguments (args: 30)
- `packages/dev/inspector/src/components/actionTabs/tabs/propertyGrids/meshes/physics/physicsMassPropertiesGridComponent.tsx` (TYPESCRIPT) | Magnitude: 9.74 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 8), Documentation Blocks (doc: 7)
- `packages/tools/guiEditor/src/diagram/gizmoScalePoint.tsx` (TYPESCRIPT) | Magnitude: 0.02 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 114), Variable Declarations (core_var_decl: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 40), camelCase Names (design_camel_case: 24)
- `packages/dev/core/src/Meshes/Node/Blocks/vectorConverterBlock.ts` (TYPESCRIPT) | Magnitude: 172.16 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 199), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Variable Declarations (core_var_decl: 38), Calls & Signatures With Arguments (args: 30)
- `packages/tools/flowGraphEditor/src/graphSystem/registerToPropertyLedger.ts` (TYPESCRIPT) | Magnitude: 0.02 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: State Mutation (state_mutation: 16), Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Imports & Includes (import: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `packages/dev/core/src/Meshes/Node/Blocks/geometryInfoBlock.ts` (TYPESCRIPT) | Magnitude: 79.8 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 30), State Mutation (state_mutation: 20), Calls & Signatures With Arguments (args: 14)
- `packages/tools/playground/src/components/commandBarComponent.tsx` (TYPESCRIPT) | Magnitude: 0.11 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 312), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Calls & Signatures With Arguments (args: 53), UI Components (ui_framework: 52)
- `packages/dev/core/src/Instrumentation/sceneInstrumentation.ts` (TYPESCRIPT) | Magnitude: 350.2 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 426), State Mutation (state_mutation: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 67), Branches & Conditionals (branch: 54)
- `packages/tools/vsm/src/actions/BaseBehavior.ts` (TYPESCRIPT) | Magnitude: 0.01 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Calls & Signatures With Arguments (args: 5), Function Declarations (func_start: 4)
- `packages/dev/core/src/PostProcesses/extractHighlightsPostProcess.ts` (TYPESCRIPT) | Magnitude: 52.44 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Imports & Includes (import: 9), Public / Exported Surface (api: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `packages/dev/core/src/Actions/abstractActionManager.ts` (TYPESCRIPT) | Magnitude: 53.24 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Public / Exported Surface (api: 19), Documentation Blocks (doc: 19)
- `packages/dev/sharedUiComponents/src/nodeGraphSystem/graphSearch.tsx` (TYPESCRIPT) | Magnitude: 152.28 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 186), Branches & Conditionals (branch: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 32), UI Components (ui_framework: 27)
- `packages/tools/playground/src/components/rendererComponent.tsx` (TYPESCRIPT) | Magnitude: 0.32 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 331), Structural Keywords (return/def/void/export) (structural_boundaries: 67), Branches & Conditionals (branch: 53), State Mutation (state_mutation: 40)
- `packages/dev/core/src/Particles/Node/Blocks/particleMathBlock.ts` (TYPESCRIPT) | Magnitude: 212.96 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 254), Structural Keywords (return/def/void/export) (structural_boundaries: 110), Branches & Conditionals (branch: 49), State Mutation (state_mutation: 42)
- `packages/dev/core/src/Rendering/IBLShadows/iblShadowsSpatialBlurPass.ts` (TYPESCRIPT) | Magnitude: 108.88 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 151), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Calls & Signatures With Arguments (args: 18), Variable Declarations (core_var_decl: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `packages/tools/accessibility/src/HtmlTwin/htmlTwinRenderer.ts` (TYPESCRIPT) | Magnitude: 0.01 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 9), Documentation Blocks (doc: 4), Imports & Includes (import: 4)
- `packages/dev/core/src/Materials/materialStencilState.ts` (TYPESCRIPT) | Magnitude: 98.54 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 125), Calls & Signatures With Arguments (args: 32), Public / Exported Surface (api: 31), Function Declarations (func_start: 30)
- `packages/dev/core/src/Materials/Occlusion/occlusionMaterial.ts` (TYPESCRIPT) | Magnitude: 6.52 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 9), Imports & Includes (import: 5), Public / Exported Surface (api: 2)
- `packages/dev/core/src/Engines/WebGPU/webgpuExternalTexture.ts` (TYPESCRIPT) | Magnitude: 3.72 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `packages/dev/core/src/PostProcesses/bloomMergePostProcess.ts` (TYPESCRIPT) | Magnitude: 54.36 | Delta: **0.087** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Imports & Includes (import: 9), Branches & Conditionals (branch: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `packages/dev/inspector/src/tools.ts` (TYPESCRIPT) | Magnitude: 60.92 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Branches & Conditionals (branch: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 10)
- `packages/dev/core/src/Engines/WebGPU/webgpuCacheRenderPipelineString.ts` (TYPESCRIPT) | Magnitude: 7.56 | Delta: **0.144** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 3), State Mutation (state_mutation: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `packages/dev/addons/src/navigation/common/tile-cache.ts` (TYPESCRIPT) | Magnitude: 24.8 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 12), State Mutation (state_mutation: 4), Variable Declarations (core_var_decl: 4)
- `packages/dev/sharedUiComponents/src/colorPicker/hexColor.tsx` (TYPESCRIPT) | Magnitude: 51.76 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 18), UI Components (ui_framework: 13), Calls & Signatures With Arguments (args: 10)
- `packages/dev/core/src/Bones/bone.ts` (TYPESCRIPT) | Magnitude: 543.32 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 635), Structural Keywords (return/def/void/export) (structural_boundaries: 99), Branches & Conditionals (branch: 93), Public / Exported Surface (api: 83)
- `packages/dev/core/src/AudioV2/abstractAudio/components/spatialAudioAttacherComponent.ts` (TYPESCRIPT) | Magnitude: 41.94 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Branches & Conditionals (branch: 9), Documentation Blocks (doc: 8)
- `packages/tools/nodeParticleEditor/src/graphSystem/blockNodeData.ts` (TYPESCRIPT) | Magnitude: 0.1 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 105), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Calls & Signatures With Arguments (args: 20), Public / Exported Surface (api: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `packages/dev/core/src/Cameras/Stereoscopic/stereoscopicScreenUniversalCamera.ts` (TYPESCRIPT) | Magnitude: 71.08 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 17), State Mutation (state_mutation: 16), Calls & Signatures With Arguments (args: 10)
- `packages/dev/core/src/Lights/spotLight.ts` (TYPESCRIPT) | Magnitude: 252.18 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 289), Structural Keywords (return/def/void/export) (structural_boundaries: 61), Calls & Signatures With Arguments (args: 44), Branches & Conditionals (branch: 39)
- `packages/tools/viewer/src/viewerElement.ts` (TYPESCRIPT) | Magnitude: 0.67 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1111), Structural Keywords (return/def/void/export) (structural_boundaries: 286), Branches & Conditionals (branch: 203), Calls & Signatures With Arguments (args: 157)
- `packages/dev/core/src/Behaviors/Cameras/framingBehavior.ts` (TYPESCRIPT) | Magnitude: 276.16 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 283), Structural Keywords (return/def/void/export) (structural_boundaries: 72), Variable Declarations (core_var_decl: 51), State Mutation (state_mutation: 44)
- `packages/tools/eslintBabylonPlugin/src/ConfigCache.ts` (TYPESCRIPT) | Magnitude: 0.06 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Variable Declarations (core_var_decl: 15), Branches & Conditionals (branch: 10), State Mutation (state_mutation: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `packages/dev/serializers/src/legacy/legacy.ts` (TYPESCRIPT) | Magnitude: 19.64 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Imports & Includes (import: 7), Public / Exported Surface (api: 6), Documentation Blocks (doc: 1)
- `packages/dev/core/src/PostProcesses/RenderPipeline/Pipelines/index.ts` (TYPESCRIPT) | Magnitude: 32.38 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 19), Imports & Includes (import: 19), Public / Exported Surface (api: 17)
- `packages/dev/core/src/Materials/Textures/Loaders/EXR/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `packages/dev/serializers/src/3MF/core/model/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `packages/dev/core/src/Rendering/screenSpaceReflections2Configuration.ts` (TYPESCRIPT) | Magnitude: 11.2 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Space Indentation (indent_spaces: 6), Public / Exported Surface (api: 5), Documentation Blocks (doc: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `packages/tools/nodeEditor/src/graphSystem/registerToPropertyLedger.ts` (TYPESCRIPT) | Magnitude: 0.02 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: State Mutation (state_mutation: 18), Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 11)
- `packages/dev/loaders/test/unit/Interactivity/flow nodes.test.ts` (TYPESCRIPT) | Magnitude: 144.92 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1629), Structural Keywords (return/def/void/export) (structural_boundaries: 165), Test Assertions (test: 81), Async & Concurrency (concurrency: 73)
- `packages/dev/core/src/Materials/drawWrapper.functions.ts` (TYPESCRIPT) | Magnitude: 2.7 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `packages/dev/core/src/Meshes/Node/Interfaces/nodeGeometryInstancingContext.ts` (TYPESCRIPT) | Magnitude: 3.16 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Public / Exported Surface (api: 2), Documentation Blocks (doc: 2), Calls & Signatures With Arguments (args: 1)
- `packages/dev/core/src/Materials/Node/nodeMaterialDefault.ts` (TYPESCRIPT) | Magnitude: 19.28 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Imports & Includes (import: 17), Variable Declarations (core_var_decl: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `packages/dev/core/src/Lights/Clustered/clusteredLightContainer.ts` (TYPESCRIPT) | Magnitude: 363.26 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 393), Structural Keywords (return/def/void/export) (structural_boundaries: 99), State Mutation (state_mutation: 88), Branches & Conditionals (branch: 62)
- `packages/tools/guiEditor/src/workbenchEditor.tsx` (TYPESCRIPT) | Magnitude: 0.16 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 265), Structural Keywords (return/def/void/export) (structural_boundaries: 79), UI Components (ui_framework: 70), Variable Declarations (core_var_decl: 53)
- `packages/dev/core/src/Lights/lightingVolume.ts` (TYPESCRIPT) | Magnitude: 531.14 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 506), State Mutation (state_mutation: 123), Branches & Conditionals (branch: 117), Variable Declarations (core_var_decl: 75)
- `packages/dev/core/src/FlowGraph/Blocks/Data/Math/flowGraphMathBlocks.ts` (TYPESCRIPT) | Magnitude: 873.64 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 719), Structural Keywords (return/def/void/export) (structural_boundaries: 427), Branches & Conditionals (branch: 217), Calls & Signatures With Arguments (args: 196)
- `packages/tools/playground/public/index.js` (JAVASCRIPT) | Magnitude: 0.16 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 219), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Global State (globals: 40), Variable Declarations (core_var_decl: 36)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `packages/dev/sharedUiComponents/src/lines/vector3LineComponent.tsx` (TYPESCRIPT) | Magnitude: 95.88 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 226), UI Components (ui_framework: 108), Variable Declarations (core_var_decl: 80), Structural Keywords (return/def/void/export) (structural_boundaries: 51)
- `packages/tools/flowGraphEditor/src/components/help/helpDialogComponent.tsx` (TYPESCRIPT) | Magnitude: 0.06 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 97), Structural Keywords (return/def/void/export) (structural_boundaries: 23), UI Components (ui_framework: 22), Variable Declarations (core_var_decl: 19)
- `packages/dev/inspector/src/components/actionTabs/tabs/propertyGrids/variantsPropertyGridComponent.tsx` (TYPESCRIPT) | Magnitude: 32.7 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Variable Declarations (core_var_decl: 15), UI Components (ui_framework: 10)
- `packages/tools/flowGraphEditor/src/sharedComponents/fileButtonLineComponent.tsx` (TYPESCRIPT) | Magnitude: 0.02 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 10), UI Components (ui_framework: 9), Variable Declarations (core_var_decl: 7)
- `packages/tools/nodeRenderGraphEditor/src/sharedComponents/fileButtonLineComponent.tsx` (TYPESCRIPT) | Magnitude: 0.02 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 10), UI Components (ui_framework: 9), Variable Declarations (core_var_decl: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `packages/dev/serializers/src/glTF/2.0/glTFAnimation.ts` (TYPESCRIPT) | Magnitude: 918.3 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 816), Branches & Conditionals (branch: 163), Variable Declarations (core_var_decl: 138), State Mutation (state_mutation: 106)
- `packages/dev/serializers/src/glTF/2.0/Extensions/KHR_materials_fuzz.ts` (TYPESCRIPT) | Magnitude: 204.96 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 153), Branches & Conditionals (branch: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 34), State Mutation (state_mutation: 32)
- `packages/dev/core/src/XR/features/WebXRHandTracking.ts` (TYPESCRIPT) | Magnitude: 641.3 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 668), Branches & Conditionals (branch: 160), Variable Declarations (core_var_decl: 114), State Mutation (state_mutation: 101)
- `packages/dev/core/src/Misc/khronosTextureContainer2Worker.ts` (TYPESCRIPT) | Magnitude: 217.56 | Delta: **0.149** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 142), Branches & Conditionals (branch: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 26), State Mutation (state_mutation: 26)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `packages/tools/playground/src/custom.d.ts` (TYPESCRIPT) | Magnitude: 0.53 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 19), Space Indentation (indent_spaces: 11), Public / Exported Surface (api: 6), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 4)
- `packages/dev/core/test/unit/Audio/helpers/mockedAudioObjects.ts` (TYPESCRIPT) | Magnitude: 233.58 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 314), Structural Keywords (return/def/void/export) (structural_boundaries: 100), State Mutation (state_mutation: 85), Variable Declarations (core_var_decl: 67)
- `packages/dev/core/test/unit/Cameras/babylon.freeCameraInputs.test.ts` (TYPESCRIPT) | Magnitude: 30.14 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 94), Variable Declarations (core_var_decl: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 24), camelCase Names (design_camel_case: 22)
- `packages/tools/nodeGeometryEditor/src/sharedComponents/checkBoxLineComponent.tsx` (TYPESCRIPT) | Magnitude: 0.07 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), UI Components (ui_framework: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Branches & Conditionals (branch: 20)
- `packages/tools/nodeParticleEditor/src/sharedComponents/checkBoxLineComponent.tsx` (TYPESCRIPT) | Magnitude: 0.07 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), UI Components (ui_framework: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Branches & Conditionals (branch: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_8
- `packages/dev/core/src/assetContainer.ts` (TYPESCRIPT) | Magnitude: 1109.88 | Delta: **0.212** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 952), Branches & Conditionals (branch: 266), Structural Keywords (return/def/void/export) (structural_boundaries: 165), State Mutation (state_mutation: 123)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `packages/dev/addons/src/atmosphere/atmospherePBRMaterialPlugin.ts` (TYPESCRIPT) | Magnitude: 133.98 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 244), Variable Declarations (core_var_decl: 76), camelCase Names (design_camel_case: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 38)
- `packages/dev/core/src/Engines/thinWebGPUEngine.ts` (TYPESCRIPT) | Magnitude: 99.2 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 118), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Branches & Conditionals (branch: 28), Public / Exported Surface (api: 24)
- `packages/dev/inspector-v2/scripts/makeAvatar.mjs` (JAVASCRIPT) | Magnitude: 57.76 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 22), camelCase Names (design_camel_case: 15)
- `packages/dev/inspector/src/components/actionTabs/tabs/propertyGrids/meshes/physics/physicsBodyGridComponent.tsx` (TYPESCRIPT) | Magnitude: 45.1 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 40), UI Components (ui_framework: 22), Variable Declarations (core_var_decl: 22)
- `packages/dev/loaders/src/glTF/2.0/Extensions/KHR_draco_mesh_compression.ts` (TYPESCRIPT) | Magnitude: 89.22 | Delta: **0.178** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Documentation Blocks (doc: 11), Branches & Conditionals (branch: 10)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `packages/dev/core/src/Engines/webgpuEngine.ts` -> Churn: **77.58%** | Cog Load: 51.7394% | Debt: 7.7165%
- `packages/tools/playground/src/tools/monaco/monacoManager.ts` -> Churn: **74.49%** | Cog Load: 88.7454% | Debt: 0.0%
- `packages/dev/core/src/Meshes/mesh.ts` -> Churn: **71.08%** | Cog Load: 52.661% | Debt: 7.9706%
- `packages/dev/inspector-v2/src/services/panes/scene/nodeExplorerService.tsx` -> Churn: **67.27%** | Cog Load: 57.7693% | Debt: 25.6695%
- `packages/dev/core/src/Meshes/GaussianSplatting/gaussianSplattingMesh.ts` -> Churn: **62.95%** | Cog Load: 53.5318% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `packages/dev/gui/src/2D/controls/control.ts` -> **Ryan Tremblay** (100.0% isolated ownership) | Magnitude: 1892.06
- `packages/dev/core/src/Engines/abstractEngine.ts` -> **Babylon.js Platform** (90.0% isolated ownership) | Magnitude: 1890.16
- `packages/dev/core/src/Meshes/GaussianSplatting/gaussianSplattingMeshBase.ts` -> **Jesse Foltz** (100.0% isolated ownership) | Magnitude: 1743.3
- `packages/dev/core/src/Inputs/scene.inputManager.ts` -> **Ryan Tremblay** (100.0% isolated ownership) | Magnitude: 1494.36
- `packages/dev/core/src/Animations/animation.ts` -> **Ryan Tremblay** (100.0% isolated ownership) | Magnitude: 1321.58

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/dev/core/src/types.ts` -> **Severity: 22.969** (Embedded: 0.3575 * Error Risk: 64.2466%)
- `packages/dev/core/src/Misc/observable.ts` -> **Severity: 22.501** (Embedded: 0.3012 * Error Risk: 74.7047%)
- `packages/dev/core/src/scene.ts` -> **Severity: 19.303** (Embedded: 0.3022 * Error Risk: 63.8783%)
- `packages/dev/core/src/Misc/decorators.ts` -> **Severity: 18.574** (Embedded: 0.2322 * Error Risk: 80.0%)
- `packages/dev/core/src/Maths/math.vector.ts` -> **Severity: 18.067** (Embedded: 0.2844 * Error Risk: 63.5177%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `packages/dev/core/src/Misc/decorators.ts` -> **Severity: 276.841** (Blast Radius: 3.859 * Doc Risk: 71.7391%)
- `packages/dev/sharedUiComponents/src/fluent/hooks/keyboardHooks.ts` -> **Severity: 240.1** (Blast Radius: 2.401 * Doc Risk: 100.0%)
- `packages/dev/core/src/Misc/logger.ts` -> **Severity: 229.543** (Blast Radius: 8.034 * Doc Risk: 28.5714%)
- `packages/dev/sharedUiComponents/src/fluent/hooks/eventHooks.ts` -> **Severity: 228.4** (Blast Radius: 2.284 * Doc Risk: 100.0%)
- `packages/dev/sharedUiComponents/src/nodeGraphSystem/stateManager.ts` -> **Severity: 199.8** (Blast Radius: 1.998 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 1713 literal sites + 54 sites through wrappers = 1767

- `throwBindingError` (function, panics_and_aborts, primitive): 30 call sites in 1 files -- `packages/tools/babylonServer/public/basis_encoder.js`
- `Node` (function, panics_and_aborts, primitive): 16 call sites in 2 files -- `packages/tools/babylonServer/public/ammo.wasm.js`
- `throwInternalError` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `packages/tools/babylonServer/public/basis_encoder.js`
- `reject` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `packages/tools/babylonServer/public/uiControls/babylon.uiControls.max.js`
- `dc` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `packages/tools/babylonServer/public/gltf_validator.js`
- `pw` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `packages/tools/babylonServer/public/gltf_validator.js`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 88248 call pairs -- scoped 50.9%, unique 0.0%, ambiguous 23.5%, external 25.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 74483 | 55.6% | 0.0% | 23.4% | 21.0% |
| javascript | 13549 | 25.8% | 0.0% | 24.7% | 49.5% |
| html | 216 | 6.9% | 0.0% | 0.0% | 93.1% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 2878 source files by call graph, 0 headers by include count, 1740 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/dev/core/src/Misc/observable.ts` | 577 (+123 possible) | 1321 | 1735 |
| `packages/dev/core/src/Misc/typeStore.ts` | 530 (+1 possible) | 32 | 20 |
| `packages/dev/core/src/Maths/math.vector.ts` | 504 (+113 possible) | 1045 | 1284 |
| `packages/dev/core/src/Misc/tools.ts` | 338 (+53 possible) | 599 | 515 |
| `packages/dev/core/src/Maths/math.color.ts` | 250 (+61 possible) | 293 | 305 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| react | 697 | 697 | 0 |
| @fluentui/react-components | 119 | 119 | 0 |
| babylonjs-gltf2interface | 84 | 84 | 0 |
| @fluentui/react-icons | 79 | 79 | 0 |
| @fortawesome/free-solid-svg-icons | 49 | 49 | 0 |
| @dev/build-tools | 45 | 45 | 0 |
| @playwright/test | 39 | 39 | 0 |
| @fortawesome/react-fontawesome | 33 | 33 | 0 |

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
