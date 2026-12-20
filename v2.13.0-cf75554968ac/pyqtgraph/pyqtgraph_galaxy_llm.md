# ARCHITECTURAL_BRIEF: pyqtgraph
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/pyqtgraph/pyqtgraph.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 532 analyzed artifact(s), 66751 LOC.
- **Load-bearing artifact:** `pyqtgraph/Qt/__init__.py` -- 296 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pyqtgraph/__init__.py` -- pulls in 90 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pyqtgraph/functions.py` at magnitude 3062.54 (structural weight, not risk).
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
| Total Artifacts | 795 |
| Analyzed Artifacts (Scanned) | 532 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 263 |
| Total LOC | 66751 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 66.9% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3346 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1906 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 22.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.1774 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 13 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 426 | 48207 | 80.1% |
| CSV | 69 | 17734 | 13.0% |
| PLAINTEXT | 12 | 0 | 2.3% |
| XML | 9 | 0 | 1.7% |
| YAML | 7 | 498 | 1.3% |
| MARKDOWN | 4 | 0 | 0.8% |
| SHELL | 1 | 2 | 0.2% |
| MAKEFILE | 1 | 120 | 0.2% |
| BATCH | 1 | 133 | 0.2% |
| CSS | 1 | 17 | 0.2% |
| C | 1 | 40 | 0.2% |

## 4.1 SOURCE ENCODINGS
All 532 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 26%, Parameter Forwarders Files 21%, Large Core Modules (3) 15%, Declarative / Non-Code 10%, Large Core Modules (2) 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 516 | 97.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 16 | 3.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 263*

**Composition by Extension & Reason:**
- `.rst`: 127x Excluded (Unsupported Extension: '.rst')
- `.png`: 90x Excluded (Explicitly Denied Extension: '.png')
- `.ui`: 10x Excluded (Unsupported Extension: '.ui')
- `.dic`: 7x Excluded (Unsupported Extension: '.dic')
- `.ipynb`: 6x Excluded (Unsupported Extension: '.ipynb')
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 524 LOC), 1x Excluded (Saturation: Line 29 exceeds 500 chars), 1x Excluded (Saturation: Line 49 exceeds 500 chars)
- `.cfg`: 3x Excluded (Unsupported Extension: '.cfg')
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.yaml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.graphml`: 2x Excluded (Unsupported Extension: '.graphml')
- `.svg`: 2x Excluded (Static Asset Blob without Intent: 1227 LOC)
- `.hex`: 2x Excluded (Unsupported Extension: '.hex')
- `.ini`: 2x Excluded (Unsupported Extension: '.ini')
- `.css`: 1x Excluded (Saturation: Line 39 exceeds 500 chars)
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 85.7 | 28.2 | 27.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 95.2 | 52.9 | 61.8 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 2.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 16.3 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 21.6 | 6.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 37.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 2.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 55.8 | 71.4 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 892 | 161 | 5 | `pyqtgraph/functions.py` |
| cleanup | 345 | 126 | 2 | `pyqtgraph/debug.py` |
| guards | 2661 | 219 | 17 | `tests/parametertree/test_Parameter.py` |
| danger | 1286 | 277 | 6 | `pyqtgraph/__init__.py` |
| concurrency | 118 | 37 | 0 | `pyqtgraph/multiprocess/processes.py` |
| connectivity | 3958 | 350 | 21 | `pyqtgraph/graphicsItems/ROI.py` |
| io | 160 | 43 | 0 | `.github/workflows/main.yml` |
| crypto | 0 | 0 | 0 | - |
| ipc | 39 | 8 | 0 | `pyqtgraph/multiprocess/processes.py` |
| time | 66 | 24 | 0 | `pyqtgraph/graphicsItems/DateAxisItem.py` |
| serialization | 20 | 11 | 0 | `tests/test_pickles.py` |
| regex | 40 | 17 | 0 | `pyqtgraph/debug.py` |
| events | 419 | 70 | 2 | `pyqtgraph/graphicsItems/GradientEditorItem.py` |
| tests | 417 | 73 | 2 | `tests/test_makeARGB.py` |
| docs | 1530 | 290 | 7 | `pyqtgraph/functions.py` |
| debt | 384 | 84 | 2 | `pyqtgraph/debug.py` |
| mutation | 27544 | 399 | 131 | `pyqtgraph/functions.py` |
| dead_code | 487 | 152 | 3 | `tests/parametertree/test_Parameter.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 224 | 194 | 1 | `pyqtgraph/functions.py` |
| ui | 20 | 12 | 0 | `pyqtgraph/graphicsItems/ImageItem.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `.github/workflows/main.yml` (Hits: 14)
- `pyqtgraph/console/repl_widget.py` (Hits: 14)
- `tests/test_configparser.py` (Hits: 14)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`pyqtgraph/Qt/__init__.py`) — 296 inbound connections
2. **__init__.py** (`pyqtgraph/__init__.py`) — 203 inbound connections
3. **functions.py** (`pyqtgraph/functions.py`) — 125 inbound connections
4. **AxisItem.py** (`pyqtgraph/graphicsItems/AxisItem.py`) — 103 inbound connections
5. **__init__.py** (`pyqtgraph/Qt/QtCore/__init__.py`) — 64 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **__init__.py** (`pyqtgraph/__init__.py`) — 90 outbound dependencies
2. **__init__.py** (`pyqtgraph/Qt/__init__.py`) — 31 outbound dependencies
3. **PlotItem.py** (`pyqtgraph/graphicsItems/PlotItem/PlotItem.py`) — 23 outbound dependencies
4. **debug.py** (`pyqtgraph/debug.py`) — 22 outbound dependencies
5. **__init__.py** (`pyqtgraph/parametertree/parameterTypes/__init__.py`) — 20 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `makeARGB` **(Many-Argument Workhorses)** (@ `pyqtgraph/functions.py`) -> Impact: **176.0** | LOC: 182
  * *Intent:* """ Convert an array of values into an ARGB array suitable for building QImages, OpenGL textures, etc. Returns the ARGB array (unsigned byte) and a bo...
- `movePoint` **(Many-Argument Workhorses)** (@ `pyqtgraph/graphicsItems/ROI.py`) -> Impact: **149.0** | LOC: 175
  * *Intent:* ## called by Handles when they are moved. ## pos is the new position of the handle in scene coords, as requested by the handle. if modifiers is None: ...
- `setRange` **(Many-Argument Workhorses)** (@ `pyqtgraph/graphicsItems/ViewBox/ViewBox.py`) -> Impact: **134.7** | LOC: 149
  * *Intent:* """ Set the visible range of the ViewBox. Must specify at least one of *rect*, *xRange*, or *yRange*. ================== =============================...
- `generateDrawSpecs` **(Many-Argument Workhorses)** (@ `pyqtgraph/graphicsItems/AxisItem.py`) -> Impact: **134.3** | LOC: 295
  * *Intent:* """ Generate the drawing specifications for the axis, ticks, and labels. This method determines all the coordinates and other information needed to dr...
- `setImage` **(Many-Argument Workhorses)** (@ `pyqtgraph/imageview/ImageView.py`) -> Impact: **130.5** | LOC: 158
- `try_make_qimage` **(Many-Argument Workhorses)** (@ `pyqtgraph/functions_qimage.py`) -> Impact: **128.0** | LOC: 145
  * *Intent:* """ Internal function to make an QImage from an ndarray without going through the full generality of makeARGB(). Only certain combinations of input ar...
- `setData` **(Many-Argument Workhorses)** (@ `pyqtgraph/graphicsItems/PlotDataItem.py`) -> Impact: **112.7** | LOC: 173
- `correctCoordinates` **(Many-Argument Workhorses)** (@ `pyqtgraph/exporters/SVGExporter.py`) -> Impact: **111.9** | LOC: 136
  * *Intent:* # correct the defs in the linearGradient for d in defs: if d.tagName == "linearGradient": # reset "gradientUnits" attribute to SVG default value d.rem...
- `childrenBounds` **(Many-Argument Workhorses)** (@ `pyqtgraph/graphicsItems/ViewBox/ViewBox.py`) -> Impact: **105.7** | LOC: 102
  * *Intent:* """Return the bounding range of all children. [[xmin, xmax], [ymin, ymax]] Values may be None if there are no specific bounds for an axis. """
- `updateViewRange` **(Many-Argument Workhorses)** (@ `pyqtgraph/graphicsItems/ViewBox/ViewBox.py`) -> Impact: **102.5** | LOC: 129
  * *Intent:* # Including a prepareForPaint call is part of the Qt strategy to # defer expensive redraw opertions until requested by a 'sigPrepareForPaint' signal #...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pyqtgraph/graphicsItems` | 39 | 17110.74 | 45.87% | 4.71% |
