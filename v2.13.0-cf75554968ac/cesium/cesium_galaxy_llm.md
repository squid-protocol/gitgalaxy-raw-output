# ARCHITECTURAL_BRIEF: cesium
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/CesiumGS/cesium.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 3979 analyzed artifact(s), 686551 LOC.
- **Load-bearing artifact:** `packages/engine/Source/Core/defined.js` -- 690 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `packages/engine/Source/DataSources/CzmlDataSource.js` -- pulls in 93 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `packages/engine/Specs/DataSources/KmlDataSourceSpec.js` at magnitude 59481.57 (structural weight, not risk).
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
| Total Artifacts | 8126 |
| Analyzed Artifacts (Scanned) | 3979 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 4147 |
| Total LOC | 686551 |
| Volatility Index | 0.004 |
| % Scanned of codebase = | 49.0% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4882 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2398 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.2335 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 119 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 2157 | 587692 | 54.2% |
| HTML | 586 | 55128 | 14.7% |
| JSON | 390 | 22338 | 9.8% |
| GLSL | 316 | 10147 | 7.9% |
| YAML | 302 | 2465 | 7.6% |
| MARKDOWN | 73 | 0 | 1.8% |
| CSS | 59 | 4333 | 1.5% |
| TYPESCRIPT | 45 | 4285 | 1.1% |
| XML | 27 | 0 | 0.7% |
| PLAINTEXT | 19 | 1 | 0.5% |
| PYTHON | 3 | 135 | 0.1% |
| SHELL | 1 | 18 | 0.0% |
| CSV | 1 | 9 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 3967 |
| utf-8 | bom | 11 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 40%, Declarative / Non-Code 22%, Large Core Modules (3) 10%, State Mutators Files 6%, Interface Declarations Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 3856 | 96.9% |
| Unknown | 1 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 91 | 2.3% |
| Static: Minified & Vendor Opaque Mass | 31 | 0.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 4147*

**Composition by Extension & Reason:**
- `.js`: 1329x Excluded (ignored directory: ThirdParty), 1x Excluded (ignored directory: .vscode), 1x Excluded (Saturation: Line 41 exceeds 500 chars)
- `.jpg`: 655x Excluded (Explicitly Denied Extension: '.jpg')
- `.png`: 569x Excluded (Explicitly Denied Extension: '.png')
- `.css`: 231x Excluded (ignored directory: ThirdParty), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.html`: 221x Excluded (ignored directory: ThirdParty), 1x Excluded (Saturation: Line 71 exceeds 500 chars), 1x Excluded (Embedded Array/Matrix Payload: 7210 commas in 996 LOC)
- `.b3dm`: 193x Excluded (Unsupported Extension: '.b3dm')
- `.gltf`: 123x Excluded (Explicitly Denied Extension: '.gltf')
- `.gif`: 117x Excluded (Explicitly Denied Extension: '.gif')
- `.bin`: 95x Excluded (Unsupported Extension: '.bin')
- `.geom`: 81x Excluded (Binary Format Detected)
- `.glb`: 78x Excluded (Unsupported Extension: '.glb')
- `.pnts`: 56x Excluded (Unsupported Extension: '.pnts')
- `.vctr`: 50x Excluded (Unsupported Extension: '.vctr')
- `.ttf`: 40x Excluded (Explicitly Denied Extension: '.ttf')
- `no_extension`: 18x Excluded (ignored directory: ThirdParty), 15x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: .idea)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 15.6 | 2.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 88.1 | 31.7 | 44.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 1.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.3 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 97.3 | 10.2 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 11.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 33.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 99.8 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.3 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 2.8 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 28.7 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 671 | 110 | 0 | `packages/engine/Specs/Scene/MetadataTablePropertySpec.js` |
| cleanup | 1399 | 422 | 1 | `packages/engine/Source/Scene/Scene.js` |
| guards | 5053 | 1138 | 3 | `packages/engine/Source/Core/Color.js` |
| danger | 2402 | 647 | 1 | `packages/engine/Source/Scene/Expression.js` |
| concurrency | 9042 | 836 | 3 | `packages/engine/Specs/Scene/Model/ModelSpec.js` |
| connectivity | 7703 | 1774 | 7 | `packages/engine/Source/Scene/GlobeSurfaceTileProvider.js` |
| io | 1923 | 391 | 0 | `packages/engine/Specs/Renderer/AutomaticUniformSpec.js` |
| crypto | 1 | 1 | 0 | `packages/sandcastle/scripts/buildGallery.js` |
| ipc | 319 | 15 | 0 | `packages/engine/Specs/DataSources/EntityClusterSpec.js` |
| time | 244 | 54 | 0 | `packages/engine/Specs/Core/JulianDateSpec.js` |
| serialization | 163 | 67 | 0 | `packages/engine/Specs/Core/ITwinPlatformSpec.js` |
| regex | 561 | 128 | 0 | `Apps/Sandcastle/CesiumSandcastle.js` |
| events | 1123 | 354 | 0 | `Apps/Sandcastle/gallery/Atmosphere.html` |
| tests | 59744 | 729 | 34 | `packages/engine/Specs/DataSources/CzmlDataSourceSpec.js` |
| docs | 12061 | 1652 | 8 | `packages/engine/Source/Scene/ModelComponents.js` |
| debt | 1433 | 552 | 1 | `Specs/getWebGLStub.js` |
| mutation | 179219 | 3006 | 120 | `packages/engine/Specs/Scene/ExpressionSpec.js` |
| dead_code | 370 | 180 | 0 | `packages/engine/Source/DataSources/CompositeEntityCollection.js` |
| credential | 47 | 28 | 0 | `packages/sandcastle/gallery/panorama/main.js` |
| threat | 39 | 18 | 0 | `packages/engine/Source/Core/GoogleEarthEnterpriseMetadata.js` |
| ml_ai | 701 | 146 | 0 | `packages/engine/Source/Scene/ScreenSpaceCameraController.js` |
| ui | 1575 | 252 | 0 | `packages/engine/Specs/DataSources/KmlDataSourceSpec.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `packages/engine/Specs/Renderer/AutomaticUniformSpec.js` (Hits: 170)
- `packages/engine/Specs/Renderer/BuiltinFunctionsSpec.js` (Hits: 66)
- `packages/engine/Specs/Renderer/UniformSpec.js` (Hits: 66)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **defined.js** (`packages/engine/Source/Core/defined.js`) — 690 inbound connections
2. **Cartesian3.js** (`packages/engine/Source/Core/Cartesian3.js`) — 621 inbound connections
3. **DeveloperError.js** (`packages/engine/Source/Core/DeveloperError.js`) — 360 inbound connections
4. **Check.js** (`packages/engine/Source/Core/Check.js`) — 324 inbound connections
5. **Frozen.js** (`packages/engine/Source/Core/Frozen.js`) — 274 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **CzmlDataSource.js** (`packages/engine/Source/DataSources/CzmlDataSource.js`) — 93 outbound dependencies
2. **Scene.js** (`packages/engine/Source/Scene/Scene.js`) — 83 outbound dependencies
3. **KmlDataSource.js** (`packages/engine/Source/DataSources/KmlDataSource.js`) — 69 outbound dependencies
4. **Cesium3DTileset.js** (`packages/engine/Source/Scene/Cesium3DTileset.js`) — 65 outbound dependencies
5. **GlobeSurfaceTileProvider.js** (`packages/engine/Source/Scene/GlobeSurfaceTileProvider.js`) — 53 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `createPickingSpecs` **(Many-Argument Workhorses)** (@ `packages/engine/Specs/Scene/PickingSpec.js`) -> Impact: **278.0** | LOC: 2619
- `addDrawCommandsForTile` **(Many-Argument Workhorses)** (@ `packages/engine/Source/Scene/GlobeSurfaceTileProvider.js`) -> Impact: **245.2** | LOC: 783
- `createQuadEdgeGeometry` **(Many-Argument Workhorses)** (@ `packages/engine/Source/Scene/Model/EdgeVisibilityPipelineStage.js`) -> Impact: **243.6** | LOC: 460
  * *Intent:* */
