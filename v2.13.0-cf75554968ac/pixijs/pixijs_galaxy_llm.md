# ARCHITECTURAL_BRIEF: pixijs
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/pixijs/pixijs.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1575 analyzed artifact(s), 114339 LOC.
- **Load-bearing artifact:** `src/scene/container/Container.ts` -- 506 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/rendering/index.ts` -- pulls in 236 dependencies, the widest assembly point in the scan.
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
| Total Artifacts | 3149 |
| Analyzed Artifacts (Scanned) | 1575 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1574 |
| Total LOC | 114339 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 50.0% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4895 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2075 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 19.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.6662 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 69 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 1394 | 108244 | 88.5% |
| MARKDOWN | 57 | 0 | 3.6% |
| GLSL | 41 | 888 | 2.6% |
| JSON | 26 | 1325 | 1.7% |
| YAML | 19 | 455 | 1.2% |
| JAVASCRIPT | 16 | 2737 | 1.0% |
| XML | 11 | 1 | 0.7% |
| PLAINTEXT | 8 | 1 | 0.5% |
| HTML | 2 | 21 | 0.1% |
| CSS | 1 | 667 | 0.1% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 1574 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 21%, Large Core Modules 15%, Data / Markup / Trivial 13%, Many-Argument Workhorses Files 10%, Large Core Modules (3) 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1508 | 95.7% |
| Unknown | 1 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 64 | 4.1% |
| Static: Minified & Vendor Opaque Mass | 2 | 0.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1574*

**Composition by Extension & Reason:**
- `.png`: 1438x Excluded (Explicitly Denied Extension: '.png')
- `.jpg`: 17x Excluded (Explicitly Denied Extension: '.jpg')
- `.wgsl`: 10x Unsupported Format (.wgsl), 5x Excluded (Unsupported Extension: '.wgsl')
- `.dds`: 13x Excluded (Binary Format Detected), 2x Excluded (Unsupported Extension: '.dds')
- `.fnt`: 10x Unsupported Format (.fnt), 3x Excluded (Unsupported Extension: '.fnt')
- `.ktx`: 9x Excluded (Binary Format Detected), 1x Excluded (Unsupported Extension: '.ktx')
- `.webp`: 9x Excluded (Explicitly Denied Extension: '.webp')
- `.ts`: 2x Excluded (Saturation: Line 9 exceeds 500 chars), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 88 exceeds 500 chars)
- `.json`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: .vscode), 1x Excluded (Massive Static Asset Blob: 32765 LOC)
- `no_extension`: 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ttf`: 7x Excluded (Explicitly Denied Extension: '.ttf')
- `.woff2`: 4x Excluded (Explicitly Denied Extension: '.woff2')
- `.mp4`: 3x Excluded (Explicitly Denied Extension: '.mp4')
- `.js`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.html`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 98.1 | 12.6 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.8 | 37.2 | 51.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 1.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.9 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 20.1 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 27.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 32.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.6 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.2 | 0.4 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 67.0 | 8.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 44.6 | 20.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 844 | 269 | 1 | `src/color/Color.ts` |
| cleanup | 527 | 160 | 1 | `src/rendering/renderers/shared/texture/__tests__/ExternalSource.test.ts` |
| guards | 2278 | 365 | 5 | `src/scene/text/TextStyle.ts` |
| danger | 1033 | 246 | 1 | `src/unsafe-eval/uniforms/uniformSyncFunctions.ts` |
| concurrency | 2616 | 633 | 4 | `src/assets/__tests__/Assets.test.ts` |
| connectivity | 5482 | 1107 | 9 | `src/rendering/index.ts` |
| io | 86 | 32 | 0 | `src/compressed-textures/__tests__/ParseDDS.test.ts` |
| crypto | 0 | 0 | 0 | - |
| ipc | 23 | 9 | 0 | `src/assets/loader/workers/WorkerManager.ts` |
| time | 28 | 12 | 0 | `src/rendering/renderers/shared/__tests__/GCSystem.test.ts` |
| serialization | 11 | 5 | 0 | `scripts/plugins/typedoc-plugin-stackblitz.mjs` |
| regex | 272 | 100 | 0 | `src/rendering/renderers/gpu/shader/utils/extractStructAndGroups.ts` |
| events | 636 | 119 | 0 | `src/events/__tests__/EventSystem.test.ts` |
| tests | 7550 | 196 | 5 | `src/scene/container/__tests__/Container.test.ts` |
| docs | 5192 | 706 | 9 | `src/scene/container/Container.ts` |
| debt | 266 | 136 | 0 | `.github/ISSUE_TEMPLATE/bug_report.yml` |
| mutation | 28071 | 1339 | 42 | `transcoders/basis/basis_transcoder.js` |
| dead_code | 692 | 421 | 1 | `src/scene/container/__tests__/Container.Culling.test.ts` |
| credential | 7 | 4 | 0 | `src/utils/__tests__/path.test.ts` |
| threat | 101 | 84 | 0 | `src/assets/__tests__/Assets.test.ts` |
| ml_ai | 956 | 194 | 1 | `examples/graphics_dynamic.ts` |
| ui | 116 | 20 | 0 | `scripts/plugins/typedoc-custom.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `src/compressed-textures/__tests__/ParseDDS.test.ts` (Hits: 14)
- `src/compressed-textures/__tests__/ParseKTX.test.ts` (Hits: 10)
- `scripts/types/fixTypes.mts` (Hits: 9)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Container.ts** (`src/scene/container/Container.ts`) — 506 inbound connections
2. **index.ts** (`src/scene/index.ts`) — 377 inbound connections
3. **types.ts** (`tests/visual/types.ts`) — 354 inbound connections
4. **Assets.ts** (`src/assets/Assets.ts`) — 279 inbound connections
5. **index.ts** (`src/assets/index.ts`) — 205 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.ts** (`src/rendering/index.ts`) — 236 outbound dependencies
2. **index.ts** (`src/scene/index.ts`) — 192 outbound dependencies
3. **index.ts** (`src/filters/index.ts`) — 40 outbound dependencies
4. **index.ts** (`src/assets/index.ts`) — 37 outbound dependencies
5. **Container.ts** (`src/scene/container/Container.ts`) — 31 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `wordWrapTaggedLines` **(Many-Argument Workhorses)** (@ `src/scene/text/canvas/utils/measureTaggedText.ts`) -> Impact: **163.3** | LOC: 303
  * *Intent:* /** * Applies word wrapping to tagged text lines. * Breaks runs at word boundaries while maintaining style information. * @param runsByLine - Array of...
- `getBitmapTextLayout` **(Many-Argument Workhorses)** (@ `src/scene/text-bitmap/utils/getBitmapTextLayout.ts`) -> Impact: **150.6** | LOC: 284
  * *Intent:* /** * @param chars * @param style * @param font * @param trimEnd * @internal */