| `pyqtgraph` | 20 | 8093.36 | 48.07% | 9.76% |
| `pyqtgraph/examples` | 118 | 5891.82 | 34.04% | 0.0% |
| `pyqtgraph/widgets` | 33 | 5474.86 | 48.69% | 5.31% |
| `pyqtgraph/graphicsItems/ViewBox` | 4 | 2574.48 | 35.03% | 2.38% |
| `pyqtgraph/opengl/items` | 14 | 2043.5 | 40.7% | 6.6% |
| `pyqtgraph/parametertree` | 6 | 1853.6 | 42.36% | 1.67% |
| `pyqtgraph/parametertree/parameterTypes` | 20 | 1796.3 | 35.08% | 0.5% |
| `pyqtgraph/flowchart/library` | 7 | 1760.28 | 54.64% | 5.81% |
| `pyqtgraph/flowchart` | 6 | 1683.18 | 34.7% | 3.37% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `pyqtgraph/GraphicsScene/mouseEvents.py` -> **100.0%** Exposure
- `pyqtgraph/Qt/OpenGLHelpers.py` -> **99.9998%** Exposure
- `pyqtgraph/PlotData.py` -> **99.999%** Exposure
- `pyqtgraph/widgets/RemoteGraphicsView.py` -> **98.603%** Exposure
- `pyqtgraph/opengl/items/GLGradientLegendItem.py` -> **92.4142%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `benchmarks/renderImageItem.py` -> **100.0%** Exposure
- `pyqtgraph/GraphicsScene/GraphicsScene.py` -> **100.0%** Exposure
- `pyqtgraph/GraphicsScene/exportDialog.py` -> **100.0%** Exposure
- `pyqtgraph/GraphicsScene/mouseEvents.py` -> **100.0%** Exposure
- `pyqtgraph/PlotData.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pyqtgraph/GraphicsScene/mouseEvents.py` -> **0** Orphaned Functions | **30** Duplicates
- `tests/parametertree/test_Parameter.py` -> **23** Orphaned Functions | **5** Duplicates
- `tests/test_functions.py` -> **17** Orphaned Functions | **0** Duplicates
- `tests/graphicsItems/test_DateAxisItem.py` -> **10** Orphaned Functions | **0** Duplicates
- `tests/graphicsItems/test_PlotDataItem.py` -> **10** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1163` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pyqtgraph/functions.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.783)
- **Top Global Matches:** file_cluster_4: 6.783, file_cluster_6: 6.812, file_cluster_12: 14.433
- **Magnitude:** 3062.54 | **LOC:** 3190 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **125** in-repo importer(s); it depends on **16**; blast radius 33.899; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.2%), Connectivity (formerly Api Exposure) (84.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 13.6752% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `makeARGB` **(Many-Argument Workhorses)** (Impact: 176.0)
    * *Intent:* """ Convert an array of values into an ARGB array suitable for building QImages, OpenGL textures, et...
  * `isocurve` **(Many-Argument Workhorses)** (Impact: 92.3)
    * *Intent:* #for i in range(index.shape[0]): # data x-axis #for j in range(index.shape[1]): # data y-axis #for k...
  * `eq` **(Defensive Guards)** (Impact: 67.0)
    * *Intent:* """The great missing equivalence function: Guaranteed evaluation to a single bool value. This functi...
  * `arrayToQPath` **(Many-Argument Workhorses)** (Impact: 63.7)
    * *Intent:* """ Convert an array of x,y coordinates to QPainterPath as efficiently as possible. The *connect* ar...
  * `_pseudoScatterExact` **(Many-Argument Workhorses)** (Impact: 43.6)
    * *Intent:* """Works by stacking points up one at a time, searching for the lowest position available at each po...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 562 instances
* *State Mutation (weighted view):* 1772
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 409`, Structural Keywords (return/def/void/export) `structural_boundaries: 232`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 648`, Commented-Out Code `dead_code: 10`
* *Architecture:* Public / Exported Surface `api: 57`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 55`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 33.899
  * `Betweenness (structural):` 0.04749 | `Closeness (structural):` 0.373789
  * `Imports (Out-Degree: 10):` .Qt, .debug, .getConfigOption, .reload, .util.cupy_helper, collections, decimal, math...
  * `Imported By (In-Degree: 125):` (Excluded from Brief to save tokens)

### `pyqtgraph/graphicsItems/ViewBox/ViewBox.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.976)
- **Top Global Matches:** file_cluster_4: 5.976, file_cluster_12: 8.549, file_cluster_15: 9.29
- **Magnitude:** 2313.28 | **LOC:** 1876 | **CtrlFlow:** 32.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **60** in-repo importer(s); it depends on **13**; blast radius 9.234; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.5%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (68.4%)
- **Documentation Coverage:** 52.6316% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setRange` **(Many-Argument Workhorses)** (Impact: 134.7)
    * *Intent:* """ Set the visible range of the ViewBox. Must specify at least one of *rect*, *xRange*, or *yRange*...
  * `childrenBounds` **(Many-Argument Workhorses)** (Impact: 105.7)
    * *Intent:* """Return the bounding range of all children. [[xmin, xmax], [ymin, ymax]] Values may be None if the...
  * `updateViewRange` **(Many-Argument Workhorses)** (Impact: 102.5)
    * *Intent:* # Including a prepareForPaint call is part of the Qt strategy to # defer expensive redraw opertions ...
  * `enableAutoRange` **(Many-Argument Workhorses)** (Impact: 46.2)
    * *Intent:* """ Enable (or disable) auto-range for *axis*, which may be ViewBox.XAxis, ViewBox.YAxis, or ViewBox...
  * `scaleBy` **(Many-Argument Workhorses)** (Impact: 36.4)
    * *Intent:* """ Scale by *s* around given center point (or center of view). *s* may be a Point or tuple (x, y). ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 341 instances
* *State Mutation (weighted view):* 1117
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 315`, Structural Keywords (return/def/void/export) `structural_boundaries: 222`, Calls & Signatures With Arguments `args: 108`, Function Declarations `func_start: 107`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 435`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 104`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 50`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.234
  * `Betweenness (structural):` 0.007006 | `Closeness (structural):` 0.272918
  * `Imports (Out-Degree: 17):` ...Point, ...Qt, ...debug, ...functions, ...getConfigOption, ..GraphicsWidget, ..ItemGroup, .ViewBoxMenu...
  * `Imported By (In-Degree: 60):` (Excluded from Brief to save tokens)

### `pyqtgraph/graphicsItems/ROI.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.847)
- **Top Global Matches:** file_cluster_15: 7.847, file_cluster_12: 8.234, file_cluster_16: 8.27
- **Magnitude:** 2304.02 | **LOC:** 2385 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **9**; blast radius 2.664; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.1%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (67.2%)
- **Documentation Coverage:** 71.2727% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `movePoint` **(Many-Argument Workhorses)** (Impact: 149.0)
    * *Intent:* ## called by Handles when they are moved. ## pos is the new position of the handle in scene coords, ...
  * `mouseDragEvent` **(Many-Argument Workhorses)** (Impact: 40.9)
  * `getArrayRegion` **(Many-Argument Workhorses)** (Impact: 36.3)
    * *Intent:* """ Return the result of :meth:`~pyqtgraph.ROI.getArrayRegion` masked by the elliptical shape of the...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 26.3)
  * `setSize` **(Many-Argument Workhorses)** (Impact: 24.7)
    * *Intent:* """ Set the ROI's size. =============== ============================================================...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 311 instances