- `getShaderExpression` **(Many-Argument Workhorses)** (@ `packages/engine/Source/Scene/Expression.js`) -> Impact: **237.1** | LOC: 262
- `intersectPlaneTestCornersEdgesFaces` **(Many-Argument Workhorses)** (@ `packages/engine/Specs/Core/OrientedBoundingBoxSpec.js`) -> Impact: **210.7** | LOC: 472
- `update` **(Compute Cores)** (@ `packages/engine/Source/Scene/BillboardCollection.js`) -> Impact: **189.6** | LOC: 539
  * *Intent:* /** * get the draw commands needed to render this primitive. * <p> * Do not call this function directly. This is documented just to * list the excepti...
- `update` **(Many-Argument Workhorses)** (@ `packages/engine/Source/Scene/VoxelEllipsoidShape.js`) -> Impact: **185.7** | LOC: 480
  * *Intent:* /** * Update the shape's state. */
- `handleZoom` **(Many-Argument Workhorses)** (@ `packages/engine/Source/Scene/ScreenSpaceCameraController.js`) -> Impact: **182.6** | LOC: 425
- `createShaders` **(Many-Argument Workhorses)** (@ `packages/engine/Source/Scene/PointCloud.js`) -> Impact: **171.8** | LOC: 397
- `Viewer` **(Many-Argument Workhorses)** (@ `packages/widgets/Source/Viewer/Viewer.js`) -> Impact: **163.6** | LOC: 535
  * *Intent:* * }); * } catch (error) { * console.log(error); * } * * // Add basic drag and drop functionality * viewer.extend(Cesium.viewerDragDropMixin); * * // S...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `packages/engine/Source/Scene` | 376 | 83455.8 | 37.58% | 6.97% |
| `packages/engine/Specs/DataSources` | 92 | 66826.01 | 4.25% | 0.0% |
| `packages/engine/Source/Core` | 291 | 54242.1 | 32.8% | 4.08% |
| `packages/engine/Specs/Scene` | 251 | 25736.4 | 7.35% | 0.0% |
| `packages/engine/Source/DataSources` | 108 | 24582.54 | 46.2% | 1.49% |
| `Apps/Sandcastle/gallery` | 215 | 14226.26 | 31.02% | 0.08% |
| `packages/engine/Source/Scene/Model` | 87 | 12743.84 | 28.21% | 0.13% |
| `packages/engine/Specs/Core` | 211 | 10836.5 | 3.6% | 0.0% |
| `packages/engine/Source/Renderer` | 46 | 8734.6 | 39.78% | 1.29% |
| `__monolith__` | 22 | 6107.86 | 9.79% | 1.76% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/workflows/dev.yml` -> **100.0%** Exposure
- `.github/workflows/prod.yml` -> **100.0%** Exposure
- `packages/engine/Source/Scene/Cesium3DTileContent.js` -> **100.0%** Exposure
- `packages/engine/Source/Scene/Empty3DTileContent.js` -> **100.0%** Exposure
- `packages/engine/Source/Scene/Tileset3DTileContent.js` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `Apps/Sandcastle/Sandcastle-header.js` -> **100.0%** Exposure
- `Apps/TimelineDemo/TimelineDemo.js` -> **100.0%** Exposure
- `Tools/jsdoc/cesium_template/publish.js` -> **100.0%** Exposure
- `packages/engine/Source/Core/ArcGISTiledElevationTerrainProvider.js` -> **100.0%** Exposure
- `packages/engine/Source/Core/AssociativeArray.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `packages/engine/Source/Scene/Cesium3DTileContent.js` -> **8** Orphaned Functions | **16** Duplicates
- `packages/engine/Specs/Core/RequestSchedulerSpec.js` -> **0** Orphaned Functions | **22** Duplicates
- `packages/engine/Specs/Scene/Cesium3DTileStyleSpec.js` -> **1** Orphaned Functions | **21** Duplicates
- `packages/engine/Specs/Scene/I3SDataProviderSpec.js` -> **1** Orphaned Functions | **17** Duplicates
- `packages/engine/Specs/Scene/GeometryRenderingSpec.js` -> **0** Orphaned Functions | **14** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `Apps/Sandcastle/gallery/Drape Imagery on 3D Tiles.html` -> **99.9997%** Exposure
- `packages/sandcastle/gallery/itwin-gaussian-splats/main.js` -> **99.9985%** Exposure
- `packages/engine/Source/Core/Ion.js` -> **99.9973%** Exposure
- `packages/sandcastle/gallery/drape-imagery-on-3d-tiles/main.js` -> **99.97%** Exposure
- `Apps/Sandcastle/gallery/iTwin Feature Service.html` -> **99.8324%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `137` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `974` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `packages/engine/Specs/DataSources/KmlDataSourceSpec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.629)
- **Top Global Matches:** file_cluster_2: 4.629, file_cluster_10: 5.341, file_cluster_17: 6.188
- **Magnitude:** 59481.57 | **LOC:** 5865 | **CtrlFlow:** 5.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.146; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (47.9%), Concurrency Surface (formerly Concurrency) (30.6%), Complexity Load (formerly Cognitive Load) (3.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 78
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 264`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 456`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 12`
* *Architecture:* Async & Concurrency `concurrency: 63`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 232`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.146
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` createCamera.js, pollToPromise.js, index.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.146
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/engine/Source/DataSources/KmlDataSource.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.875)
- **Top Global Matches:** file_cluster_6: 6.875, file_cluster_4: 7.523, file_cluster_15: 14.977
- **Magnitude:** 3296.68 | **LOC:** 4250 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **69**; blast radius 0.159; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (67.9%), Guard Balance (formerly Safety Score) (67.3%), Concurrency Surface (formerly Concurrency) (50.0%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processScreenOverlay` **(Many-Argument Workhorses)** (Impact: 101.4)
  * `processNetworkLink` **(Many-Argument Workhorses)** (Impact: 93.0)
  * `applyStyle` **(Many-Argument Workhorses)** (Impact: 76.2)
  * `processDescription` **(Many-Argument Workhorses)** (Impact: 75.3)
  * `processStyles` **(Many-Argument Workhorses)** (Impact: 72.2)
    * *Intent:* //Processes all shared and external styles and stores //their id into the provided styleCollection. ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 422 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 88
* *State Mutation (weighted view):* 1404
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 511`, Structural Keywords (return/def/void/export) `structural_boundaries: 344`, Calls & Signatures With Arguments `args: 131`, Function Declarations `func_start: 112`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 560`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 28`, Imports & Includes `import: 69`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Documentation Blocks `doc: 31`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.159
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.000251
  * `Imports (Out-Degree: 66):` ArcType.js, AssociativeArray.js, BoundingRectangle.js, Cartesian2.js, Cartesian3.js, Cartographic.js, ClockRange.js, ClockStep.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/engine/Source/Scene/Scene.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.447)
