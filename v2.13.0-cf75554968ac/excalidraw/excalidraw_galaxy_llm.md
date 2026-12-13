# ARCHITECTURAL_BRIEF: excalidraw
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/excalidraw/excalidraw.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 873 analyzed artifact(s), 193024 LOC.
- **Load-bearing artifact:** `packages/common/src/index.ts` -- 291 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `packages/excalidraw/components/App.tsx` -- pulls in 80 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `.env.production` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 1225 |
| Analyzed Artifacts (Scanned) | 873 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 352 |
| Total LOC | 193024 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 71.3% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3698 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1703 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 38.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.4183 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 75 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 597 | 140599 | 68.4% |
| CSS | 85 | 7992 | 9.7% |
| JSON | 75 | 41098 | 8.6% |
| MARKDOWN | 48 | 0 | 5.5% |
| JAVASCRIPT | 25 | 2791 | 2.9% |
| YAML | 14 | 280 | 1.6% |
| XML | 13 | 23 | 1.5% |
| PLAINTEXT | 13 | 2 | 1.5% |
| HTML | 2 | 229 | 0.2% |
| DOCKERFILE | 1 | 10 | 0.1% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 871 |
| unknown | unknown | 2 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 22%, Callbacks & Closures Files 22%, Declarative / Non-Code 20%, Large Core Modules (3) 7%, Large Core Modules (2) 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 806 | 92.3% |
| Unknown | 2 | 0.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 59 | 6.8% |
| Static: Minified & Vendor Opaque Mass | 6 | 0.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 352*

**Composition by Extension & Reason:**
- `.woff2`: 237x Excluded (Explicitly Denied Extension: '.woff2')
- `.png`: 32x Excluded (Explicitly Denied Extension: '.png')
- `.snap`: 20x Excluded (Unsupported Extension: '.snap'), 4x Unsupported Format (.snap)
- `no_extension`: 18x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Unsupported Extension: '.excalidrawlib'), 1x Unsupported Format (.undeterminable)
- `.json`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.jpeg`: 5x Excluded (Explicitly Denied Extension: '.jpeg')
- `.ts`: 1x Excluded (Machine-Generated Source Code Signature: 97 LOC), 1x Excluded (Machine-Generated Source Code Signature: 161 LOC), 1x Excluded (Embedded Array/Matrix Payload: 11397 commas in 1325 LOC)
- `.ttf`: 5x Excluded (Explicitly Denied Extension: '.ttf')
- `.ico`: 3x Excluded (Explicitly Denied Extension: '.ico')
- `.lock`: 3x Excluded (Unsupported Extension: '.lock')
- `.rules`: 2x Excluded (Unsupported Extension: '.rules')
- `.tsx`: 1x Excluded (Saturation: Line 43 exceeds 500 chars), 1x Excluded (Saturation: Line 11 exceeds 500 chars)
- `.jpg`: 2x Excluded (Explicitly Denied Extension: '.jpg')
- `.wasm`: 2x Excluded (Binary Format Detected)
- `.development`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 10.9 | 5.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 25.1 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.9 | 2.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 9.2 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 22.8 | 19.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 16.7 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 23.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 98.4 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 4.7 | 1.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 7.7 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 58.0 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 99.9 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 917 | 193 | 3 | `packages/excalidraw/wysiwyg/textWysiwyg.test.tsx` |
| cleanup | 97 | 42 | 0 | `excalidraw-app/collab/Collab.tsx` |
| guards | 3244 | 374 | 10 | `packages/excalidraw/components/App.tsx` |
| danger | 1152 | 237 | 3 | `packages/excalidraw/subset/woff2/woff2-bindings.ts` |
| concurrency | 2178 | 188 | 6 | `packages/excalidraw/tests/flip.test.tsx` |
| connectivity | 3491 | 550 | 8 | `packages/excalidraw/components/icons.tsx` |
| io | 137 | 59 | 0 | `scripts/woff2/woff2-esbuild-plugins.js` |
| crypto | 0 | 0 | 0 | - |
| ipc | 17 | 7 | 0 | `packages/excalidraw/components/App.tsx` |
| time | 88 | 32 | 0 | `packages/excalidraw/components/TTDDialog/utils/chat.test.ts` |
| serialization | 103 | 52 | 0 | `packages/excalidraw/components/App.tsx` |
| regex | 353 | 77 | 0 | `packages/element/src/embeddable.ts` |
| events | 268 | 84 | 0 | `excalidraw-app/collab/Collab.tsx` |
| tests | 6404 | 111 | 10 | `packages/excalidraw/tests/history.test.tsx` |
| docs | 760 | 164 | 2 | `packages/excalidraw/types.ts` |
| debt | 387 | 142 | 1 | `packages/element/src/delta.ts` |
| mutation | 23809 | 589 | 67 | `packages/excalidraw/components/App.tsx` |
| dead_code | 120 | 33 | 0 | `packages/element/tests/resize.test.tsx` |
| credential | 59 | 13 | 0 | `packages/excalidraw/locales/ja-JP.json` |
| threat | 245 | 19 | 0 | `packages/excalidraw/locales/km-KH.json` |
| ml_ai | 903 | 117 | 2 | `packages/element/src/bounds.ts` |
| ui | 4829 | 370 | 12 | `packages/excalidraw/components/App.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `scripts/woff2/woff2-esbuild-plugins.js` (Hits: 12)
- `excalidraw-app/index.html` (Hits: 10)
- `excalidraw-app/data/localStorage.ts` (Hits: 7)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **index.ts** (`packages/common/src/index.ts`) — 291 inbound connections
2. **types.ts** (`packages/element/src/types.ts`) — 202 inbound connections
3. **types.ts** (`packages/excalidraw/types.ts`) — 178 inbound connections
4. **utils.ts** (`packages/common/src/utils.ts`) — 162 inbound connections
5. **index.ts** (`packages/element/src/index.ts`) — 129 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **App.tsx** (`packages/excalidraw/components/App.tsx`) — 80 outbound dependencies
2. **App.tsx** (`excalidraw-app/App.tsx`) — 51 outbound dependencies
3. **index.ts** (`packages/element/src/index.ts`) — 48 outbound dependencies
4. **LayerUI.tsx** (`packages/excalidraw/components/LayerUI.tsx`) — 46 outbound dependencies
5. **index.tsx** (`packages/excalidraw/index.tsx`) — 39 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `renderElementToSvg` **(Many-Argument Workhorses)** (@ `packages/excalidraw/renderer/staticSvgScene.ts`) -> Impact: **331.0** | LOC: 620
- `resizeMultipleElements` **(Many-Argument Workhorses)** (@ `packages/element/src/resizeElements.ts`) -> Impact: **255.7** | LOC: 352
- `textWysiwyg` **(Many-Argument Workhorses)** (@ `packages/excalidraw/wysiwyg/textWysiwyg.tsx`) -> Impact: **230.8** | LOC: 825
- `cropElement` **(Many-Argument Workhorses)** (@ `packages/element/src/cropElement.ts`) -> Impact: **207.7** | LOC: 373
- `convertToExcalidrawElements` **(Many-Argument Workhorses)** (@ `packages/element/src/transform.ts`) -> Impact: **195.2** | LOC: 301
- `generateDynamicAABBs` **(Many-Argument Workhorses)** (@ `packages/element/src/elbowArrow.ts`) -> Impact: **188.8** | LOC: 177
  * *Intent:* /** * Create dynamically resizing, always touching * bounding boxes having a minimum extent represented * by the given static bounds. */
