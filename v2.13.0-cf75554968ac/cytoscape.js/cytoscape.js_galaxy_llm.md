# ARCHITECTURAL_BRIEF: cytoscape.js
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/cytoscape/cytoscape.js.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 642 analyzed artifact(s), 109001 LOC.
- **Load-bearing artifact:** `src/util/index.mjs` -- 85 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/collection/index.mjs` -- pulls in 21 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `documentation/js/cytoscape.umd.js` at magnitude 28838.34 (structural weight, not risk).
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
| Total Artifacts | 772 |
| Analyzed Artifacts (Scanned) | 642 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 130 |
| Total LOC | 109001 |
| Volatility Index | 0.003 |
| % Scanned of codebase = | 83.2% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5802 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2449 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.4594 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 55 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 277 | 95264 | 43.1% |
| MARKDOWN | 218 | 331 | 34.0% |
| CSS | 80 | 7734 | 12.5% |
| HTML | 37 | 851 | 5.8% |
| JSON | 17 | 2517 | 2.6% |
| YAML | 5 | 233 | 0.8% |
| SHELL | 4 | 189 | 0.6% |
| XML | 2 | 0 | 0.3% |
| TYPESCRIPT | 1 | 1882 | 0.2% |
| PLAINTEXT | 1 | 0 | 0.2% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 639 |
| utf-8 | bom | 3 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 45%, Declarative / Non-Code 18%, Large Core Modules (3) 10%, Parameter Forwarders Files 9%, Compute Cores Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 423 | 65.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 218 | 34.0% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 130*

**Composition by Extension & Reason:**
- `.png`: 56x Excluded (Explicitly Denied Extension: '.png')
- `.json`: 13x Excluded (ignored directory: debug), 3x Excluded (Massive Static Asset Blob: 12896 LOC), 2x Excluded (Massive Static Asset Blob: 5251 LOC)
- `.js`: 16x Excluded (ignored directory: debug), 3x Excluded (ignored directory: dist), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.html`: 4x Excluded (ignored directory: debug)
- `.css`: 2x Excluded (ignored directory: debug), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.mjs`: 2x Excluded (ignored directory: dist)
- `.jpg`: 1x Excluded (Explicitly Denied Extension: '.jpg')
- `.cycss`: 1x Excluded (Unsupported Extension: '.cycss')
- `.otf`: 1x Excluded (Explicitly Denied Extension: '.otf')
- `.eot`: 1x Excluded (Explicitly Denied Extension: '.eot')
- `.ttf`: 1x Excluded (Explicitly Denied Extension: '.ttf')
- `.woff`: 1x Excluded (Explicitly Denied Extension: '.woff')
- `.woff2`: 1x Excluded (Explicitly Denied Extension: '.woff2')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 24.8 | 4.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 87.9 | 37.5 | 51.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 4.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 18.5 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 15.4 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 6.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 40.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 92.4 | 2.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.5 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 37.0 | 0.2 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 55.3 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 24 | 13 | 0 | `documentation/js/cytoscape.umd.js` |
| cleanup | 68 | 18 | 0 | `documentation/js/cytoscape.cjs.js` |
| guards | 167 | 49 | 0 | `documentation/js/cytoscape.cjs.js` |
| danger | 412 | 76 | 1 | `index.d.ts` |
| concurrency | 586 | 55 | 0 | `tests-examples/demo-todo-app.spec.js` |
| connectivity | 1154 | 252 | 4 | `documentation/template.html` |
| io | 276 | 72 | 1 | `documentation/template.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 162 | 11 | 0 | `documentation/js/cytoscape.cjs.js` |
| time | 33 | 8 | 0 | `documentation/js/cytoscape.cjs.js` |
| serialization | 24 | 9 | 0 | `.github/workflows/scripts/merge_unstable_to_master.sh` |
| regex | 219 | 21 | 0 | `documentation/js/cytoscape.cjs.js` |
| events | 630 | 48 | 0 | `documentation/js/cytoscape.cjs.js` |
| tests | 5068 | 142 | 3 | `test/core-graph-manipulation.mjs` |
| docs | 1493 | 61 | 0 | `index.d.ts` |
| debt | 457 | 46 | 0 | `documentation/js/cytoscape.cjs.js` |
| mutation | 39425 | 310 | 70 | `documentation/js/cytoscape.umd.js` |
| dead_code | 800 | 92 | 1 | `documentation/js/cytoscape.cjs.js` |
| credential | 1 | 1 | 0 | `documentation/demos/wine-cheese-map/index.html` |
| threat | 3 | 3 | 0 | `documentation/js/cytoscape.cjs.js` |
| ml_ai | 17 | 6 | 0 | `.github/workflows/scripts/merge_unstable_to_master.sh` |
| ui | 228 | 85 | 1 | `documentation/js/cytoscape.cjs.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `documentation/template.html` (Hits: 28)
- `documentation/demos/fcose-gene/index.html` (Hits: 22)
- `documentation/demos/colajs-graph/index.html` (Hits: 19)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **index.mjs** (`src/util/index.mjs`) — 85 inbound connections
2. **is.mjs** (`src/is.mjs`) — 66 inbound connections
3. **math.mjs** (`src/math.mjs`) — 36 inbound connections
4. **test.mjs** (`src/test.mjs`) — 30 inbound connections
5. **index.js** (`benchmark/suite/index.js`) — 27 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.mjs** (`src/collection/index.mjs`) — 21 outbound dependencies
2. **index.mjs** (`src/collection/algorithms/index.mjs`) — 19 outbound dependencies
3. **index.mjs** (`src/core/index.mjs`) — 16 outbound dependencies
4. **index.mjs** (`src/extensions/renderer/canvas/index.mjs`) — 16 outbound dependencies
5. **index.html** (`documentation/demos/fcose-gene/index.html`) — 14 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `load` **(I/O & Config Routines)** (@ `src/extensions/renderer/base/load-listeners.mjs`) -> Impact: **548.0** | LOC: 2101
- `load` **(I/O & Config Routines)** (@ `documentation/js/cytoscape.cjs.js`) -> Impact: **511.7** | LOC: 1874
- `load` **(I/O & Config Routines)** (@ `documentation/js/cytoscape.umd.js`) -> Impact: **511.7** | LOC: 1874
- `drawNode` **(Many-Argument Workhorses)** (@ `src/extensions/renderer/canvas/drawing-nodes.mjs`) -> Impact: **375.0** | LOC: 569
- `drawNode` **(Many-Argument Workhorses)** (@ `documentation/js/cytoscape.cjs.js`) -> Impact: **314.4** | LOC: 449
- `drawNode` **(Many-Argument Workhorses)** (@ `documentation/js/cytoscape.umd.js`) -> Impact: **314.4** | LOC: 449
- `parseImpl` **(Many-Argument Workhorses)** (@ `src/style/parse.mjs`) -> Impact: **309.3** | LOC: 373
  * *Intent:* // parse a property; return null on invalid; return parsed property otherwise // fields : // - name : the name of the property // - value : the parsed...
- `parseImpl` **(Many-Argument Workhorses)** (@ `documentation/js/cytoscape.cjs.js`) -> Impact: **308.1** | LOC: 349
  * *Intent:* // parse a property; return null on invalid; return parsed property otherwise // fields : // - name : the name of the property // - value : the parsed...
- `parseImpl` **(Many-Argument Workhorses)** (@ `documentation/js/cytoscape.umd.js`) -> Impact: **308.1** | LOC: 349
  * *Intent:* // parse a property; return null on invalid; return parsed property otherwise // fields : // - name : the name of the property // - value : the parsed...
- `drawText` **(Many-Argument Workhorses)** (@ `src/extensions/renderer/canvas/drawing-label-text.mjs`) -> Impact: **192.4** | LOC: 223

*Function archetypes referenced above:*
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `documentation/js` | 3 | 57487.08 | 74.34% | 15.96% |
| `src/extensions/renderer/canvas` | 15 | 4849.46 | 70.08% | 0.0% |
| `src/collection/algorithms` | 20 | 3294.36 | 71.95% | 3.14% |
| `src` | 17 | 2955.48 | 56.73% | 0.0% |
| `src/extensions/renderer/base` | 6 | 2775.62 | 60.99% | 12.85% |
| `src/extensions/renderer/base/coord-ele-math` | 10 | 2742.56 | 73.21% | 0.0% |
| `documentation` | 4 | 2724.56 | 23.02% | 0.0% |
| `src/collection` | 18 | 2690.14 | 51.15% | 0.0% |
| `src/style` | 9 | 2037.34 | 62.34% | 0.0% |
| `src/extensions/renderer/canvas/webgl` | 7 | 1726.98 | 38.12% | 18.31% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `index.d.ts` -> **100.0%** Exposure
- `benchmark/suite/index.js` -> **99.9447%** Exposure
- `documentation/demos/multiple-instances/code.js` -> **94.6665%** Exposure
- `src/selector/state.mjs` -> **74.4868%** Exposure
- `src/extensions/renderer/canvas/webgl/misc-upscaler.js` -> **54.601%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `benchmark/graphs/random.js` -> **100.0%** Exposure
- `documentation/docmaker.mjs` -> **100.0%** Exposure
- `documentation/js/cytoscape.cjs.js` -> **100.0%** Exposure
- `documentation/js/cytoscape.umd.js` -> **100.0%** Exposure
- `src/animation.mjs` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `index.d.ts` -> **181** Orphaned Functions | **71** Duplicates
- `documentation/js/cytoscape.cjs.js` -> **70** Orphaned Functions | **54** Duplicates
- `documentation/js/cytoscape.umd.js` -> **0** Orphaned Functions | **54** Duplicates
- `test/collection-algorithms.mjs` -> **1** Orphaned Functions | **29** Duplicates
- `test/events.mjs` -> **0** Orphaned Functions | **21** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `3` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `245` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `documentation/js/cytoscape.umd.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 15.484)
- **Top Global Matches:** file_cluster_4: 15.484, file_cluster_15: 18.124, file_cluster_12: 18.642
- **Magnitude:** 28838.34 | **LOC:** 32410 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 1.262; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.3%)
- **Documentation Coverage:** 93.4365% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load` **(I/O & Config Routines)** (Impact: 511.7)
  * `drawNode` **(Many-Argument Workhorses)** (Impact: 314.4)
  * `parseImpl` **(Many-Argument Workhorses)** (Impact: 308.1)
    * *Intent:* // parse a property; return null on invalid; return parsed property otherwise // fields : // - name ...
  * `render` **(Compute Cores)** (Impact: 173.1)
  * `touchmoveHandler` **(Compute Cores)** (Impact: 165.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 23 instances
* *Amplified Cascading Flux:* 3661 instances
* *Async & Concurrency (weighted view):* 154
* *State Mutation (weighted view):* 12152
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4452`, Structural Keywords (return/def/void/export) `structural_boundaries: 8289`, Calls & Signatures With Arguments `args: 1896`, Function Declarations `func_start: 2618`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 54`, State Mutation `state_mutation: 4830`, Commented-Out Code `dead_code: 135`, TODO / Stub Markers `planned_debt: 8`, Duplicated Logic `duplicate_logic: 54`
* *Architecture:* Public / Exported Surface `api: 73`, Async & Concurrency `concurrency: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Documentation Blocks `doc: 186`, Test Assertions `test: 366`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.262
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00156
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `documentation/js/cytoscape.cjs.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 15.335)
- **Top Global Matches:** file_cluster_4: 15.335, file_cluster_15: 18.018, file_cluster_12: 18.551
- **Magnitude:** 28528.06 | **LOC:** 31815 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **26** in-repo importer(s); blast radius 23.214; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.5%)
- **Documentation Coverage:** 93.8028% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load` **(I/O & Config Routines)** (Impact: 511.7)
  * `drawNode` **(Many-Argument Workhorses)** (Impact: 314.4)
  * `parseImpl` **(Many-Argument Workhorses)** (Impact: 308.1)
    * *Intent:* // parse a property; return null on invalid; return parsed property otherwise // fields : // - name ...
  * `render` **(Compute Cores)** (Impact: 173.1)
  * `touchmoveHandler` **(Compute Cores)** (Impact: 165.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 24 instances
* *Amplified Cascading Flux:* 3683 instances
* *Async & Concurrency (weighted view):* 159
* *State Mutation (weighted view):* 12068
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4419`, Structural Keywords (return/def/void/export) `structural_boundaries: 8229`, Calls & Signatures With Arguments `args: 1858`, Function Declarations `func_start: 2570`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 52`, State Mutation `state_mutation: 4702`, Commented-Out Code `dead_code: 146`, TODO / Stub Markers `planned_debt: 9`, Duplicated Logic `duplicate_logic: 54`, Unreferenced Definitions `unreferenced_by_name: 70`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Documentation Blocks `doc: 170`, Test Assertions `test: 366`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 23.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.041
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 26):` (Excluded from Brief to save tokens)

### `documentation/template.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.627)
- **Top Global Matches:** file_cluster_13: 6.627, file_cluster_10: 8.077, file_cluster_2: 8.194
- **Magnitude:** 2336.1 | **LOC:** 303 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.983; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (74.2%), Guard Balance (formerly Safety Score) (54.5%), Complexity Load (formerly Cognitive Load) (22.2%), Connectivity (formerly Api Exposure) (11.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 13`
* *Architecture:* File & Network I/O `io: 28`, Public / Exported Surface `api: 29`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.983
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` font-awesome.css, github.css, reset.css, style.css, js.cytoscape.org, classList.min.js, cytoscape-logo.png, cytoscape-logo.svg...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/extensions/renderer/base/load-listeners.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.223)
- **Top Global Matches:** file_cluster_4: 7.223, file_cluster_6: 11.751, file_cluster_12: 11.861
- **Magnitude:** 1881.1 | **LOC:** 2203 | **CtrlFlow:** 29.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 1.135; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load` **(I/O & Config Routines)** (Impact: 548.0)
  * `mousemoveHandler` **(Compute Cores)** (Impact: 120.8)
  * `mouseupHandler` **(Compute Cores)** (Impact: 85.3)
  * `wheelHandler` **(Compute Cores)** (Impact: 48.1)
  * `mousedownHandler` **(Compute Cores)** (Impact: 40.2)
    * *Intent:* // Primary key
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 220 instances
* *Async & Concurrency (weighted view):* 36
* *State Mutation (weighted view):* 723
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 313`, Structural Keywords (return/def/void/export) `structural_boundaries: 368`, Calls & Signatures With Arguments `args: 88`, Function Declarations `func_start: 59`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 283`, Commented-Out Code `dead_code: 12`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 82`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.135
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.009011
  * `Imports (Out-Degree: 3):` is.mjs, math.mjs, index.mjs
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/math.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.432)
- **Top Global Matches:** file_cluster_10: 7.432, file_cluster_15: 7.492, file_cluster_4: 8.809
- **Magnitude:** 1455.22 | **LOC:** 1479 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **36** in-repo importer(s); blast radius 15.69; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `roundRectangleIntersectLine` **(Many-Argument Workhorses)** (Impact: 73.0)
  * `finiteLinesIntersect` **(Many-Argument Workhorses)** (Impact: 53.8)
    * *Intent:* // (x1,y1)=>(x2,y2) intersect with (x3,y3)=>(x4,y4)
  * `polygonIntersectLine` **(Many-Argument Workhorses)** (Impact: 36.0)
    * *Intent:* // math.polygonIntersectLine( x, y, basePoints, centerX, centerY, width, height, padding ) // inters...
  * `intersectLineCircle` **(Many-Argument Workhorses)** (Impact: 33.9)
    * *Intent:* // Returns intersections of increasing distance from line's start point
  * `median` **(Many-Argument Workhorses)** (Impact: 33.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 185 instances
* *State Mutation (weighted view):* 622
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 164`, Structural Keywords (return/def/void/export) `structural_boundaries: 466`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 82`
* *Risk/State:* State Mutation `state_mutation: 252`, Commented-Out Code `dead_code: 6`
* *Architecture:* Public / Exported Surface `api: 72`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 15.69
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.053637
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 36):` (Excluded from Brief to save tokens)

### `src/collection/dimensions/bounds.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.153)
- **Top Global Matches:** file_cluster_6: 7.153, file_cluster_8: 11.734, file_cluster_4: 13.923
- **Magnitude:** 1065.02 | **LOC:** 1045 | **CtrlFlow:** 27.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 1.167; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `boundingBoxImpl` **(Many-Argument Workhorses)** (Impact: 134.8)
    * *Intent:* // get the bounding box of the elements (in raw model position)
  * `updateBoundsFromLabel` **(Many-Argument Workhorses)** (Impact: 68.8)
  * `updateCompoundBounds` **(Compute Cores)** (Impact: 67.9)
  * `update` **(Compute Cores)** (Impact: 55.3)
  * `computePaddingValues` **(Compute Cores)** (Impact: 50.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 133 instances
* *State Mutation (weighted view):* 467
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 150`, Structural Keywords (return/def/void/export) `structural_boundaries: 258`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 29`
* *Risk/State:* State Mutation `state_mutation: 201`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.167
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.011353
  * `Imports (Out-Degree: 6):` is.mjs, math.mjs, index.mjs
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/extensions/renderer/canvas/drawing-nodes.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.832)
- **Top Global Matches:** file_cluster_6: 6.832, file_cluster_8: 12.081, file_cluster_4: 13.543
- **Magnitude:** 934.28 | **LOC:** 805 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 1.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `drawNode` **(Many-Argument Workhorses)** (Impact: 375.0)
  * `drawOutline` **(I/O & Config Routines)** (Impact: 68.2)
  * `drawPie` **(Many-Argument Workhorses)** (Impact: 42.1)
  * `drawStripe` **(Many-Argument Workhorses)** (Impact: 35.3)
  * `drawBorder` **(I/O & Config Routines)** (Impact: 22.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 87 instances
* *State Mutation (weighted view):* 284
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 135`, Structural Keywords (return/def/void/export) `structural_boundaries: 171`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 20`
* *Risk/State:* State Mutation `state_mutation: 110`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 5`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.059
  * `Betweenness (structural):` 2.4e-05 | `Closeness (structural):` 0.009011
  * `Imports (Out-Degree: 5):` is.mjs, math.mjs, round.mjs, index.mjs
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/extensions/layout/cose.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.382)
- **Top Global Matches:** file_cluster_4: 6.382, file_cluster_6: 10.556, file_cluster_15: 11.565
- **Magnitude:** 859.8 | **LOC:** 1341 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 1.151; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Dead Code Surface (formerly Dead Code) (92.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.3%)
- **Documentation Coverage:** 39.4737% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createLayoutInfo` **(Many-Argument Workhorses)** (Impact: 49.0)
    * *Intent:* /** * used in the layout process */
  * `findClippingPoint` **(Many-Argument Workhorses)** (Impact: 42.1)
    * *Intent:* /** * the rectangular bounding box of it's source/target node */
  * `run` **(I/O & Config Routines)** (Impact: 28.0)
    * *Intent:* /** */
  * `findLCA_aux` **(Many-Argument Workhorses)** (Impact: 24.3)
    * *Intent:* /** * * * X is the number of ancestors (max: 2) found in * graphIx (and it's subgraphs), * Y is the ...
  * `nodeRepulsion` **(Many-Argument Workhorses)** (Impact: 23.8)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 130 instances
* *State Mutation (weighted view):* 441
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 125`, Structural Keywords (return/def/void/export) `structural_boundaries: 283`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 34`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 181`, Commented-Out Code `dead_code: 76`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 22`, Test Assertions `test: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.151
  * `Betweenness (structural):` 1.3e-05 | `Closeness (structural):` 0.010109
  * `Imports (Out-Degree: 4):` is.mjs, math.mjs, index.mjs
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/extensions/renderer/base/coord-ele-math/edge-control-points.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.363)
- **Top Global Matches:** file_cluster_6: 6.363, file_cluster_8: 12.016, file_cluster_4: 13.113
- **Magnitude:** 796.66 | **LOC:** 1058 | **CtrlFlow:** 22.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 1.08; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.9%), Guard Balance (formerly Safety Score) (71.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `findTaxiPoints` **(Many-Argument Workhorses)** (Impact: 95.3)
  * `findEdgeControlPoints` **(Compute Cores)** (Impact: 92.6)
  * `tryToCorrectInvalidPoints` **(Many-Argument Workhorses)** (Impact: 34.9)
  * `storeAllpts` **(Compute Cores)** (Impact: 34.9)
  * `findBezierPoints` **(Many-Argument Workhorses)** (Impact: 34.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 117 instances
* *State Mutation (weighted view):* 385
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 122`, Structural Keywords (return/def/void/export) `structural_boundaries: 207`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 20`
* *Risk/State:* State Mutation `state_mutation: 151`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.08
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.008192
  * `Imports (Out-Degree: 6):` is.mjs, map.mjs, math.mjs, round.mjs, index.mjs
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/extensions/renderer/canvas/drawing-redraw.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.99)
- **Top Global Matches:** file_cluster_6: 5.99, file_cluster_4: 10.267, file_cluster_8: 15.154
- **Magnitude:** 737.74 | **LOC:** 722 | **CtrlFlow:** 32.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 1.059; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `render` **(Compute Cores)** (Impact: 171.7)
  * `createGradientStyleFor` **(Many-Argument Workhorses)** (Impact: 64.9)
  * `drawSelectionRectangle` **(Many-Argument Workhorses)** (Impact: 32.3)
  * `setContextTransform` **(Compute Cores)** (Impact: 24.5)
  * `matchCanvasSize` **(Compute Cores)** (Impact: 14.5)
    * *Intent:* // Resize canvas
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 105 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 339
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 101`, Structural Keywords (return/def/void/export) `structural_boundaries: 121`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 129`, Commented-Out Code `dead_code: 11`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 15`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.059
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.009011
  * `Imports (Out-Degree: 2):` math.mjs, index.mjs
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/style/apply.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.94)
- **Top Global Matches:** file_cluster_6: 6.94, file_cluster_4: 9.727, file_cluster_8: 16.556
- **Magnitude:** 719.7 | **LOC:** 850 | **CtrlFlow:** 27.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 1.196; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.7%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (76.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `applyParsedProperty` **(Many-Argument Workhorses)** (Impact: 116.8)
    * *Intent:* // // now, this function flattens the property, and here's how: // // for parsedProp:{ bypass: true,...
  * `updateStyleHints` **(Compute Cores)** (Impact: 46.9)
  * `updateTransitions` **(Compute Cores)** (Impact: 44.4)
    * *Intent:* // diffProps : { name => { prev, next } }
  * `getPropertiesDiff` **(Compute Cores)** (Impact: 36.0)
  * `applyContextStyle` **(Many-Argument Workhorses)** (Impact: 32.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 90 instances
* *Async & Concurrency (weighted view):* 25
* *State Mutation (weighted view):* 302
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 128`, Structural Keywords (return/def/void/export) `structural_boundaries: 235`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 26`
* *Risk/State:* State Mutation `state_mutation: 122`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.196
  * `Betweenness (structural):` 9e-06 | `Closeness (structural):` 0.013022
  * `Imports (Out-Degree: 4):` is.mjs, promise.mjs, index.mjs
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/collection/index.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.666)
- **Top Global Matches:** file_cluster_6: 7.666, file_cluster_4: 9.199, file_cluster_15: 15.993
- **Magnitude:** 704.88 | **LOC:** 839 | **CtrlFlow:** 25.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **21**; blast radius 2.439; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `restore` **(Many-Argument Workhorses)** (Impact: 103.0)
  * `remove` **(Compute Cores)** (Impact: 56.5)
  * `Collection` **(Many-Argument Workhorses)** (Impact: 56.3)
    * *Intent:* // represents a set of nodes, edges, or both together
  * `json` **(Compute Cores)** (Impact: 45.4)
  * `move` **(Compute Cores)** (Impact: 30.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 98 instances
* *State Mutation (weighted view):* 315
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 127`, Structural Keywords (return/def/void/export) `structural_boundaries: 193`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 34`
* *Risk/State:* State Mutation `state_mutation: 119`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 21`
* *Defense:* Test Assertions `test: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.439
  * `Betweenness (structural):` 0.004163 | `Closeness (structural):` 0.01618
  * `Imports (Out-Degree: 21):` is.mjs, map.mjs, set.mjs, index.mjs, index.mjs, animation.mjs, class.mjs, comparators.mjs...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/extensions/renderer/base/coord-ele-math/coords.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.662)
- **Top Global Matches:** file_cluster_6: 5.662, file_cluster_4: 10.18, file_cluster_8: 14.934
- **Magnitude:** 611.54 | **LOC:** 581 | **CtrlFlow:** 29.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 1.08; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getAllInBox` **(Many-Argument Workhorses)** (Impact: 185.0)
    * *Intent:* // 'Give me everything from this box'
  * `findNearestElements` **(Many-Argument Workhorses)** (Impact: 150.7)
  * `checkEdge` **(Compute Cores)** (Impact: 34.9)
  * `addEle` **(Compute Cores)** (Impact: 27.6)
  * `checkLabel` **(Compute Cores)** (Impact: 20.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 127
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 182`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`
* *Risk/State:* State Mutation `state_mutation: 51`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.08
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.008192
  * `Imports (Out-Degree: 2):` math.mjs, index.mjs
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/extensions/renderer/canvas/webgl/drawing-elements-webgl.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.538)
- **Top Global Matches:** file_cluster_15: 7.538, file_cluster_4: 7.765, file_cluster_9: 8.687
- **Magnitude:** 609.8 | **LOC:** 1154 | **CtrlFlow:** 13.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 1.163; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.3%), Complexity Load (formerly Cognitive Load) (49.8%)
- **Documentation Coverage:** 45.4545% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `drawNode` **(Many-Argument Workhorses)** (Impact: 36.1)
    * *Intent:* /** * Draw a node using either a texture or a "simple shape". */
  * `drawTexture` **(Many-Argument Workhorses)** (Impact: 33.4)
    * *Intent:* /** * Draws a texture using the texture atlas. */
  * `drawEdgeArrow` **(Many-Argument Workhorses)** (Impact: 26.9)
    * *Intent:* /** * Only supports drawing triangles at the moment. */
  * `drawEdgeLine` **(Many-Argument Workhorses)** (Impact: 23.6)
    * *Intent:* /** * Draw straight-line or bezier curve edges. */
  * `_getAdjustedBB` **(Many-Argument Workhorses)** (Impact: 16.8)
    * *Intent:* /** * Adjusts a node or label BB to accomodate padding and split for wrapped textures. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 74 instances
* *State Mutation (weighted view):* 289
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 89`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 141`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.163
  * `Betweenness (structural):` 0.000188 | `Closeness (structural):` 0.008192
  * `Imports (Out-Degree: 6):` math.mjs, index.mjs, atlas.mjs, shader-sdf.mjs, webgl-util.mjs, gl-matrix
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/core/viewport.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.085)
- **Top Global Matches:** file_cluster_4: 8.085, file_cluster_6: 8.167, file_cluster_15: 14.608
- **Magnitude:** 545.36 | **LOC:** 610 | **CtrlFlow:** 32.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 1.237; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.8%), Guard Balance (formerly Safety Score) (72.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getFitViewport` **(Compute Cores)** (Impact: 44.6)
  * `getZoomedViewport` **(Compute Cores)** (Impact: 31.5)
  * `viewport` **(Compute Cores)** (Impact: 29.5)
  * `zoomRange` **(Compute Cores)** (Impact: 23.6)
  * `panBy` **(Compute Cores)** (Impact: 23.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 76 instances
* *State Mutation (weighted view):* 231
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 115`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 31`
* *Risk/State:* State Mutation `state_mutation: 79`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.237
  * `Betweenness (structural):` 8.4e-05 | `Closeness (structural):` 0.014588
  * `Imports (Out-Degree: 2):` is.mjs, math.mjs
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/extensions/renderer/canvas/layered-texture-cache.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.709)
- **Top Global Matches:** file_cluster_4: 7.709, file_cluster_15: 8.267, file_cluster_10: 9.359
- **Magnitude:** 530.44 | **LOC:** 669 | **CtrlFlow:** 24.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 1.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Dead Code Surface (formerly Dead Code) (78.5%), Complexity Load (formerly Cognitive Load) (73.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getLayers` **(Many-Argument Workhorses)** (Impact: 91.6)
  * `drawEleInLayer` **(Many-Argument Workhorses)** (Impact: 18.9)
  * `dequeue` **(Compute Cores)** (Impact: 18.8)
  * `updateElementsInLayers` **(Compute Cores)** (Impact: 16.9)
  * `validateLayersElesOrdering` **(Compute Cores)** (Impact: 15.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 69 instances
* *State Mutation (weighted view):* 219
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 26`
* *Risk/State:* State Mutation `state_mutation: 81`, Commented-Out Code `dead_code: 29`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.059
  * `Betweenness (structural):` 4.9e-05 | `Closeness (structural):` 0.009011
  * `Imports (Out-Degree: 5):` heap.mjs, is.mjs, math.mjs, index.mjs, texture-cache-defs.mjs
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/collection/algorithms/k-clustering.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.364)
- **Top Global Matches:** file_cluster_15: 7.364, file_cluster_10: 8.036, file_cluster_9: 8.561
- **Magnitude:** 524.56 | **LOC:** 469 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 1.032; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `kMeans` **(Compute Cores)** (Impact: 25.4)
  * `kMedoids` **(Compute Cores)** (Impact: 23.4)
  * `fuzzyCMeans` **(Compute Cores)** (Impact: 19.2)
  * `updateCentroids` **(Many-Argument Workhorses)** (Impact: 15.7)
  * `assign` **(Many-Argument Workhorses)** (Impact: 14.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 109 instances
* *State Mutation (weighted view):* 334
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 146`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 116`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.032
  * `Betweenness (structural):` 3.2e-05 | `Closeness (structural):` 0.011353
  * `Imports (Out-Degree: 2):` index.mjs, clustering-distances.mjs
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/extensions/renderer/base/coord-ele-math/labels.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.785)
- **Top Global Matches:** file_cluster_6: 5.785, file_cluster_4: 11.126, file_cluster_8: 14.064
- **Magnitude:** 477.94 | **LOC:** 566 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 1.498; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.0%), Guard Balance (formerly Safety Score) (71.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getLabelText` **(Compute Cores)** (Impact: 58.1)
  * `recalculateEdgeLabelProjections` **(Compute Cores)** (Impact: 56.8)
  * `calculateEndProjection` **(Compute Cores)** (Impact: 36.9)
  * `recalculateNodeLabelProjection` **(Compute Cores)** (Impact: 16.6)
  * `calculateLabelAngle` **(Compute Cores)** (Impact: 16.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 65 instances
* *State Mutation (weighted view):* 209
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 88`, Structural Keywords (return/def/void/export) `structural_boundaries: 185`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`
* *Risk/State:* State Mutation `state_mutation: 79`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.498
  * `Betweenness (structural):` 3.6e-05 | `Closeness (structural):` 0.008597
  * `Imports (Out-Degree: 4):` is.mjs, math.mjs, index.mjs
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/style/parse.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.237)
- **Top Global Matches:** file_cluster_8: 8.237, file_cluster_6: 10.536, file_cluster_4: 18.741
- **Magnitude:** 471.04 | **LOC:** 436 | **CtrlFlow:** 47.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 1.196; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseImpl` **(Many-Argument Workhorses)** (Impact: 309.3)
    * *Intent:* // parse a property; return null on invalid; return parsed property otherwise // fields : // - name ...
  * `parse` **(Many-Argument Workhorses)** (Impact: 28.4)
    * *Intent:* // a caching layer for property parsing
  * `parseImplWarn` **(Compute Cores)** (Impact: 16.3)
  * `checkEnums` **(Interface Declarations)** (Impact: 3.8)
    * *Intent:* // several types also allow enums
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 106
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 94`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 36`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.196
  * `Betweenness (structural):` 1.1e-05 | `Closeness (structural):` 0.013022
  * `Imports (Out-Degree: 5):` is.mjs, math.mjs, index.mjs
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests-examples/demo-todo-app.spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.647)
- **Top Global Matches:** file_cluster_10: 6.647, file_cluster_15: 9.37, file_cluster_2: 10.006
- **Magnitude:** 463.58 | **LOC:** 450 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.983; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (90.4%), Mutation Surface (formerly State Flux) (59.9%), Debt Markers (formerly Tech Debt) (47.2%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createDefaultTodos` **(Parameter Forwarders)** (Impact: 3.3)
  * `checkNumberOfTodosInLocalStorage` **(Callbacks & Closures)** (Impact: 2.0)
    * *Intent:* /** */
  * `checkNumberOfCompletedTodosInLocalStorage` **(Callbacks & Closures)** (Impact: 2.0)
    * *Intent:* /** */
  * `checkTodosInLocalStorage` **(Callbacks & Closures)** (Impact: 2.0)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 47 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 426
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 207`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 14`, TODO / Stub Markers `planned_debt: 15`
* *Architecture:* File & Network I/O `io: 3`, Async & Concurrency `concurrency: 191`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 3`, Test Assertions `test: 82`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.983
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` test
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/extensions/renderer/canvas/drawing-label-text.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.955)
- **Top Global Matches:** file_cluster_8: 7.955, file_cluster_6: 9.638, file_cluster_4: 17.818
- **Magnitude:** 456.18 | **LOC:** 403 | **CtrlFlow:** 34.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 1.059; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `drawText` **(Many-Argument Workhorses)** (Impact: 192.4)
  * `drawElementText` **(Many-Argument Workhorses)** (Impact: 61.4)
  * `getTextAngle` **(Compute Cores)** (Impact: 13.0)
  * `getFontCache` **(Compute Cores)** (Impact: 6.7)
  * `eleTextBiggerThanMin` **(Compute Cores)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 156
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 88`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 54`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.059
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.009011
  * `Imports (Out-Degree: 2):` math.mjs, index.mjs
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/extensions/renderer/canvas/ele-texture-cache.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.353)
- **Top Global Matches:** file_cluster_15: 7.353, file_cluster_4: 7.84, file_cluster_10: 8.445
- **Magnitude:** 442.82 | **LOC:** 556 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 1.24; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getElement` **(Many-Argument Workhorses)** (Impact: 136.4)
  * `invalidateElement` **(Compute Cores)** (Impact: 10.4)
  * `shouldRedraw` **(Many-Argument Workhorses)** (Impact: 9.7)
  * `dequeue` **(Compute Cores)** (Impact: 8.7)
  * `removeFromQueue` **(Compute Cores)** (Impact: 6.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 52 instances
* *State Mutation (weighted view):* 187
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 129`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 25`
* *Risk/State:* State Mutation `state_mutation: 83`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.24
  * `Betweenness (structural):` 0.000166 | `Closeness (structural):` 0.009465
  * `Imports (Out-Degree: 6):` heap.mjs, math.mjs, index.mjs, ele-texture-cache-lookup.mjs, texture-cache-defs.mjs
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/extensions/renderer/base/node-shapes.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.19)
- **Top Global Matches:** file_cluster_15: 7.19, file_cluster_10: 7.559, file_cluster_16: 8.713
- **Magnitude:** 432.44 | **LOC:** 659 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 1.135; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.0%), Complexity Load (formerly Cognitive Load) (40.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `checkPoint` **(Many-Argument Workhorses)** (Impact: 48.5)
  * `checkPoint` **(Many-Argument Workhorses)** (Impact: 27.1)
  * `checkPoint` **(Many-Argument Workhorses)** (Impact: 23.6)
  * `generateBarrel` **(I/O & Config Routines)** (Impact: 22.4)
  * `checkPoint` **(Many-Argument Workhorses)** (Impact: 21.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 94
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 137`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 36`
* *Risk/State:* State Mutation `state_mutation: 46`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.135
  * `Betweenness (structural):` 2.5e-05 | `Closeness (structural):` 0.009011
  * `Imports (Out-Degree: 2):` math.mjs, round.mjs
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/extensions/renderer/canvas/drawing-edges.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.397)
- **Top Global Matches:** file_cluster_6: 8.397, file_cluster_8: 9.458, file_cluster_4: 16.197
- **Magnitude:** 421.3 | **LOC:** 432 | **CtrlFlow:** 27.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 1.059; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.3%), Guard Balance (formerly Safety Score) (66.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `drawArrowShape` **(Many-Argument Workhorses)** (Impact: 73.0)
  * `drawEdgePath` **(Many-Argument Workhorses)** (Impact: 71.5)
  * `drawEdge` **(Many-Argument Workhorses)** (Impact: 59.7)
  * `drawArrowhead` **(Many-Argument Workhorses)** (Impact: 41.8)
  * `drawEdgeOverlayUnderlay` **(Compute Cores)** (Impact: 11.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 122
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 46`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.059
  * `Betweenness (structural):` 2.4e-05 | `Closeness (structural):` 0.009011
  * `Imports (Out-Degree: 3):` round.mjs, index.mjs
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/collection/algorithms/affinity-propagation.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.753)
- **Top Global Matches:** file_cluster_4: 6.753, file_cluster_6: 9.521, file_cluster_9: 12.619
- **Magnitude:** 396.64 | **LOC:** 330 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 1.032; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `affinityPropagation` **(Compute Cores)** (Impact: 58.3)
  * `getPreference` **(Compute Cores)** (Impact: 16.4)
  * `assign` **(Many-Argument Workhorses)** (Impact: 15.7)
  * `assignClusters` **(Compute Cores)** (Impact: 13.3)
  * `setOptions` **(Callbacks & Closures)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 87 instances