- **Top Global Matches:** file_cluster_4: 6.447, file_cluster_15: 9.599, file_cluster_11: 10.537
- **Magnitude:** 2595.72 | **LOC:** 5293 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **83**; blast radius 0.149; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (67.4%), Complexity Load (formerly Cognitive Load) (46.5%), Connectivity (formerly Api Exposure) (40.4%)
- **Documentation Coverage:** 19.2308% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `executeCommands` **(Many-Argument Workhorses)** (Impact: 112.9)
    * *Intent:* /** * Execute the draw commands for all the render passes. * * */
  * `updateAndClearFramebuffers` **(Many-Argument Workhorses)** (Impact: 95.8)
  * `executeCommand` **(Many-Argument Workhorses)** (Impact: 71.1)
    * *Intent:* /** * Execute a single draw command, or one of its derived commands if appropriate for the current r...
  * `updateEnvironment` **(I/O & Config Routines)** (Impact: 43.5)
    * *Intent:* /** */
  * `updateHeight` **(Many-Argument Workhorses)** (Impact: 38.7)
    * *Intent:* /** * Calls the callback when a new tile is rendered that contains the given cartographic. The only ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 326 instances
* *State Mutation (weighted view):* 1225
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 338`, Structural Keywords (return/def/void/export) `structural_boundaries: 292`, Calls & Signatures With Arguments `args: 170`, Function Declarations `func_start: 163`
* *Risk/State:* State Mutation `state_mutation: 573`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 83`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 160`, Resource Cleanup (close/free/dispose) `cleanup: 30`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.149
  * `Betweenness (structural):` 8e-06 | `Closeness (structural):` 0.000251
  * `Imports (Out-Degree: 83):` BoundingRectangle.js, BoundingSphere.js, BoxGeometry.js, Cartesian3.js, Cartographic.js, Check.js, Color.js, ColorGeometryInstanceAttribute.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/engine/Source/DataSources/CzmlDataSource.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.395)
- **Top Global Matches:** file_cluster_4: 6.395, file_cluster_15: 7.972, file_cluster_16: 9.483
- **Magnitude:** 2297.16 | **LOC:** 5152 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 66.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **93**; blast radius 0.146; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.5%), Guard Balance (formerly Safety Score) (57.1%), Complexity Load (formerly Cognitive Load) (35.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (21.9%)
- **Documentation Coverage:** 80.198% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processProperty` **(Many-Argument Workhorses)** (Impact: 130.5)
  * `processPositionProperty` **(Many-Argument Workhorses)** (Impact: 128.4)
  * `processMaterialProperty` **(Many-Argument Workhorses)** (Impact: 116.1)
  * `unwrapInterval` **(Defensive Guards)** (Impact: 105.6)
  * `getPropertyType` **(Compute Cores)** (Impact: 96.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 231 instances
* *Async & Concurrency (weighted view):* 14
* *State Mutation (weighted view):* 757
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 456`, Structural Keywords (return/def/void/export) `structural_boundaries: 355`, Calls & Signatures With Arguments `args: 107`, Function Declarations `func_start: 101`
* *Risk/State:* State Mutation `state_mutation: 295`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 93`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 47`, Documentation Blocks `doc: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.146
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 92):` ArcType.js, BoundingRectangle.js, Cartesian2.js, Cartesian3.js, Cartographic.js, ClockRange.js, ClockStep.js, Color.js...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/engine/Source/Core/GeometryPipeline.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.542)
- **Top Global Matches:** file_cluster_6: 5.542, file_cluster_4: 10.51, file_cluster_8: 14.672
- **Magnitude:** 2196.76 | **LOC:** 3292 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **24**; blast radius 0.262; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.0%), Complexity Load (formerly Cognitive Load) (60.8%), Connectivity (formerly Api Exposure) (53.2%)
- **Documentation Coverage:** 53.2258% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `computeTriangleAttributes` **(Many-Argument Workhorses)** (Impact: 89.8)
  * `splitLongitudePolyline` **(I/O & Config Routines)** (Impact: 53.2)
  * `compressVertices` **(Compute Cores)** (Impact: 49.9)
    * *Intent:* /** * Compresses and packs geometry normal attribute values to save memory. * * * geometry = Cesium....
  * `splitTriangle` **(Many-Argument Workhorses)** (Impact: 49.1)
  * `splitLongitudeTriangles` **(Compute Cores)** (Impact: 43.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 364 instances
* *State Mutation (weighted view):* 1230
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 327`, Structural Keywords (return/def/void/export) `structural_boundaries: 219`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 48`
* *Risk/State:* State Mutation `state_mutation: 502`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.262
  * `Betweenness (structural):` 7.2e-05 | `Closeness (structural):` 0.010129
  * `Imports (Out-Degree: 24):` AttributeCompression.js, BoundingSphere.js, Cartesian2.js, Cartesian3.js, Cartesian4.js, Cartographic.js, ComponentDatatype.js, DeveloperError.js...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `packages/engine/Source/Scene/Camera.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.428)
- **Top Global Matches:** file_cluster_4: 7.428, file_cluster_15: 7.89, file_cluster_11: 9.228
- **Magnitude:** 2013.68 | **LOC:** 3990 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **30**; blast radius 0.168; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (67.2%), Connectivity (formerly Api Exposure) (58.2%), Complexity Load (formerly Cognitive Load) (47.9%)
- **Documentation Coverage:** 28.2609% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `updateMembers` **(Compute Cores)** (Impact: 60.3)
  * `rectangleCameraPosition3D` **(Many-Argument Workhorses)** (Impact: 41.0)
  * `_updateCameraChanged` **(I/O & Config Routines)** (Impact: 33.0)
  * `setView` **(Defensive Guards)** (Impact: 29.5)
    * *Intent:* * // 4. View rectangle with a top-down view * viewer.camera.setView({ * destination : Cesium.Rectang...
  * `flyTo` **(Compute Cores)** (Impact: 29.4)
    * *Intent:* * up : new Cesium.Cartesian3(-0.47934589305293746, -0.8553216253114552, 0.1966022179118339) * } * })...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 294 instances
* *State Mutation (weighted view):* 1035
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 301`, Structural Keywords (return/def/void/export) `structural_boundaries: 186`, Calls & Signatures With Arguments `args: 105`, Function Declarations `func_start: 105`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 447`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Documentation Blocks `doc: 89`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.168
  * `Betweenness (structural):` 7e-06 | `Closeness (structural):` 0.001293
  * `Imports (Out-Degree: 30):` BoundingSphere.js, Cartesian2.js, Cartesian3.js, Cartesian4.js, Cartographic.js, DeveloperError.js, EasingFunction.js, Ellipsoid.js...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `packages/engine/Source/Scene/Expression.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.914)
- **Top Global Matches:** file_cluster_4: 6.914, file_cluster_6: 8.586, file_cluster_15: 13.631
- **Magnitude:** 1980.12 | **LOC:** 2234 | **CtrlFlow:** 35.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **11**; blast radius 0.205; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.2%), Guard Balance (formerly Safety Score) (64.9%), Connectivity (formerly Api Exposure) (26.7%)
- **Documentation Coverage:** 88.7755% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getShaderExpression` **(Many-Argument Workhorses)** (Impact: 237.1)
  * `setEvaluateFunction` **(Compute Cores)** (Impact: 133.7)
  * `parseCall` **(Compute Cores)** (Impact: 109.0)
  * `getEvaluateTernaryComponentwise` **(Compute Cores)** (Impact: 54.0)
  * `createRuntimeAst` **(Compute Cores)** (Impact: 49.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 189 instances
* *State Mutation (weighted view):* 613
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 541`, Structural Keywords (return/def/void/export) `structural_boundaries: 327`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 95`
* *Risk/State:* State Mutation `state_mutation: 235`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.205
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.001379
  * `Imports (Out-Degree: 10):` Cartesian2.js, Cartesian3.js, Cartesian4.js, Check.js, Color.js, DeveloperError.js, Math.js, RuntimeError.js...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `packages/engine/Source/Scene/GltfLoader.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.742)
- **Top Global Matches:** file_cluster_15: 6.742, file_cluster_4: 7.303, file_cluster_16: 8.538
- **Magnitude:** 1973.82 | **LOC:** 3182 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 38.5%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **36**; blast radius 0.193; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (76.5%), Guard Balance (formerly Safety Score) (65.8%), Complexity Load (formerly Cognitive Load) (58.0%)
- **Documentation Coverage:** 77.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadPrimitive` **(Many-Argument Workhorses)** (Impact: 68.6)
    * *Intent:* /** * Load resources associated with a mesh primitive for a glTF node */
  * `loadVertexAttribute` **(Many-Argument Workhorses)** (Impact: 41.2)
  * `loadMaterial` **(Many-Argument Workhorses)** (Impact: 40.0)
    * *Intent:* /** * Load textures and parse factors and flags for a glTF material * */
  * `loadAttribute` **(Many-Argument Workhorses)** (Impact: 39.2)
  * `loadInstancedAttribute` **(Many-Argument Workhorses)** (Impact: 37.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 226 instances
* *Async & Concurrency (weighted view):* 48
* *State Mutation (weighted view):* 847
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 262`, Structural Keywords (return/def/void/export) `structural_boundaries: 232`, Calls & Signatures With Arguments `args: 114`, Function Declarations `func_start: 101`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 395`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 32`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.193
  * `Betweenness (structural):` 9.4e-05 | `Closeness (structural):` 0.002097
  * `Imports (Out-Degree: 36):` ArticulationStageType.js, Cartesian2.js, Cartesian3.js, Cartesian4.js, Check.js, ComponentDatatype.js, Credit.js, FeatureDetection.js...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `packages/engine/Source/Scene/ScreenSpaceCameraController.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.748)