* *State Mutation (weighted view):* 1107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 274`, Structural Keywords (return/def/void/export) `structural_boundaries: 293`, Calls & Signatures With Arguments `args: 151`, Function Declarations `func_start: 150`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 485`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* Public / Exported Surface `api: 141`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 45`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.664
  * `Betweenness (structural):` 0.000174 | `Closeness (structural):` 0.257341
  * `Imports (Out-Degree: 6):` ..Point, ..Qt, ..SRTTransform, ..functions, .GraphicsObject, .UIGraphicsItem, math, numpy...
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `pyqtgraph/graphicsItems/AxisItem.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.135)
- **Top Global Matches:** file_cluster_4: 6.135, file_cluster_12: 9.001, file_cluster_16: 10.246
- **Magnitude:** 1638.04 | **LOC:** 1780 | **CtrlFlow:** 29.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **103** in-repo importer(s); it depends on **9**; blast radius 9.606; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (47.1%)
- **Documentation Coverage:** 40.8163% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generateDrawSpecs` **(Many-Argument Workhorses)** (Impact: 134.3)
    * *Intent:* """ Generate the drawing specifications for the axis, ticks, and labels. This method determines all ...
  * `tickSpacing` **(Many-Argument Workhorses)** (Impact: 50.0)
    * *Intent:* """ Determine the spacing of ticks on the axis. This method is called whenever the axis needs to be ...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 41.4)
  * `_updateMaxTextSize` **(Stateful Encapsulated Methods)** (Impact: 30.7)
    * *Intent:* ## Informs that the maximum tick size orthogonal to the axis has ## changed; we use this to decide w...
  * `setStyle` **(Many-Argument Workhorses)** (Impact: 29.6)
    * *Intent:* #self.setCacheMode(self.DeviceCoordinateCache) """ Set various style options. Parameters ---------- ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 283 instances
* *State Mutation (weighted view):* 901
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 238`, Structural Keywords (return/def/void/export) `structural_boundaries: 118`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 335`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 48`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 34`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.606
  * `Betweenness (structural):` 0.003996 | `Closeness (structural):` 0.287798
  * `Imports (Out-Degree: 13):` ..Point, ..Qt, ..debug, ..functions, ..getConfigOption, .GraphicsWidget, math, numpy...
  * `Imported By (In-Degree: 103):` (Excluded from Brief to save tokens)

### `pyqtgraph/graphicsItems/PlotCurveItem.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.861)
- **Top Global Matches:** file_cluster_4: 5.861, file_cluster_6: 7.225, file_cluster_16: 13.489
- **Magnitude:** 1552.46 | **LOC:** 1294 | **CtrlFlow:** 28.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **9**; blast radius 2.571; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.7%)
- **Documentation Coverage:** 71.2329% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `paintGL` **(Many-Argument Workhorses)** (Impact: 93.8)
  * `paint` **(Many-Argument Workhorses)** (Impact: 68.7)
  * `dataBounds` **(Many-Argument Workhorses)** (Impact: 61.8)
    * *Intent:* ## Need this to run as fast as possible. ## check cache first: cache = self._boundsCache[ax] if cach...
  * `arrayToLineSegments` **(Many-Argument Workhorses)** (Impact: 58.2)
  * `updateData` **(Stateful Encapsulated Methods)** (Impact: 58.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 284 instances
* *State Mutation (weighted view):* 926
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 186`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 358`, Commented-Out Code `dead_code: 9`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 35`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 13`, Locks & Synchronization `sync_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.571
  * `Betweenness (structural):` 0.000694 | `Closeness (structural):` 0.253424
  * `Imports (Out-Degree: 12):` ..Qt, ..debug, ..functions, ..getConfigOption, .GraphicsObject, importlib, math, numpy...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `pyqtgraph/graphicsItems/ScatterPlotItem.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.793)
- **Top Global Matches:** file_cluster_12: 6.793, file_cluster_16: 7.86, file_cluster_15: 8.254
- **Magnitude:** 1505.3 | **LOC:** 1242 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **11**; blast radius 7.354; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (59.5%)
- **Documentation Coverage:** 62.406% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addPoints` **(Many-Argument Workhorses)** (Impact: 80.0)
    * *Intent:* """ Add new points to the scatter plot. Arguments are the same as setData() """
  * `paint` **(Many-Argument Workhorses)** (Impact: 35.3)
  * `dataBounds` **(Many-Argument Workhorses)** (Impact: 33.0)
  * `setPointData` **(Defensive Guards)** (Impact: 25.4)
  * `_style` **(Stateful Encapsulated Methods)** (Impact: 23.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 250 instances
* *State Mutation (weighted view):* 836
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 182`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 336`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 60`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 30`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.354
  * `Betweenness (structural):` 0.004481 | `Closeness (structural):` 0.290502
  * `Imports (Out-Degree: 12):` ..Point, ..Qt, ..debug, ..functions, ..getConfigOption, .GraphicsObject, collections, itertools...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `pyqtgraph/debug.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.04)
