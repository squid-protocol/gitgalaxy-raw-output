# ARCHITECTURAL_BRIEF: ngl
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/nglviewer/ngl.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 581 analyzed artifact(s), 59980 LOC.
- **Load-bearing artifact:** `src/globals.ts` -- 152 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/ngl.ts` -- pulls in 146 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `lib/pako_inflate.es6.js` at magnitude 3651.48 (structural weight, not risk).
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
| Total Artifacts | 1128 |
| Analyzed Artifacts (Scanned) | 581 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 547 |
| Total LOC | 59980 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 51.5% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4097 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2281 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 46.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.9756 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 31 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 336 | 44453 | 57.8% |
| JAVASCRIPT | 166 | 12688 | 28.6% |
| GLSL | 32 | 1529 | 5.5% |
| MARKDOWN | 16 | 0 | 2.8% |
| HTML | 7 | 384 | 1.2% |
| PLAINTEXT | 6 | 0 | 1.0% |
| JSON | 4 | 97 | 0.7% |
| CSS | 3 | 439 | 0.5% |
| PYTHON | 3 | 86 | 0.5% |
| SHELL | 3 | 54 | 0.5% |
| YAML | 2 | 25 | 0.3% |
| CSV | 2 | 225 | 0.3% |
| XML | 1 | 0 | 0.2% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 580 |
| utf-8 | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 27%, Large Core Modules (3) 18%, Data / Markup / Trivial 18%, State Mutators Files 10%, Interface Declarations Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 559 | 96.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 22 | 3.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 547*

**Composition by Extension & Reason:**
- `.ts`: 300x Excluded (ignored directory: dist), 1x Excluded (Saturation: Line 66 exceeds 500 chars)
- `.pdb`: 65x Excluded (Unsupported Extension: '.pdb')
- `.cif`: 23x Excluded (Unsupported Extension: '.cif')
- `.png`: 18x Excluded (Explicitly Denied Extension: '.png')
- `.gz`: 17x Excluded (Explicitly Denied Extension: '.gz')
- `.gro`: 15x Excluded (Unsupported Extension: '.gro')
- `.xvg`: 9x Excluded (Unsupported Extension: '.xvg')
- `.js`: 3x Excluded (ignored directory: dist), 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 3 exceeds 500 chars)
- `.sdf`: 6x Excluded (Unsupported Extension: '.sdf')
- `.mmtf`: 5x Excluded (Unsupported Extension: '.mmtf')
- `.ccp4`: 5x Excluded (Unsupported Extension: '.ccp4')
- `.json`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: .vscode)
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Unsupported Extension: '.sublime-project')
- `.mol2`: 4x Excluded (Unsupported Extension: '.mol2')
- `.map`: 4x Excluded (ignored directory: dist)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 98.5 | 23.1 | 10.9 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 93.6 | 40.1 | 54.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 3.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 15.2 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 24.4 | 19.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 14.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 48.2 | 44.1 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 99.6 | 2.7 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 44.0 | 33.3 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 236 | 73 | 1 | `src/geometry/spline.ts` |
| cleanup | 103 | 35 | 0 | `examples/js/gui.js` |
| guards | 623 | 110 | 2 | `src/parser/cif-parser.ts` |
| danger | 959 | 169 | 4 | `src/parser/cif-parser.ts` |
| concurrency | 321 | 182 | 2 | `examples/js/gui.js` |
| connectivity | 2091 | 322 | 8 | `src/proxy/atom-proxy.ts` |
| io | 163 | 48 | 0 | `examples/webapp.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 13 | 5 | 0 | `src/worker/worker.ts` |
| time | 23 | 10 | 0 | `src/stage/mouse-observer.ts` |
| serialization | 32 | 16 | 0 | `examples/js/gui.js` |
| regex | 201 | 34 | 0 | `src/parser/obj-parser.ts` |
| events | 98 | 21 | 0 | `examples/js/ui/ui.js` |
| tests | 694 | 39 | 0 | `test/utils/tests-bitarray.spec.ts` |
| docs | 1318 | 318 | 5 | `src/proxy/atom-proxy.ts` |
| debt | 382 | 114 | 2 | `src/geometry/helixorient.ts` |
| mutation | 20821 | 436 | 86 | `lib/pako_inflate.es6.js` |
| dead_code | 365 | 68 | 1 | `lib/pako_inflate.es6.js` |
| credential | 0 | 0 | 0 | - |
| threat | 16 | 1 | 0 | `src/surface/av-surface.ts` |
| ml_ai | 490 | 85 | 1 | `src/surface/marching-cubes.ts` |
| ui | 47 | 14 | 0 | `examples/css/main.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `examples/webapp.html` (Hits: 12)
- `test/writer/tests-pdb-writer.spec.ts` (Hits: 12)
- `test/parser/tests-pdb-parser.spec.ts` (Hits: 10)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **globals.ts** (`src/globals.ts`) — 152 inbound connections
2. **utils.ts** (`src/utils.ts`) — 113 inbound connections
3. **atom-proxy.ts** (`src/proxy/atom-proxy.ts`) — 63 inbound connections
4. **structure.ts** (`src/structure/structure.ts`) — 50 inbound connections
5. **viewer.ts** (`src/viewer/viewer.ts`) — 49 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **ngl.ts** (`src/ngl.ts`) — 146 outbound dependencies
2. **structure-component.ts** (`src/component/structure-component.ts`) — 38 outbound dependencies
3. **stage.ts** (`src/stage/stage.ts`) — 37 outbound dependencies
4. **structure.ts** (`src/structure/structure.ts`) — 37 outbound dependencies
5. **structure-view.ts** (`src/structure/structure-view.ts`) — 24 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `inflate` **(Many-Argument Workhorses)** (@ `lib/pako_inflate.es6.js`) -> Impact: **461.6** | LOC: 1091
- `EDTSurface` **(Many-Argument Workhorses)** (@ `src/surface/edt-surface.ts`) -> Impact: **435.2** | LOC: 788
- `MarchingCubes` **(Many-Argument Workhorses)** (@ `src/surface/marching-cubes.ts`) -> Impact: **387.8** | LOC: 666
- `getView` **(Compute Cores)** (@ `src/structure/structure.ts`) -> Impact: **342.3** | LOC: 1019
- `_parseChunkOfLines` **(Many-Argument Workhorses)** (@ `src/parser/pdb-parser.ts`) -> Impact: **279.5** | LOC: 430
- `_parseChunkOfLines` **(Many-Argument Workhorses)** (@ `src/parser/kin-parser.ts`) -> Impact: **206.2** | LOC: 365
  * *Intent:* // @vectorlist {mc} color= white master= {mainchain} // { n thr A 1 B13.79 1crnFH} P 17.047, 14.099, 3.625 { n thr A 1 B13.79 1crnFH} L 17.047, 14.099...
- `triangulate` **(Many-Argument Workhorses)** (@ `src/surface/marching-cubes.ts`) -> Impact: **185.8** | LOC: 223
- `_parse` **(I/O & Config Routines)** (@ `src/parser/pdb-parser.ts`) -> Impact: **178.8** | LOC: 617
- `inflate_table` **(Many-Argument Workhorses)** (@ `lib/pako_inflate.es6.js`) -> Impact: **155.6** | LOC: 291
  * *Intent:* // module.exports =
- `parseSele` **(Compute Cores)** (@ `src/selection/selection-parser.ts`) -> Impact: **154.9** | LOC: 468

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/parser` | 37 | 7181.46 | 50.13% | 1.24% |
| `src/surface` | 9 | 4884.46 | 67.9% | 0.0% |
| `lib` | 4 | 4843.87 | 38.71% | 49.89% |
| `src/representation` | 33 | 3758.24 | 37.84% | 2.12% |
| `src/buffer` | 35 | 3199.04 | 32.43% | 6.41% |
| `src/structure` | 8 | 2950.82 | 51.26% | 8.19% |
| `src/math` | 6 | 2188.82 | 57.13% | 7.19% |
| `src/utils` | 15 | 1942.94 | 45.14% | 2.92% |
| `src/viewer` | 7 | 1717.9 | 48.87% | 5.64% |
| `examples/js/ui` | 3 | 1704.02 | 97.13% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `lib/pako_inflate.es6.d.ts` -> **100.0%** Exposure
- `src/geometry/primitive.ts` -> **99.9986%** Exposure
- `src/geometry/helixorient.ts` -> **98.5505%** Exposure
- `src/chemistry/interactions/refine-contacts.ts` -> **82.1184%** Exposure
- `lib/mmtf.es6.d.ts` -> **81.7574%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `lib/mmtf.es6.js` -> **100.0%** Exposure
- `lib/pako_inflate.es6.js` -> **100.0%** Exposure
- `scripts/js/lib/queue.js` -> **100.0%** Exposure
- `src/align/align-utils.ts` -> **100.0%** Exposure
- `src/align/alignment.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `examples/js/ui/ui.js` -> **22** Orphaned Functions | **24** Duplicates
- `src/geometry/primitive.ts` -> **0** Orphaned Functions | **12** Duplicates
- `examples/js/gui.js` -> **0** Orphaned Functions | **6** Duplicates
- `lib/pako_inflate.es6.d.ts` -> **0** Orphaned Functions | **6** Duplicates
- `scripts/js/slimer/gallery.js` -> **5** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `5` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `235` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `lib/pako_inflate.es6.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.257)
- **Top Global Matches:** file_cluster_6: 6.257, file_cluster_4: 9.209, file_cluster_8: 16.42
- **Magnitude:** 3651.48 | **LOC:** 2973 | **CtrlFlow:** 26.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 1.015; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (93.6%), Complexity Load (formerly Cognitive Load) (89.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 81.5789% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `inflate` **(Many-Argument Workhorses)** (Impact: 461.6)
  * `inflate_table` **(Many-Argument Workhorses)** (Impact: 155.6)
    * *Intent:* // module.exports =
  * `inflate_fast` **(Many-Argument Workhorses)** (Impact: 97.4)
    * *Intent:* */ // module.exports =
  * `push` **(Many-Argument Workhorses)** (Impact: 68.3)
    * *Intent:* * We strongly recommend to use `Uint8Array` on input for best speed (output * format is detected aut...
  * `string2buf` **(Compute Cores)** (Impact: 28.1)
    * *Intent:* // convert string to array (typed, when possible)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 812 instances
* *State Mutation (weighted view):* 2554
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 418`, Structural Keywords (return/def/void/export) `structural_boundaries: 345`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`
* *Risk/State:* State Mutation `state_mutation: 930`, Commented-Out Code `dead_code: 94`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.114329
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/surface/edt-surface.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 10.861)
- **Top Global Matches:** file_cluster_3: 10.861, file_cluster_8: 13.725, file_cluster_6: 26.395
- **Magnitude:** 1446.94 | **LOC:** 817 | **CtrlFlow:** 28.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.754; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `EDTSurface` **(Many-Argument Workhorses)** (Impact: 435.2)
  * `fastoneshell` **(Many-Argument Workhorses)** (Impact: 115.2)
  * `fillatom` **(Compute Cores)** (Impact: 37.7)
  * `fillAtomWaals` **(Compute Cores)** (Impact: 35.2)
  * `marchingcubeinit` **(Compute Cores)** (Impact: 32.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 206 instances
* *State Mutation (weighted view):* 656
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 127`, Structural Keywords (return/def/void/export) `structural_boundaries: 134`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 244`, Commented-Out Code `dead_code: 14`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.754
  * `Betweenness (structural):` 0.000933 | `Closeness (structural):` 0.113985
  * `Imports (Out-Degree: 5):` grid, vector-utils, types, surface-utils, volume
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/surface/marching-cubes.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.302)
- **Top Global Matches:** file_cluster_6: 8.302, file_cluster_8: 9.561, file_cluster_4: 16.021
- **Magnitude:** 1396.98 | **LOC:** 986 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 0.971; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.0%), Guard Balance (formerly Safety Score) (80.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 92.3077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MarchingCubes` **(Many-Argument Workhorses)** (Impact: 387.8)
  * `triangulate` **(Many-Argument Workhorses)** (Impact: 185.8)
  * `polygonize` **(Many-Argument Workhorses)** (Impact: 117.5)
  * `mx` **(Many-Argument Workhorses)** (Impact: 34.8)
  * `VIntX` **(Many-Argument Workhorses)** (Impact: 15.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 195 instances
* *State Mutation (weighted view):* 592
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 132`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 202`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.971
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.140213
  * `Imports (Out-Degree: 1):` utils
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/structure/structure.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.133)
- **Top Global Matches:** file_cluster_4: 9.133, file_cluster_12: 11.576, file_cluster_6: 12.443
- **Magnitude:** 1189.18 | **LOC:** 1125 | **CtrlFlow:** 26.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **50** in-repo importer(s); it depends on **37**; blast radius 25.867; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (87.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.0%)
- **Documentation Coverage:** 56.3218% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getView` **(Compute Cores)** (Impact: 342.3)
  * `getBondData` **(Compute Cores)** (Impact: 84.9)
  * `getAtomData` **(Compute Cores)** (Impact: 28.2)
    * *Intent:* //
  * `getAtomSet` **(Compute Cores)** (Impact: 24.2)
    * *Intent:* /** * Get a set of atoms * @param {Boolean|Selection|BitArray} selection - object defining how to * ...
  * `getBoundingBox` **(Compute Cores)** (Impact: 22.5)
    * *Intent:* // /** * Gets the bounding box of the (selected) structure atoms * @param {Selection} [selection] - ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 121 instances
* *State Mutation (weighted view):* 410
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 177`, Structural Keywords (return/def/void/export) `structural_boundaries: 113`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, State Mutation `state_mutation: 168`, TODO / Stub Markers `planned_debt: 25`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 37`
* *Defense:* Documentation Blocks `doc: 22`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 25.867
  * `Betweenness (structural):` 0.040511 | `Closeness (structural):` 0.219133
  * `Imports (Out-Degree: 35):` spatial-hash, globals, array-utils, matrix-utils, principal-axes, atom-proxy, bond-proxy, chain-proxy...
  * `Imported By (In-Degree: 50):` (Excluded from Brief to save tokens)

### `lib/mmtf.es6.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.433)
- **Top Global Matches:** file_cluster_4: 6.433, file_cluster_6: 8.001, file_cluster_15: 12.849
- **Magnitude:** 1188.08 | **LOC:** 1876 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 1.021; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.3%), Complexity Load (formerly Cognitive Load) (49.0%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `traverseMmtf` **(Many-Argument Workhorses)** (Impact: 69.5)
    * *Intent:* /** * Traverse the MMTF structure data. */
  * `decodeMsgpack` **(Compute Cores)** (Impact: 60.5)
    * *Intent:* */ /** * msgpack decode module. */ /** * decode binary encoded MessagePack v5 (http://msgpack.org/) ...
  * `encode$1` **(I/O & Config Routines)** (Impact: 49.2)
    * *Intent:* /** * encode data value (recursively) into binary encoded MessagePack v5 (http://msgpack.org/) */
  * `encodedSize` **(Compute Cores)** (Impact: 48.5)
  * `performDecoding` **(Many-Argument Workhorses)** (Impact: 39.9)
    * *Intent:* */ /** * [performDecoding description] */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 193 instances
* *State Mutation (weighted view):* 592
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 219`, Structural Keywords (return/def/void/export) `structural_boundaries: 311`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 59`
* *Risk/State:* State Mutation `state_mutation: 206`, Commented-Out Code `dead_code: 34`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 50`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.021
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.114955
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `examples/js/gui.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.404)
- **Top Global Matches:** file_cluster_10: 7.404, file_cluster_15: 7.637, file_cluster_4: 8.892
- **Magnitude:** 1135.88 | **LOC:** 2397 | **CtrlFlow:** 7.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.755; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (68.3%), Guard Balance (formerly Safety Score) (62.3%), Concurrency Surface (formerly Concurrency) (51.2%), Connectivity (formerly Api Exposure) (16.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createParameterInput` **(Compute Cores)** (Impact: 38.6)
  * `TrajectoryElementWidget` **(Many-Argument Workhorses)** (Impact: 36.3)
    * *Intent:* // Trajectory
  * `DirectoryListingWidget` **(Many-Argument Workhorses)** (Impact: 35.0)
    * *Intent:* // Listing
  * `SidebarWidget` **(Compute Cores)** (Impact: 30.9)
    * *Intent:* // Sidebar
  * `StageWidget` **(Compute Cores)** (Impact: 29.1)
    * *Intent:* // Stage
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 106 instances
* *Async & Concurrency (weighted view):* 48
* *State Mutation (weighted view):* 487
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 286`, Calls & Signatures With Arguments `args: 203`, Function Declarations `func_start: 78`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 275`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.755
  * `Betweenness (structural):` 9e-06 | `Closeness (structural):` 0.001724
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/viewer/viewer.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.238)
- **Top Global Matches:** file_cluster_16: 7.238, file_cluster_15: 7.712, file_cluster_12: 7.732
- **Magnitude:** 1003.52 | **LOC:** 1410 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **49** in-repo importer(s); it depends on **15**; blast radius 8.128; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.8%), Complexity Load (formerly Cognitive Load) (64.1%)
- **Documentation Coverage:** 82.8125% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onBeforeRender` **(Many-Argument Workhorses)** (Impact: 51.4)
  * `_updateBoundingBox` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `setCamera` **(Compute Cores)** (Impact: 27.5)
  * `constructor` **(Compute Cores)** (Impact: 22.3)
  * `_initRenderer` **(I/O & Config Routines)** (Impact: 20.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 133 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 506
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 153`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 240`, Commented-Out Code `dead_code: 20`, TODO / Stub Markers `planned_debt: 12`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.128
  * `Betweenness (structural):` 0.01779 | `Closeness (structural):` 0.182651
  * `Imports (Out-Degree: 13):` buffer, colormaker, globals, math-utils, BasicLine.frag, BasicLine.vert, Quad.frag, Quad.vert...
  * `Imported By (In-Degree: 49):` (Excluded from Brief to save tokens)

### `src/math/matrix-utils.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.586)
- **Top Global Matches:** file_cluster_15: 7.586, file_cluster_4: 7.624, file_cluster_12: 7.736
- **Magnitude:** 975.1 | **LOC:** 736 | **CtrlFlow:** 13.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **2**; blast radius 3.727; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.7%), Complexity Load (formerly Cognitive Load) (85.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `JacobiSVDImpl` **(Many-Argument Workhorses)** (Impact: 130.4)
  * `svd` **(Many-Argument Workhorses)** (Impact: 36.0)
  * `multiply` **(Many-Argument Workhorses)** (Impact: 9.4)
    * *Intent:* // C = A * B
  * `multiplyAtB` **(Many-Argument Workhorses)** (Impact: 9.4)
    * *Intent:* // C = A' * B
  * `multiplyABt` **(Many-Argument Workhorses)** (Impact: 9.3)
    * *Intent:* // C = A * B'
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 192 instances
* *State Mutation (weighted view):* 650
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 266`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.727
  * `Betweenness (structural):` 0.001606 | `Closeness (structural):` 0.16462
  * `Imports (Out-Degree: 2):` types, vector-utils
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `src/parser/pdb-parser.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.489)
- **Top Global Matches:** file_cluster_8: 11.489, file_cluster_3: 14.048, file_cluster_6: 23.612
- **Magnitude:** 973.64 | **LOC:** 741 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **13**; blast radius 2.753; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.4%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parseChunkOfLines` **(Many-Argument Workhorses)** (Impact: 279.5)
  * `_parse` **(I/O & Config Routines)** (Impact: 178.8)
  * `getModresId` **(Compute Cores)** (Impact: 10.3)
  * `constructor` **(Generic / Templated Code)** (Impact: 5.6)
    * *Intent:* /** * Create a pdb parser * @param {Streamer} streamer - streamer object * @param {Object} params - ...
  * `type` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 151 instances
* *State Mutation (weighted view):* 482
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 128`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 180`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 13`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.753
  * `Betweenness (structural):` 0.00649 | `Closeness (structural):` 0.146409
  * `Imports (Out-Degree: 11):` globals, ngl, streamer, entity, structure-constants, structure-utils, assembly, unitcell...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/structure/structure-utils.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.94)