- **Top Global Matches:** file_cluster_6: 5.748, file_cluster_4: 11.498, file_cluster_8: 13.653
- **Magnitude:** 1815.52 | **LOC:** 3112 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **26**; blast radius 0.147; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (65.5%), Complexity Load (formerly Cognitive Load) (49.9%), Connectivity (formerly Api Exposure) (19.6%)
- **Documentation Coverage:** 82.9268% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleZoom` **(Many-Argument Workhorses)** (Impact: 182.6)
  * `pan3D` **(Many-Argument Workhorses)** (Impact: 73.1)
  * `look3D` **(Many-Argument Workhorses)** (Impact: 66.5)
  * `rotateCVOnTerrain` **(Many-Argument Workhorses)** (Impact: 58.8)
  * `spin3D` **(Many-Argument Workhorses)** (Impact: 55.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 215 instances
* *State Mutation (weighted view):* 811
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 282`, Structural Keywords (return/def/void/export) `structural_boundaries: 147`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`
* *Risk/State:* State Mutation `state_mutation: 381`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 30`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.147
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000335
  * `Imports (Out-Degree: 26):` Cartesian2.js, Cartesian3.js, Cartesian4.js, Cartographic.js, DeveloperError.js, Ellipsoid.js, HeadingPitchRoll.js, IntersectionTests.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/engine/Specs/Scene/Cesium3DTilesetSpec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.937)