- **Top Global Matches:** file_cluster_12: 8.04, file_cluster_7: 9.165, file_cluster_5: 10.086
- **Magnitude:** 1480.52 | **LOC:** 1296 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **22**; blast radius 10.573; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.3%), Connectivity (formerly Api Exposure) (84.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 53.4161% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `objectSize` **(Many-Argument Workhorses)** (Impact: 63.4)
    * *Intent:* """Guess how much memory an object is using"""
  * `findRefPath` **(Many-Argument Workhorses)** (Impact: 57.5)
    * *Intent:* """Determine all paths of object references from startObj to endObj"""
  * `searchRefs` **(Compute Cores)** (Impact: 28.8)
    * *Intent:* """Pseudo-interactive function for tracing references backward. **Arguments:** obj: The initial obje...
  * `diff` **(Many-Argument Workhorses)** (Impact: 27.5)
    * *Intent:* #self.newRefs.clear() #self.newRefs.update(refs) """ Compute all differences between the current obj...
  * `refPathString` **(Defensive Guards)** (Impact: 26.6)
    * *Intent:* """Given a list of adjacent objects in a reference path, print the 'natural' path names (ie, attribu...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 236 instances
* *Async & Concurrency (weighted view):* 31
* *State Mutation (weighted view):* 768
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 201`, Structural Keywords (return/def/void/export) `structural_boundaries: 244`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 80`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 49`, State Mutation `state_mutation: 296`, Commented-Out Code `dead_code: 14`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 72`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 54`, Documentation Blocks `doc: 42`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.573
  * `Betweenness (structural):` 0.003581 | `Closeness (structural):` 0.276496
  * `Imports (Out-Degree: 4):` .Qt, .util, .util.mutex, PyQt5, __future__, cProfile, contextlib, faulthandler...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `pyqtgraph/graphicsItems/PlotDataItem.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.911)
- **Top Global Matches:** file_cluster_4: 5.911, file_cluster_16: 8.982, file_cluster_15: 9.101
- **Magnitude:** 1295.2 | **LOC:** 1890 | **CtrlFlow:** 26.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **12**; blast radius 3.343; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (53.0%)
- **Documentation Coverage:** 42.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setData` **(Many-Argument Workhorses)** (Impact: 112.7)
  * `_getDisplayDataset` **(Many-Argument Workhorses)** (Impact: 91.4)
    * *Intent:* """ Get data suitable for display as a :class:`PlotDataset`. Warnings -------- This method is not co...
  * `updateItems` **(Many-Argument Workhorses)** (Impact: 39.6)
    * *Intent:* """ Update the displayed curve and scatter plot. This method is called internally to redraw the curv...
  * `dataType` **(Defensive Guards)** (Impact: 22.4)
  * `viewRangeChanged` **(Stateful Encapsulated Methods)** (Impact: 21.2)
    * *Intent:* # def viewTransformChanged(self): # """ view transform (and thus range) has changed, replot if neede...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 215 instances
* *State Mutation (weighted view):* 692
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 168`, Structural Keywords (return/def/void/export) `structural_boundaries: 130`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 262`, Commented-Out Code `dead_code: 7`
* *Architecture:* Public / Exported Surface `api: 53`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 35`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.343
  * `Betweenness (structural):` 0.000957 | `Closeness (structural):` 0.25582
  * `Imports (Out-Degree: 13):` ..Qt, ..debug, ..functions, ..getConfigOption, .GraphicsObject, .PlotCurveItem, .ScatterPlotItem, bisect...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `pyqtgraph/graphicsItems/PlotItem/PlotItem.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.85)
- **Top Global Matches:** file_cluster_12: 6.85, file_cluster_4: 7.696, file_cluster_15: 9.003
- **Magnitude:** 1180.72 | **LOC:** 1646 | **CtrlFlow:** 25.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **64** in-repo importer(s); it depends on **23**; blast radius 9.587; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.9%), Connectivity (formerly Api Exposure) (75.2%)
- **Documentation Coverage:** 51.634% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 52.3)
  * `multiDataPlot` **(Many-Argument Workhorses)** (Impact: 47.5)
    * *Intent:* """ Allow plotting multiple curves on the same plot in one call. Parameters ---------- x, y : array_...
  * `showAxes` **(Many-Argument Workhorses)** (Impact: 47.3)
    * *Intent:* """ Convenience method for quickly configuring axis settings. Parameters ---------- selection : bool...
  * `setDownsampling` **(Many-Argument Workhorses)** (Impact: 31.8)
    * *Intent:* """ Set the downsampling mode for the PlotItem. Downsampling reduces the number of samples drawn to ...
  * `addItem` **(Many-Argument Workhorses)** (Impact: 30.6)
    * *Intent:* """ Add a :class:`~pyqtgraph.GraphicsItem` to the :class:`~pyqtgraph.ViewBox`. If the item has plot ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 139 instances