- `renderChildren` **(Many-Argument Workhorses)** (@ `src/scene/graphics/shared/svg/SVGParser.ts`) -> Impact: **139.3** | LOC: 236
  * *Intent:* /** * Recursively renders SVG elements and their children. * Handles styling inheritance and different SVG shape types. * @param svg - The SVG element...
- `buildLine` **(Many-Argument Workhorses)** (@ `src/scene/graphics/shared/buildCommands/buildLine.ts`) -> Impact: **130.7** | LOC: 391
  * *Intent:* /** * Builds a line to draw using the polygon method. * @param points * @param lineStyle * @param flipAlignment * @param closed * @param vertices * @p...
- `execute` **(Many-Argument Workhorses)** (@ `src/scene/graphics/canvas/CanvasGraphicsAdaptor.ts`) -> Impact: **119.6** | LOC: 244
- `recursive` **(Many-Argument Workhorses)** (@ `src/scene/graphics/shared/buildCommands/buildAdaptiveBezier.ts`) -> Impact: **116.7** | LOC: 187
  * *Intent:* // eslint-disable-next-line max-params
- `measureTaggedText` **(Many-Argument Workhorses)** (@ `src/scene/text/canvas/utils/measureTaggedText.ts`) -> Impact: **105.3** | LOC: 186
  * *Intent:* /** * Measures tagged text with multiple styles. * Handles per-run font measurement and per-line metrics. * @param text - The tagged text to measure *...
- `_renderTaggedTextToCanvas` **(Many-Argument Workhorses)** (@ `src/scene/text/canvas/CanvasTextGenerator.ts`) -> Impact: **103.8** | LOC: 264
  * *Intent:* /** * Renders tagged text (with per-run styles) to canvas. * @param measured - The measured text metrics containing runsByLine * @param style - The ba...
- `execute` **(Many-Argument Workhorses)** (@ `src/rendering/batcher/canvas/CanvasBatchAdaptor.ts`) -> Impact: **89.5** | LOC: 196
- `canvasTaggedTextSplitFromRuns` **(Many-Argument Workhorses)** (@ `src/scene/text/utils/canvasTextSplit.ts`) -> Impact: **87.6** | LOC: 187

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `__monolith__` | 5 | 5046.44 | 0.97% | 0.0% |
| `examples` | 87 | 3102.56 | 34.84% | 0.0% |
| `transcoders/basis` | 1 | 2314.58 | 95.85% | 18.97% |
| `src/scene/container/__tests__` | 32 | 2000.36 | 3.54% | 0.0% |
| `src/events` | 14 | 1754.18 | 11.11% | 1.24% |
| `src/scene/graphics/shared` | 7 | 1356.42 | 17.85% | 5.62% |
| `src/scene/graphics/shared/buildCommands` | 12 | 1316.58 | 36.22% | 0.83% |
| `src/scene/container` | 8 | 1074.2 | 18.63% | 4.62% |
| `src/scene/graphics/shared/path` | 3 | 1027.76 | 37.83% | 7.08% |
| `src/scene/text/canvas/utils` | 7 | 991.39 | 31.2% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/ISSUE_TEMPLATE/bug_report.yml` -> **100.0%** Exposure
- `types/Temp.d.ts` -> **100.0%** Exposure
- `scripts/jest/jest-snapshot-resolver.js` -> **99.3307%** Exposure
- `src/scene/text-html/utils/loadSVGImage.ts` -> **97.0688%** Exposure
- `src/unsafe-eval/ubo/uboSyncFunctions.ts` -> **84.5754%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `.stackblitz/bunny-mark/src/Bunny.js` -> **100.0%** Exposure
- `.stackblitz/bunny-mark/src/index.js` -> **100.0%** Exposure
- `transcoders/basis/basis_transcoder.js` -> **100.0%** Exposure
- `scripts/utils/autoGenerateUnsafeEvalFunctions.ts` -> **100.0%** Exposure
- `scripts/utils/bump.mts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `transcoders/basis/basis_transcoder.js` -> **10** Orphaned Functions | **0** Duplicates
- `src/scene/sprite-animated/__tests__/AnimatedSprite.test.ts` -> **0** Orphaned Functions | **8** Duplicates
- `src/events/__tests__/EventSystem.test.ts` -> **3** Orphaned Functions | **3** Duplicates
- `src/assets/loader/__tests__/Loader.test.ts` -> **1** Orphaned Functions | **3** Duplicates
- `src/scene/container/__tests__/display-status.test.ts` -> **0** Orphaned Functions | **4** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `9` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1158` packages imported that bypass the dependency whitelist.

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `transcoders/basis/basis_transcoder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.483)
- **Top Global Matches:** file_cluster_15: 7.483, file_cluster_10: 8.647, file_cluster_12: 9.0
- **Magnitude:** 2314.58 | **LOC:** 1265 | **CtrlFlow:** 51.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.214; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.9%), Guard Balance (formerly Safety Score) (92.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `craftInvokerFunction` **(Compute Cores)** (Impact: 62.5)
  * `__embind_register_std_string` **(Compute Cores)** (Impact: 49.7)
  * `genericPointerToWireType` **(Compute Cores)** (Impact: 41.5)
  * `__embind_register_class` **(Many-Argument Workhorses)** (Impact: 34.9)
  * `stringToUTF8Array` **(Compute Cores)** (Impact: 34.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 354 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 1174
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 425`, Structural Keywords (return/def/void/export) `structural_boundaries: 372`, Calls & Signatures With Arguments `args: 220`, Function Declarations `func_start: 194`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 466`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` fs, path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/events/EventBoundary.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.45)
- **Top Global Matches:** file_cluster_4: 6.45, file_cluster_6: 7.469, file_cluster_16: 13.647
- **Magnitude:** 824.22 | **LOC:** 1487 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **12**; blast radius 0.535; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.1%), Complexity Load (formerly Cognitive Load) (39.3%), Connectivity (formerly Api Exposure) (13.8%)
- **Documentation Coverage:** 5.7692% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `hitTestMoveRecursive` **(Many-Argument Workhorses)** (Impact: 70.4)
  * `mapPointerMove` **(Compute Cores)** (Impact: 57.6)
    * *Intent:* /** * Maps the upstream `pointermove` to downstream `pointerout`, `pointerover`, and `pointermove` e...
  * `hitTestRecursive` **(Many-Argument Workhorses)** (Impact: 45.1)
    * *Intent:* /** * @param currentTarget - The Container that is to be hit tested. * @param eventMode - The event ...
  * `mapPointerUp` **(Compute Cores)** (Impact: 41.2)
    * *Intent:* /** * Maps the upstream `pointerup` event to downstream `pointerup`, `pointerupoutside`, * and `clic...
  * `propagate` **(Compute Cores)** (Impact: 21.2)
    * *Intent:* /** * target `e.target`. * @param e - The event to propagate. * @param type - The type of event to p...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 90 instances
* *State Mutation (weighted view):* 324
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 155`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 144`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 43`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.535
  * `Betweenness (structural):` 9.7e-05 | `Closeness (structural):` 0.036057
  * `Imports (Out-Degree: 11):` Point, Renderable, Container, warn, EventBoundaryTypes, EventTicker, FederatedEvent, FederatedEventTarget...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/rendering/renderers/__tests__/Extract.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.14)
- **Top Global Matches:** file_cluster_10: 5.14, file_cluster_2: 6.885, file_cluster_13: 7.428
- **Magnitude:** 636.54 | **LOC:** 477 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (39.3%), Mutation Surface (formerly State Flux) (19.0%), Complexity Load (formerly Cognitive Load) (17.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Async & Concurrency (weighted view):* 68
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 23`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Async & Concurrency `concurrency: 58`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 84`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` init, WebGLRenderer, ExtractSystem, RenderTexture, Texture, @test-utils, maths, scene...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/scene/graphics/shared/GraphicsContext.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.626)
- **Top Global Matches:** file_cluster_15: 5.626, file_cluster_16: 7.342, file_cluster_11: 7.394
- **Magnitude:** 575.68 | **LOC:** 1285 | **CtrlFlow:** 16.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **26** in-repo importer(s); it depends on **19**; blast radius 2.594; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (83.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.2%)
- **Documentation Coverage:** 3.7383% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `texture` **(Many-Argument Workhorses)** (Impact: 32.9)
  * `containsPoint` **(Compute Cores)** (Impact: 27.4)
    * *Intent:* /** * Check to see if a point is contained within this geometry. * @param point - Point to check if ...
  * `fill` **(Many-Argument Workhorses)** (Impact: 21.3)
  * `destroy` **(Compute Cores)** (Impact: 20.5)
    * *Intent:* /** * Destroys the GraphicsData object. * @param options - Options parameter. A boolean will act as ...
  * `setTransform` **(Many-Argument Workhorses)** (Impact: 19.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 171
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 94`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 87`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 68`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 85`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.594
  * `Betweenness (structural):` 0.005987 | `Closeness (structural):` 0.187428
  * `Imports (Out-Degree: 18):` Color, Matrix, Point, PointData, GCSystem, Shader, Texture, uid...
  * `Imported By (In-Degree: 26):` (Excluded from Brief to save tokens)

### `src/utils/path.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.69)
- **Top Global Matches:** file_cluster_6: 5.69, file_cluster_4: 12.266, file_cluster_8: 12.576
- **Magnitude:** 572.02 | **LOC:** 940 | **CtrlFlow:** 31.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **1**; blast radius 1.864; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.5%), Complexity Load (formerly Cognitive Load) (40.7%), Connectivity (formerly Api Exposure) (26.7%)
- **Documentation Coverage:** 23.8095% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `normalizeStringPosix` **(Many-Argument Workhorses)** (Impact: 62.3)
    * *Intent:* // Resolves . and .. elements in a path with directory names
  * `basename` **(Many-Argument Workhorses)** (Impact: 49.7)
    * *Intent:* /** * Returns the last portion of a path * @param path - The path to test * @param ext - Optional ex...
  * `parse` **(Compute Cores)** (Impact: 47.7)
    * *Intent:* * // ext: '.png', * // name: 'baz' * // } * // Parse a file path * const parsedFile = path.parse('C:...
  * `extname` **(Compute Cores)** (Impact: 27.2)
    * *Intent:* * Returns the extension of the path, from the last occurrence of the . (period) character to end of ...
  * `toAbsolute` **(Defensive Guards)** (Impact: 19.1)
    * *Intent:* * Converts URL to an absolute path. * When loading from a Web Worker, we must use absolute paths. * ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 87 instances
* *State Mutation (weighted view):* 263
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 127`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 89`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.864
  * `Betweenness (structural):` 3.1e-05 | `Closeness (structural):` 0.12614
  * `Imports (Out-Degree: 1):` adapter
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/scene/graphics/shared/path/GraphicsPath.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.435)
- **Top Global Matches:** file_cluster_15: 5.435, file_cluster_12: 7.215, file_cluster_11: 7.592
- **Magnitude:** 555.2 | **LOC:** 863 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **9**; blast radius 1.777; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (82.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.6%)
- **Documentation Coverage:** 6.8966% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `transform` **(Compute Cores)** (Impact: 28.6)
    * *Intent:* /** * Applies a transformation matrix to all drawing instructions within the `GraphicsPath`. * This ...
  * `star` **(Many-Argument Workhorses)** (Impact: 21.0)
    * *Intent:* * @param x - The x-coordinate of the center of the star. * @param y - The y-coordinate of the center...
  * `getLastPoint` **(Compute Cores)** (Impact: 19.8)
    * *Intent:* /** * Retrieves the last point from the current drawing instructions in the `GraphicsPath`. * This m...
  * `bezierCurveToShort` **(Many-Argument Workhorses)** (Impact: 13.8)
    * *Intent:* /** * Adds a cubic Bezier curve to the path. * It requires two points: the second control point and ...
  * `quadraticCurveToShort` **(Many-Argument Workhorses)** (Impact: 11.7)
    * *Intent:* /** * Adds a quadratic curve to the path. It uses the previous point as the control point. * @param ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 68 instances
* *State Mutation (weighted view):* 256
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 120`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 47`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 31`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.777
  * `Betweenness (structural):` 0.001136 | `Closeness (structural):` 0.181338
  * `Imports (Out-Degree: 9):` Matrix, Point, PointData, uid, warn, Bounds, parseSVGPath, ShapePath...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `src/scene/container/Container.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.389)
- **Top Global Matches:** file_cluster_15: 6.389, file_cluster_11: 6.825, file_cluster_12: 7.528
- **Magnitude:** 536.5 | **LOC:** 2142 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **506** in-repo importer(s); it depends on **31**; blast radius 26.481; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.5%), Complexity Load (formerly Cognitive Load) (28.0%)
- **Documentation Coverage:** 23.9437% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `updateTransform` **(Compute Cores)** (Impact: 21.1)
    * *Intent:* * @param opts - Transform options to update * @param opts.x - The x position * @param opts.y - The y...
  * `addChild` **(Compute Cores)** (Impact: 19.1)
    * *Intent:* * container.addChild(sprite); * * // Add multiple children * container.addChild(background, player, ...
  * `destroy` **(Compute Cores)** (Impact: 14.9)
    * *Intent:* /** * Removes all internal references and listeners as well as removes children from the display lis...
  * `setSize` **(Defensive Guards)** (Impact: 14.7)
    * *Intent:* /** * Sets the size of the container to the specified width and height. * This is more efficient tha...
  * `removeChild` **(Compute Cores)** (Impact: 13.6)
    * *Intent:* * const removed = container.removeChild(sprite); * * // Remove multiple children * const bg = contai...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 63 instances
* *State Mutation (weighted view):* 219
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 108`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 93`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 68`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 115`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 26.481
  * `Betweenness (structural):` 0.019959 | `Closeness (structural):` 0.313703
  * `Imports (Out-Degree: 30):` Color, cullingMixin, Extensions, Matrix, Size, const, ObservablePoint, PointData...
  * `Imported By (In-Degree: 506):` (Excluded from Brief to save tokens)

### `src/events/EventSystem.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.933)
- **Top Global Matches:** file_cluster_4: 5.933, file_cluster_6: 9.854, file_cluster_12: 11.518
- **Magnitude:** 487.82 | **LOC:** 1168 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **11**; blast radius 0.599; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (73.3%), Complexity Load (formerly Cognitive Load) (47.0%), Connectivity (formerly Api Exposure) (38.0%)
- **Documentation Coverage:** 4.878% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_normalizeToPointerData` **(Compute Cores)** (Impact: 64.6)
    * *Intent:* /** * Ensures that the original event object contains all data that a regular pointer event would ha...
  * `setCursor` **(Compute Cores)** (Impact: 25.2)
    * *Intent:* * * // Using callback-based cursor * app.renderer.events.cursorStyles.dynamic = (mode) => { * docume...
  * `_addEvents` **(I/O & Config Routines)** (Impact: 13.2)
  * `_removeEvents` **(I/O & Config Routines)** (Impact: 12.8)
  * `_onPointerDown` **(Stateful Encapsulated Methods)** (Impact: 11.6)
    * *Intent:* /** * @param nativeEvent - The native mouse/pointer/touch event. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 68 instances
* *State Mutation (weighted view):* 260
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 124`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 44`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.599
  * `Betweenness (structural):` 0.000917 | `Closeness (structural):` 0.038724
  * `Imports (Out-Degree: 11):` Extensions, PointData, System, types, EventBoundary, EventTicker, FederatedEvent, FederatedEventTarget...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/scene/text/canvas/utils/measureTaggedText.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.87)
- **Top Global Matches:** file_cluster_8: 5.87, file_cluster_6: 12.713, file_cluster_4: 21.33
- **Magnitude:** 478.06 | **LOC:** 633 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 0.422; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.7%), Complexity Load (formerly Cognitive Load) (40.4%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wordWrapTaggedLines` **(Many-Argument Workhorses)** (Impact: 163.3)
    * *Intent:* /** * Applies word wrapping to tagged text lines. * Breaks runs at word boundaries while maintaining...
  * `measureTaggedText` **(Many-Argument Workhorses)** (Impact: 105.3)
    * *Intent:* /** * Measures tagged text with multiple styles. * Handles per-run font measurement and per-line met...
  * `tokenizeTaggedRuns` **(Compute Cores)** (Impact: 10.0)
    * *Intent:* /** * Tokenizes an array of TextStyleRuns into individual styled tokens. * Each token is a word, spa...
  * `getWordGroupWidth` **(Callbacks & Closures)** (Impact: 6.5)
    * *Intent:* // Helper to calculate the total width of a word group starting at index // A word group is a sequen...
  * `measureTokenWidth` **(Compute Cores)** (Impact: 6.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 50 instances
* *State Mutation (weighted view):* 168
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 68`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.422
  * `Betweenness (structural):` 2.1e-05 | `Closeness (structural):` 0.122734
  * `Imports (Out-Degree: 5):` ICanvasRenderingContext2D, TextStyle, parseTaggedText, textTokenization, types
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/scene/text/canvas/CanvasTextGenerator.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.21)
- **Top Global Matches:** file_cluster_8: 6.21, file_cluster_6: 16.869, file_cluster_3: 20.051
- **Magnitude:** 472.34 | **LOC:** 785 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 0.957; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (67.0%), Guard Balance (formerly Safety Score) (63.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_renderTaggedTextToCanvas` **(Many-Argument Workhorses)** (Impact: 103.8)
    * *Intent:* /** * Renders tagged text (with per-run styles) to canvas. * @param measured - The measured text met...
  * `_renderTextToCanvas` **(Many-Argument Workhorses)** (Impact: 84.5)
    * *Intent:* /** * Renders text to its canvas, and updates its texture. * @param style - The style of the text * ...
  * `_drawLetterSpacing` **(Many-Argument Workhorses)** (Impact: 61.5)
    * *Intent:* * 1. Native letter spacing if supported by the browser * 2. Manual letter spacing calculation if not...
  * `_setFillAndStrokeStyles` **(Stateful Encapsulated Methods)** (Impact: 12.5)
    * *Intent:* /** * Sets fill and stroke styles on the canvas context for text rendering. * @param context - The c...
  * `_getAlignmentOffset` **(Stateful Encapsulated Methods)** (Impact: 8.7)
    * *Intent:* /** * Calculates the X offset for text alignment. * @param lineWidth - The width of the current line...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 50 instances
* *State Mutation (weighted view):* 170
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 70`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.957
  * `Betweenness (structural):` 0.000241 | `Closeness (structural):` 0.151407
  * `Imports (Out-Degree: 8):` Color, Rectangle, CanvasPool, getCanvasBoundingBox, TextStyle, CanvasTextMetrics, fontStringFromTextStyle, getCanvasFillStyle
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/scene/container/bounds/Bounds.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.308)
- **Top Global Matches:** file_cluster_15: 6.308, file_cluster_11: 6.817, file_cluster_4: 8.206
- **Magnitude:** 469.56 | **LOC:** 1017 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **48** in-repo importer(s); it depends on **2**; blast radius 9.141; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (84.0%), Guard Balance (formerly Safety Score) (82.0%), Complexity Load (formerly Cognitive Load) (45.6%)
- **Documentation Coverage:** 5.3571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addFrame` **(Many-Argument Workhorses)** (Impact: 49.2)
    * *Intent:* * // Add transformed frame * const matrix = new Matrix() * .translate(50, 50) * .rotate(Math.PI / 4)...
  * `applyMatrix` **(Compute Cores)** (Impact: 20.3)
    * *Intent:* * Applies a transformation matrix to the bounds, updating its coordinates. * Transforms all corners ...
  * `addVertexData` **(Many-Argument Workhorses)** (Impact: 19.6)
    * *Intent:* * .translate(50, 50) * .rotate(Math.PI / 4); * bounds.addVertexData(vertices, 0, 6, matrix); * * // ...
  * `fitBounds` **(Compute Cores)** (Impact: 11.7)
    * *Intent:* * ```ts * const bounds = new Bounds(0, 0, 200, 200); * // Fit to specific coordinates * bounds.fitBo...
  * `containsPoint` **(Compute Cores)** (Impact: 9.1)
    * *Intent:* * // Basic point check * console.log(bounds.containsPoint(50, 50)); // true * console.log(bounds.con...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 73 instances
* *State Mutation (weighted view):* 257
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 111`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 41`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.141
  * `Betweenness (structural):` 0.000101 | `Closeness (structural):` 0.282816
  * `Imports (Out-Degree: 2):` Matrix, Rectangle
  * `Imported By (In-Degree: 48):` (Excluded from Brief to save tokens)

### `src/scene/graphics/shared/buildCommands/buildLine.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.51)
- **Top Global Matches:** file_cluster_8: 6.51, file_cluster_6: 17.448, file_cluster_3: 19.633
- **Magnitude:** 458.6 | **LOC:** 555 | **CtrlFlow:** 12.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **4**; blast radius 0.339; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.1%), Complexity Load (formerly Cognitive Load) (60.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `buildLine` **(Many-Argument Workhorses)** (Impact: 130.7)
    * *Intent:* /** * Builds a line to draw using the polygon method. * @param points * @param lineStyle * @param fl...
  * `round` **(Many-Argument Workhorses)** (Impact: 33.5)
    * *Intent:* * * Ignored from docs since it is not directly exposed. * @ignore * @private * @param {number} cx - ...
  * `square` **(Many-Argument Workhorses)** (Impact: 11.2)
    * *Intent:* * * Ignored from docs since it is not directly exposed. * @ignore * @private * @param {number} x - X...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 76 instances
* *State Mutation (weighted view):* 274
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 122`, Commented-Out Code `dead_code: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.339
  * `Betweenness (structural):` 0.000338 | `Closeness (structural):` 0.180319
  * `Imports (Out-Degree: 4):` Point, FillTypes, const, getOrientationOfPoints
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/scene/graphics/shared/Graphics.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.306)
- **Top Global Matches:** file_cluster_0: 6.306, file_cluster_5: 9.432, file_cluster_15: 9.463
- **Magnitude:** 445.4 | **LOC:** 2048 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **188** in-repo importer(s); it depends on **15**; blast radius 6.299; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (91.1%), Guard Balance (formerly Safety Score) (53.8%), Complexity Load (formerly Cognitive Load) (17.1%)
- **Documentation Coverage:** 1.0989% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `texture` **(Compute Cores)** (Impact: 15.9)
  * `setTransform` **(Compute Cores)** (Impact: 15.9)
  * `transform` **(Compute Cores)** (Impact: 15.9)
  * `lineStyle` **(Generic / Templated Code)** (Impact: 14.8)
    * *Intent:* // -------- v7 deprecations --------- /** * @param width * @param color * @param alpha */
  * `destroy` **(Defensive Guards)** (Impact: 12.1)
    * *Intent:* * then the context will still be destroyed. * * If you want to explicitly not destroy this context t...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 95`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 18`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 92`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 67`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.299
  * `Betweenness (structural):` 0.003847 | `Closeness (structural):` 0.202722
  * `Imports (Out-Degree: 15):` Color, Matrix, PointData, Instruction, Texture, deprecation, Bounds, destroyTypes...
  * `Imported By (In-Degree: 188):` (Excluded from Brief to save tokens)