* *State Mutation (weighted view):* 261
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 104`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 87`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.032
  * `Betweenness (structural):` 3.3e-05 | `Closeness (structural):` 0.011353
  * `Imports (Out-Degree: 4):` is.mjs, math.mjs, index.mjs, clustering-distances.mjs
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `documentation/demos/images-breadthfirst-layout/code.js` (JAVASCRIPT) | Magnitude: 11.68 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 125), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 9)
- `snippets/images.js` (JAVASCRIPT) | Magnitude: 15.74 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 122), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 10)
- `test/collection-hierarchical.mjs` (JAVASCRIPT) | Magnitude: 62.76 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 193), Test Assertions (test: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Variable Declarations (core_var_decl: 37)
- `src/extension.mjs` (JAVASCRIPT) | Magnitude: 212.06 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 155), Structural Keywords (return/def/void/export) (structural_boundaries: 63), Branches & Conditionals (branch: 36), Calls & Signatures With Arguments (args: 30)
- `src/math.mjs` (JAVASCRIPT) | Magnitude: 1455.22 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 939), Structural Keywords (return/def/void/export) (structural_boundaries: 466), Variable Declarations (core_var_decl: 398), State Mutation (state_mutation: 252)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/extensions/renderer/canvas/index.mjs` (JAVASCRIPT) | Magnitude: 307.02 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 264), Structural Keywords (return/def/void/export) (structural_boundaries: 127), State Mutation (state_mutation: 62), Variable Declarations (core_var_decl: 62)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `test/collection-astar-edges.mjs` (JAVASCRIPT) | Magnitude: 28.58 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 105), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Test Assertions (test: 19), Calls & Signatures With Arguments (args: 16)
- `src/extensions/renderer/canvas/webgl/drawing-redraw-webgl.mjs` (JAVASCRIPT) | Magnitude: 333.74 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 414), Variable Declarations (core_var_decl: 94), snake_case Names (design_snake_case: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 53)
- `src/collection/compounds.mjs` (JAVASCRIPT) | Magnitude: 170.1 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 140), Structural Keywords (return/def/void/export) (structural_boundaries: 59), Variable Declarations (core_var_decl: 39), snake_case Names (design_snake_case: 37)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/collection/algorithms/index.mjs` (JAVASCRIPT) | Magnitude: 16.86 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 21), Imports & Includes (import: 19), Space Indentation (indent_spaces: 19), Branches & Conditionals (branch: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/extensions/layout/index.mjs` (JAVASCRIPT) | Magnitude: 16.36 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 8), Space Indentation (indent_spaces: 8), Branches & Conditionals (branch: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/core/viewport.mjs` (JAVASCRIPT) | Magnitude: 545.36 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 454), Structural Keywords (return/def/void/export) (structural_boundaries: 125), Branches & Conditionals (branch: 115), Variable Declarations (core_var_decl: 90)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `src/collection/traversing.mjs` (JAVASCRIPT) | Magnitude: 332.2 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 265), Structural Keywords (return/def/void/export) (structural_boundaries: 139), Variable Declarations (core_var_decl: 106), snake_case Names (design_snake_case: 87)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/extensions/renderer/canvas/webgl/drawing-elements-webgl.mjs` -> **Mike Kucera** (100.0% isolated ownership) | Magnitude: 609.8
- `src/extensions/renderer/canvas/webgl/webgl-util.mjs` -> **Mike Kucera** (100.0% isolated ownership) | Magnitude: 234.14

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/index.mjs` -> **Severity: 1.232** (Bridge: 0.0123 * Flux: 99.9849%)
- `src/test.mjs` -> **Severity: 1.066** (Bridge: 0.0116 * Flux: 91.6827%)
- `src/extension.mjs` -> **Severity: 0.626** (Bridge: 0.0063 * Flux: 99.9994%)
- `src/core/index.mjs` -> **Severity: 0.429** (Bridge: 0.0043 * Flux: 99.9863%)
- `src/collection/index.mjs` -> **Severity: 0.416** (Bridge: 0.0042 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/util/index.mjs` -> **Severity: 8.372** (Embedded: 0.1318 * Error Risk: 63.5424%)
- `src/util/hash.mjs` -> **Severity: 5.637** (Embedded: 0.0851 * Error Risk: 66.228%)
- `src/util/maps.mjs` -> **Severity: 5.522** (Embedded: 0.0825 * Error Risk: 66.9491%)
- `src/util/colors.mjs` -> **Severity: 5.443** (Embedded: 0.0827 * Error Risk: 65.8004%)
- `src/util/memoize.mjs` -> **Severity: 5.068** (Embedded: 0.0837 * Error Risk: 60.5532%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/util/index.mjs` -> **Severity: 4224.5** (Blast Radius: 42.245 * Doc Risk: 100.0%)
- `src/is.mjs` -> **Severity: 4041.8** (Blast Radius: 40.418 * Doc Risk: 100.0%)
- `src/index.mjs` -> **Severity: 2395.4** (Blast Radius: 23.954 * Doc Risk: 100.0%)
- `documentation/js/cytoscape.cjs.js` -> **Severity: 2177.538** (Blast Radius: 23.214 * Doc Risk: 93.8028%)
- `src/math.mjs` -> **Severity: 1569.0** (Blast Radius: 15.69 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 68 literal sites + 48 sites through wrappers = 116

- `error` (function, panics_and_aborts, primitive): 23 call sites in 1 files -- `documentation/js/cytoscape.cjs.js`
- `error` (function, panics_and_aborts, primitive): 23 call sites in 1 files -- `documentation/js/cytoscape.umd.js`
- `_nonIterableRest` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `documentation/js/cytoscape.cjs.js`
- `_nonIterableRest` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `documentation/js/cytoscape.umd.js`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 16397 call pairs -- scoped 23.6%, unique 0.0%, ambiguous 5.4%, external 71.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 16378 | 23.7% | 0.0% | 5.4% | 70.9% |
| html | 11 | 0.0% | 0.0% | 0.0% | 100.0% |
| shell | 8 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 244 source files by call graph, 0 headers by include count, 398 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/extensions/renderer/canvas/webgl/atlas.mjs` | 8 (+5 possible) | 9 | 8 |
| `src/util/strings.mjs` | 5 (+1 possible) | 4 | 0 |
| `src/extensions/renderer/canvas/webgl/misc-upscaler.js` | 4 (+7 possible) | 4 | 1 |
| `src/extensions/renderer/canvas/webgl/webgl-util.mjs` | 3 | 10 | 7 |
| `src/extensions/layout/cose.mjs` | 2 | 2 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| chai | 34 | 34 | 0 |
| cytoscape | 4 | 4 | 0 |
| @playwright/test | 3 | 3 | 0 |
| gl-matrix | 2 | 2 | 0 |
| lodash | 2 | 4 | 0 |
| mocha | 2 | 2 | 0 |
| @eslint/js | 1 | 1 | 0 |
| @rollup/plugin-babel | 1 | 1 | 0 |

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