* *State Mutation (weighted view):* 467
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 191`, Structural Keywords (return/def/void/export) `structural_boundaries: 178`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 77`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 189`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 75`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 38`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.587
  * `Betweenness (structural):` 0.018071 | `Closeness (structural):` 0.273608
  * `Imports (Out-Degree: 21):` ...Qt, ...WidgetGroup, ...exporters, ...functions, ...icons, ...widgets.FileDialog, ..AxisItem, ..ButtonItem...
  * `Imported By (In-Degree: 64):` (Excluded from Brief to save tokens)

### `pyqtgraph/graphicsItems/ImageItem.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.308)
- **Top Global Matches:** file_cluster_4: 5.308, file_cluster_16: 8.615, file_cluster_15: 8.813
- **Magnitude:** 1039.98 | **LOC:** 1227 | **CtrlFlow:** 27.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **15**; blast radius 3.161; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (45.4%)
- **Documentation Coverage:** 56.383% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getHistogram` **(Many-Argument Workhorses)** (Impact: 64.0)
  * `setImage` **(Stateful Encapsulated Methods)** (Impact: 54.8)
  * `render` **(Stateful Encapsulated Methods)** (Impact: 45.5)
    * *Intent:* # Convert data to QImage for display. self._unrenderable = True if self.image is None or self.image....
  * `setOpts` **(Many-Argument Workhorses)** (Impact: 34.5)
    * *Intent:* """ Set display and processing options for this ImageItem. :class:`~pyqtgraph.ImageItem` and :meth:`...
  * `drawAt` **(Many-Argument Workhorses)** (Impact: 24.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 156 instances
* *State Mutation (weighted view):* 525
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 145`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 213`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 47`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 24`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.161
  * `Betweenness (structural):` 0.003034 | `Closeness (structural):` 0.256426
  * `Imports (Out-Degree: 14):` ..Point, ..Qt, ..colormap, ..debug, ..functions, ..functions_qimage, ..getConfigOption, ..util.cupy_helper...
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `pyqtgraph/flowchart/Flowchart.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.291)
- **Top Global Matches:** file_cluster_12: 6.291, file_cluster_7: 8.463, file_cluster_5: 9.234
- **Magnitude:** 913.16 | **LOC:** 926 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **17**; blast radius 1.903; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.7%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (65.4%)
- **Documentation Coverage:** 74.8148% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process` **(Many-Argument Workhorses)** (Impact: 36.6)
    * *Intent:* """ Process data through the flowchart, returning the output. Keyword arguments must be the names of...
  * `nodeOutputChanged` **(Many-Argument Workhorses)** (Impact: 21.4)
    * *Intent:* """Triggered when a node's output values have changed. (NOT called during process()) Propagates new ...
  * `processOrder` **(Defensive Guards)** (Impact: 19.2)
    * *Intent:* """Return the order of operations required to process this chart. The order returned should look lik...
  * `hoverOver` **(Defensive Guards)** (Impact: 18.4)
    * *Intent:* #print "FlowchartWidget.hoverOver called." term = None for item in items: if item is self.hoverItem:...
  * `selectionChanged` **(Defensive Guards)** (Impact: 16.8)
    * *Intent:* #print "FlowchartWidget.selectionChanged called." items = self._scene.selectedItems() #print " scene...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 134 instances
* *State Mutation (weighted view):* 460
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 113`, Structural Keywords (return/def/void/export) `structural_boundaries: 156`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 192`, Commented-Out Code `dead_code: 4`
* *Architecture:* Public / Exported Surface `api: 70`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 19`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.903
  * `Betweenness (structural):` 0.002164 | `Closeness (structural):` 0.011078
  * `Imports (Out-Degree: 26):` ..DataTreeWidget, ..FileDialog, ..Qt, ..configfile, ..debug, ..dockarea, ..functions, ..graphicsItems.GraphicsObject...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `pyqtgraph/imageview/ImageView.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.5)
- **Top Global Matches:** file_cluster_4: 6.5, file_cluster_12: 8.546, file_cluster_15: 8.999
- **Magnitude:** 897.34 | **LOC:** 946 | **CtrlFlow:** 25.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **18**; blast radius 4.072; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.6%), Connectivity (formerly Api Exposure) (56.1%)
- **Documentation Coverage:** 51.2195% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setImage` **(Many-Argument Workhorses)** (Impact: 130.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 51.7)
  * `normalize` **(Compute Cores)** (Impact: 28.3)
    * *Intent:* """ Process *image* using the normalization options configured in the control panel. This can be rep...
  * `roiChanged` **(Compute Cores)** (Impact: 27.1)
    * *Intent:* # Extract image data from ROI if self.image is None: return image = self.getProcessedImage() # getAr...
  * `keyPressEvent` **(Compute Cores)** (Impact: 15.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 121 instances
* *State Mutation (weighted view):* 399
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 149`, Structural Keywords (return/def/void/export) `structural_boundaries: 113`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 157`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 24`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.072
  * `Betweenness (structural):` 0.002716 | `Closeness (structural):` 0.250781
  * `Imports (Out-Degree: 23):` ..Qt, ..SignalProxy, ..debug, ..functions, ..getConfigOption, ..graphicsItems.GradientEditorItem, ..graphicsItems.ImageItem, ..graphicsItems.InfiniteLine...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `pyqtgraph/colormap.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.007)
- **Top Global Matches:** file_cluster_4: 7.007, file_cluster_12: 9.491, file_cluster_9: 11.285
- **Magnitude:** 873.06 | **LOC:** 847 | **CtrlFlow:** 28.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **26** in-repo importer(s); it depends on **7**; blast radius 4.105; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.9%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (74.4%)
- **Documentation Coverage:** 8.4746% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `map` **(Many-Argument Workhorses)** (Impact: 37.2)
    * *Intent:* """ map(data, mode=ColorMap.BYTE) Returns an array of colors corresponding to a single value or an a...
  * `_getFromFile` **(Stateful Encapsulated Methods)** (Impact: 30.7)
  * `getSubset` **(Many-Argument Workhorses)** (Impact: 21.4)
    * *Intent:* """ Returns a new ColorMap object that extracts the subset specified by 'start' and 'length' to the ...
  * `getFromMatplotlib` **(Defensive Guards)** (Impact: 20.6)
    * *Intent:* """ Generates a ColorMap object from a Matplotlib definition. Same as ``colormap.get(name, source='m...
  * `getStops` **(Compute Cores)** (Impact: 20.5)
    * *Intent:* """ Returns a tuple (stops, colors) containing a list of all stops (ranging 0.0 to 1.0) and a list o...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 159 instances
* *State Mutation (weighted view):* 514
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 119`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 196`, Commented-Out Code `dead_code: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 31`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 28`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.105
  * `Betweenness (structural):` 0.002 | `Closeness (structural):` 0.266532
  * `Imports (Out-Degree: 2):` .Qt, .functions, collections.abc, colorcet, matplotlib.pyplot, numpy, os
  * `Imported By (In-Degree: 26):` (Excluded from Brief to save tokens)

### `pyqtgraph/multiprocess/remoteproxy.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.228)
- **Top Global Matches:** file_cluster_12: 7.228, file_cluster_7: 9.707, file_cluster_5: 10.027
- **Magnitude:** 868.32 | **LOC:** 1143 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **11**; blast radius 1.654; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (75.1%), Guard Balance (formerly Safety Score) (75.0%)
- **Documentation Coverage:** 83.2461% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleRequest` **(Defensive Guards)** (Impact: 71.6)
    * *Intent:* """Handle a single request from the remote process. Blocks until a request is available."""
  * `send` **(Many-Argument Workhorses)** (Impact: 48.2)
    * *Intent:* """Send a request or return packet to the remote process. Generally it is not necessary to call this...
  * `callObj` **(Many-Argument Workhorses)** (Impact: 23.6)
  * `result` **(Stateful Encapsulated Methods)** (Impact: 19.6)
    * *Intent:* """ Return the result for this request. If block is True, wait until the result has arrived or *time...
  * `getResult` **(Defensive Guards)** (Impact: 19.2)
    * *Intent:* ## raises NoResultError if the result is not available yet #print self.results.keys(), os.getpid() w...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 95 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 31
* *State Mutation (weighted view):* 329
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 101`, Structural Keywords (return/def/void/export) `structural_boundaries: 233`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 139`, Commented-Out Code `dead_code: 4`
* *Architecture:* Public / Exported Surface `api: 85`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 22`, Locks & Synchronization `sync_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.654
  * `Betweenness (structural):` 4.5e-05 | `Closeness (structural):` 0.181608
  * `Imports (Out-Degree: 2):` ..util, builtins, numpy, os, pickle, sys, threading, time...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `pyqtgraph/graphicsItems/PColorMeshItem.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 4.863)