### `src/filters/FilterSystem.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.688)
- **Top Global Matches:** file_cluster_4: 6.688, file_cluster_16: 7.112, file_cluster_15: 8.206
- **Magnitude:** 441.24 | **LOC:** 1093 | **CtrlFlow:** 11.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **24**; blast radius 0.945; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.1%), Connectivity (formerly Api Exposure) (40.7%)
- **Documentation Coverage:** 36.1111% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_calculateFilterBounds` **(Many-Argument Workhorses)** (Impact: 53.1)
  * `_updateFilterUniforms` **(Many-Argument Workhorses)** (Impact: 25.0)
    * *Intent:* /** * Updates the filter uniforms with the current filter state. * @param input - The input texture ...
  * `_calculateFilterArea` **(Stateful Encapsulated Methods)** (Impact: 16.0)
    * *Intent:* /** * Calculates the filter area bounds based on the instruction type. * @param instruction - The fi...
  * `_applyFiltersToTexture` **(Many-Argument Workhorses)** (Impact: 11.5)
  * `_setupBindGroupsAndRender` **(Stateful Encapsulated Methods)** (Impact: 9.8)
    * *Intent:* /** * Sets up the bind groups and renders the filter. * @param filter - The filter to apply * @param...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 201
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 95`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 31`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.945
  * `Betweenness (structural):` 0.00831 | `Closeness (structural):` 0.173964
  * `Imports (Out-Degree: 24):` Extensions, PassthroughFilter, Matrix, Rectangle, WebGLRenderer, WebGPURenderer, BindGroup, Renderable...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `src/scene/text/TextStyle.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.406)