- `updateElbowArrowPoints` **(Many-Argument Workhorses)** (@ `packages/element/src/elbowArrow.ts`) -> Impact: **176.3** | LOC: 261
  * *Intent:* /** * */
- `CommandPaletteInner` **(Compute Cores)** (@ `packages/excalidraw/components/CommandPalette/CommandPalette.tsx`) -> Impact: **174.6** | LOC: 777
- `handleEndpointDrag` **(Many-Argument Workhorses)** (@ `packages/element/src/elbowArrow.ts`) -> Impact: **174.2** | LOC: 195
- `perform` **(Many-Argument Workhorses)** (@ `packages/excalidraw/actions/actionFinalize.tsx`) -> Impact: **169.0** | LOC: 294

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `packages/element/src` | 47 | 15432.72 | 25.27% | 7.01% |
| `__monolith__` | 13 | 10128.16 | 6.22% | 2.87% |
| `packages/excalidraw/components` | 134 | 5187.35 | 6.45% | 2.61% |
| `packages/excalidraw/actions` | 47 | 4885.02 | 7.72% | 4.2% |
| `packages/excalidraw/tests` | 33 | 3085.23 | 6.41% | 0.0% |
| `packages/excalidraw/subset/woff2` | 2 | 2991.84 | 61.97% | 13.37% |
| `packages/element/tests` | 22 | 2909.79 | 2.12% | 0.0% |
| `packages/excalidraw` | 37 | 2769.63 | 19.31% | 1.3% |
| `packages/excalidraw/data` | 14 | 2025.78 | 26.79% | 6.89% |
| `packages/common/src` | 21 | 1775.08 | 22.92% | 3.24% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `packages/excalidraw/actions/actionAlign.tsx` -> **99.9006%** Exposure
- `packages/element/src/sortElements.ts` -> **68.9269%** Exposure
- `packages/excalidraw/hooks/useOutsideClick.ts` -> **62.2459%** Exposure
- `packages/excalidraw/components/AppStateObserver.ts` -> **55.4135%** Exposure
- `packages/excalidraw/actions/actionFrame.ts` -> **53.6312%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `packages/common/debug.ts` -> **100.0%** Exposure
- `packages/common/src/appEventBus.ts` -> **100.0%** Exposure
- `packages/common/src/binary-heap.ts` -> **100.0%** Exposure
- `packages/common/src/queue.ts` -> **100.0%** Exposure
- `packages/common/src/url.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `excalidraw-app/tests/collab.test.tsx` -> **7** Orphaned Functions | **0** Duplicates
- `packages/excalidraw/charts.test.ts` -> **0** Orphaned Functions | **7** Duplicates
- `packages/element/src/visualdebug.ts` -> **6** Orphaned Functions | **0** Duplicates
- `packages/excalidraw/actions/actionAlign.tsx` -> **0** Orphaned Functions | **6** Duplicates
- `packages/element/src/delta.ts` -> **0** Orphaned Functions | **4** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `dev-docs/docusaurus.config.js` -> **99.8599%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `271` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1578` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `.env.production` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.425
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.425
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/excalidraw/subset/woff2/woff2-bindings.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.579)
- **Top Global Matches:** file_cluster_15: 7.579, file_cluster_10: 8.038, file_cluster_11: 9.079
- **Magnitude:** 2967.44 | **LOC:** 4052 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 1.127; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `craftInvokerFunction` **(Many-Argument Workhorses)** (Impact: 66.1)
  * `__embind_register_std_string` **(Compute Cores)** (Impact: 51.8)
  * `genericPointerToWireType` **(Compute Cores)** (Impact: 43.8)
  * `__embind_register_class` **(Many-Argument Workhorses)** (Impact: 39.4)
  * `stringToUTF8Array` **(Many-Argument Workhorses)** (Impact: 38.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 381 instances
* *Async & Concurrency (weighted view):* 15
* *State Mutation (weighted view):* 1270
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 522`, Structural Keywords (return/def/void/export) `structural_boundaries: 325`, Calls & Signatures With Arguments `args: 393`, Function Declarations `func_start: 367`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 508`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 26`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 1`, Test Assertions `test: 90`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.127
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.067804
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/element/tests/binding.test.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.945)
- **Top Global Matches:** file_cluster_10: 4.945, file_cluster_2: 6.346, file_cluster_12: 6.896
- **Magnitude:** 1801.06 | **LOC:** 698 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.425; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (63.6%), Guard Balance (formerly Safety Score) (37.3%), Complexity Load (formerly Cognitive Load) (4.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`
* *Architecture:* Async & Concurrency `concurrency: 18`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Test Assertions `test: 109`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.425
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` dom, transformHandles, types, common, excalidraw, actionBoundText, i18n, api...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/element/src/elbowArrow.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.334)
- **Top Global Matches:** file_cluster_8: 7.334, file_cluster_6: 18.405, file_cluster_3: 18.875
- **Magnitude:** 1676.68 | **LOC:** 2310 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **11**; blast radius 1.066; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (92.8%), Guard Balance (formerly Safety Score) (53.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (27.1%), Complexity Load (formerly Cognitive Load) (26.5%)
- **Documentation Coverage:** 67.7419% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generateDynamicAABBs` **(Many-Argument Workhorses)** (Impact: 188.8)
    * *Intent:* /** * Create dynamically resizing, always touching * bounding boxes having a minimum extent represen...
  * `updateElbowArrowPoints` **(Many-Argument Workhorses)** (Impact: 176.3)
    * *Intent:* /** * */
  * `handleEndpointDrag` **(Many-Argument Workhorses)** (Impact: 174.2)
  * `handleSegmentMove` **(Many-Argument Workhorses)** (Impact: 157.5)
    * *Intent:* /** * */
  * `estimateSegmentCount` **(Many-Argument Workhorses)** (Impact: 130.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 79 instances
* *State Mutation (weighted view):* 250
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 383`, Structural Keywords (return/def/void/export) `structural_boundaries: 240`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 29`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 92`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 67`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.066
  * `Betweenness (structural):` 0.000174 | `Closeness (structural):` 0.174828
  * `Imports (Out-Degree: 17):` binding, bounds, collision, distance, heading, mutateElement, typeChecks, types...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `packages/excalidraw/actions/actionDuplicateSelection.test.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 3.377)