- **Top Global Matches:** file_cluster_4: 4.863, file_cluster_15: 9.192, file_cluster_16: 9.331
- **Magnitude:** 830.04 | **LOC:** 787 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 1.006; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.5%)
- **Documentation Coverage:** 84.3137% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `paintGL` **(Many-Argument Workhorses)** (Impact: 41.8)
  * `setup` **(Many-Argument Workhorses)** (Impact: 31.0)
  * `_prepareData` **(Stateful Encapsulated Methods)** (Impact: 29.2)
    * *Intent:* """ Check the shape of the data. Return a set of 2d array x, y, z ready to be used to draw the pictu...
  * `paint` **(Many-Argument Workhorses)** (Impact: 26.2)
  * `_drawPicture` **(Compute Cores)** (Impact: 21.7)
    * *Intent:* # on entry, the following members are all valid: x, y, z, levels # this function does not alter any ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 159 instances
* *State Mutation (weighted view):* 525
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 207`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 27`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 6`, Locks & Synchronization `sync_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.006
  * `Betweenness (structural):` 1e-05 | `Closeness (structural):` 0.245936
  * `Imports (Out-Degree: 5):` ..Qt, ..colormap, ..functions, .GraphicsObject, enum, importlib, numpy
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pyqtgraph/examples/relativity/relativity.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.014)
- **Top Global Matches:** file_cluster_12: 6.014, file_cluster_15: 7.0, file_cluster_16: 8.248
- **Magnitude:** 793.74 | **LOC:** 763 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 1.33; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (87.3%), Connectivity (formerly Api Exposure) (66.9%), Complexity Load (formerly Cognitive Load) (64.1%), Dead Code Surface (formerly Dead Code) (3.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runReference` **(Many-Argument Workhorses)** (Impact: 21.9)
  * `getCurve` **(Compute Cores)** (Impact: 19.6)
  * `hypIntersect` **(Many-Argument Workhorses)** (Impact: 18.8)
    * *Intent:* ## given a reference clock (seen from inertial frame) has rx, rt, and rv, ## and another clock start...
  * `stepTo` **(Compute Cores)** (Impact: 15.4)
  * `runInertial` **(Compute Cores)** (Impact: 13.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 132 instances
* *State Mutation (weighted view):* 499
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 75`, Structural Keywords (return/def/void/export) `structural_boundaries: 122`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 235`, Commented-Out Code `dead_code: 6`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 44`, Imports & Includes `import: 10`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.33
  * `Betweenness (structural):` 0.000721 | `Closeness (structural):` 0.003766
  * `Imports (Out-Degree: 21):` collections, numpy, os, pyqtgraph, pyqtgraph.Qt, pyqtgraph.parametertree, sys, time
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pyqtgraph/graphicsItems/GradientEditorItem.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.044)
- **Top Global Matches:** file_cluster_12: 7.044, file_cluster_15: 7.555, file_cluster_16: 8.486
- **Magnitude:** 771.04 | **LOC:** 981 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **10**; blast radius 1.913; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.0%), Connectivity (formerly Api Exposure) (73.9%)
- **Documentation Coverage:** 74.5763% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getColor` **(Many-Argument Workhorses)** (Impact: 38.9)
    * *Intent:* """ Return a color for a given value. ============== ===============================================...
  * `mouseClickEvent` **(Compute Cores)** (Impact: 14.4)
    * *Intent:* #return #pos = self.mapToScene(ev.pos()) #if ev.button() == QtCore.Qt.MouseButton.LeftButton and sel...
  * `mouseDragEvent` **(Compute Cores)** (Impact: 11.3)
  * `getLookupTable` **(Many-Argument Workhorses)** (Impact: 11.2)
    * *Intent:* """ Return an RGB(A) lookup table (ndarray). ============== ========================================...
  * `setOrientation` **(Many-Argument Workhorses)** (Impact: 10.5)
    * *Intent:* ## public """Set the orientation of the TickSliderItem. ============== =============================...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 102 instances
* *State Mutation (weighted view):* 364
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 90`, Structural Keywords (return/def/void/export) `structural_boundaries: 123`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 160`, Commented-Out Code `dead_code: 18`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 60`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 25`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.913
  * `Betweenness (structural):` 0.000962 | `Closeness (structural):` 0.251072
  * `Imports (Out-Degree: 8):` ..Qt, ..colormap, ..functions, ..widgets.ColorMapMenu, ..widgets.SpinBox, .GradientPresets, .GraphicsWidget, numpy...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `pyqtgraph/parametertree/Parameter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.127)
- **Top Global Matches:** file_cluster_12: 6.127, file_cluster_15: 9.04, file_cluster_7: 9.071
- **Magnitude:** 696.06 | **LOC:** 879 | **CtrlFlow:** 21.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **38** in-repo importer(s); it depends on **7**; blast radius 7.589; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.5%), Connectivity (formerly Api Exposure) (73.6%)
- **Documentation Coverage:** 25.5639% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `restoreState` **(Many-Argument Workhorses)** (Impact: 43.4)
    * *Intent:* """ Restore the state of this parameter and its children from a structure generated using saveState(...
  * `insertChild` **(Many-Argument Workhorses)** (Impact: 29.0)
    * *Intent:* """ Insert a new child at pos. If pos is a Parameter, then insert at the position of that Parameter....
  * `setOpts` **(Compute Cores)** (Impact: 16.9)
    * *Intent:* """ Set any arbitrary options on this parameter. The exact behavior of this function will depend on ...
  * `saveState` **(Compute Cores)** (Impact: 16.8)
    * *Intent:* """ Return a structure representing the entire state of the parameter tree. The tree state may be re...
  * `setName` **(Compute Cores)** (Impact: 12.8)
    * *Intent:* """Attempt to change the name of this parameter; return the actual name. (The parameter may reject t...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 80 instances
* *State Mutation (weighted view):* 282
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 151`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 122`, Commented-Out Code `dead_code: 3`
* *Architecture:* Public / Exported Surface `api: 62`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 51`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.589
  * `Betweenness (structural):` 0.004953 | `Closeness (structural):` 0.204753
  * `Imports (Out-Degree: 3):` ..Qt, ..functions, .ParameterItem, collections, re, warnings, weakref
  * `Imported By (In-Degree: 38):` (Excluded from Brief to save tokens)

### `pyqtgraph/graphicsItems/InfiniteLine.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.437)
- **Top Global Matches:** file_cluster_15: 6.437, file_cluster_16: 6.449, file_cluster_12: 6.785
- **Magnitude:** 684.98 | **LOC:** 622 | **CtrlFlow:** 25.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **9**; blast radius 2.274; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (46.9%)
- **Documentation Coverage:** 63.1579% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 43.6)
  * `setPos` **(Defensive Guards)** (Impact: 27.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 23.9)
  * `addMarker` **(Many-Argument Workhorses)** (Impact: 22.3)
    * *Intent:* """Add a marker to be displayed on the line. ============= =========================================...
  * `setHoverPen` **(Defensive Guards)** (Impact: 15.0)
    * *Intent:* """Set the pen for drawing the line while the mouse hovers over it. Allowable arguments are any that...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 105 instances
* *State Mutation (weighted view):* 350
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 81`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 140`, Commented-Out Code `dead_code: 3`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.274
  * `Betweenness (structural):` 0.000364 | `Closeness (structural):` 0.252536
  * `Imports (Out-Degree: 8):` ..Point, ..Qt, ..functions, .GraphicsItem, .GraphicsObject, .TextItem, .ViewBox, math...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `pyqtgraph/flowchart/Terminal.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.972)
- **Top Global Matches:** file_cluster_12: 5.972, file_cluster_15: 6.183, file_cluster_16: 7.285
- **Magnitude:** 632.66 | **LOC:** 584 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.705; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.4%), Connectivity (formerly Api Exposure) (60.4%)
- **Documentation Coverage:** 85.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `recolor` **(Compute Cores)** (Impact: 24.9)
  * `connectTo` **(Many-Argument Workhorses)** (Impact: 21.4)
  * `mouseDragEvent` **(Defensive Guards)** (Impact: 20.9)
  * `setValue` **(Stateful Encapsulated Methods)** (Impact: 16.9)
    * *Intent:* """If this is a single-value terminal, val should be a single value. If this is a multi-value termin...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 12.3)
    * *Intent:* """ Construct a new terminal. ============== =======================================================...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 56 instances
* *State Mutation (weighted view):* 211
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 130`, Calls & Signatures With Arguments `args: 72`, Function Declarations `func_start: 72`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 99`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 73`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.705
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.008138
  * `Imports (Out-Degree: 4):` ..Point, ..Qt, ..functions, ..graphicsItems.GraphicsObject, weakref
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyqtgraph/opengl/GLViewWidget.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.132)
- **Top Global Matches:** file_cluster_12: 6.132, file_cluster_15: 8.041, file_cluster_4: 8.265
- **Magnitude:** 618.96 | **LOC:** 569 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **10**; blast radius 1.586; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (60.4%)
- **Documentation Coverage:** 63.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setCameraPosition` **(Many-Argument Workhorses)** (Impact: 44.1)
  * `drawItemTree` **(Many-Argument Workhorses)** (Impact: 23.6)
  * `pan` **(Many-Argument Workhorses)** (Impact: 20.3)
    * *Intent:* """ Moves the center (look-at) position while holding the camera in place. ============== ==========...
  * `mouseMoveEvent` **(Defensive Guards)** (Impact: 16.4)
  * `evalKeyState` **(Compute Cores)** (Impact: 15.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 87 instances
* *State Mutation (weighted view):* 323
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 149`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 14`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.586
  * `Betweenness (structural):` 0.005882 | `Closeness (structural):` 0.036011
  * `Imports (Out-Degree: 7):` ..Qt, ..Vector, ..debug, ..functions, ..getConfigOption, OpenGL, importlib, math...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `pyqtgraph/examples/optics/pyoptic.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.426)