- **Top Global Matches:** file_cluster_12: 7.406, file_cluster_15: 7.841, file_cluster_0: 8.077
- **Magnitude:** 402.68 | **LOC:** 1549 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **65** in-repo importer(s); it depends on **13**; blast radius 6.5; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (58.6%), Connectivity (formerly Api Exposure) (45.5%), Complexity Load (formerly Cognitive Load) (36.6%)
- **Documentation Coverage:** 18.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `convertV7Tov8Style` **(Defensive Guards)** (Impact: 44.5)
  * `destroy` **(Defensive Guards)** (Impact: 21.6)
    * *Intent:* /** * Destroys this text style. * @param options - Options parameter. A boolean will act as if all o...
  * `dropShadow` **(Compute Cores)** (Impact: 9.2)
  * `_createProxy` **(Stateful Encapsulated Methods)** (Impact: 7.7)
  * `_toObject` **(Stateful Encapsulated Methods)** (Impact: 7.3)
    * *Intent:* * Returns an object with the same values as this TextStyle instance. * @returns Object with the same...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 136
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 106`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 52`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 75`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.5
  * `Betweenness (structural):` 0.004417 | `Closeness (structural):` 0.147413
  * `Imports (Out-Degree: 12):` Color, Filter, uid, deprecation, warn, destroyTypes, FillTypes, GraphicsContext...
  * `Imported By (In-Degree: 65):` (Excluded from Brief to save tokens)

### `src/rendering/renderers/shared/renderTarget/RenderTargetSystem.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.518)
- **Top Global Matches:** file_cluster_4: 6.518, file_cluster_15: 8.191, file_cluster_16: 8.642
- **Magnitude:** 397.54 | **LOC:** 708 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **18**; blast radius 1.008; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (67.9%), Guard Balance (formerly Safety Score) (62.2%), Complexity Load (formerly Cognitive Load) (41.4%)
- **Documentation Coverage:** 25.5814% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `destroyGpuRenderTarget` **(Many-Argument Workhorses)** (Impact: 84.8)
    * *Intent:* /** * destroys the gpu render target * @param {RendererRenderTarget} gpuRenderTarget - the gpu rende...
  * `bind` **(Many-Argument Workhorses)** (Impact: 42.5)
    * *Intent:* * render into * texture's frame to define the region (in mip 0 space). * @param renderSurface - the ...
  * `clear` **(Many-Argument Workhorses)** (Impact: 15.9)
  * `clear` **(Many-Argument Workhorses)** (Impact: 13.8)
    * *Intent:* /** * clears the current render target to the specified color * @param {RenderTarget} renderTarget -...
  * `init` **(Many-Argument Workhorses)** (Impact: 12.6)
    * *Intent:* /** * Initializes the adaptor. * @param {Renderer} renderer - the renderer * @param {RenderTargetSys...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 119
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 53`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 50`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.008
  * `Betweenness (structural):` 0.001895 | `Closeness (structural):` 0.205261
  * `Imports (Out-Degree: 18):` Color, ICanvas, Matrix, Rectangle, CanvasRenderTargetAdaptor, GlRenderTarget, const, GpuRenderTarget...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `src/accessibility/AccessibilitySystem.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.13)
- **Top Global Matches:** file_cluster_4: 6.13, file_cluster_16: 9.539, file_cluster_15: 10.841
- **Magnitude:** 395.66 | **LOC:** 913 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **10**; blast radius 0.625; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (67.8%), Complexity Load (formerly Cognitive Load) (35.5%), Connectivity (formerly Api Exposure) (14.9%)
- **Documentation Coverage:** 5.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_addChild` **(Compute Cores)** (Impact: 35.9)
    * *Intent:* /** * Creates or reuses a div element for a Container and adds it to the accessibility layer. * Sets...
  * `postrender` **(I/O & Config Routines)** (Impact: 25.1)
    * *Intent:* /** * Updates the accessibility layer during rendering. * - Removes divs for containers no longer in...
  * `_deactivate` **(I/O & Config Routines)** (Impact: 13.7)
    * *Intent:* /** * Deactivates the accessibility system. Removes listeners and accessibility elements. * @private...
  * `_updateAccessibleObjects` **(Stateful Encapsulated Methods)** (Impact: 11.3)
    * *Intent:* /** * This recursive function will run through the scene graph and add any new accessible objects to...
  * `_activate` **(I/O & Config Routines)** (Impact: 11.2)
    * *Intent:* /** * Activating will cause the Accessibility layer to be shown. * This is called when a user presse...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 60 instances
* *State Mutation (weighted view):* 208
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 74`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 88`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 53`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.625
  * `Betweenness (structural):` 0.000487 | `Closeness (structural):` 0.036617
  * `Imports (Out-Degree: 10):` CanvasObserver, FederatedEvent, Extensions, Rectangle, System, types, Container, isMobile...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/scene/sprite/__tests__/Sprite.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.557)
- **Top Global Matches:** file_cluster_10: 4.557, file_cluster_2: 6.847, file_cluster_13: 7.365
- **Magnitude:** 374.49 | **LOC:** 389 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (72.9%), Guard Balance (formerly Safety Score) (39.4%), Concurrency Surface (formerly Concurrency) (26.9%), Complexity Load (formerly Cognitive Load) (5.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 25`
* *Architecture:* Async & Concurrency `concurrency: 4`, Imports & Includes `import: 6`
* *Defense:* Test Assertions `test: 93`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` Container, NineSliceSprite, Sprite, @test-utils, maths, rendering
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/color/Color.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.935)
- **Top Global Matches:** file_cluster_4: 6.935, file_cluster_6: 10.163, file_cluster_15: 12.625
- **Magnitude:** 359.98 | **LOC:** 1195 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **47** in-repo importer(s); it depends on **2**; blast radius 5.308; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (63.9%), Connectivity (formerly Api Exposure) (53.2%), Complexity Load (formerly Cognitive Load) (44.4%)
- **Documentation Coverage:** 2.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `isColorLike` **(Type Conversions)** (Impact: 42.7)
    * *Intent:* * ``` * @remarks * Checks for the following formats: * - Numbers (0x000000 to 0xffffff) * - CSS colo...
  * `_normalize` **(Compute Cores)** (Impact: 36.9)
    * *Intent:* /** * Normalize the input value into rgba * @param value - Input value */
  * `_isSourceEqual` **(Stateful Encapsulated Methods)** (Impact: 30.0)
    * *Intent:* /** * Equality check for color sources. * @param value1 - First color source * @param value2 - Secon...
  * `_cloneSource` **(Stateful Encapsulated Methods)** (Impact: 16.4)
    * *Intent:* /** * Copy a color source internally. * @param value - Color source */
  * `value` **(Compute Cores)** (Impact: 10.8)
    * *Intent:* * * // Copying from another color * const red = new Color('red'); * color.value = red; // Copies red...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 127
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 61`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 39`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 5.308
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.263266
  * `Imports (Out-Degree: 0):` colord, names
  * `Imported By (In-Degree: 47):` (Excluded from Brief to save tokens)