- **Top Global Matches:** file_cluster_6: 5.94, file_cluster_4: 10.799, file_cluster_8: 14.881
- **Magnitude:** 930.28 | **LOC:** 1112 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **12**; blast radius 8.116; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.6%), Complexity Load (formerly Cognitive Load) (68.2%)
- **Documentation Coverage:** 89.7436% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assignSecondaryStructure` **(Many-Argument Workhorses)** (Impact: 70.6)
  * `calculateBondsBetween` **(Many-Argument Workhorses)** (Impact: 48.0)
  * `calculateChainnames` **(Many-Argument Workhorses)** (Impact: 44.3)
    * *Intent:* /** * When no chain names are set for the given structure, calculates * chains based on: * - polymer...
  * `calculateBondsWithin` **(Many-Argument Workhorses)** (Impact: 42.0)
  * `compareModelChainResno` **(Compute Cores)** (Impact: 23.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 127 instances
* *State Mutation (weighted view):* 440
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 164`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 186`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.116
  * `Betweenness (structural):` 0.006198 | `Closeness (structural):` 0.171564
  * `Imports (Out-Degree: 10):` helixbundle, kdtree, globals, polymer, residue-proxy, structure, structure-builder, assembly...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `src/parser/kin-parser.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.498)
- **Top Global Matches:** file_cluster_6: 6.498, file_cluster_4: 11.135, file_cluster_8: 15.139
- **Magnitude:** 910.74 | **LOC:** 794 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 1.092; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.2%), Guard Balance (formerly Safety Score) (81.5%), Connectivity (formerly Api Exposure) (29.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parseChunkOfLines` **(Many-Argument Workhorses)** (Impact: 206.2)
    * *Intent:* // @vectorlist {mc} color= white master= {mainchain} // { n thr A 1 B13.79 1crnFH} P 17.047, 14.099,...
  * `_parse` **(I/O & Config Routines)** (Impact: 119.1)
  * `hsvToRgb` **(Compute Cores)** (Impact: 17.0)
  * `parseListDef` **(Compute Cores)** (Impact: 15.8)
  * `parseGroup` **(Compute Cores)** (Impact: 12.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 145 instances
* *State Mutation (weighted view):* 480
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 143`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 190`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.092
  * `Betweenness (structural):` 0.001069 | `Closeness (structural):` 0.144757
  * `Imports (Out-Degree: 2):` globals, parser, three
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/parser/cif-parser.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 14.205)
- **Top Global Matches:** file_cluster_8: 14.205, file_cluster_6: 16.438, file_cluster_4: 23.134
- **Magnitude:** 903.1 | **LOC:** 1149 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **15**; blast radius 1.259; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.7%), Guard Balance (formerly Safety Score) (83.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parse` **(I/O & Config Routines)** (Impact: 104.7)
  * `processSymmetry` **(Many-Argument Workhorses)** (Impact: 81.1)
  * `processSecondaryStructure` **(Many-Argument Workhorses)** (Impact: 75.5)
  * `processConnections` **(Many-Argument Workhorses)** (Impact: 58.4)
  * `parseCore` **(Many-Argument Workhorses)** (Impact: 34.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 129 instances
* *State Mutation (weighted view):* 458
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 197`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 133`, State Mutation `state_mutation: 200`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.259
  * `Betweenness (structural):` 0.002211 | `Closeness (structural):` 0.144757
  * `Imports (Out-Degree: 13):` globals, ngl, selection, chemcomp-map, entity, structure-builder, structure-utils, assembly...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `examples/js/ui/ui.extra.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.553)
- **Top Global Matches:** file_cluster_15: 7.553, file_cluster_10: 8.151, file_cluster_11: 8.746
- **Magnitude:** 873.22 | **LOC:** 1137 | **CtrlFlow:** 9.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.755; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (98.5%), Guard Balance (formerly Safety Score) (77.1%), Connectivity (formerly Api Exposure) (51.4%), Concurrency Surface (formerly Concurrency) (34.9%)
- **Documentation Coverage:** 98.4496% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `VirtualTable` **(Many-Argument Workhorses)** (Impact: 71.8)
    * *Intent:* // Virtual Table
  * `VirtualList` **(Many-Argument Workhorses)** (Impact: 41.4)
    * *Intent:* // Virtual List
  * `generatorFn` **(Callbacks & Closures)** (Impact: 18.3)
    * *Intent:* // list
  * `PopupMenu` **(Many-Argument Workhorses)** (Impact: 17.8)
    * *Intent:* // Popup Menu (requires Tether)
  * `setCollapsed` **(Compute Cores)** (Impact: 10.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 94 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 472
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 74`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 284`, Commented-Out Code `dead_code: 3`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 2`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.755
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001724
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/math/array-utils.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.06)
- **Top Global Matches:** file_cluster_4: 6.06, file_cluster_15: 9.394, file_cluster_12: 10.149
- **Magnitude:** 733.26 | **LOC:** 530 | **CtrlFlow:** 26.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **29** in-repo importer(s); it depends on **3**; blast radius 8.99; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (87.2%), Guard Balance (formerly Safety Score) (86.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 96.3636% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `quicksortIP` **(Many-Argument Workhorses)** (Impact: 71.0)
    * *Intent:* * Complexity: http://bigocheatsheet.com/ see Quicksort * * @example * points: [x, y, z, x, y, z, x, ...
  * `quicksortCmp` **(Many-Argument Workhorses)** (Impact: 60.2)
  * `quickselectCmp` **(Many-Argument Workhorses)** (Impact: 38.8)
  * `circularMean` **(Many-Argument Workhorses)** (Impact: 19.0)
  * `serialBlockArray` **(Many-Argument Workhorses)** (Impact: 11.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 124 instances
* *State Mutation (weighted view):* 381
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 93`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 133`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 8.99
  * `Betweenness (structural):` 0.004327 | `Closeness (structural):` 0.203119
  * `Imports (Out-Degree: 2):` types, math-constants, three
  * `Imported By (In-Degree: 29):` (Excluded from Brief to save tokens)

### `examples/js/ui/ui.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.831)
- **Top Global Matches:** file_cluster_10: 7.831, file_cluster_15: 8.137, file_cluster_11: 8.586
- **Magnitude:** 702.8 | **LOC:** 1038 | **CtrlFlow:** 7.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.755; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (98.2%), Guard Balance (formerly Safety Score) (78.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Number` **(Callbacks & Closures)** (Impact: 14.9)
    * *Intent:* // Number
  * `Integer` **(Callbacks & Closures)** (Impact: 13.5)
    * *Intent:* // Integer
  * `FancySelect` **(I/O & Config Routines)** (Impact: 12.5)
    * *Intent:* // FancySelect
  * `setValue` **(Compute Cores)** (Impact: 11.3)
  * `createOption` **(Compute Cores)** (Impact: 6.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 93 instances
* *State Mutation (weighted view):* 444
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 160`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 90`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 258`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 24`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.755
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001724
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/buffer/buffer.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.838)
- **Top Global Matches:** file_cluster_4: 7.838, file_cluster_12: 9.922, file_cluster_7: 11.807
- **Magnitude:** 641.78 | **LOC:** 878 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **42** in-repo importer(s); it depends on **7**; blast radius 10.779; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.5%), Connectivity (formerly Api Exposure) (75.0%)
- **Documentation Coverage:** 75.5102% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setParameters` **(Compute Cores)** (Impact: 29.9)
    * *Intent:* /** * Set buffer parameters * @param {BufferParameters} params - buffer parameters object * @return ...
  * `setUniforms` **(Compute Cores)** (Impact: 29.0)
  * `makeWireframeIndex` **(I/O & Config Routines)** (Impact: 25.9)
  * `setAttributes` **(Compute Cores)** (Impact: 20.7)
    * *Intent:* /** * Sets buffer attributes * @param {Object} data - An object where the keys are the attribute nam...
  * `getDefines` **(Compute Cores)** (Impact: 18.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 98 instances
* *State Mutation (weighted view):* 337
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 142`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 141`, TODO / Stub Markers `planned_debt: 8`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.779
  * `Betweenness (structural):` 0.022703 | `Closeness (structural):` 0.155415
  * `Imports (Out-Degree: 6):` globals, array-utils, shader-utils, types, utils, picker, three
  * `Imported By (In-Degree: 42):` (Excluded from Brief to save tokens)

### `src/surface/av-surface.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.965)
- **Top Global Matches:** file_cluster_4: 6.965, file_cluster_12: 9.286, file_cluster_15: 9.301
- **Magnitude:** 593.12 | **LOC:** 629 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 0.754; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.1%)
- **Documentation Coverage:** 95.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AVSurface` **(Many-Argument Workhorses)** (Impact: 134.0)
  * `makeAVHash` **(Many-Argument Workhorses)** (Impact: 43.4)
  * `obscured` **(Many-Argument Workhorses)** (Impact: 26.1)
  * `projectTorus` **(Many-Argument Workhorses)** (Impact: 22.2)
  * `init` **(Many-Argument Workhorses)** (Impact: 19.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 83 instances
* *State Mutation (weighted view):* 263
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 157`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 97`, Commented-Out Code `dead_code: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.754
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.113985
  * `Imports (Out-Degree: 6):` array-utils, vector-utils, types, utils, surface-utils, volume
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/utils.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.725)
- **Top Global Matches:** file_cluster_5: 8.725, file_cluster_12: 9.258, file_cluster_7: 9.507
- **Magnitude:** 569.96 | **LOC:** 577 | **CtrlFlow:** 30.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **113** in-repo importer(s); it depends on **1**; blast radius 69.643; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.9%)
- **Documentation Coverage:** 96.2264% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deepEqual` **(Compute Cores)** (Impact: 42.0)
  * `throttle` **(Many-Argument Workhorses)** (Impact: 31.9)
  * `download` **(Compute Cores)** (Impact: 30.4)
  * `getTypedArray` **(Compute Cores)** (Impact: 18.3)
  * `uint8ToLines` **(Many-Argument Workhorses)** (Impact: 15.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 46 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 151
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 121`, Structural Keywords (return/def/void/export) `structural_boundaries: 157`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, State Mutation `state_mutation: 59`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 42`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 69.643
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.307365
  * `Imports (Out-Degree: 0):` three
  * `Imported By (In-Degree: 113):` (Excluded from Brief to save tokens)

### `src/selection/selection-test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 10.416)
- **Top Global Matches:** file_cluster_3: 10.416, file_cluster_8: 17.481, file_cluster_6: 29.866
- **Magnitude:** 561.9 | **LOC:** 377 | **CtrlFlow:** 84.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 3.8; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.8%), Complexity Load (formerly Cognitive Load) (54.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `atomTestFn` **(Compute Cores)** (Impact: 140.0)
  * `residueTestFn` **(Compute Cores)** (Impact: 101.2)
  * `makeTest` **(Compute Cores)** (Impact: 71.3)
  * `test` **(Compute Cores)** (Impact: 49.3)
    * *Intent:* // ( x and y ) can short circuit on false // ( x or y ) can short circuit on true // not ( x and y )
  * `chainTestFn` **(Compute Cores)** (Impact: 32.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 173`, Structural Keywords (return/def/void/export) `structural_boundaries: 149`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 16`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.8
  * `Betweenness (structural):` 0.001964 | `Closeness (structural):` 0.149293
  * `Imports (Out-Degree: 6):` atom-proxy, chain-proxy, model-proxy, residue-proxy, utils, selection-constants
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/geometry/spline.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.313)
- **Top Global Matches:** file_cluster_5: 7.313, file_cluster_12: 7.551, file_cluster_7: 9.407
- **Magnitude:** 550.9 | **LOC:** 667 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **10**; blast radius 0.963; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.6%), Complexity Load (formerly Cognitive Load) (68.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getNormalDir` **(Many-Argument Workhorses)** (Impact: 43.8)
  * `constructor` **(Compute Cores)** (Impact: 18.2)
  * `getAtomIterator` **(Compute Cores)** (Impact: 13.4)
  * `interpolateNormalDir` **(Many-Argument Workhorses)** (Impact: 12.1)
  * `interpolateTangent` **(Stateful Encapsulated Methods)** (Impact: 11.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 79 instances
* *State Mutation (weighted view):* 269
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 111`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.963
  * `Betweenness (structural):` 0.000114 | `Closeness (structural):` 0.116861
  * `Imports (Out-Degree: 10):` colormaker, globals, array-utils, math-utils, atom-proxy, polymer, types, picker...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/parser/ply-parser.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.332)
- **Top Global Matches:** file_cluster_4: 5.332, file_cluster_6: 10.21, file_cluster_15: 10.759
- **Magnitude:** 525.82 | **LOC:** 899 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 0.806; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.5%)
- **Documentation Coverage:** 97.2973% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleElement` **(Many-Argument Workhorses)** (Impact: 55.5)
  * `getBinaryReader` **(Compute Cores)** (Impact: 41.1)
  * `parseASCIINumber` **(Compute Cores)** (Impact: 31.8)
  * `parseHeader` **(Many-Argument Workhorses)** (Impact: 29.2)
  * `postProcess` **(I/O & Config Routines)** (Impact: 18.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 62 instances
* *State Mutation (weighted view):* 196
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 115`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 72`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.806
  * `Betweenness (structural):` 0.000459 | `Closeness (structural):` 0.144256
  * `Imports (Out-Degree: 2):` globals, surface-parser, three
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/store/residue-type.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.992)
- **Top Global Matches:** file_cluster_4: 6.992, file_cluster_12: 7.702, file_cluster_15: 9.043
- **Magnitude:** 512.4 | **LOC:** 752 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 3.222; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.0%), Guard Balance (formerly Safety Score) (68.1%)
- **Documentation Coverage:** 88.2353% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addRing` **(Many-Argument Workhorses)** (Impact: 35.2)
    * *Intent:* // /** * Ring finding code below adapted from MolQL * Copyright (c) 2017 MolQL contributors, license...
  * `assignBondReferenceAtomIndices` **(I/O & Config Routines)** (Impact: 21.1)
    * *Intent:* /** * For bonds with order > 1, pick a reference atom * @return {undefined} */
  * `getBackboneType` **(Compute Cores)** (Impact: 19.2)
  * `constructor` **(Many-Argument Workhorses)** (Impact: 15.3)
    * *Intent:* /** * @param {Structure} structure - the structure object * @param {String} resname - name of the re...
  * `getMoleculeType` **(Compute Cores)** (Impact: 13.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 64 instances
* *State Mutation (weighted view):* 209
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 121`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 81`, TODO / Stub Markers `planned_debt: 10`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.222
  * `Betweenness (structural):` 0.000254 | `Closeness (structural):` 0.149695
  * `Imports (Out-Degree: 7):` matrix-utils, principal-axes, atom-proxy, residue-proxy, structure, structure-constants, structure-utils, utils
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/stage/stage.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.215)
- **Top Global Matches:** file_cluster_12: 8.215, file_cluster_4: 8.967, file_cluster_5: 10.002
- **Magnitude:** 455.78 | **LOC:** 958 | **CtrlFlow:** 16.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **26** in-repo importer(s); it depends on **37**; blast radius 8.222; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (75.8%), Guard Balance (formerly Safety Score) (63.3%)
- **Documentation Coverage:** 39.0625% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `toggleFullscreen` **(Compute Cores)** (Impact: 47.6)
    * *Intent:* /** * Toggle fullscreen * @param {Element} [element] - document element to put into fullscreen, * de...
  * `defaultFileRepresentation` **(I/O & Config Routines)** (Impact: 44.3)
    * *Intent:* /** * Create default representations for the given component * @param {StructureComponent|SurfaceCom...
  * `setParameters` **(Compute Cores)** (Impact: 11.3)
    * *Intent:* /** * Set stage parameters */
  * `loadFile` **(Generic / Templated Code)** (Impact: 8.9)
    * *Intent:* * * @example * // load from URL and add a 'ball+stick' representation with double/triple bonds * sta...
  * `setSize` **(State Mutators)** (Impact: 7.4)
    * *Intent:* /** * Set width and height * @param {String} width - CSS width value * @param {String} height - CSS ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 46 instances
* *Async & Concurrency (weighted view):* 14
* *State Mutation (weighted view):* 158
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 66`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 29`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.222
  * `Betweenness (structural):` 0.032582 | `Closeness (structural):` 0.156436
  * `Imports (Out-Degree: 36):` animation, component, component-collection, representation-collection, representation-element, structure-component, surface-component, volume-component...
  * `Imported By (In-Degree: 26):` (Excluded from Brief to save tokens)

### `src/trajectory/trajectory.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.438)
- **Top Global Matches:** file_cluster_15: 6.438, file_cluster_12: 7.344, file_cluster_10: 7.776
- **Magnitude:** 447.72 | **LOC:** 626 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **11**; blast radius 2.457; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.8%), Connectivity (formerly Api Exposure) (47.9%)
- **Documentation Coverage:** 54.5455% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setFrameInterpolated` **(Many-Argument Workhorses)** (Impact: 32.3)
    * *Intent:* /** * Interpolated and set trajectory to frame indices * @param {Integer} i - the frame index * @par...
  * `_process` **(Many-Argument Workhorses)** (Impact: 21.5)
  * `removePbc` **(Compute Cores)** (Impact: 20.6)
  * `loadFrame` **(Callbacks & Closures)** (Impact: 16.6)
    * *Intent:* /** * Load frame index * @param {Integer|Integer[]} i - the frame index * @param {Function} callback...
  * `setParameters` **(Compute Cores)** (Impact: 15.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 198
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 88`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 11`
* *Defense:* Documentation Blocks `doc: 15`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.457
  * `Betweenness (structural):` 0.002925 | `Closeness (structural):` 0.120928
  * `Imports (Out-Degree: 10):` superposition, globals, array-utils, math-utils, atom-proxy, selection, structure, types...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `src/parser/sdf-parser.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.148)
- **Top Global Matches:** file_cluster_3: 7.148, file_cluster_8: 20.663, file_cluster_6: 33.451
- **Magnitude:** 440.06 | **LOC:** 246 | **CtrlFlow:** 35.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 1.235; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parseChunkOfLines` **(Many-Argument Workhorses)** (Impact: 136.1)
  * `_parse` **(I/O & Config Routines)** (Impact: 77.0)
  * `type` **(Interface Declarations)** (Impact: 1.1)
  * `_postProcess` **(State Mutators)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 71 instances
* *State Mutation (weighted view):* 217
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 75`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.235
  * `Betweenness (structural):` 0.001138 | `Closeness (structural):` 0.145135
  * `Imports (Out-Degree: 3):` globals, structure-utils, structure-parser
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `src/representation/slice-representation.ts` (TYPESCRIPT) | Magnitude: 37.62 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 125), Structural Keywords (return/def/void/export) (structural_boundaries: 24), State Mutation (state_mutation: 17), Private Scope (private/static/_name) (encapsulation: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `examples/scripts/test/xray.js` (JAVASCRIPT) | Magnitude: 18.76 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Calls & Signatures With Arguments (args: 3), Async & Concurrency (concurrency: 3), Closures & Lambdas (closures: 3)
- `examples/scripts/color/volume-esp.js` (JAVASCRIPT) | Magnitude: 17.44 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Variable Declarations (core_var_decl: 3), camelCase Names (design_camel_case: 3)
- `examples/scripts/showcase/norovirus.js` (JAVASCRIPT) | Magnitude: 17.5 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Calls & Signatures With Arguments (args: 2), Async & Concurrency (concurrency: 2), Closures & Lambdas (closures: 2)
- `examples/embedded.html` (HTML) | Magnitude: 35.24 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/stage/key-behavior.ts` (TYPESCRIPT) | Magnitude: 31.3 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), State Mutation (state_mutation: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 6)
- `src/chemistry/interactions/refine-contacts.ts` (TYPESCRIPT) | Magnitude: 220.2 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 179), Structural Keywords (return/def/void/export) (structural_boundaries: 69), Variable Declarations (core_var_decl: 40), Branches & Conditionals (branch: 33)
- `src/worker/worker.ts` (TYPESCRIPT) | Magnitude: 115.2 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), State Mutation (state_mutation: 18), Branches & Conditionals (branch: 14), Variable Declarations (core_var_decl: 7)
- `src/component/annotation.ts` (TYPESCRIPT) | Magnitude: 78.0 | Delta: **0.122** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 105), State Mutation (state_mutation: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Branches & Conditionals (branch: 12)
- `src/representation/axes-representation.ts` (TYPESCRIPT) | Magnitude: 84.84 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 196), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Variable Declarations (core_var_decl: 26), State Mutation (state_mutation: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `src/color/structuredata-colormaker.ts` (TYPESCRIPT) | Magnitude: 41.6 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Branches & Conditionals (branch: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 11), State Mutation (state_mutation: 6)
- `examples/test.html` (HTML) | Magnitude: 89.72 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7)
- `src/color/chainindex-colormaker.ts` (TYPESCRIPT) | Magnitude: 18.46 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 9), State Mutation (state_mutation: 4), Imports & Includes (import: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/buffer/image-buffer.ts` (TYPESCRIPT) | Magnitude: 117.72 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 110), State Mutation (state_mutation: 38), Variable Declarations (core_var_decl: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 19)
- `src/datasource/rcsb-datasource.ts` (TYPESCRIPT) | Magnitude: 26.82 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Branches & Conditionals (branch: 8), Variable Declarations (core_var_decl: 6)
- `src/color/element-colormaker.ts` (TYPESCRIPT) | Magnitude: 17.66 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 132), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 4), Branches & Conditionals (branch: 3)
- `src/representation/dihedral-histogram-representation.ts` (TYPESCRIPT) | Magnitude: 166.54 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 383), Structural Keywords (return/def/void/export) (structural_boundaries: 68), Variable Declarations (core_var_decl: 67), camelCase Names (design_camel_case: 39)
- `src/math/matrix-utils.ts` (TYPESCRIPT) | Magnitude: 975.1 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 562), Variable Declarations (core_var_decl: 272), State Mutation (state_mutation: 266), snake_case Names (design_snake_case: 226)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/stage/animation-behavior.ts` (TYPESCRIPT) | Magnitude: 10.8 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 4), Calls & Signatures With Arguments (args: 3)
- `src/ngl.ts` (TYPESCRIPT) | Magnitude: 33.24 | Delta: **0.147** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 154), Imports & Includes (import: 153), Space Indentation (indent_spaces: 104), Public / Exported Surface (api: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `examples/scripts/representation/molecularsurface.js` (JAVASCRIPT) | Magnitude: 16.26 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Calls & Signatures With Arguments (args: 1), Async & Concurrency (concurrency: 1), Closures & Lambdas (closures: 1)
- `examples/scripts/test/pdbDaminoacids.js` (JAVASCRIPT) | Magnitude: 16.26 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Calls & Signatures With Arguments (args: 1), Async & Concurrency (concurrency: 1), Closures & Lambdas (closures: 1)
- `examples/scripts/test/matrix.js` (JAVASCRIPT) | Magnitude: 17.8 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `src/stage/mouse-behavior.ts` (TYPESCRIPT) | Magnitude: 27.64 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), State Mutation (state_mutation: 10), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 8)
- `src/utils/gzip-decompressor.ts` (TYPESCRIPT) | Magnitude: 13.9 | Delta: **0.131** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), State Mutation (state_mutation: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Variable Declarations (core_var_decl: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/representation/dihedral-representation.ts` (TYPESCRIPT) | Magnitude: 202.88 | Delta: **0.144** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 349), Variable Declarations (core_var_decl: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 39), State Mutation (state_mutation: 39)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `src/loader/loader.ts` (TYPESCRIPT) | Magnitude: 27.4 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Documentation Blocks (doc: 5), Imports & Includes (import: 5)
- `src/representation/cartoon-representation.ts` (TYPESCRIPT) | Magnitude: 135.2 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 148), Structural Keywords (return/def/void/export) (structural_boundaries: 46), State Mutation (state_mutation: 30), Branches & Conditionals (branch: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `src/datasource/pdbe-datasource.ts` (TYPESCRIPT) | Magnitude: 43.38 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Branches & Conditionals (branch: 11), Variable Declarations (core_var_decl: 10)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/representation/measurement-representation.ts` -> **Severity: 7.503** (Bridge: 0.0754 * Flux: 99.4923%)
- `src/globals.ts` -> **Severity: 5.739** (Bridge: 0.0854 * Flux: 67.192%)
- `src/utils/picker.ts` -> **Severity: 5.07** (Bridge: 0.0513 * Flux: 98.9128%)
- `src/structure/structure.ts` -> **Severity: 4.051** (Bridge: 0.0405 * Flux: 100.0%)
- `src/stage/stage.ts` -> **Severity: 3.256** (Bridge: 0.0326 * Flux: 99.9442%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/utils.ts` -> **Severity: 22.735** (Embedded: 0.3074 * Error Risk: 73.9689%)
- `src/globals.ts` -> **Severity: 18.494** (Embedded: 0.327 * Error Risk: 56.5599%)
- `src/math/array-utils.ts` -> **Severity: 17.658** (Embedded: 0.2031 * Error Risk: 86.9336%)
- `src/structure/structure.ts` -> **Severity: 16.881** (Embedded: 0.2191 * Error Risk: 77.0333%)
- `src/math/matrix-utils.ts` -> **Severity: 14.603** (Embedded: 0.1646 * Error Risk: 88.7094%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/utils.ts` -> **Severity: 6701.495** (Blast Radius: 69.643 * Doc Risk: 96.2264%)
- `src/globals.ts` -> **Severity: 3256.328** (Blast Radius: 50.654 * Doc Risk: 64.2857%)
- `src/structure/structure.ts` -> **Severity: 1456.876** (Blast Radius: 25.867 * Doc Risk: 56.3218%)
- `src/streamer/streamer.ts` -> **Severity: 1411.7** (Blast Radius: 14.117 * Doc Risk: 100.0%)
- `src/utils/registry.ts` -> **Severity: 1351.088** (Blast Radius: 15.441 * Doc Risk: 87.5%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 81 literal sites + 2 sites through wrappers = 83

- `log` (function, debug_prints, primitive): 1 call sites in 1 files -- `src/stage/stage.ts`
- `onError` (function, debug_prints, primitive): 1 call sites in 1 files -- `scripts/js/slimer/gallery.js`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 10029 call pairs -- scoped 34.5%, unique 0.0%, ambiguous 23.5%, external 42.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 6983 | 44.9% | 0.0% | 16.2% | 38.9% |
| javascript | 2891 | 10.9% | 0.0% | 42.3% | 46.9% |
| html | 108 | 7.4% | 0.0% | 0.0% | 92.6% |
| python | 34 | 8.8% | 0.0% | 0.0% | 91.2% |
| shell | 13 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 336 source files by call graph, 0 headers by include count, 245 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/animation/animation.ts` | 181 | 38 | 28 |
| `src/stage/stage.ts` | 164 (+1 possible) | 40 | 35 |
| `src/utils.ts` | 112 | 151 | 123 |
| `src/structure/structure.ts` | 60 (+11 possible) | 92 | 75 |
| `src/utils/bitarray.ts` | 33 (+3 possible) | 43 | 28 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| three | 102 | 102 | 0 |
| signals | 18 | 18 | 0 |
| sprintf-js | 3 | 3 | 0 |
| argparse | 2 | 2 | 0 |
| molstar | 2 | 2 | 0 |
| performance-now | 2 | 2 | 0 |
| @rollup/plugin-commonjs | 1 | 1 | 0 |
| @rollup/plugin-json | 1 | 1 | 0 |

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