- **Top Global Matches:** file_cluster_12: 5.426, file_cluster_15: 7.242, file_cluster_16: 8.574
- **Magnitude:** 590.0 | **LOC:** 562 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 1.193; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (85.1%), Connectivity (formerly Api Exposure) (67.2%), Complexity Load (formerly Cognitive Load) (58.5%)
- **Documentation Coverage:** 83.908% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `intersectRay` **(Compute Cores)** (Impact: 27.0)
    * *Intent:* ## return the point of intersection and the angle of incidence #print "intersect ray" h = self.h2 r ...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 14.7)
    * *Intent:* """ Arguments for each surface are: x1,x2 - position of center of _physical surface_ r1,r2 - radius ...
  * `transmissionCurve` **(Type Conversions)** (Impact: 11.1)
  * `__init__` **(Compute Cores)** (Impact: 9.9)
  * `propagateRay` **(Many-Argument Workhorses)** (Impact: 7.5)
    * *Intent:* """Refract, reflect, absorb, and/or scatter ray. This function may create and return new rays"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 98 instances
* *State Mutation (weighted view):* 350
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 154`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 48`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 13`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.193
  * `Betweenness (structural):` 0.000576 | `Closeness (structural):` 0.001883
  * `Imports (Out-Degree: 11):` csv, gzip, math, numpy, os, pyqtgraph, pyqtgraph.Qt
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyqtgraph/examples/ExampleApp.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.967)
- **Top Global Matches:** file_cluster_12: 5.967, file_cluster_15: 6.467, file_cluster_16: 8.522
- **Magnitude:** 585.46 | **LOC:** 606 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **14**; blast radius 1.833; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (83.3%), Connectivity (formerly Api Exposure) (67.8%), Complexity Load (formerly Cognitive Load) (53.2%)
- **Documentation Coverage:** 73.0769% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `match_multiline` **(Many-Argument Workhorses)** (Impact: 22.1)
    * *Intent:* """Do highlighting of multi-line strings. =========== ==============================================...
  * `keyPressEvent` **(Compute Cores)** (Impact: 17.0)
  * `populateTree` **(Defensive Guards)** (Impact: 14.9)
  * `getMatchingTitles` **(Defensive Guards)** (Impact: 14.0)
  * `filterByContent` **(Defensive Guards)** (Impact: 11.9)
    * *Intent:* # If the new text isn't valid regex, fail early and highlight the search filter red to indicate a pr...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 89 instances
* *State Mutation (weighted view):* 355
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 177`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 29`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.833
  * `Betweenness (structural):` 0.001187 | `Closeness (structural):` 0.00565
  * `Imports (Out-Degree: 18):` argparse, collections, exampleLoaderTemplate_generic, functools, keyword, os, pkgutil, pyqtgraph...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pyqtgraph/widgets/SpinBox.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.239)
- **Top Global Matches:** file_cluster_4: 6.239, file_cluster_12: 8.027, file_cluster_15: 8.841
- **Magnitude:** 578.08 | **LOC:** 656 | **CtrlFlow:** 27.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **8**; blast radius 2.604; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.9%), Connectivity (formerly Api Exposure) (63.9%)
- **Documentation Coverage:** 52.1739% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setOpts` **(Many-Argument Workhorses)** (Impact: 48.1)
    * *Intent:* """Set options affecting the behavior of the SpinBox. ============== ===============================...
  * `setValue` **(Many-Argument Workhorses)** (Impact: 45.1)
    * *Intent:* """Set the value of this SpinBox. If the value is out of bounds, it will be clipped to the nearest b...
  * `validate` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `_stepByValue` **(Stateful Encapsulated Methods)** (Impact: 20.4)
  * `formatText` **(Compute Cores)** (Impact: 17.5)
    * *Intent:* # get the number of decimal places to print decimals = self.opts['decimals'] suffix = self.opts['suf...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 79 instances