### `src/scene/graphics/__tests__/Graphics.Drawing.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.325)
- **Top Global Matches:** file_cluster_10: 4.325, file_cluster_2: 6.383, file_cluster_13: 7.165
- **Magnitude:** 356.57 | **LOC:** 482 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (90.0%), Guard Balance (formerly Safety Score) (44.1%), Concurrency Surface (formerly Concurrency) (32.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (16.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Async & Concurrency (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 40`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 1`, Imports & Includes `import: 8`
* *Defense:* Test Assertions `test: 84`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` Bounds, getLocalBounds, Graphics, GraphicsContext, maths, rendering
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/rendering/batcher/shared/Batcher.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.452)
- **Top Global Matches:** file_cluster_15: 5.452, file_cluster_16: 7.011, file_cluster_11: 7.212
- **Magnitude:** 350.64 | **LOC:** 827 | **CtrlFlow:** 8.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **17**; blast radius 1.419; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (79.2%), Guard Balance (formerly Safety Score) (66.5%), Complexity Load (formerly Cognitive Load) (30.8%)
- **Documentation Coverage:** 61.1111% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `break` **(I/O & Config Routines)** (Impact: 30.3)
    * *Intent:* /** * breaks the batcher. This happens when a batch gets too big, * or we need to switch to a differ...
  * `destroy` **(Compute Cores)** (Impact: 12.9)
    * *Intent:* /** * Destroys the batch and its resources. * @param options - destruction options * @param options....
  * `_resizeIndexBuffer` **(Stateful Encapsulated Methods)** (Impact: 8.5)
  * `_finishBatch` **(Many-Argument Workhorses)** (Impact: 7.8)
  * `checkAndUpdateTexture` **(Compute Cores)** (Impact: 5.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 180
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 96`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 49`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 56`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.419
  * `Betweenness (structural):` 0.001886 | `Closeness (structural):` 0.198849
  * `Imports (Out-Degree: 17):` Bounds, ViewableBuffer, uid, deprecation, GlobalResourceRegistry, BindGroup, fastCopy, Geometry...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `src/culling/__tests__/Culler.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.588)
- **Top Global Matches:** file_cluster_10: 4.588, file_cluster_2: 6.081, file_cluster_13: 6.859
- **Magnitude:** 350.04 | **LOC:** 479 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (54.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (16.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Async & Concurrency (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 106`
* *Architecture:* Async & Concurrency `concurrency: 10`, Imports & Includes `import: 10`
* *Defense:* Test Assertions `test: 73`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 18):` Culler, CullerPlugin, @test-utils, app, assets, extensions, filters, maths...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/scene/text/utils/canvasTextSplit.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.165)
- **Top Global Matches:** file_cluster_8: 11.165, file_cluster_3: 13.169, file_cluster_6: 23.74
- **Magnitude:** 349.94 | **LOC:** 492 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 0.559; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.3%), Complexity Load (formerly Cognitive Load) (69.1%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `canvasTaggedTextSplitFromRuns` **(Many-Argument Workhorses)** (Impact: 87.6)
  * `canvasTextSplit` **(Compute Cores)** (Impact: 52.7)
    * *Intent:* /** * Splits a Text object into segments based on the text's layout and style, * and adds these segm...
  * `groupTextSegments` **(Compute Cores)** (Impact: 14.2)
    * *Intent:* /** * Groups text segments into lines based on measured text metrics * @param segments - Array of te...
  * `getAlignmentOffset` **(Compute Cores)** (Impact: 12.7)
  * `isNewlineCharacter` **(Compute Cores)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 49 instances
* *State Mutation (weighted view):* 170
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 72`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.559
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.142135
  * `Imports (Out-Degree: 10):` Matrix, Container, FillGradient, SplitText, types, Text, TextStyle, CanvasTextGenerator...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/scene/text-bitmap/utils/getBitmapTextLayout.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.338)
- **Top Global Matches:** file_cluster_6: 7.338, file_cluster_4: 8.848, file_cluster_15: 15.953
- **Magnitude:** 335.52 | **LOC:** 388 | **CtrlFlow:** 23.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **3**; blast radius 0.468; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.8%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getBitmapTextLayout` **(Many-Argument Workhorses)** (Impact: 150.6)
    * *Intent:* /** * @param chars * @param style * @param font * @param trimEnd * @internal */
  * `alignJustify` **(I/O & Config Routines)** (Impact: 7.3)
  * `nextWord` **(Compute Cores)** (Impact: 7.0)
  * `alignCenter` **(State Mutators)** (Impact: 4.9)
  * `alignRight` **(State Mutators)** (Impact: 4.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 147
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 57`, Commented-Out Code `dead_code: 4`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.468
  * `Betweenness (structural):` 3.3e-05 | `Closeness (structural):` 0.123871
  * `Imports (Out-Degree: 3):` TextStyle, textTokenization, AbstractBitmapFont
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `src/scene/SceneMixins.d.ts` (TYPESCRIPT) | Magnitude: 0.86 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 57), Space Indentation (indent_spaces: 47), Class / Struct Declarations (class_start: 27), Imports & Includes (import: 12)
- `tests/visual/scenes/mesh/sprite-sheet-mesh.scene.ts` (TYPESCRIPT) | Magnitude: 6.32 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 6), Variable Declarations (core_var_decl: 6)
- `src/math-extras/pointExtras.ts` (TYPESCRIPT) | Magnitude: 123.54 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 98), Structural Keywords (return/def/void/export) (structural_boundaries: 24), State Mutation (state_mutation: 24), Branches & Conditionals (branch: 16)
- `src/scene/particle-container/shared/Particle.ts` (TYPESCRIPT) | Magnitude: 36.94 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Documentation Blocks (doc: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Public / Exported Surface (api: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `examples/misc_slots.ts` (TYPESCRIPT) | Magnitude: 109.66 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 169), State Mutation (state_mutation: 42), Variable Declarations (core_var_decl: 41), snake_case Names (design_snake_case: 35)
- `tests/visual/scenes/text-split/text-stroke-shadow-split.scene.ts` (TYPESCRIPT) | Magnitude: 6.12 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Variable Declarations (core_var_decl: 4), Imports & Includes (import: 3)
- `tests/visual/scenes/text-bitmap/bitmap-text-break-word-at-start.scene.ts` (TYPESCRIPT) | Magnitude: 4.96 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Imports & Includes (import: 3), Dependency Injection (dependency_injection: 2)
- `tests/visual/scenes/text/text-break-word-at-start.scene.ts` (TYPESCRIPT) | Magnitude: 4.96 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Imports & Includes (import: 3), Dependency Injection (dependency_injection: 2)
- `tests/visual/scenes/text-split/bitmap-text-break-word-split.scene.ts` (TYPESCRIPT) | Magnitude: 6.66 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 5), Imports & Includes (import: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `src/filters/FilterPipe.ts` (TYPESCRIPT) | Magnitude: 32.38 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `src/rendering/renderers/shared/texture/TextureMatrix.ts` (TYPESCRIPT) | Magnitude: 95.0 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 89), State Mutation (state_mutation: 24), Variable Declarations (core_var_decl: 14), Documentation Blocks (doc: 12)
- `src/rendering/renderers/shared/renderTarget/GlobalUniformSystem.ts` (TYPESCRIPT) | Magnitude: 107.76 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 156), Structural Keywords (return/def/void/export) (structural_boundaries: 47), State Mutation (state_mutation: 30), Public / Exported Surface (api: 13)
- `src/assets/__tests__/bundle.test.ts` (TYPESCRIPT) | Magnitude: 12.61 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 393), Structural Keywords (return/def/void/export) (structural_boundaries: 90), Test Assertions (test: 75), Async & Concurrency (concurrency: 66)
- `src/rendering/renderers/shared/view/ViewSystem.ts` (TYPESCRIPT) | Magnitude: 53.86 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Documentation Blocks (doc: 28), Public / Exported Surface (api: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/scene/view/ViewContainer.ts` (TYPESCRIPT) | Magnitude: 91.42 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 98), Structural Keywords (return/def/void/export) (structural_boundaries: 52), Documentation Blocks (doc: 22), Public / Exported Surface (api: 21)
- `examples/container_blend-modes_comparison.ts` (TYPESCRIPT) | Magnitude: 40.68 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), State Mutation (state_mutation: 12), Variable Declarations (core_var_decl: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8)
- `src/rendering/renderers/canvas/CanvasContextSystem.ts` (TYPESCRIPT) | Magnitude: 129.2 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 149), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Branches & Conditionals (branch: 23), Documentation Blocks (doc: 23)
- `src/utils/pool/Pool.ts` (TYPESCRIPT) | Magnitude: 78.8 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Branches & Conditionals (branch: 14), State Mutation (state_mutation: 13)
- `src/rendering/renderers/shared/buffer/Buffer.ts` (TYPESCRIPT) | Magnitude: 132.32 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 132), Documentation Blocks (doc: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Branches & Conditionals (branch: 25)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/visual/scenes/textures/multiple-render-targets.scene.ts` (TYPESCRIPT) | Magnitude: 30.22 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 109), Variable Declarations (core_var_decl: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 14), State Mutation (state_mutation: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/rendering/renderers/canvas/texture/CanvasTextureSystem.ts` (TYPESCRIPT) | Magnitude: 26.54 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 12)
- `tests/visual/scenes/sprite/tiling-sprite-clamp-offset.scene.ts` (TYPESCRIPT) | Magnitude: 8.62 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 6), Variable Declarations (core_var_decl: 6)
- `tests/visual/scenes/graphics/earcut.scene.ts` (TYPESCRIPT) | Magnitude: 29.04 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 7), State Mutation (state_mutation: 5), Variable Declarations (core_var_decl: 5)
- `tests/visual/scenes/text/tagged/text-trim-dynamic-tagged.scene.ts` (TYPESCRIPT) | Magnitude: 7.78 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 5), Variable Declarations (core_var_decl: 3)
- `src/dom/CanvasObserver.ts` (TYPESCRIPT) | Magnitude: 75.54 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 101), Variable Declarations (core_var_decl: 17), State Mutation (state_mutation: 16), Branches & Conditionals (branch: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `src/scene/mesh/shared/MeshPipe.ts` (TYPESCRIPT) | Magnitude: 113.44 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 152), Structural Keywords (return/def/void/export) (structural_boundaries: 43), State Mutation (state_mutation: 25), Public / Exported Surface (api: 16)
- `src/rendering/renderers/shared/buffer/BufferResource.ts` (TYPESCRIPT) | Magnitude: 38.34 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Documentation Blocks (doc: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 12)
- `src/rendering/renderers/gl/state/GlStateSystem.ts` (TYPESCRIPT) | Magnitude: 194.64 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 205), State Mutation (state_mutation: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Branches & Conditionals (branch: 26)
- `src/scene/text-html/HTMLTextPipe.ts` (TYPESCRIPT) | Magnitude: 111.04 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 125), Structural Keywords (return/def/void/export) (structural_boundaries: 27), State Mutation (state_mutation: 23), Branches & Conditionals (branch: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/unsafe-eval/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `src/rendering/index.ts` (TYPESCRIPT) | Magnitude: 255.72 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 236), Public / Exported Surface (api: 236), Imports & Includes (import: 236)
- `src/scene/index.ts` (TYPESCRIPT) | Magnitude: 210.84 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 192), Public / Exported Surface (api: 192), Imports & Includes (import: 192), Branches & Conditionals (branch: 3)
- `src/filters/index.ts` (TYPESCRIPT) | Magnitude: 55.8 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 40), Public / Exported Surface (api: 40), Imports & Includes (import: 40), Branches & Conditionals (branch: 20)
- `src/rendering/init.ts` (TYPESCRIPT) | Magnitude: 16.22 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Imports & Includes (import: 10), State Mutation (state_mutation: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/visual/scenes/sprite/nine-slice.scene.ts` (TYPESCRIPT) | Magnitude: 12.66 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 9), State Mutation (state_mutation: 6), Imports & Includes (import: 4)
- `src/scene/particle-container/gl/GlParticleContainerAdaptor.ts` (TYPESCRIPT) | Magnitude: 11.74 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 5)
- `tests/visual/scenes/text-bitmap/bitmap-text.scene.ts` (TYPESCRIPT) | Magnitude: 8.72 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Imports & Includes (import: 5), Variable Declarations (core_var_decl: 3)
- `tests/visual/scenes/text/text-fill-pattern.scene.ts` (TYPESCRIPT) | Magnitude: 7.5 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Variable Declarations (core_var_decl: 5), Imports & Includes (import: 4)
- `tests/visual/scenes/graphics/graphics-fills.scene.ts` (TYPESCRIPT) | Magnitude: 14.86 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Variable Declarations (core_var_decl: 9), State Mutation (state_mutation: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `src/rendering/renderers/shared/texture/sources/CubeTextureSource.ts` (TYPESCRIPT) | Magnitude: 46.64 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 114), Variable Declarations (core_var_decl: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Generics & Type Parameters (generics: 13)
- `src/rendering/renderers/shared/shader/UniformGroup.ts` (TYPESCRIPT) | Magnitude: 60.12 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Documentation Blocks (doc: 22), Public / Exported Surface (api: 19)
- `src/assets/cache/Cache.ts` (TYPESCRIPT) | Magnitude: 5.42 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Variable Declarations (core_var_decl: 12), Calls & Signatures With Arguments (args: 11)
- `src/rendering/mask/MaskEffectManager.ts` (TYPESCRIPT) | Magnitude: 31.44 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Public / Exported Surface (api: 8), Calls & Signatures With Arguments (args: 7)
- `src/rendering/renderers/gl/texture/utils/mapViewDimensionToGlTarget.ts` (TYPESCRIPT) | Magnitude: 11.9 | Delta: **0.144** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Branches & Conditionals (branch: 3), Short-Circuit Boolean Operators (short_circuit: 3)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `src/scene/text/utils/canvasTextSplit.ts` -> Churn: **66.96%** | Cog Load: 69.0978% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/scene/graphics/shared/GraphicsContext.ts` -> **Mat Groves** (100.0% isolated ownership) | Magnitude: 575.68
- `src/scene/container/Container.ts` -> **Bjorn Stromberg** (100.0% isolated ownership) | Magnitude: 536.5
- `src/events/EventSystem.ts` -> **Kai Gritun** (100.0% isolated ownership) | Magnitude: 487.82
- `src/scene/text/canvas/utils/measureTaggedText.ts` -> **Zyie** (100.0% isolated ownership) | Magnitude: 478.06
- `src/scene/text/canvas/CanvasTextGenerator.ts` -> **Zyie** (100.0% isolated ownership) | Magnitude: 472.34

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/scene/container/Container.ts` -> **Severity: 1.996** (Bridge: 0.02 * Flux: 99.9967%)
- `src/rendering/renderers/shared/texture/sources/TextureSource.ts` -> **Severity: 1.649** (Bridge: 0.0165 * Flux: 100.0%)
- `src/rendering/renderers/shared/texture/Texture.ts` -> **Severity: 0.868** (Bridge: 0.0087 * Flux: 100.0%)
- `src/filters/FilterSystem.ts` -> **Severity: 0.831** (Bridge: 0.0083 * Flux: 99.9975%)
- `src/assets/Assets.ts` -> **Severity: 0.789** (Bridge: 0.0079 * Flux: 99.5775%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/scene/container/bounds/Bounds.ts` -> **Severity: 23.194** (Embedded: 0.2828 * Error Risk: 82.0107%)
- `src/maths/matrix/Matrix.ts` -> **Severity: 21.335** (Embedded: 0.2924 * Error Risk: 72.9734%)
- `src/extensions/Extensions.ts` -> **Severity: 20.221** (Embedded: 0.3356 * Error Risk: 60.2475%)
- `src/scene/container/Container.ts` -> **Severity: 19.605** (Embedded: 0.3137 * Error Risk: 62.4956%)
- `src/rendering/renderers/shared/texture/Texture.ts` -> **Severity: 18.896** (Embedded: 0.2818 * Error Risk: 67.0565%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/utils/logging/deprecation.ts` -> **Severity: 1385.2** (Blast Radius: 13.852 * Doc Risk: 100.0%)
- `src/scene/container/Container.ts` -> **Severity: 634.053** (Blast Radius: 26.481 * Doc Risk: 23.9437%)
- `src/rendering/renderers/gl/WebGLRenderer.ts` -> **Severity: 416.6** (Blast Radius: 4.166 * Doc Risk: 100.0%)
- `src/rendering/renderers/shared/texture/sources/TextureSource.ts` -> **Severity: 285.496** (Blast Radius: 8.208 * Doc Risk: 34.7826%)
- `src/scene/view/ViewContainer.ts` -> **Severity: 247.656** (Blast Radius: 7.925 * Doc Risk: 31.25%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 188 literal sites + 36 sites through wrappers = 224

- `throwBindingError` (function, panics_and_aborts, primitive): 30 call sites in 1 files -- `transcoders/basis/basis_transcoder.js`
- `throwInternalError` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `transcoders/basis/basis_transcoder.js`
- `instantiateArrayBuffer` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `transcoders/basis/basis_transcoder.js`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 13451 call pairs -- scoped 48.4%, unique 0.0%, ambiguous 15.5%, external 36.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 12700 | 49.1% | 0.0% | 15.9% | 35.0% |
| javascript | 751 | 35.7% | 0.0% | 9.6% | 54.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1063 source files by call graph, 0 headers by include count, 512 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/maths/matrix/Matrix.ts` | 61 (+21 possible) | 67 | 43 |
| `src/scene/text/TextStyle.ts` | 49 (+48 possible) | 35 | 40 |
| `src/color/Color.ts` | 39 (+3 possible) | 44 | 45 |
| `src/rendering/renderers/shared/texture/Texture.ts` | 39 (+16 possible) | 33 | 14 |
| `src/rendering/renderers/shared/geometry/Geometry.ts` | 37 (+2 possible) | 28 | 29 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| ~ | 442 | 817 | 0 |
| pixi.js | 113 | 115 | 0 |
| @test-utils | 60 | 60 | 0 |
| eventemitter3 | 19 | 19 | 0 |
| preact | 12 | 12 | 0 |
| gsap | 10 | 15 | 0 |
| fs-extra | 6 | 6 | 0 |
| pixi-filters | 5 | 5 | 0 |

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