- **Top Global Matches:** file_cluster_10: 6.937, file_cluster_15: 8.221, file_cluster_2: 9.498
- **Magnitude:** 1791.14 | **LOC:** 7338 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.146; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (42.9%), Complexity Load (formerly Cognitive Load) (39.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (8.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `findTileByUri` **(Compute Cores)** (Impact: 7.6)
  * `testColorBlendMode` **(I/O & Config Routines)** (Impact: 5.9)
  * `numberOfChildrenWithoutContent` **(Compute Cores)** (Impact: 4.8)
  * `checkPointAndFeatureCounts` **(Many-Argument Workhorses)** (Impact: 4.1)
  * `testBackFaceCulling` **(Callbacks & Closures)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 150 instances
* *Amplified Cascading Flux:* 43 instances
* *Async & Concurrency (weighted view):* 1159
* *State Mutation (weighted view):* 450
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 560`, Calls & Signatures With Arguments `args: 647`, Function Declarations `func_start: 25`
* *Risk/State:* State Mutation `state_mutation: 364`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 409`, Imports & Includes `import: 6`
* *Defense:* Test Assertions `test: 1317`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.146
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` Cesium3DTilesTester.js, createScene.js, generateJsonBuffer.js, pollToPromise.js, Ellipsoid.js, index.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/engine/Source/Scene/GlobeSurfaceTileProvider.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.764)
- **Top Global Matches:** file_cluster_4: 7.764, file_cluster_15: 9.076, file_cluster_11: 9.475
- **Magnitude:** 1786.28 | **LOC:** 2911 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **53**; blast radius 0.151; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (78.9%), Guard Balance (formerly Safety Score) (67.0%), Connectivity (formerly Api Exposure) (60.0%)
- **Documentation Coverage:** 73.5632% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addDrawCommandsForTile` **(Many-Argument Workhorses)** (Impact: 245.2)
  * `updateTileBoundingRegion` **(Many-Argument Workhorses)** (Impact: 69.6)
  * `computeTileVisibility` **(Many-Argument Workhorses)** (Impact: 67.3)
    * *Intent:* /** * Determines the visibility of a given tile. The tile may be fully visible, partially visible, o...
  * `canRenderWithoutLosingDetail` **(Many-Argument Workhorses)** (Impact: 45.6)
    * *Intent:* /** * Determines if the given not-fully-loaded tile can be rendered without losing detail that * was...
  * `_onLayerAdded` **(Many-Argument Workhorses)** (Impact: 34.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 201 instances
* *State Mutation (weighted view):* 821
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 211`, Structural Keywords (return/def/void/export) `structural_boundaries: 260`, Calls & Signatures With Arguments `args: 113`, Function Declarations `func_start: 105`
* *Risk/State:* State Mutation `state_mutation: 419`
* *Architecture:* Public / Exported Surface `api: 66`, Imports & Includes `import: 53`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 30`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.151
  * `Betweenness (structural):` 7e-06 | `Closeness (structural):` 0.000335
  * `Imports (Out-Degree: 53):` BoundingSphere.js, BoxOutlineGeometry.js, Cartesian2.js, Cartesian3.js, Cartesian4.js, Cartographic.js, Color.js, ColorGeometryInstanceAttribute.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/engine/Source/Scene/Cesium3DTileset.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.113)
- **Top Global Matches:** file_cluster_15: 8.113, file_cluster_4: 8.869, file_cluster_11: 8.902
- **Magnitude:** 1780.28 | **LOC:** 3934 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **65**; blast radius 0.233; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (70.6%), Complexity Load (formerly Cognitive Load) (46.9%), Connectivity (formerly Api Exposure) (38.6%)
- **Documentation Coverage:** 5.042% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Cesium3DTileset` **(Many-Argument Workhorses)** (Impact: 126.9)
    * *Intent:* * scene.primitives.add(tileset); * * // Common settings for the dynamicScreenSpaceError optimization...
  * `updateTiles` **(Many-Argument Workhorses)** (Impact: 52.7)
    * *Intent:* /** */
  * `updateForPass` **(Many-Argument Workhorses)** (Impact: 41.9)
    * *Intent:* /** */
  * `loadTileset` **(Many-Argument Workhorses)** (Impact: 29.5)
    * *Intent:* /** * Loads the main tileset JSON file or a tileset JSON file referenced from a tile. * * or when th...
  * `addTileDebugLabel` **(Many-Argument Workhorses)** (Impact: 23.2)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 286 instances
* *Async & Concurrency (weighted view):* 34
* *State Mutation (weighted view):* 960
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 230`, Structural Keywords (return/def/void/export) `structural_boundaries: 228`, Calls & Signatures With Arguments `args: 120`, Function Declarations `func_start: 111`
* *Risk/State:* State Mutation `state_mutation: 388`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 65`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 66`, Documentation Blocks `doc: 142`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 0.000293 | `Closeness (structural):` 0.001724
  * `Imports (Out-Degree: 65):` ApproximateTerrainHeights.js, BoundingSphere.js, Cartesian2.js, Cartesian3.js, Cartographic.js, Check.js, Color.js, Credit.js...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `packages/engine/Source/Scene/Primitive.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.323)
- **Top Global Matches:** file_cluster_4: 6.323, file_cluster_6: 8.115, file_cluster_15: 13.348
- **Magnitude:** 1678.44 | **LOC:** 2505 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **40**; blast radius 0.298; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.3%), Complexity Load (formerly Cognitive Load) (62.8%), Connectivity (formerly Api Exposure) (36.4%)
- **Documentation Coverage:** 72.4138% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(Compute Cores)** (Impact: 71.1)
    * *Intent:* /** * get the draw commands needed to render this primitive. * <p> * Do not call this function direc...
  * `updateAndQueueCommands` **(Many-Argument Workhorses)** (Impact: 57.4)
  * `loadAsynchronous` **(Many-Argument Workhorses)** (Impact: 47.8)
  * `modifyForEncodedNormals` **(Compute Cores)** (Impact: 47.1)
  * `createCommands` **(Many-Argument Workhorses)** (Impact: 44.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 243 instances
* *Async & Concurrency (weighted view):* 31
* *State Mutation (weighted view):* 902
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 226`, Structural Keywords (return/def/void/export) `structural_boundaries: 181`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 53`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 416`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 21`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.298
  * `Betweenness (structural):` 0.000155 | `Closeness (structural):` 0.007349
  * `Imports (Out-Degree: 40):` BoundingSphere.js, Cartesian2.js, Cartesian3.js, Cartesian4.js, Cartographic.js, Color.js, ComponentDatatype.js, DeveloperError.js...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `packages/engine/Source/Scene/Model/Model.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.237)
- **Top Global Matches:** file_cluster_15: 8.237, file_cluster_11: 8.816, file_cluster_10: 9.066
- **Magnitude:** 1532.0 | **LOC:** 3341 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **44**; blast radius 0.181; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (67.0%), Complexity Load (formerly Cognitive Load) (51.5%), Connectivity (formerly Api Exposure) (39.1%)
- **Documentation Coverage:** 25.7862% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Model` **(Many-Argument Workhorses)** (Impact: 85.4)
    * *Intent:* * * * */
  * `update` **(Compute Cores)** (Impact: 35.6)
    * *Intent:* /** * get the draw commands needed to render this primitive. * <p> * Do not call this function direc...
  * `fromGltfAsync` **(Defensive Guards)** (Impact: 24.0)
    * *Intent:* * } * }); * viewer.scene.primitives.add(model); * model.readyEvent.addEventListener(() => { * model....
  * `destroy` **(I/O & Config Routines)** (Impact: 19.6)
    * *Intent:* * release of WebGL resources, instead of relying on the garbage collector to destroy this object. * ...
  * `submitDrawCommands` **(Compute Cores)** (Impact: 18.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 227 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 759
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 204`, Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 153`, Function Declarations `func_start: 149`
* *Risk/State:* State Mutation `state_mutation: 305`
* *Architecture:* Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 88`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.181
  * `Betweenness (structural):` 0.000242 | `Closeness (structural):` 0.001644
  * `Imports (Out-Degree: 44):` BoundingSphere.js, Cartesian3.js, Cartographic.js, Check.js, Color.js, Credit.js, DeveloperError.js, DistanceDisplayCondition.js...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `packages/engine/Source/Scene/TerrainFillMesh.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.749)
- **Top Global Matches:** file_cluster_8: 7.749, file_cluster_6: 9.489, file_cluster_4: 17.737
- **Magnitude:** 1513.38 | **LOC:** 2223 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **20**; blast radius 0.148; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.2%), Complexity Load (formerly Cognitive Load) (55.2%), Connectivity (formerly Api Exposure) (20.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `propagateEdge` **(Many-Argument Workhorses)** (Impact: 128.6)
  * `visitRenderedTiles` **(Many-Argument Workhorses)** (Impact: 116.2)
  * `addEdgeMesh` **(Many-Argument Workhorses)** (Impact: 94.4)
  * `getCornerFromEdge` **(Many-Argument Workhorses)** (Impact: 87.8)
  * `createFillMesh` **(Many-Argument Workhorses)** (Impact: 72.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 197 instances
* *State Mutation (weighted view):* 670
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 198`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 24`
* *Risk/State:* State Mutation `state_mutation: 276`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 20`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.148
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000377
  * `Imports (Out-Degree: 20):` AttributeCompression.js, BoundingSphere.js, Cartesian2.js, Cartesian3.js, Cartesian4.js, Cartographic.js, DeveloperError.js, HeightmapTerrainData.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/engine/Source/Core/Matrix4.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.152)
- **Top Global Matches:** file_cluster_4: 6.152, file_cluster_15: 8.421, file_cluster_16: 9.862
- **Magnitude:** 1437.46 | **LOC:** 3234 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **135** in-repo importer(s); it depends on **9**; blast radius 2.195; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (95.0%), Guard Balance (formerly Safety Score) (71.0%), Complexity Load (formerly Cognitive Load) (46.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Matrix4` **(Many-Argument Workhorses)** (Impact: 71.8)
    * *Intent:* */
  * `equalsEpsilon` **(Compute Cores)** (Impact: 41.2)
    * *Intent:* * * // b = [10.0, 14.0, 18.0, 22.0] * // [11.0, 15.0, 19.0, 23.0] * // [12.0, 16.0, 20.0, 24.0] * //...
  * `equals` **(Compute Cores)** (Impact: 34.4)
    * *Intent:* * * // b = [10.0, 14.0, 18.0, 22.0] * // [11.0, 15.0, 19.0, 23.0] * // [12.0, 16.0, 20.0, 24.0] * //...
  * `equalsArray` **(Compute Cores)** (Impact: 33.0)
    * *Intent:* /** */
  * `computeViewportTransformation` **(Many-Argument Workhorses)** (Impact: 22.6)
    * *Intent:* * * // Create viewport transformation using an explicit viewport and depth range. * const m = Cesium...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 61 instances
* *State Mutation (weighted view):* 896
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 63`
* *Risk/State:* State Mutation `state_mutation: 774`, Commented-Out Code `dead_code: 10`
* *Architecture:* Public / Exported Surface `api: 47`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 83`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.195
  * `Betweenness (structural):` 4.3e-05 | `Closeness (structural):` 0.0565
  * `Imports (Out-Degree: 9):` Cartesian3.js, Cartesian4.js, Check.js, DeveloperError.js, Frozen.js, Math.js, Matrix3.js, RuntimeError.js...
  * `Imported By (In-Degree: 135):` (Excluded from Brief to save tokens)

### `packages/engine/Source/Scene/PolylineCollection.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.959)
- **Top Global Matches:** file_cluster_6: 6.959, file_cluster_4: 7.961, file_cluster_15: 15.01
- **Magnitude:** 1383.74 | **LOC:** 1948 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **37**; blast radius 0.167; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.3%), Guard Balance (formerly Safety Score) (73.1%), Connectivity (formerly Api Exposure) (31.3%)
- **Documentation Coverage:** 70.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write` **(Many-Argument Workhorses)** (Impact: 114.2)
  * `writeUpdate` **(Many-Argument Workhorses)** (Impact: 80.9)
  * `createCommandLists` **(Many-Argument Workhorses)** (Impact: 76.3)
  * `update` **(Compute Cores)** (Impact: 58.0)
    * *Intent:* /** * get the draw commands needed to render this primitive. * <p> * Do not call this function direc...
  * `createVertexArrays` **(Many-Argument Workhorses)** (Impact: 46.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 214 instances
* *State Mutation (weighted view):* 772
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 180`, Structural Keywords (return/def/void/export) `structural_boundaries: 151`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`
* *Risk/State:* State Mutation `state_mutation: 344`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 5`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 13`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.167
  * `Betweenness (structural):` 2e-05 | `Closeness (structural):` 0.0014
  * `Imports (Out-Degree: 34):` BoundingSphere.js, Cartesian2.js, Cartesian3.js, Cartesian4.js, Cartographic.js, Color.js, ComponentDatatype.js, DeveloperError.js...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/engine/Source/Scene/BillboardCollection.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.352)
- **Top Global Matches:** file_cluster_15: 7.352, file_cluster_11: 8.624, file_cluster_4: 8.761
- **Magnitude:** 1329.76 | **LOC:** 2151 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 30.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **38**; blast radius 0.179; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (77.5%), Guard Balance (formerly Safety Score) (72.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (51.1%)
- **Documentation Coverage:** 56.8966% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(Compute Cores)** (Impact: 189.6)
    * *Intent:* /** * get the draw commands needed to render this primitive. * <p> * Do not call this function direc...
  * `BillboardCollection` **(Compute Cores)** (Impact: 30.3)
    * *Intent:* * * // Create a billboard collection with two billboards * const billboards = scene.primitives.add(n...
  * `updateMode` **(Many-Argument Workhorses)** (Impact: 25.1)
  * `writeCompressedAttribute3` **(Many-Argument Workhorses)** (Impact: 24.9)
  * `recomputeActualPositions` **(Many-Argument Workhorses)** (Impact: 23.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 225 instances
* *State Mutation (weighted view):* 762
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 156`, Structural Keywords (return/def/void/export) `structural_boundaries: 143`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 50`
* *Risk/State:* State Mutation `state_mutation: 312`
* *Architecture:* File & Network I/O `io: 23`, Public / Exported Surface `api: 9`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 22`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.179
  * `Betweenness (structural):` 2.2e-05 | `Closeness (structural):` 0.002328
  * `Imports (Out-Degree: 36):` AttributeCompression.js, BoundingRectangle.js, BoundingSphere.js, Cartesian2.js, Cartesian3.js, Check.js, Color.js, ComponentDatatype.js...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/engine/Source/Core/RectangleGeometry.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.264)