* *State Mutation (weighted view):* 265
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 107`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.604
  * `Betweenness (structural):` 0.00032 | `Closeness (structural):` 0.258571
  * `Imports (Out-Degree: 3):` ..Qt, ..SignalProxy, ..functions, decimal, math, re, sys, warnings
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `pyqtgraph/opengl/MeshData.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.583)
- **Top Global Matches:** file_cluster_16: 6.583, file_cluster_12: 7.046, file_cluster_15: 7.55
- **Magnitude:** 577.26 | **LOC:** 515 | **CtrlFlow:** 26.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **3**; blast radius 2.065; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (38.5%)
- **Documentation Coverage:** 15.0943% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 24.3)
    * *Intent:* """ ============== ===================================================== **Arguments:** vertexes (Nv...
  * `setVertexes` **(Stateful Encapsulated Methods)** (Impact: 16.7)
    * *Intent:* """ Set the array (Nv, 3) of vertex coordinates. If indexed=='faces', then the data must have shape ...
  * `vertexes` **(Stateful Encapsulated Methods)** (Impact: 14.6)
    * *Intent:* """Return an array (N,3) of the positions of vertexes in the mesh. By default, each unique vertex ap...
  * `vertexNormals` **(Stateful Encapsulated Methods)** (Impact: 13.5)
    * *Intent:* """ Return an array of normal vectors. By default, the array will be (N, 3) with one entry per uniqu...
  * `save` **(Compute Cores)** (Impact: 12.3)
    * *Intent:* """Serialize this mesh to a string appropriate for disk storage"""
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 90 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 330
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 150`, Commented-Out Code `dead_code: 4`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.065
  * `Betweenness (structural):` 1.7e-05 | `Closeness (structural):` 0.033515
  * `Imports (Out-Degree: 1):` ..Qt, numpy, pickle
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `pyqtgraph/examples/scrollingPlots.py` (PYTHON) | Magnitude: 110.96 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: State Mutation (state_mutation: 44), Space Indentation (indent_spaces: 41), Variable Declarations (core_var_decl: 30), snake_case Names (design_snake_case: 27)
- `tests/dockarea/test_dockarea.py` (PYTHON) | Magnitude: 95.52 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 191), Structural Keywords (return/def/void/export) (structural_boundaries: 64), Defensive Checks (assert/try/guards) (safety: 47), Variable Declarations (core_var_decl: 45)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `pyqtgraph/widgets/GraphicsView.py` (PYTHON) | Magnitude: 364.34 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 249), State Mutation (state_mutation: 88), Structural Keywords (return/def/void/export) (structural_boundaries: 67), Variable Declarations (core_var_decl: 65)
- `pyqtgraph/parametertree/parameterTypes/list.py` (PYTHON) | Magnitude: 144.28 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 76), State Mutation (state_mutation: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Branches & Conditionals (branch: 16)
- `pyqtgraph/exporters/Exporter.py` (PYTHON) | Magnitude: 160.66 | Delta: **0.145** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 31), State Mutation (state_mutation: 30), Variable Declarations (core_var_decl: 26)
- `pyqtgraph/examples/syntax.py` (PYTHON) | Magnitude: 210.4 | Delta: **0.154** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 160), State Mutation (state_mutation: 76), Variable Declarations (core_var_decl: 69), PascalCase Names (design_pascal_case: 43)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `pyqtgraph/graphicsItems/InfiniteLine.py` (PYTHON) | Magnitude: 684.98 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 367), State Mutation (state_mutation: 140), Structural Keywords (return/def/void/export) (structural_boundaries: 84), Branches & Conditionals (branch: 81)
- `pyqtgraph/widgets/VerticalLabel.py` (PYTHON) | Magnitude: 65.18 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Branches & Conditionals (branch: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 14), State Mutation (state_mutation: 10)
- `pyqtgraph/opengl/items/GLGridItem.py` (PYTHON) | Magnitude: 93.66 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), State Mutation (state_mutation: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Variable Declarations (core_var_decl: 17)
- `tests/test_pickles.py` (PYTHON) | Magnitude: 8.62 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 6), State Mutation (state_mutation: 4), Serialization & Parsing (JSON etc.) (serialization_parsing: 4)
- `tests/opengl/items/common.py` (PYTHON) | Magnitude: 2.98 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Defensive Checks (assert/try/guards) (safety: 2), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `pyqtgraph/Qt/__init__.py` (PYTHON) | Magnitude: 213.66 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 211), Structural Keywords (return/def/void/export) (structural_boundaries: 91), State Mutation (state_mutation: 82), Variable Declarations (core_var_decl: 69)
- `pyqtgraph/graphicsItems/GraphicsWidget.py` (PYTHON) | Magnitude: 62.28 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 22), State Mutation (state_mutation: 15), Private Scope (private/static/_name) (encapsulation: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `pyqtgraph/parametertree/parameterTypes/__init__.py` (PYTHON) | Magnitude: 15.88 | Delta: **0.146** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 40), Imports & Includes (import: 20), Variable Declarations (core_var_decl: 19), snake_case Names (design_snake_case: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/widgets/test_combobox.py` (PYTHON) | Magnitude: 9.08 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Defensive Checks (assert/try/guards) (safety: 9), State Mutation (state_mutation: 5)
- `tests/widgets/test_histogramlutwidget.py` (PYTHON) | Magnitude: 20.08 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), State Mutation (state_mutation: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 8)
- `pyqtgraph/examples/Arrow.py` (PYTHON) | Magnitude: 31.64 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: State Mutation (state_mutation: 12), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 12), Short Names (design_short_vars: 10)
- `tests/exporters/test_exporter_dialog.py` (PYTHON) | Magnitude: 6.4 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Variable Declarations (core_var_decl: 5), snake_case Names (design_snake_case: 5)
- `pyqtgraph/examples/GLGradientLegendItem.py` (PYTHON) | Magnitude: 32.6 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: State Mutation (state_mutation: 15), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 13), Short Names (design_short_vars: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `pyqtgraph/functions.py` (PYTHON) | Magnitude: 3062.54 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1692), State Mutation (state_mutation: 648), Variable Declarations (core_var_decl: 572), snake_case Names (design_snake_case: 486)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `pyqtgraph/examples/verlet_chain/relax.py` (PYTHON) | Magnitude: 71.98 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), State Mutation (state_mutation: 17), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 11)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pyqtgraph/__init__.py` -> **Severity: 14.437** (Bridge: 0.1444 * Flux: 100.0%)
- `pyqtgraph/functions.py` -> **Severity: 4.749** (Bridge: 0.0475 * Flux: 100.0%)
- `pyqtgraph/graphicsItems/PlotItem/PlotItem.py` -> **Severity: 1.807** (Bridge: 0.0181 * Flux: 100.0%)
- `pyqtgraph/widgets/ColorMapWidget.py` -> **Severity: 0.991** (Bridge: 0.0099 * Flux: 100.0%)
- `pyqtgraph/widgets/DataFilterWidget.py` -> **Severity: 0.991** (Bridge: 0.0099 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pyqtgraph/Qt/__init__.py` -> **Severity: 42.538** (Embedded: 0.5876 * Error Risk: 72.3958%)
- `pyqtgraph/__init__.py` -> **Severity: 36.585** (Embedded: 0.3978 * Error Risk: 91.9606%)
- `pyqtgraph/functions.py` -> **Severity: 32.577** (Embedded: 0.3738 * Error Risk: 87.1528%)
- `pyqtgraph/Qt/internals.py` -> **Severity: 27.86** (Embedded: 0.3463 * Error Risk: 80.4586%)
- `pyqtgraph/graphicsItems/AxisItem.py` -> **Severity: 25.489** (Embedded: 0.2878 * Error Risk: 88.5645%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pyqtgraph/Qt/__init__.py` -> **Severity: 11726.77** (Blast Radius: 137.962 * Doc Risk: 85.0%)
- `pyqtgraph/Qt/internals.py` -> **Severity: 3241.4** (Blast Radius: 32.414 * Doc Risk: 100.0%)
- `pyqtgraph/__init__.py` -> **Severity: 1535.998** (Blast Radius: 33.28 * Doc Risk: 46.1538%)
- `pyqtgraph/Point.py` -> **Severity: 1185.2** (Blast Radius: 14.815 * Doc Risk: 80.0%)
- `pyqtgraph/graphicsItems/GraphicsObject.py` -> **Severity: 904.3** (Blast Radius: 9.043 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 275 literal sites + 12 sites through wrappers = 287
- **`panics_and_aborts`:** 408 literal sites + 3 sites through wrappers = 411

- `p` (function, debug_prints, primitive): 12 call sites in 1 files -- `tests/test_stability.py`
- `raiseException` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `pyqtgraph/examples/console_exception_inspection.py`
- `some_func2` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `pyqtgraph/examples/DataTreeWidget.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 19073 call pairs -- scoped 33.8%, unique 0.0%, ambiguous 18.7%, external 47.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 19072 | 33.8% | 0.0% | 18.7% | 47.6% |
| c | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 347 source files by call graph, 0 headers by include count, 185 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pyqtgraph/graphicsItems/ViewBox/ViewBox.py` | 136 (+7 possible) | 262 | 443 |
| `pyqtgraph/functions.py` | 107 (+14 possible) | 179 | 256 |
| `pyqtgraph/parametertree/Parameter.py` | 76 (+5 possible) | 166 | 206 |
| `pyqtgraph/opengl/GLGraphicsItem.py` | 68 (+13 possible) | 143 | 139 |
| `pyqtgraph/widgets/ComboBox.py` | 58 | 92 | 107 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| numpy | 191 | 198 | 0 |
| pytest | 43 | 43 | 0 |
| PyQt5 | 8 | 11 | 0 |
| PyQt6 | 7 | 10 | 0 |
| PySide6 | 7 | 10 | 0 |
| cupy | 5 | 5 | 0 |
| numba | 4 | 4 | 0 |
| scipy | 4 | 5 | 0 |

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