- **Top Global Matches:** file_cluster_10: 3.377, file_cluster_2: 5.377, file_cluster_17: 6.379
- **Magnitude:** 1527.31 | **LOC:** 532 | **CtrlFlow:** 4.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.425; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (27.8%), Complexity Load (formerly Cognitive Load) (3.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 4`
* *Risk/State:* FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Async & Concurrency `concurrency: 6`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Test Assertions `test: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.425
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` index, api, test-utils, actionDuplicateSelection, common
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/element/src/binding.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.117)
- **Top Global Matches:** file_cluster_6: 6.117, file_cluster_4: 11.336, file_cluster_8: 14.257
- **Magnitude:** 1332.06 | **LOC:** 2941 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 85.7%
- **Blast Radius:** changing it is visible to **29** in-repo importer(s); it depends on **16**; blast radius 1.908; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (92.3%), Connectivity (formerly Api Exposure) (71.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (61.7%), Guard Balance (formerly Safety Score) (54.0%)
- **Documentation Coverage:** 85.9155% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `updateBoundPoint` **(Many-Argument Workhorses)** (Impact: 132.2)
  * `getBindingSideMidPoint` **(Many-Argument Workhorses)** (Impact: 106.4)
  * `bindPointToSnapToElementOutline` **(Many-Argument Workhorses)** (Impact: 70.3)
  * `updateBoundElements` **(Many-Argument Workhorses)** (Impact: 69.0)
    * *Intent:* // Supports translating, rotating and scaling `changedElement` with bound // linear elements.
  * `snapToMid` **(Many-Argument Workhorses)** (Impact: 66.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 102 instances
* *State Mutation (weighted view):* 314
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 398`, Structural Keywords (return/def/void/export) `structural_boundaries: 318`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 110`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 61`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.908
  * `Betweenness (structural):` 0.000508 | `Closeness (structural):` 0.188908
  * `Imports (Out-Degree: 22):` Scene, bounds, collision, distance, elbowArrow, heading, linearElementEditor, mutateElement...
  * `Imported By (In-Degree: 29):` (Excluded from Brief to save tokens)

### `packages/excalidraw/components/App.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.815)
- **Top Global Matches:** file_cluster_4: 6.815, file_cluster_6: 9.482, file_cluster_15: 13.415
- **Magnitude:** 1239.08 | **LOC:** 12839 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 59.3%
- **Blast Radius:** changing it is visible to **77** in-repo importer(s); it depends on **80**; blast radius 8.401; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Guard Balance (formerly Safety Score) (50.4%), Connectivity (formerly Api Exposure) (30.1%), Concurrency Surface (formerly Concurrency) (21.7%)
- **Documentation Coverage:** 92.6829% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleDelayedBindModeChange` **(Many-Argument Workhorses)** (Impact: 133.3)
  * `maybeDragNewGenericElement` **(Many-Argument Workhorses)** (Impact: 41.8)
  * `handleAppOnDrop` **(Defensive Guards)** (Impact: 41.6)
  * `handleIframeLikeCenterClick` **(I/O & Config Routines)** (Impact: 37.5)
    * *Intent:* /** @returns true if iframe-like element click handled */
  * `isIframeLikeElementCenter` **(Stateful Encapsulated Methods)** (Impact: 32.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 53 instances
* *Async & Concurrency (weighted view):* 78
* *State Mutation (weighted view):* 223
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 208`, Structural Keywords (return/def/void/export) `structural_boundaries: 322`, Calls & Signatures With Arguments `args: 482`, Function Declarations `func_start: 216`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 117`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 35`, Async & Concurrency `concurrency: 28`, Imports & Includes `import: 82`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 76`, Documentation Blocks `doc: 32`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.401
  * `Betweenness (structural):` 0.199408 | `Closeness (structural):` 0.229254
  * `Imports (Out-Degree: 106):` actions, actionBoundText, actionCanvas, actionClipboard, actionElementLink, actionElementLock, actionFrame, actionHistory...
  * `Imported By (In-Degree: 77):` (Excluded from Brief to save tokens)

### `packages/element/src/linearElementEditor.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.032)
- **Top Global Matches:** file_cluster_6: 8.032, file_cluster_8: 9.399, file_cluster_4: 15.956
- **Magnitude:** 1178.18 | **LOC:** 2508 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **26** in-repo importer(s); it depends on **15**; blast radius 2.288; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (83.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (67.5%), Connectivity (formerly Api Exposure) (63.9%), Guard Balance (formerly Safety Score) (53.0%)
- **Documentation Coverage:** 87.7551% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handlePointDragging` **(Many-Argument Workhorses)** (Impact: 136.8)
  * `movePoints` **(Many-Argument Workhorses)** (Impact: 75.3)
  * `handlePointerMove` **(Many-Argument Workhorses)** (Impact: 73.6)
  * `handlePointerDown` **(Many-Argument Workhorses)** (Impact: 71.2)
  * `_updatePoints` **(Many-Argument Workhorses)** (Impact: 68.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 67 instances
* *State Mutation (weighted view):* 232
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 268`, Structural Keywords (return/def/void/export) `structural_boundaries: 149`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 98`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 21`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.288
  * `Betweenness (structural):` 0.00132 | `Closeness (structural):` 0.190042
  * `Imports (Out-Degree: 24):` Scene, binding, bounds, heading, mutateElement, shape, sizeHelpers, textElement...
  * `Imported By (In-Degree: 26):` (Excluded from Brief to save tokens)

### `packages/element/src/delta.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.842)
- **Top Global Matches:** file_cluster_4: 7.842, file_cluster_0: 10.058, file_cluster_16: 11.173
- **Magnitude:** 1148.3 | **LOC:** 2067 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **13**; blast radius 0.901; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.4%), Guard Balance (formerly Safety Score) (54.6%), Complexity Load (formerly Cognitive Load) (40.9%), Connectivity (formerly Api Exposure) (39.5%)
- **Documentation Coverage:** 51.938% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `filterInvisibleChanges` **(Many-Argument Workhorses)** (Impact: 79.5)
    * *Intent:* /** * Mutates `nextAppState` be filtering out state related to deleted elements. * * @returns `true`...
  * `squash` **(Defensive Guards)** (Impact: 48.8)
  * `distinctKeysIterator` **(Many-Argument Workhorses)** (Impact: 42.7)
    * *Intent:* /** * Iterator comparing values of object properties based on the passed joining strategy. * * @yiel...
  * `calculate` **(Many-Argument Workhorses)** (Impact: 34.4)
    * *Intent:* /** * Calculates the `Delta`s between the previous and next set of elements. * * @param prevElements...
  * `applyLatestChanges` **(Many-Argument Workhorses)** (Impact: 34.3)
    * *Intent:* /** * Update delta/s based on the existing elements. * * @param nextElements current elements * @par...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 83 instances
* *State Mutation (weighted view):* 257
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 223`, Structural Keywords (return/def/void/export) `structural_boundaries: 207`, Calls & Signatures With Arguments `args: 100`, Function Declarations `func_start: 77`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 91`, TODO / Stub Markers `planned_debt: 7`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 46`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 54`, Documentation Blocks `doc: 31`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.901
  * `Betweenness (structural):` 3.3e-05 | `Closeness (structural):` 0.17082
  * `Imports (Out-Degree: 15):` Scene, binding, fractionalIndex, groups, linearElementEditor, mutateElement, store, textElement...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `packages/element/src/resizeElements.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.16)
- **Top Global Matches:** file_cluster_8: 7.16, file_cluster_6: 17.789, file_cluster_3: 19.695
- **Magnitude:** 891.26 | **LOC:** 1501 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **16**; blast radius 0.801; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.9%), Connectivity (formerly Api Exposure) (36.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resizeMultipleElements` **(Many-Argument Workhorses)** (Impact: 255.7)
  * `resizeSingleElement` **(Many-Argument Workhorses)** (Impact: 115.2)
  * `transformElements` **(Many-Argument Workhorses)** (Impact: 54.2)
    * *Intent:* // Returns true when transform (resizing/rotation) happened
  * `getNextMultipleWidthAndHeightFromPointer` **(Many-Argument Workhorses)** (Impact: 51.6)
  * `rotateMultipleElements` **(Many-Argument Workhorses)** (Impact: 46.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 48 instances
* *State Mutation (weighted view):* 153
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 191`, Structural Keywords (return/def/void/export) `structural_boundaries: 123`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 57`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.801
  * `Betweenness (structural):` 9.6e-05 | `Closeness (structural):` 0.179409
  * `Imports (Out-Degree: 20):` Scene, binding, bounds, groups, linearElementEditor, mutateElement, textElement, textMeasurements...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `packages/common/src/utils.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.49)
- **Top Global Matches:** file_cluster_5: 7.49, file_cluster_12: 8.951, file_cluster_7: 10.904
- **Magnitude:** 865.96 | **LOC:** 1332 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **162** in-repo importer(s); it depends on **5**; blast radius 29.864; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (69.1%), Guard Balance (formerly Safety Score) (59.6%)
- **Documentation Coverage:** 74.7368% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `isShallowEqual` **(Many-Argument Workhorses)** (Impact: 46.1)
    * *Intent:* /** * Returns whether object/array is shallow equal. * Considers empty object/arrays as equal (wheth...
  * `easeToValuesRAF` **(Compute Cores)** (Impact: 26.1)
    * *Intent:* * const onCancel = () => { * console.log("Animation canceled"); * }; * * const cancelAnimation = eas...
  * `updateActiveTool` **(Defensive Guards)** (Impact: 17.2)
  * `addEventListener` **(Defensive Guards)** (Impact: 16.9)
    * *Intent:* // implem
  * `composeEventHandlers` **(Defensive Guards)** (Impact: 16.8)
    * *Intent:* // taken from Radix UI // https://github.com/radix-ui/primitives/blob/main/packages/core/primitive/s...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 51 instances
* *Async & Concurrency (weighted view):* 38
* *State Mutation (weighted view):* 168
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 150`, Structural Keywords (return/def/void/export) `structural_boundaries: 441`, Calls & Signatures With Arguments `args: 126`, Function Declarations `func_start: 101`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, State Mutation `state_mutation: 66`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 96`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Documentation Blocks `doc: 28`, Immutability (const/readonly/final) `immutability_locks: 25`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 29.864
  * `Betweenness (structural):` 0.033026 | `Closeness (structural):` 0.305212
  * `Imports (Out-Degree: 6):` constants, utility-types, types, types, math
  * `Imported By (In-Degree: 162):` (Excluded from Brief to save tokens)

### `packages/excalidraw/snapping.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.382)
- **Top Global Matches:** file_cluster_4: 7.382, file_cluster_6: 7.901, file_cluster_9: 13.975
- **Magnitude:** 736.74 | **LOC:** 1415 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **5**; blast radius 2.61; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.2%), Connectivity (formerly Api Exposure) (58.8%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `snapResizingElements` **(Many-Argument Workhorses)** (Impact: 75.6)
  * `getGapSnaps` **(Many-Argument Workhorses)** (Impact: 70.7)
  * `createGapSnapLines` **(Many-Argument Workhorses)** (Impact: 39.6)
  * `getElementsCorners` **(Many-Argument Workhorses)** (Impact: 37.8)
  * `getPointSnaps` **(Many-Argument Workhorses)** (Impact: 33.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 75 instances
* *State Mutation (weighted view):* 244
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 118`, Structural Keywords (return/def/void/export) `structural_boundaries: 194`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 94`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.61
  * `Betweenness (structural):` 0.000377 | `Closeness (structural):` 0.196834
  * `Imports (Out-Degree: 11):` types, common, element, types, math
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `packages/excalidraw/renderer/interactiveScene.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.68)
- **Top Global Matches:** file_cluster_6: 6.68, file_cluster_4: 11.414, file_cluster_8: 14.68
- **Magnitude:** 726.14 | **LOC:** 2091 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 62.5%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **12**; blast radius 0.673; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (76.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (61.6%), Guard Balance (formerly Safety Score) (52.3%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `renderBindingHighlightForBindableElement_simple` **(Many-Argument Workhorses)** (Impact: 139.0)
  * `renderBindingHighlightForBindableElement_complex` **(Many-Argument Workhorses)** (Impact: 118.4)
  * `renderLinearPointHandles` **(Many-Argument Workhorses)** (Impact: 86.7)
  * `renderFocusPointIndicator` **(Defensive Guards)** (Impact: 30.0)
  * `renderSingleLinearPoint` **(Many-Argument Workhorses)** (Impact: 24.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 162
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 184`, Structural Keywords (return/def/void/export) `structural_boundaries: 147`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 74`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.673
  * `Betweenness (structural):` 0.000853 | `Closeness (structural):` 0.101942
  * `Imports (Out-Degree: 27):` clients, renderSnaps, roundRect, scrollbars, types, textAutoResizeHandle, types, helpers...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `packages/excalidraw/tests/elementLocking.test.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 3.822)
- **Top Global Matches:** file_cluster_10: 3.822, file_cluster_2: 5.199, file_cluster_13: 6.141
- **Magnitude:** 689.95 | **LOC:** 391 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.425; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (54.2%), Complexity Load (formerly Cognitive Load) (3.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 4`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 10`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Test Assertions `test: 61`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.425
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` actions, i18n, index, api, ui, test-utils, dom, common
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/excalidraw/wysiwyg/textWysiwyg.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.682)
- **Top Global Matches:** file_cluster_6: 6.682, file_cluster_4: 12.779, file_cluster_8: 13.044
- **Magnitude:** 682.52 | **LOC:** 1023 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 80.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 0.492; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Concurrency Surface (formerly Concurrency) (73.3%), Complexity Load (formerly Cognitive Load) (68.5%), Guard Balance (formerly Safety Score) (58.5%)
- **Documentation Coverage:** 96.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `textWysiwyg` **(Many-Argument Workhorses)** (Impact: 230.8)
  * `onkeydown` **(Compute Cores)** (Impact: 47.8)
  * `updateWysiwygStyle` **(I/O & Config Routines)** (Impact: 29.2)
  * `onPointerDown` **(Compute Cores)** (Impact: 26.6)
    * *Intent:* // prevent blur when changing properties from the menu
  * `bindBlurEvent` **(Compute Cores)** (Impact: 20.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 47 instances
* *Async & Concurrency (weighted view):* 32
* *State Mutation (weighted view):* 162
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 101`, Structural Keywords (return/def/void/export) `structural_boundaries: 104`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 68`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.492
  * `Betweenness (structural):` 0.003313 | `Closeness (structural):` 0.160944
  * `Imports (Out-Degree: 22):` actions, actionCanvas, actionProperties, clipboard, App, types, common, element...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/excalidraw/actions/actionProperties.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.6)
- **Top Global Matches:** file_cluster_4: 6.6, file_cluster_15: 10.914, file_cluster_10: 11.035
- **Magnitude:** 636.64 | **LOC:** 2044 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **19**; blast radius 0.497; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.2%), Connectivity (formerly Api Exposure) (50.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (50.0%), Mutation Surface (formerly State Flux) (27.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `perform` **(Many-Argument Workhorses)** (Impact: 92.4)
  * `perform` **(Many-Argument Workhorses)** (Impact: 65.2)
  * `PanelComponent` **(Compute Cores)** (Impact: 41.6)
  * `getFormValue` **(Many-Argument Workhorses)** (Impact: 24.0)
  * `perform` **(Many-Argument Workhorses)** (Impact: 22.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 135`, Structural Keywords (return/def/void/export) `structural_boundaries: 301`, Calls & Signatures With Arguments `args: 141`, Function Declarations `func_start: 41`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.497
  * `Betweenness (structural):` 0.007074 | `Closeness (structural):` 0.126853
  * `Imports (Out-Degree: 36):` analytics, ColorPicker, FontPicker, IconPicker, RadioSelection, Range, icons, fonts...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `packages/element/src/frame.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.84)
- **Top Global Matches:** file_cluster_4: 7.84, file_cluster_6: 8.518, file_cluster_10: 14.662
- **Magnitude:** 592.02 | **LOC:** 950 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **13**; blast radius 1.78; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.4%), Connectivity (formerly Api Exposure) (69.3%), Guard Balance (formerly Safety Score) (56.2%), Complexity Load (formerly Cognitive Load) (25.1%)
- **Documentation Coverage:** 78.4615% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `isElementInFrame` **(Many-Argument Workhorses)** (Impact: 71.7)
    * *Intent:* // TODO: this a huge bottleneck for large scenes, optimise // given an element, return if the elemen...
  * `getElementsInResizingFrame` **(Many-Argument Workhorses)** (Impact: 44.9)
  * `shouldApplyFrameClip` **(Many-Argument Workhorses)** (Impact: 44.6)
  * `addElementsToFrame` **(Many-Argument Workhorses)** (Impact: 43.9)
    * *Intent:* /** * Retains (or repairs for target frame) the ordering invriant where children * elements come rig...
  * `filterElementsEligibleAsFrameChildren` **(Compute Cores)** (Impact: 26.8)
    * *Intent:* // --------------------------- Frame Operations ------------------------------- /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 115
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 111`, Structural Keywords (return/def/void/export) `structural_boundaries: 166`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 33`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 39`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 8`, Immutability (const/readonly/final) `immutability_locks: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.78
  * `Betweenness (structural):` 0.000777 | `Closeness (structural):` 0.187094
  * `Imports (Out-Degree: 15):` Scene, bounds, groups, mutateElement, selection, textElement, typeChecks, types...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `packages/element/src/bounds.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.561)
- **Top Global Matches:** file_cluster_4: 7.561, file_cluster_15: 9.735, file_cluster_0: 9.791
- **Magnitude:** 584.08 | **LOC:** 1315 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **61** in-repo importer(s); it depends on **15**; blast radius 4.73; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.0%), Connectivity (formerly Api Exposure) (71.5%), Guard Balance (formerly Safety Score) (55.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (48.3%)
- **Documentation Coverage:** 80.9524% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getArrowheadPoints` **(Many-Argument Workhorses)** (Impact: 67.0)
  * `getElementLineSegments` **(Many-Argument Workhorses)** (Impact: 45.7)
    * *Intent:* /* * for a given element, `getElementLineSegments` returns line segments * that can be used for visu...
  * `getMinMaxXYFromCurvePathOps` **(Compute Cores)** (Impact: 25.1)
  * `getBounds` **(Many-Argument Workhorses)** (Impact: 20.2)
  * `calculateBounds` **(Many-Argument Workhorses)** (Impact: 20.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 127
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 115`, Structural Keywords (return/def/void/export) `structural_boundaries: 196`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 51`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.73
  * `Betweenness (structural):` 0.003579 | `Closeness (structural):` 0.201052
  * `Imports (Out-Degree: 16):` linearElementEditor, shape, textElement, typeChecks, types, utils, common, utility-types...
  * `Imported By (In-Degree: 61):` (Excluded from Brief to save tokens)

### `packages/element/src/renderElement.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.381)
- **Top Global Matches:** file_cluster_8: 6.381, file_cluster_6: 11.738, file_cluster_4: 20.419
- **Magnitude:** 569.32 | **LOC:** 1129 | **CtrlFlow:** 16.4% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **16**; blast radius 0.861; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (94.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.8%), Connectivity (formerly Api Exposure) (36.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `renderElement` **(Many-Argument Workhorses)** (Impact: 147.6)
  * `drawElementOnCanvas` **(Many-Argument Workhorses)** (Impact: 109.1)
  * `generateElementWithCanvas` **(Many-Argument Workhorses)** (Impact: 47.5)
  * `generateElementCanvas` **(Many-Argument Workhorses)** (Impact: 41.1)
  * `drawElementFromCanvas` **(Many-Argument Workhorses)** (Impact: 24.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 121
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 53`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.861
  * `Betweenness (structural):` 0.000204 | `Closeness (structural):` 0.173392
  * `Imports (Out-Degree: 21):` bounds, cropElement, frame, linearElementEditor, shape, textElement, textMeasurements, typeChecks...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `packages/element/src/shape.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.98)
- **Top Global Matches:** file_cluster_6: 5.98, file_cluster_4: 11.668, file_cluster_8: 13.697
- **Magnitude:** 552.26 | **LOC:** 1235 | **CtrlFlow:** 16.4% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **19**; blast radius 1.637; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (87.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.7%), Connectivity (formerly Api Exposure) (41.8%)
- **Documentation Coverage:** 76.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getArrowheadShapes` **(Many-Argument Workhorses)** (Impact: 91.4)
  * `_generateElementShape` **(Many-Argument Workhorses)** (Impact: 84.4)
    * *Intent:* /** * Generates the roughjs shape for given element. * * Low-level. Use `ShapeCache.generateElementS...
  * `generateRoughOptions` **(Many-Argument Workhorses)** (Impact: 47.6)
  * `getElementShape` **(Compute Cores)** (Impact: 30.2)
    * *Intent:* /** * get the pure geometric shape of an excalidraw elementw * which is then used for hit detection ...
  * `generateElbowArrowShape` **(Many-Argument Workhorses)** (Impact: 29.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 118
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 151`, Structural Keywords (return/def/void/export) `structural_boundaries: 153`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 44`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.637
  * `Betweenness (structural):` 0.00066 | `Closeness (structural):` 0.186818
  * `Imports (Out-Degree: 17):` bounds, collision, comparisons, heading, renderElement, typeChecks, types, utils...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `packages/excalidraw/data/library.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.351)
- **Top Global Matches:** file_cluster_4: 8.351, file_cluster_12: 9.492, file_cluster_10: 10.853
- **Magnitude:** 540.68 | **LOC:** 1002 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **13**; blast radius 3.11; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (98.9%), Complexity Load (formerly Cognitive Load) (67.1%), Guard Balance (formerly Safety Score) (54.3%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `useHandleLibrary` **(Defensive Guards)** (Impact: 57.3)
  * `updateLibrary` **(Compute Cores)** (Impact: 25.8)
    * *Intent:* // NOTE this is a high-level public API (exposed on ExcalidrawAPI) with // a slight overhead (always...
  * `persistLibraryUpdate` **(Many-Argument Workhorses)** (Impact: 17.3)
  * `distributeLibraryItemsOnSquareGrid` **(Compute Cores)** (Impact: 15.9)
  * `createLibraryUpdate` **(Compute Cores)** (Impact: 13.7)
    * *Intent:* /** * Returns { deletedItems, addedItems } maps of all added and deleted items * since last onLibrar...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 22 instances
* *Amplified Cascading Flux:* 30 instances
* *Async & Concurrency (weighted view):* 156
* *State Mutation (weighted view):* 120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 154`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 60`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 46`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 21`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.11
  * `Betweenness (structural):` 0.003082 | `Closeness (structural):` 0.207135
  * `Imports (Out-Degree: 18):` App, editor-jotai, errors, useLibraryItemSvg, i18n, types, blob, restore...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `packages/excalidraw/data/restore.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.509)
- **Top Global Matches:** file_cluster_8: 7.509, file_cluster_6: 13.591, file_cluster_4: 21.98
- **Magnitude:** 505.1 | **LOC:** 1029 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **9**; blast radius 1.097; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (66.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (65.9%), Guard Balance (formerly Safety Score) (48.5%), Connectivity (formerly Api Exposure) (43.0%)
- **Documentation Coverage:** 76.1905% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `restoreElement` **(Many-Argument Workhorses)** (Impact: 119.2)
  * `restoreElements` **(Many-Argument Workhorses)** (Impact: 101.0)
  * `repairBinding` **(Many-Argument Workhorses)** (Impact: 57.7)
  * `restoreAppState` **(Defensive Guards)** (Impact: 49.3)
  * `repairBoundElement` **(Defensive Guards)** (Impact: 19.0)
    * *Intent:* /** * Repairs target bound element's container's boundElements array, * or removes contaienrId if co...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 67
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 151`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 25`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 11`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.097
  * `Betweenness (structural):` 0.00062 | `Closeness (structural):` 0.173037
  * `Imports (Out-Degree: 29):` appState, scene, types, types, common, utility-types, element, types...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `packages/excalidraw/renderer/staticSvgScene.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.049)
- **Top Global Matches:** file_cluster_6: 6.049, file_cluster_8: 11.619, file_cluster_4: 13.26
- **Magnitude:** 461.3 | **LOC:** 787 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.47; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (82.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.0%), Complexity Load (formerly Cognitive Load) (26.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `renderElementToSvg` **(Many-Argument Workhorses)** (Impact: 331.0)
  * `renderSceneToSvg` **(Many-Argument Workhorses)** (Impact: 25.1)
  * `maybeWrapNodesInFrameClipPath` **(Many-Argument Workhorses)** (Impact: 10.8)
  * `roughSVGDrawWithPrecision` **(Compute Cores)** (Impact: 6.8)
  * `addToRoot` **(Callbacks & Closures)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 31`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.47
  * `Betweenness (structural):` 1.7e-05 | `Closeness (structural):` 0.108444
  * `Imports (Out-Degree: 18):` types, types, common, element, types, core, svg
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `excalidraw-app/collab/Collab.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.824)
- **Top Global Matches:** file_cluster_10: 7.824, file_cluster_12: 8.191, file_cluster_15: 8.893
- **Magnitude:** 448.92 | **LOC:** 1052 | **CtrlFlow:** 11.4% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **29**; blast radius 0.493; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (98.0%), Mutation Surface (formerly State Flux) (96.2%), Complexity Load (formerly Cognitive Load) (61.6%), Guard Balance (formerly Safety Score) (56.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `startCollaboration` **(Compute Cores)** (Impact: 48.6)
  * `initializeRoom` **(Defensive Guards)** (Impact: 15.0)
  * `constructor` **(Callbacks & Closures)** (Impact: 14.4)
  * `stopCollaboration` **(Compute Cores)** (Impact: 13.7)
  * `saveCollabRoomToFirebase` **(Defensive Guards)** (Impact: 11.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 30 instances
* *Async & Concurrency (weighted view):* 67
* *State Mutation (weighted view):* 128
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 160`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 68`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 27`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.493
  * `Betweenness (structural):` 0.000482 | `Closeness (structural):` 0.006307
  * `Imports (Out-Degree: 32):` app-jotai, app_constants, data, FileManager, LocalData, fileStatusStore, firebase, localStorage...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `excalidraw-app/CustomStats.tsx` (TYPESCRIPT) | Magnitude: 20.48 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 26), UI Components (ui_framework: 18), Variable Declarations (core_var_decl: 15)
- `packages/utils/tests/geometry.test.ts` (TYPESCRIPT) | Magnitude: 17.66 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 120), Test Assertions (test: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Calls & Signatures With Arguments (args: 12)
- `packages/common/src/keys.ts` (TYPESCRIPT) | Magnitude: 30.26 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Variable Declarations (core_var_decl: 12), Public / Exported Surface (api: 10)
- `packages/excalidraw/components/dropdownMenu/DropdownMenuItemCustom.tsx` (TYPESCRIPT) | Magnitude: 11.16 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Branches & Conditionals (branch: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Variable Declarations (core_var_decl: 3)
- `packages/element/src/textWrapping.ts` (TYPESCRIPT) | Magnitude: 271.54 | Delta: **0.095** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 379), Variable Declarations (core_var_decl: 124), Structural Keywords (return/def/void/export) (structural_boundaries: 91), camelCase Names (design_camel_case: 73)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `packages/excalidraw/components/InlineIcon.tsx` (TYPESCRIPT) | Magnitude: 7.02 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Variable Declarations (core_var_decl: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Branches & Conditionals (branch: 2)
- `packages/excalidraw/components/TTDDialog/Chat/TTDChatPanel.tsx` (TYPESCRIPT) | Magnitude: 40.84 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 128), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Variable Declarations (core_var_decl: 38), camelCase Names (design_camel_case: 32)
- `packages/excalidraw/tests/tool.test.tsx` (TYPESCRIPT) | Magnitude: 77.21 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Test Assertions (test: 17), Calls & Signatures With Arguments (args: 10)
- `packages/excalidraw/components/main-menu/DefaultItems.tsx` (TYPESCRIPT) | Magnitude: 150.22 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 489), Variable Declarations (core_var_decl: 132), Structural Keywords (return/def/void/export) (structural_boundaries: 117), UI Components (ui_framework: 67)
- `packages/excalidraw/actions/actionCropEditor.tsx` (TYPESCRIPT) | Magnitude: 19.64 | Delta: **0.151** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 8), Imports & Includes (import: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `packages/excalidraw/renderer/animation.ts` (TYPESCRIPT) | Magnitude: 63.12 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Branches & Conditionals (branch: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 10), State Mutation (state_mutation: 7)
- `examples/with-script-in-browser/components/ExampleApp.tsx` (TYPESCRIPT) | Magnitude: 324.48 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 890), Variable Declarations (core_var_decl: 156), Structural Keywords (return/def/void/export) (structural_boundaries: 140), camelCase Names (design_camel_case: 79)
- `packages/excalidraw/actions/manager.tsx` (TYPESCRIPT) | Magnitude: 111.8 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 157), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Variable Declarations (core_var_decl: 29), Calls & Signatures With Arguments (args: 17)
- `packages/excalidraw/actions/actionElementLink.ts` (TYPESCRIPT) | Magnitude: 36.52 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Imports & Includes (import: 7), Variable Declarations (core_var_decl: 6)
- `packages/excalidraw/components/TTDDialog/common.ts` (TYPESCRIPT) | Magnitude: 64.86 | Delta: **0.139** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 120), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Variable Declarations (core_var_decl: 14), Branches & Conditionals (branch: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `packages/element/src/align.ts` (TYPESCRIPT) | Magnitude: 7.26 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Imports & Includes (import: 7), Variable Declarations (core_var_decl: 7)
- `packages/excalidraw/renderer/renderSnaps.ts` (TYPESCRIPT) | Magnitude: 84.08 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 138), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Variable Declarations (core_var_decl: 20), Branches & Conditionals (branch: 19)
- `packages/excalidraw/components/MagicButton.tsx` (TYPESCRIPT) | Magnitude: 3.72 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 11), UI Components (ui_framework: 10), Variable Declarations (core_var_decl: 10)
- `packages/element/src/textElement.ts` (TYPESCRIPT) | Magnitude: 290.98 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 398), Structural Keywords (return/def/void/export) (structural_boundaries: 111), Variable Declarations (core_var_decl: 76), Branches & Conditionals (branch: 63)
- `packages/excalidraw/actions/actionHistory.tsx` (TYPESCRIPT) | Magnitude: 60.6 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 103), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Variable Declarations (core_var_decl: 21), Short-Circuit Boolean Operators (short_circuit: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `packages/common/src/index.ts` (TYPESCRIPT) | Magnitude: 32.34 | Delta: **0.177** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 17), Public / Exported Surface (api: 17), Imports & Includes (import: 17)
- `packages/excalidraw/actions/index.ts` (TYPESCRIPT) | Magnitude: 47.56 | Delta: **0.215** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Public / Exported Surface (api: 31), Imports & Includes (import: 31)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `packages/excalidraw/components/FilledButton.scss` (CSS) | Magnitude: 3.99 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 256), Public / Exported Surface (api: 73), Class / Struct Declarations (class_start: 37), Closures & Lambdas (closures: 35)
- `packages/excalidraw/components/Stack.tsx` (TYPESCRIPT) | Magnitude: 17.14 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 9), Branches & Conditionals (branch: 6)
- `packages/excalidraw/actions/shortcuts.ts` (TYPESCRIPT) | Magnitude: 11.76 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 113), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 5), Branches & Conditionals (branch: 3)
- `packages/excalidraw/scene/zoom.ts` (TYPESCRIPT) | Magnitude: 4.96 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Variable Declarations (core_var_decl: 8), camelCase Names (design_camel_case: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 5)
- `packages/excalidraw/components/LibraryMenuControlButtons.tsx` (TYPESCRIPT) | Magnitude: 7.34 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Variable Declarations (core_var_decl: 6), Imports & Includes (import: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `packages/excalidraw/data/json.ts` (TYPESCRIPT) | Magnitude: 72.34 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 103), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Variable Declarations (core_var_decl: 19), Short-Circuit Boolean Operators (short_circuit: 11)
- `excalidraw-app/components/TopErrorBoundary.tsx` (TYPESCRIPT) | Magnitude: 39.02 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 127), Variable Declarations (core_var_decl: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 20), camelCase Names (design_camel_case: 19)
- `packages/excalidraw/tests/shortcuts.test.tsx` (TYPESCRIPT) | Magnitude: 38.88 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 6), Test Assertions (test: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `packages/element/src/cropElement.ts` (TYPESCRIPT) | Magnitude: 437.18 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 498), Variable Declarations (core_var_decl: 120), camelCase Names (design_camel_case: 96), Branches & Conditionals (branch: 76)
- `packages/element/src/zindex.ts` (TYPESCRIPT) | Magnitude: 411.04 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 452), Variable Declarations (core_var_decl: 88), Structural Keywords (return/def/void/export) (structural_boundaries: 87), Branches & Conditionals (branch: 84)
- `packages/excalidraw/clipboard.ts` (TYPESCRIPT) | Magnitude: 416.0 | Delta: **0.162** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 468), Structural Keywords (return/def/void/export) (structural_boundaries: 176), Branches & Conditionals (branch: 96), Variable Declarations (core_var_decl: 83)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `packages/excalidraw/tests/App.test.tsx` (TYPESCRIPT) | Magnitude: 13.66 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 6), Calls & Signatures With Arguments (args: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `packages/excalidraw/components/TTDDialog/TTDDialogInput.tsx` (TYPESCRIPT) | Magnitude: 39.58 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 101), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Variable Declarations (core_var_decl: 23), Branches & Conditionals (branch: 14)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `packages/element/src/elbowArrow.ts` -> **Márk Tolmács** (100.0% isolated ownership) | Magnitude: 1676.68
- `packages/element/src/binding.ts` -> **Márk Tolmács** (85.7% isolated ownership) | Magnitude: 1332.06
- `packages/element/src/linearElementEditor.ts` -> **Márk Tolmács** (100.0% isolated ownership) | Magnitude: 1178.18
- `packages/common/src/utils.ts` -> **David Luzar** (100.0% isolated ownership) | Magnitude: 865.96
- `packages/excalidraw/snapping.ts` -> **Márk Tolmács** (100.0% isolated ownership) | Magnitude: 736.74

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `packages/excalidraw/components/App.tsx` -> **Severity: 3.563** (Bridge: 0.1994 * Flux: 17.8698%)
- `packages/common/src/utils.ts` -> **Severity: 3.303** (Bridge: 0.033 * Flux: 100.0%)
- `packages/element/src/index.ts` -> **Severity: 1.764** (Bridge: 0.0258 * Flux: 68.3679%)
- `packages/excalidraw/fonts/Fonts.ts` -> **Severity: 1.303** (Bridge: 0.0147 * Flux: 88.9533%)
- `packages/element/src/store.ts` -> **Severity: 0.921** (Bridge: 0.0124 * Flux: 74.1444%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/common/src/utility-types.ts` -> **Severity: 21.009** (Embedded: 0.2626 * Error Risk: 80.0%)
- `packages/common/src/utils.ts` -> **Severity: 18.188** (Embedded: 0.3052 * Error Risk: 59.5921%)
- `packages/element/src/types.ts` -> **Severity: 16.149** (Embedded: 0.3239 * Error Risk: 49.8499%)
- `packages/common/src/binary-heap.ts` -> **Severity: 16.027** (Embedded: 0.2276 * Error Risk: 70.4314%)
- `packages/common/src/appEventBus.ts` -> **Severity: 14.635** (Embedded: 0.2286 * Error Risk: 64.0091%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `packages/common/src/utils.ts` -> **Severity: 2231.94** (Blast Radius: 29.864 * Doc Risk: 74.7368%)
- `packages/math/src/utils.ts` -> **Severity: 1703.6** (Blast Radius: 17.036 * Doc Risk: 100.0%)
- `packages/common/src/constants.ts` -> **Severity: 895.2** (Blast Radius: 8.952 * Doc Risk: 100.0%)
- `packages/element/src/index.ts` -> **Severity: 799.4** (Blast Radius: 11.991 * Doc Risk: 66.6667%)
- `packages/excalidraw/components/App.tsx` -> **Severity: 778.629** (Blast Radius: 8.401 * Doc Risk: 92.6829%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 314 literal sites + 52 sites through wrappers = 366

- `throwBindingError` (function, panics_and_aborts, primitive): 30 call sites in 1 files -- `packages/excalidraw/subset/woff2/woff2-bindings.ts`
- `abortFnPtrError` (function, panics_and_aborts, primitive): 14 call sites in 1 files -- `packages/excalidraw/subset/woff2/woff2-bindings.ts`
- `setValue` (function, panics_and_aborts, primitive): 4 call sites in 2 files -- `packages/excalidraw/subset/woff2/woff2-bindings.ts`
- `throwInternalError` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `packages/excalidraw/subset/woff2/woff2-bindings.ts`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 15677 call pairs -- scoped 46.3%, unique 0.0%, ambiguous 7.7%, external 46.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 15420 | 46.8% | 0.0% | 7.8% | 45.4% |
| javascript | 240 | 15.8% | 0.0% | 5.0% | 79.2% |
| html | 17 | 11.8% | 0.0% | 0.0% | 88.2% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 521 source files by call graph, 0 headers by include count, 352 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/common/src/utils.ts` | 159 (+4 possible) | 278 | 402 |
| `packages/excalidraw/i18n.ts` | 102 | 191 | 229 |
| `packages/element/src/typeChecks.ts` | 86 | 251 | 343 |
| `packages/math/src/point.ts` | 78 | 190 | 259 |
| `packages/excalidraw/components/App.tsx` | 70 (+11 possible) | 86 | 59 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @excalidraw/common | 292 | 335 | 0 |
| react | 193 | 193 | 0 |
| @excalidraw/element | 183 | 277 | 0 |
| @excalidraw/excalidraw | 104 | 267 | 0 |
| @excalidraw/math | 88 | 93 | 0 |
| clsx | 73 | 73 | 0 |
| vitest | 34 | 34 | 0 |
| radix-ui | 24 | 24 | 0 |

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