- **Top Global Matches:** file_cluster_6: 5.264, file_cluster_4: 10.899, file_cluster_8: 13.84
- **Magnitude:** 1325.66 | **LOC:** 1481 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **26**; blast radius 0.182; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.7%), Complexity Load (formerly Cognitive Load) (58.9%), Connectivity (formerly Api Exposure) (26.9%)
- **Documentation Coverage:** 45.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructExtrudedRectangle` **(Many-Argument Workhorses)** (Impact: 131.7)
  * `constructRectangle` **(Many-Argument Workhorses)** (Impact: 64.2)
  * `calculateAttributesWall` **(Many-Argument Workhorses)** (Impact: 36.0)
  * `calculateAttributes` **(Many-Argument Workhorses)** (Impact: 34.5)
  * `createGeometry` **(Compute Cores)** (Impact: 21.3)
    * *Intent:* /** * Computes the geometric representation of a rectangle, including its vertices, indices, and a b...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 285 instances
* *State Mutation (weighted view):* 921
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 146`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`
* *Risk/State:* State Mutation `state_mutation: 351`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.182
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.000566
  * `Imports (Out-Degree: 26):` BoundingSphere.js, Cartesian2.js, Cartesian3.js, Cartographic.js, Check.js, ComponentDatatype.js, DeveloperError.js, Ellipsoid.js...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/engine/Source/Scene/Cesium3DTile.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.257)
- **Top Global Matches:** file_cluster_4: 7.257, file_cluster_15: 7.396, file_cluster_11: 8.651
- **Magnitude:** 1252.32 | **LOC:** 2476 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **45**; blast radius 0.157; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (76.6%), Guard Balance (formerly Safety Score) (66.6%), Complexity Load (formerly Cognitive Load) (40.1%)
- **Documentation Coverage:** 5.9701% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Cesium3DTile` **(Many-Argument Workhorses)** (Impact: 86.8)
    * *Intent:* /** * the content is loaded on-demand when needed based on the view. * <p> * </p> * */
  * `applyDebugSettings` **(Many-Argument Workhorses)** (Impact: 80.4)
    * *Intent:* /** */
  * `isPriorityDeferred` **(Many-Argument Workhorses)** (Impact: 31.0)
    * *Intent:* /** */
  * `createBoundingVolume` **(Many-Argument Workhorses)** (Impact: 30.5)
    * *Intent:* /** * Create a bounding volume from the tile's bounding volume header. * * * */
  * `processArrayBuffer` **(Many-Argument Workhorses)** (Impact: 28.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 142 instances
* *Async & Concurrency (weighted view):* 60
* *State Mutation (weighted view):* 560
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 155`, Structural Keywords (return/def/void/export) `structural_boundaries: 165`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 58`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 276`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 45`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 79`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.157
  * `Betweenness (structural):` 9.7e-05 | `Closeness (structural):` 0.00137
  * `Imports (Out-Degree: 45):` BoundingSphere.js, Cartesian3.js, Color.js, ColorGeometryInstanceAttribute.js, CullingVolume.js, Ellipsoid.js, Intersect.js, JulianDate.js...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/engine/Specs/Scene/Model/ModelSpec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.205)
- **Top Global Matches:** file_cluster_10: 7.205, file_cluster_15: 8.929, file_cluster_2: 9.367
- **Magnitude:** 1227.2 | **LOC:** 5109 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.146; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (75.9%), Guard Balance (formerly Safety Score) (44.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (8.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `verifyDebugWireframe` **(Many-Argument Workhorses)** (Impact: 20.4)
  * `verifyRender` **(Defensive Guards)** (Impact: 19.6)
  * `setFeaturesWithOpacity` **(Many-Argument Workhorses)** (Impact: 6.9)
  * `zoomTo` **(Defensive Guards)** (Impact: 3.9)
  * `viewFog` **(State Mutators)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 60 instances
* *Amplified Cascading Flux:* 42 instances
* *Async & Concurrency (weighted view):* 732
* *State Mutation (weighted view):* 347
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 337`, Calls & Signatures With Arguments `args: 336`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 263`, Commented-Out Code `dead_code: 2`
* *Architecture:* Async & Concurrency `concurrency: 432`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Test Assertions `test: 850`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.146
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` createScene.js, pollToPromise.js, index.js, loadAndZoomToModelAsync.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/engine/Specs/Scene/BillboardCollectionSpec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.066)
- **Top Global Matches:** file_cluster_10: 6.066, file_cluster_11: 7.884, file_cluster_2: 8.746
- **Magnitude:** 1190.3 | **LOC:** 2801 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.146; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (46.5%), Complexity Load (formerly Cognitive Load) (45.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (11.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `invokeCallback` **(Callbacks & Closures)** (Impact: 1.6)
  * `image` **(Interface Declarations)** (Impact: 1.1)
  * `image` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 115 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 728
* *State Mutation (weighted view):* 413
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 233`, Calls & Signatures With Arguments `args: 291`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 405`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Async & Concurrency `concurrency: 153`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 576`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.146
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` createScene.js, pollToPromise.js, index.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/engine/Source/Workers/decodeI3S.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.657)
- **Top Global Matches:** file_cluster_4: 5.657, file_cluster_6: 8.505, file_cluster_15: 12.157
- **Magnitude:** 1190.26 | **LOC:** 1656 | **CtrlFlow:** 12.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.146; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.3%), Complexity Load (formerly Cognitive Load) (65.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generateGltfBuffer` **(Many-Argument Workhorses)** (Impact: 114.7)
  * `decodeDracoAttribute` **(Many-Argument Workhorses)** (Impact: 52.8)
  * `generateNormals` **(Many-Argument Workhorses)** (Impact: 46.1)
  * `generateIndexArray` **(Many-Argument Workhorses)** (Impact: 41.2)
  * `decodeDracoEncodedGeometry` **(Compute Cores)** (Impact: 38.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 158 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 561
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 153`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 38`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 245`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.146
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` Cartesian3.js, Cartographic.js, Color.js, Ellipsoid.js, Math.js, Matrix3.js, WebMercatorProjection.js, defined.js...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/engine/Source/Core/CorridorGeometry.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.024)
- **Top Global Matches:** file_cluster_4: 7.024, file_cluster_6: 7.128, file_cluster_15: 14.213
- **Magnitude:** 1181.72 | **LOC:** 1412 | **CtrlFlow:** 9.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **21**; blast radius 0.193; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (79.4%), Complexity Load (formerly Cognitive Load) (55.5%), Connectivity (formerly Api Exposure) (30.1%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `combine` **(Many-Argument Workhorses)** (Impact: 91.6)
  * `extrudedAttributes` **(Many-Argument Workhorses)** (Impact: 57.5)
  * `computePositionsExtruded` **(Many-Argument Workhorses)** (Impact: 28.7)
  * `computeRectangle` **(Many-Argument Workhorses)** (Impact: 23.1)
  * `createGeometry` **(Compute Cores)** (Impact: 15.4)
    * *Intent:* /** * Computes the geometric representation of a corridor, including its vertices, indices, and a bo...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 226 instances
* *State Mutation (weighted view):* 855
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 100`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`
* *Risk/State:* State Mutation `state_mutation: 403`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.193
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.000566
  * `Imports (Out-Degree: 21):` BoundingSphere.js, Cartesian3.js, Cartographic.js, Check.js, ComponentDatatype.js, CornerType.js, CorridorGeometryLibrary.js, Ellipsoid.js...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `packages/sandcastle/src/SharePopover.tsx` (TYPESCRIPT) | Magnitude: 36.6 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 88), UI Components (ui_framework: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `packages/engine/Specs/DataSources/PolylineOutlineMaterialPropertySpec.js` (JAVASCRIPT) | Magnitude: 52.0 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 196), Test Assertions (test: 46), State Mutation (state_mutation: 33), Variable Declarations (core_var_decl: 23)
- `packages/engine/Source/DataSources/DataSource.js` (JAVASCRIPT) | Magnitude: 21.16 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Documentation Blocks (doc: 12), Branches & Conditionals (branch: 4), Calls & Signatures With Arguments (args: 3)
- `packages/engine/Specs/Core/Intersections2DSpec.js` (JAVASCRIPT) | Magnitude: 26.28 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 561), Test Assertions (test: 206), Variable Declarations (core_var_decl: 36), snake_case Names (design_snake_case: 36)
- `packages/engine/Specs/Scene/Model/PickingPipelineStageSpec.js` (JAVASCRIPT) | Magnitude: 101.12 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 289), Variable Declarations (core_var_decl: 67), Test Assertions (test: 54), camelCase Names (design_camel_case: 41)
- `Specs/MockDataSource.js` (JAVASCRIPT) | Magnitude: 22.1 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: State Mutation (state_mutation: 13), Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `packages/sandcastle/gallery/custom-primitive-dev/main.js` (JAVASCRIPT) | Magnitude: 82.58 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 200), Variable Declarations (core_var_decl: 60), snake_case Names (design_snake_case: 33), State Mutation (state_mutation: 32)
- `packages/engine/Source/Core/Heap.js` (JAVASCRIPT) | Magnitude: 145.14 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 108), State Mutation (state_mutation: 34), Variable Declarations (core_var_decl: 30), snake_case Names (design_snake_case: 27)
- `packages/engine/Source/DataSources/TimeIntervalCollectionProperty.js` (JAVASCRIPT) | Magnitude: 35.94 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 7)
- `packages/engine/Source/Renderer/Texture3D.js` (JAVASCRIPT) | Magnitude: 269.46 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 468), Variable Declarations (core_var_decl: 53), Branches & Conditionals (branch: 46), State Mutation (state_mutation: 45)
- `packages/widgets/Source/VRButton/VRButtonViewModel.js` (JAVASCRIPT) | Magnitude: 141.52 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 136), Branches & Conditionals (branch: 30), State Mutation (state_mutation: 24), Calls & Signatures With Arguments (args: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `packages/sandcastle/public/templates/bucket.css` (CSS) | Magnitude: 1.15 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Class / Struct Declarations (class_start: 9), Public / Exported Surface (api: 6), Defensive Checks (assert/try/guards) (safety: 4)
- `Apps/Sandcastle/gallery/Imagery Color To Alpha.html` (HTML) | Magnitude: 28.2 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Variable Declarations (core_var_decl: 25), snake_case Names (design_snake_case: 22), Calls & Signatures With Arguments (args: 13)
- `Apps/Sandcastle/gallery/Scene Rendering Performance.html` (HTML) | Magnitude: 126.3 | Delta: **0.134** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 307), Variable Declarations (core_var_decl: 50), snake_case Names (design_snake_case: 42), Calls & Signatures With Arguments (args: 38)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `Apps/Sandcastle/gallery/development/Rectangle Outline.html` (HTML) | Magnitude: 22.66 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Variable Declarations (core_var_decl: 18), snake_case Names (design_snake_case: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 8)
- `Apps/Sandcastle/gallery/development/Wall Outline.html` (HTML) | Magnitude: 22.68 | Delta: **0.122** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Variable Declarations (core_var_decl: 18), snake_case Names (design_snake_case: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `packages/engine/Source/Scene/GltfDracoLoader.js` (JAVASCRIPT) | Magnitude: 145.34 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 158), State Mutation (state_mutation: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Variable Declarations (core_var_decl: 25)
- `packages/engine/Source/Scene/Cesium3DTileFeature.js` (JAVASCRIPT) | Magnitude: 109.38 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 129), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Branches & Conditionals (branch: 23), Calls & Signatures With Arguments (args: 20)
- `packages/engine/Source/DataSources/ScaledPositionProperty.js` (JAVASCRIPT) | Magnitude: 70.98 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 15), State Mutation (state_mutation: 13), Branches & Conditionals (branch: 10)
- `packages/engine/Source/Renderer/CubeMap.js` (JAVASCRIPT) | Magnitude: 242.98 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 438), Structural Keywords (return/def/void/export) (structural_boundaries: 62), Variable Declarations (core_var_decl: 50), State Mutation (state_mutation: 47)
- `packages/engine/Source/Workers/createVerticesFromCesium3DTilesTerrain.js` (JAVASCRIPT) | Magnitude: 7.0 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Variable Declarations (core_var_decl: 7), camelCase Names (design_camel_case: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `packages/engine/Source/Scene/CullFace.js` (JAVASCRIPT) | Magnitude: 14.64 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 4), Space Indentation (indent_spaces: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Branches & Conditionals (branch: 1)
- `packages/engine/Source/Core/Iso8601.js` (JAVASCRIPT) | Magnitude: 16.4 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Documentation Blocks (doc: 4), Variable Declarations (core_var_decl: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `packages/widgets/Source/widgets.css` (CSS) | Magnitude: 0.77 | Delta: **0.138** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Imports & Includes (import: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `packages/engine/Specs/DataSources/PolylineVolumeGraphicsSpec.js` (JAVASCRIPT) | Magnitude: 55.04 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 196), Test Assertions (test: 68), State Mutation (state_mutation: 36), Variable Declarations (core_var_decl: 22)
- `Apps/Sandcastle/gallery/Box.html` (HTML) | Magnitude: 24.84 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Variable Declarations (core_var_decl: 19), snake_case Names (design_snake_case: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 8)
- `packages/engine/Source/Workers/createTaskProcessorWorker.js` (JAVASCRIPT) | Magnitude: 55.76 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), State Mutation (state_mutation: 9), Defensive Checks (assert/try/guards) (safety: 5), Async & Concurrency (concurrency: 5)
- `Apps/Sandcastle/gallery/development/Ground Primitive Materials.html` (HTML) | Magnitude: 125.48 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 506), Calls & Signatures With Arguments (args: 45), Function Declarations (func_start: 42), State Mutation (state_mutation: 27)
- `packages/sandcastle/src/SettingsModal.css` (CSS) | Magnitude: 0.77 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), UI Components (ui_framework: 6), Class / Struct Declarations (class_start: 4), Closures & Lambdas (closures: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `packages/engine/Source/Core/PolygonGeometryLibrary.js` (JAVASCRIPT) | Magnitude: 1066.86 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 947), Variable Declarations (core_var_decl: 254), State Mutation (state_mutation: 242), Structural Keywords (return/def/void/export) (structural_boundaries: 146)
- `packages/widgets/Source/Timeline/Timeline.js` (JAVASCRIPT) | Magnitude: 707.22 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 781), State Mutation (state_mutation: 207), Variable Declarations (core_var_decl: 127), Branches & Conditionals (branch: 104)
- `packages/engine/Source/Core/CorridorGeometry.js` (JAVASCRIPT) | Magnitude: 1181.72 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1128), State Mutation (state_mutation: 403), Variable Declarations (core_var_decl: 294), snake_case Names (design_snake_case: 141)
- `packages/widgets/Source/Viewer/viewerDragDropMixin.js` (JAVASCRIPT) | Magnitude: 164.16 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 203), Branches & Conditionals (branch: 29), Variable Declarations (core_var_decl: 27), Calls & Signatures With Arguments (args: 25)
- `packages/engine/Source/Scene/Cesium3DTile.js` (JAVASCRIPT) | Magnitude: 1252.32 | Delta: **0.139** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1327), State Mutation (state_mutation: 276), Variable Declarations (core_var_decl: 226), Structural Keywords (return/def/void/export) (structural_boundaries: 165)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `packages/sandcastle/gallery/circles-and-ellipses/main.js` (JAVASCRIPT) | Magnitude: 18.7 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Variable Declarations (core_var_decl: 4), State Mutation (state_mutation: 3), camelCase Names (design_camel_case: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `packages/engine/Source/Core/ApproximateTerrainHeights.js` (JAVASCRIPT) | Magnitude: 136.9 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 155), Variable Declarations (core_var_decl: 45), camelCase Names (design_camel_case: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 31)
- `packages/engine/Source/Scene/GltfPipeline/parseGlb.js` (JAVASCRIPT) | Magnitude: 68.46 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Variable Declarations (core_var_decl: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 17), camelCase Names (design_camel_case: 16)
- `packages/engine/Source/Core/getAbsoluteUri.js` (JAVASCRIPT) | Magnitude: 27.44 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Branches & Conditionals (branch: 7), State Mutation (state_mutation: 3)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `packages/engine/Source/Scene/GaussianSplatPrimitive.js` -> Churn: **100.0%** | Cog Load: 51.0132% | Debt: 0.0%
- `packages/engine/Source/Scene/CubeMapPanorama.js` -> Churn: **88.24%** | Cog Load: 52.2093% | Debt: 0.0%
- `packages/engine/Source/Scene/GltfLoader.js` -> Churn: **76.48%** | Cog Load: 57.9594% | Debt: 0.0%
- `packages/sandcastle/src/Gallery/GalleryItemStore.ts` -> Churn: **73.7%** | Cog Load: 56.3269% | Debt: 0.0%
- `packages/engine/Source/DataSources/PathVisualizer.js` -> Churn: **72.02%** | Cog Load: 66.3028% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `packages/engine/Source/DataSources/KmlDataSource.js` -> **MohammadShujaullah** (100.0% isolated ownership) | Magnitude: 3296.68
- `packages/engine/Source/Scene/Scene.js` -> **lukemckinstry** (100.0% isolated ownership) | Magnitude: 2595.72
- `packages/engine/Source/Scene/ScreenSpaceCameraController.js` -> **Leafmire** (100.0% isolated ownership) | Magnitude: 1815.52
- `packages/engine/Specs/Scene/Cesium3DTilesetSpec.js` -> **Matt Schwartz** (100.0% isolated ownership) | Magnitude: 1791.14
- `packages/engine/Source/Core/RectangleGeometry.js` -> **MohammadShujaullah** (100.0% isolated ownership) | Magnitude: 1325.66

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `packages/engine/Source/Core/Transforms.js` -> **Severity: 0.059** (Bridge: 0.0006 * Flux: 99.9617%)
- `packages/engine/Source/Core/Resource.js` -> **Severity: 0.057** (Bridge: 0.0006 * Flux: 99.9973%)
- `packages/engine/Source/Scene/Cesium3DTileset.js` -> **Severity: 0.029** (Bridge: 0.0003 * Flux: 100.0%)
- `packages/engine/Source/Core/Rectangle.js` -> **Severity: 0.028** (Bridge: 0.0003 * Flux: 100.0%)
- `packages/engine/Source/Core/Geometry.js` -> **Severity: 0.024** (Bridge: 0.0002 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/engine/Source/Core/Cartesian3.js` -> **Severity: 10.721** (Embedded: 0.1591 * Error Risk: 67.3746%)
- `packages/engine/Source/Core/Check.js` -> **Severity: 10.172** (Embedded: 0.159 * Error Risk: 63.9868%)
- `packages/engine/Source/Core/DeveloperError.js` -> **Severity: 10.142** (Embedded: 0.1694 * Error Risk: 59.8688%)
- `packages/engine/Source/Core/Math.js` -> **Severity: 9.262** (Embedded: 0.1286 * Error Risk: 72.0237%)
- `packages/engine/Source/Core/Frozen.js` -> **Severity: 4.898** (Embedded: 0.091 * Error Risk: 53.8495%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `packages/engine/Source/Core/DeveloperError.js` -> **Severity: 1725.88** (Blast Radius: 43.147 * Doc Risk: 40.0%)
- `Apps/Sandcastle/Sandcastle-header.js` -> **Severity: 1360.9** (Blast Radius: 13.609 * Doc Risk: 100.0%)
- `Specs/createScene.js` -> **Severity: 1199.9** (Blast Radius: 11.999 * Doc Risk: 100.0%)
- `Specs/pollToPromise.js` -> **Severity: 758.4** (Blast Radius: 7.584 * Doc Risk: 100.0%)
- `Specs/createCanvas.js` -> **Severity: 688.9** (Blast Radius: 6.889 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 692 literal sites + 2 sites through wrappers = 694
- **`panics_and_aborts`:** 1928 literal sites + 19 sites through wrappers = 1947

- `handleError` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `packages/engine/Source/Scene/GltfLoader.js`
- `handleError` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `packages/engine/Source/Scene/GltfVertexBufferLoader.js`
- `handleError` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `packages/engine/Source/Scene/GltfIndexBufferLoader.js`
- `handleError` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `packages/engine/Source/Scene/GltfJsonLoader.js`
- `handleError` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `packages/engine/Source/Scene/GltfSpzLoader.js`
- `handleError` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `packages/engine/Source/Scene/GltfDracoLoader.js`
- `highlightLine` (function, debug_prints, primitive): 2 call sites in 1 files -- `packages/sandcastle/src/App.tsx`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 70270 call pairs -- scoped 35.1%, unique 0.0%, ambiguous 12.4%, external 52.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 62370 | 38.3% | 0.0% | 13.7% | 48.0% |
| html | 7101 | 8.7% | 0.0% | 0.0% | 91.3% |
| typescript | 763 | 19.4% | 0.1% | 19.5% | 60.9% |
| python | 31 | 29.0% | 0.0% | 0.0% | 71.0% |
| shell | 5 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1858 source files by call graph, 0 headers by include count, 2121 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/engine/Source/Core/Cartesian3.js` | 518 (+243 possible) | 288 | 228 |
| `packages/engine/Source/Core/DeveloperError.js` | 392 | 963 | 1274 |
| `packages/engine/Source/Core/Cartesian2.js` | 202 (+14 possible) | 114 | 133 |
| `packages/engine/Source/Core/destroyObject.js` | 178 | 182 | 2 |
| `packages/engine/Source/Core/Color.js` | 158 (+13 possible) | 85 | 70 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @cesium/engine | 120 | 120 | 0 |
| react | 22 | 22 | 0 |
| urijs | 20 | 20 | 0 |
| @stratakit/bricks | 13 | 14 | 0 |
| @ariakit/react | 8 | 8 | 0 |
| @stratakit/foundations | 8 | 8 | 0 |
| globby | 7 | 7 | 0 |
| yargs | 6 | 8 | 0 |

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
