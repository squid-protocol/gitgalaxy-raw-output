# ARCHITECTURAL_BRIEF: Chart.js
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/chartjs/Chart.js.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1050 analyzed artifact(s), 69037 LOC.
- **Load-bearing artifact:** `docs/general/data-structures.md` -- 56 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `docs/getting-started/usage.md` -- pulls in 24 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/core/core.scale.js` at magnitude 1408.52 (structural weight, not risk).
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
| Total Artifacts | 1750 |
| Analyzed Artifacts (Scanned) | 1050 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 700 |
| Total LOC | 69037 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 60.0% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5845 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.351 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 9.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.0428 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 19 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 653 | 55862 | 62.2% |
| JSON | 146 | 6970 | 13.9% |
| MARKDOWN | 142 | 0 | 13.5% |
| TYPESCRIPT | 84 | 5716 | 8.0% |
| YAML | 10 | 372 | 1.0% |
| PLAINTEXT | 9 | 0 | 0.9% |
| SHELL | 4 | 76 | 0.4% |
| HTML | 2 | 41 | 0.2% |

## 4.1 SOURCE ENCODINGS
All 1050 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 43%, Data / Markup / Trivial 32%, Parameter Forwarders Files 6%, Compute Cores Files 6%, State Mutators Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 899 | 85.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 151 | 14.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 700*

**Composition by Extension & Reason:**
- `.png`: 679x Excluded (Explicitly Denied Extension: '.png')
- `.yml`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 45 exceeds 500 chars), 1x Excluded (Saturation: Line 31 exceeds 500 chars)
- `no_extension`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ts`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')
- `.svg`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.styl`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.drawio`: 1x Excluded (Unsupported Extension: '.drawio')
- `.md`: 1x Excluded (Machine-Generated Source Code Signature: 16 LOC)
- `.yaml`: 1x Excluded (Massive Static Asset Blob: 17244 LOC)
- `.js`: 1x Excluded (Saturation: Line 1 exceeds 500 chars)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 75.7 | 4.2 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 91.2 | 38.3 | 50.7 | 50.7 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 0.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.1 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 89.8 | 6.5 | 3.5 | 3.5 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 8.1 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 33.5 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 26.1 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 33 | 15 | 0 | `src/helpers/helpers.dom.ts` |
| cleanup | 45 | 16 | 0 | `test/specs/core.controller.tests.js` |
| guards | 94 | 24 | 0 | `src/types/index.d.ts` |
| danger | 106 | 39 | 0 | `scripts/deploy-docs.sh` |
| concurrency | 237 | 35 | 0 | `test/specs/plugin.tooltip.tests.js` |
| connectivity | 1446 | 635 | 1 | `src/types/index.d.ts` |
| io | 14 | 3 | 0 | `test/types/autogen.js` |
| crypto | 0 | 0 | 0 | - |
| ipc | 4 | 2 | 0 | `test/BasicChartWebWorker.js` |
| time | 20 | 11 | 0 | `src/core/core.animator.js` |
| serialization | 10 | 7 | 0 | `src/helpers/helpers.segment.js` |
| regex | 20 | 10 | 0 | `rollup.config.js` |
| events | 13 | 9 | 0 | `src/core/core.controller.js` |
| tests | 4081 | 58 | 0 | `test/specs/core.controller.tests.js` |
| docs | 1100 | 78 | 0 | `src/types/index.d.ts` |
| debt | 147 | 47 | 0 | `src/types/index.d.ts` |
| mutation | 9499 | 718 | 13 | `src/core/core.scale.js` |
| dead_code | 336 | 125 | 1 | `src/types/index.d.ts` |
| credential | 2 | 2 | 0 | `test/specs/helpers.color.tests.js` |
| threat | 1 | 1 | 0 | `test/fixtures/core.scale/label-offset-vertical-axes.json` |
| ml_ai | 124 | 10 | 0 | `src/helpers/helpers.canvas.ts` |
| ui | 22 | 9 | 0 | `test/specs/platform.dom.tests.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `test/types/autogen.js` (Hits: 6)
- `scripts/deploy-docs.sh` (Hits: 5)
- `scripts/sample-redirect-template.html` (Hits: 3)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **data-structures.md** (`docs/general/data-structures.md`) — 56 inbound connections
2. **line.md** (`docs/charts/line.md`) — 49 inbound connections
3. **types.ts** (`src/types.ts`) — 45 inbound connections
4. **index.d.ts** (`src/types/index.d.ts`) — 43 inbound connections
5. **helpers.core.ts** (`src/helpers/helpers.core.ts`) — 41 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **usage.md** (`docs/getting-started/usage.md`) — 24 outbound dependencies
2. **index.umd.ts** (`src/index.umd.ts`) — 18 outbound dependencies
3. **index.ts** (`src/helpers/index.ts`) — 16 outbound dependencies
4. **index.ts** (`src/core/index.ts`) — 14 outbound dependencies
5. **integration.md** (`docs/getting-started/integration.md`) — 13 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `drawPointLegend` **(Many-Argument Workhorses)** (@ `src/helpers/helpers.canvas.ts`) -> Impact: **100.2** | LOC: 142
  * *Intent:* // eslint-disable-next-line complexity
- `_computeLabelItems` **(Compute Cores)** (@ `src/core/core.scale.js`) -> Impact: **96.8** | LOC: 183
  * *Intent:* /** */
- `generateTicks` **(Many-Argument Workhorses)** (@ `src/scales/scale.linearbase.js`) -> Impact: **75.3** | LOC: 121
  * *Intent:* * * 2. If generationOptions.min, generationOptions.max, and generationOptions.count is defined * spacing = (max - min) / count * Ticks are generated a...
- `_longestText` **(Many-Argument Workhorses)** (@ `src/helpers/helpers.canvas.ts`) -> Impact: **49.6** | LOC: 52
  * *Intent:* /** * @private */ // eslint-disable-next-line complexity
- `updateElements` **(Many-Argument Workhorses)** (@ `src/controllers/controller.line.js`) -> Impact: **47.0** | LOC: 45
- `drawBorder` **(Many-Argument Workhorses)** (@ `src/elements/element.arc.ts`) -> Impact: **44.1** | LOC: 50
- `_computeGridLineItems` **(Compute Cores)** (@ `src/core/core.scale.js`) -> Impact: **43.3** | LOC: 130
  * *Intent:* /** */
- `updateElements` **(Many-Argument Workhorses)** (@ `src/controllers/controller.scatter.js`) -> Impact: **42.3** | LOC: 41
- `_getYAxisLabelAlignment` **(Compute Cores)** (@ `src/core/core.scale.js`) -> Impact: **38.7** | LOC: 67
- `_calculatePadding` **(Many-Argument Workhorses)** (@ `src/core/core.scale.js`) -> Impact: **38.2** | LOC: 49

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/core` | 21 | 4776.6 | 29.52% | 1.02% |
| `src/helpers` | 18 | 2835.45 | 29.07% | 1.59% |
| `test/specs` | 54 | 2487.98 | 2.31% | 0.0% |
| `src/plugins` | 7 | 1863.86 | 39.39% | 3.7% |
| `src/scales` | 8 | 1543.72 | 36.88% | 0.0% |
| `src/controllers` | 9 | 1357.68 | 29.18% | 0.0% |
| `src/elements` | 5 | 786.66 | 30.06% | 0.0% |
| `src/plugins/plugin.filler` | 8 | 608.94 | 39.27% | 2.28% |
| `docs/scripts` | 7 | 254.42 | 27.85% | 0.0% |
| `src/platform` | 4 | 253.46 | 9.24% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/types/animation.d.ts` -> **100.0%** Exposure
- `src/types/index.d.ts` -> **99.9968%** Exposure
- `src/types/layout.d.ts` -> **99.9447%** Exposure
- `rollup.config.js` -> **92.4142%** Exposure
- `karma.conf.cjs` -> **63.9633%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `docs/scripts/analyzer.js` -> **100.0%** Exposure
- `docs/scripts/log2.js` -> **100.0%** Exposure
- `src/controllers/controller.bar.js` -> **100.0%** Exposure
- `src/controllers/controller.line.js` -> **100.0%** Exposure
- `src/core/core.animation.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/types/index.d.ts` -> **157** Orphaned Functions | **22** Duplicates
- `src/types/animation.d.ts` -> **11** Orphaned Functions | **0** Duplicates
- `test/specs/plugin.tooltip.tests.js` -> **3** Orphaned Functions | **6** Duplicates
- `test/specs/scale.radialLinear.tests.js` -> **0** Orphaned Functions | **8** Duplicates
- `test/specs/core.plugin.tests.js` -> **3** Orphaned Functions | **4** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `90` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/core/core.scale.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.099)
- **Top Global Matches:** file_cluster_4: 7.099, file_cluster_15: 8.515, file_cluster_12: 9.403
- **Magnitude:** 1408.52 | **LOC:** 1713 | **CtrlFlow:** 24.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **7**; blast radius 2.823; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.6%), Connectivity (formerly Api Exposure) (57.0%)
- **Documentation Coverage:** 40.566% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_computeLabelItems` **(Compute Cores)** (Impact: 96.8)
    * *Intent:* /** */
  * `_computeGridLineItems` **(Compute Cores)** (Impact: 43.3)
    * *Intent:* /** */
  * `_getYAxisLabelAlignment` **(Compute Cores)** (Impact: 38.7)
  * `_calculatePadding` **(Many-Argument Workhorses)** (Impact: 38.2)
  * `titleArgs` **(Many-Argument Workhorses)** (Impact: 28.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 216 instances
* *State Mutation (weighted view):* 740
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 238`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 87`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 308`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 74`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.823
  * `Betweenness (structural):` 0.000302 | `Closeness (structural):` 0.03101
  * `Imports (Out-Degree: 7):` helpers.canvas.js, helpers.core.js, helpers.extras.js, helpers.math.js, helpers.options.js, core.element.js, core.scale.autoskip.js
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `src/plugins/plugin.tooltip.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.838)
- **Top Global Matches:** file_cluster_15: 5.838, file_cluster_11: 7.86, file_cluster_10: 7.91
- **Magnitude:** 918.38 | **LOC:** 1351 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 0.828; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.6%), Complexity Load (formerly Cognitive Load) (54.9%)
- **Documentation Coverage:** 59.2105% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_drawColorBox` **(Many-Argument Workhorses)** (Impact: 28.5)
    * *Intent:* /** */
  * `getCaretPosition` **(Many-Argument Workhorses)** (Impact: 24.8)
  * `getBackgroundPoint` **(Many-Argument Workhorses)** (Impact: 21.4)
    * *Intent:* /** * Helper to get the location a tooltip needs to be placed at given the initial position (via the...
  * `drawBackground` **(Many-Argument Workhorses)** (Impact: 19.9)
  * `handleEvent` **(Many-Argument Workhorses)** (Impact: 19.7)
    * *Intent:* /** * Handle an event */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 111 instances
* *State Mutation (weighted view):* 415
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 122`, Structural Keywords (return/def/void/export) `structural_boundaries: 113`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 193`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 22`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.828
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.024844
  * `Imports (Out-Degree: 8):` core.animations.js, core.element.js, helpers.canvas.js, helpers.core.js, helpers.math.js, helpers.options.js, helpers.rtl.js, index.js
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/core/core.datasetController.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.953)
- **Top Global Matches:** file_cluster_15: 5.953, file_cluster_11: 7.899, file_cluster_12: 7.924
- **Magnitude:** 778.36 | **LOC:** 1078 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **5**; blast radius 2.961; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.4%), Connectivity (formerly Api Exposure) (65.5%)
- **Documentation Coverage:** 51.9608% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Compute Cores)** (Impact: 29.7)
    * *Intent:* /** */
  * `applyStack` **(Many-Argument Workhorses)** (Impact: 26.1)
  * `getMinMax` **(Compute Cores)** (Impact: 19.3)
    * *Intent:* /** */
  * `clearStacks` **(Compute Cores)** (Impact: 18.3)
  * `getLastIndexInStack` **(Compute Cores)** (Impact: 13.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 81 instances
* *State Mutation (weighted view):* 284
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 106`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 122`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 42`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.961
  * `Betweenness (structural):` 0.000215 | `Closeness (structural):` 0.030786
  * `Imports (Out-Degree: 6):` helpers.collection.js, helpers.core.js, index.js, core.animations.js, core.defaults.js
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `src/core/core.controller.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.019)
- **Top Global Matches:** file_cluster_15: 7.019, file_cluster_10: 7.193, file_cluster_12: 7.391
- **Magnitude:** 674.0 | **LOC:** 1270 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **12**; blast radius 9.516; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.9%), Connectivity (formerly Api Exposure) (45.8%)
- **Documentation Coverage:** 55.3191% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Many-Argument Workhorses)** (Impact: 21.0)
    * *Intent:* // eslint-disable-next-line max-statements
  * `update` **(Compute Cores)** (Impact: 15.9)
  * `buildOrUpdateScales` **(Callbacks & Closures)** (Impact: 15.2)
    * *Intent:* /** * Builds a map of scale ID to scale object for future lookup. */
  * `_resize` **(Compute Cores)** (Impact: 13.4)
  * `updateHoverStyle` **(Compute Cores)** (Impact: 12.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 64 instances
* *State Mutation (weighted view):* 242
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 113`, Structural Keywords (return/def/void/export) `structural_boundaries: 136`, Calls & Signatures With Arguments `args: 114`, Function Declarations `func_start: 83`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 114`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 37`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.516
  * `Betweenness (structural):` 0.00253 | `Closeness (structural):` 0.043008
  * `Imports (Out-Degree: 17):` package.json, helpers.core.js, helpers.extras.js, index.js, index.js, core.animator.js, core.config.js, core.defaults.js...
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `src/controllers/controller.bar.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.137)
- **Top Global Matches:** file_cluster_4: 6.137, file_cluster_15: 8.034, file_cluster_11: 9.468
- **Magnitude:** 566.26 | **LOC:** 683 | **CtrlFlow:** 22.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 0.8; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.9%), Complexity Load (formerly Cognitive Load) (46.8%)
- **Documentation Coverage:** 51.1111% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `updateElements` **(Many-Argument Workhorses)** (Impact: 37.4)
  * `_getStacks` **(Compute Cores)** (Impact: 26.5)
    * *Intent:* /** * Returns the stacks based on groups and bar visibility. */
  * `setBorderSkipped` **(Many-Argument Workhorses)** (Impact: 26.1)
  * `_calculateBarValuePixels` **(Compute Cores)** (Impact: 26.1)
    * *Intent:* /** * Note: pixel values are not clamped to the scale area. */
  * `computeFlexCategoryTraits` **(Many-Argument Workhorses)** (Impact: 14.8)
    * *Intent:* /** * Computes an "optimal" category that globally arranges bars side by side (no gap when * percent...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 79 instances
* *State Mutation (weighted view):* 245
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 84`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 87`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.8
  * `Betweenness (structural):` 1.4e-05 | `Closeness (structural):` 0.024952
  * `Imports (Out-Degree: 4):` core.datasetController.js, index.js
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/helpers/helpers.canvas.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.362)
- **Top Global Matches:** file_cluster_4: 7.362, file_cluster_6: 8.085, file_cluster_9: 13.661
- **Magnitude:** 507.74 | **LOC:** 528 | **CtrlFlow:** 27.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **4**; blast radius 4.917; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.2%), Connectivity (formerly Api Exposure) (56.5%)
- **Documentation Coverage:** 29.0323% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `drawPointLegend` **(Many-Argument Workhorses)** (Impact: 100.2)
    * *Intent:* // eslint-disable-next-line complexity
  * `_longestText` **(Many-Argument Workhorses)** (Impact: 49.6)
    * *Intent:* /** * @private */ // eslint-disable-next-line complexity
  * `renderText` **(Many-Argument Workhorses)** (Impact: 23.3)
    * *Intent:* /** * Render text onto the canvas */
  * `_steppedLineTo` **(Many-Argument Workhorses)** (Impact: 20.6)
    * *Intent:* /** * @private */
  * `_isPointInArea` **(Compute Cores)** (Impact: 16.5)
    * *Intent:* /** * Returns true if the point is inside the rectangle * @param point - The point to test * @param ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 62 instances
* *State Mutation (weighted view):* 189
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 65`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.917
  * `Betweenness (structural):` 0.000195 | `Closeness (structural):` 0.049759
  * `Imports (Out-Degree: 4):` geometric.js, index.js, helpers.core.js, helpers.math.js
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `src/plugins/plugin.legend.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.293)
- **Top Global Matches:** file_cluster_15: 7.293, file_cluster_4: 8.265, file_cluster_10: 8.317
- **Magnitude:** 494.9 | **LOC:** 721 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.828; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.6%), Complexity Load (formerly Cognitive Load) (54.4%)
- **Documentation Coverage:** 74.4186% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_draw` **(I/O & Config Routines)** (Impact: 32.8)
    * *Intent:* /** */
  * `drawLegendBox` **(Many-Argument Workhorses)** (Impact: 25.1)
    * *Intent:* // current position
  * `handleEvent` **(Compute Cores)** (Impact: 15.4)
    * *Intent:* /** * Handle an event */
  * `isListened` **(Compute Cores)** (Impact: 14.3)
  * `_getLegendItemAt` **(Compute Cores)** (Impact: 11.4)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 61 instances
* *State Mutation (weighted view):* 241
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 119`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.828
  * `Betweenness (structural):` 1.6e-05 | `Closeness (structural):` 0.024844
  * `Imports (Out-Degree: 10):` core.defaults.js, core.element.js, core.layouts.js, helpers.canvas.js, helpers.extras.js, helpers.options.js, index.js
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/scales/scale.time.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.47)
- **Top Global Matches:** file_cluster_12: 6.47, file_cluster_15: 6.479, file_cluster_11: 8.384
- **Magnitude:** 400.12 | **LOC:** 676 | **CtrlFlow:** 25.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 1.109; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.5%), Connectivity (formerly Api Exposure) (46.5%)
- **Documentation Coverage:** 19.5122% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_tickFormatFunction` **(Many-Argument Workhorses)** (Impact: 21.0)
    * *Intent:* /** * Function to format an individual tick mark */
  * `parse` **(Compute Cores)** (Impact: 18.9)
    * *Intent:* /** */
  * `determineDataLimits` **(I/O & Config Routines)** (Impact: 15.9)
  * `_generate` **(I/O & Config Routines)** (Impact: 14.0)
    * *Intent:* /** * Generates a maximum of `capacity` timestamps between min and max, rounded to the * `minor` uni...
  * `determineUnitForFormatting` **(Many-Argument Workhorses)** (Impact: 12.7)
    * *Intent:* /** * Figures out what unit to format a set of ticks with */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 163
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 61`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 39`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.109
  * `Betweenness (structural):` 3.2e-05 | `Closeness (structural):` 0.025172
  * `Imports (Out-Degree: 5):` core.adapters.js, core.scale.js, helpers.collection.js, helpers.core.js, helpers.math.js
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/scales/scale.radialLinear.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.21)
- **Top Global Matches:** file_cluster_15: 5.21, file_cluster_11: 7.617, file_cluster_16: 7.703
- **Magnitude:** 399.8 | **LOC:** 685 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.864; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.5%), Connectivity (formerly Api Exposure) (48.3%)
- **Documentation Coverage:** 64.1509% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `drawRadiusLine` **(Many-Argument Workhorses)** (Impact: 18.2)
  * `updateLimits` **(Many-Argument Workhorses)** (Impact: 18.1)
  * `determineLimits` **(Many-Argument Workhorses)** (Impact: 15.6)
  * `drawGrid` **(I/O & Config Routines)** (Impact: 13.7)
    * *Intent:* /** */
  * `yForAngle` **(Compute Cores)** (Impact: 12.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 43 instances
* *State Mutation (weighted view):* 146
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 60`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.864
  * `Betweenness (structural):` 5.8e-05 | `Closeness (structural):` 0.024952
  * `Imports (Out-Degree: 8):` core.defaults.js, core.ticks.js, helpers.canvas.js, helpers.core.js, helpers.math.js, helpers.options.js, scale.linearbase.js
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/helpers/helpers.core.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.668)
- **Top Global Matches:** file_cluster_5: 7.668, file_cluster_12: 8.465, file_cluster_0: 8.662
- **Magnitude:** 338.38 | **LOC:** 417 | **CtrlFlow:** 31.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **41** in-repo importer(s); it depends on **2**; blast radius 21.811; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (89.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.9%)
- **Documentation Coverage:** 35.8696% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `each` **(Many-Argument Workhorses)** (Impact: 25.9)
  * `merge` **(Many-Argument Workhorses)** (Impact: 19.3)
  * `_elementsEqual` **(Compute Cores)** (Impact: 13.0)
    * *Intent:* /** * Returns true if the `a0` and `a1` arrays have the same content, else returns false. * @param a...
  * `_mergerIf` **(Compute Cores)** (Impact: 12.7)
    * *Intent:* /** * Merges source[key] in target[key] only if target[key] is undefined. * @private */
  * `_merger` **(Many-Argument Workhorses)** (Impact: 11.9)
    * *Intent:* /** * The default merger when Chart.helpers.merge is called without merger option. * Note(SB): also ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 123`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 22`
* *Architecture:* Public / Exported Surface `api: 45`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.811
  * `Betweenness (structural):` 0.001618 | `Closeness (structural):` 0.060699
  * `Imports (Out-Degree: 2):` basic.js, index.js
  * `Imported By (In-Degree: 41):` (Excluded from Brief to save tokens)

### `src/helpers/helpers.segment.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.127)
- **Top Global Matches:** file_cluster_15: 7.127, file_cluster_12: 7.463, file_cluster_10: 7.981
- **Magnitude:** 337.12 | **LOC:** 365 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 1.392; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.1%), Complexity Load (formerly Cognitive Load) (51.7%)
- **Documentation Coverage:** 52.1739% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_boundSegment` **(Compute Cores)** (Impact: 32.6)
    * *Intent:* /** * Returns the sub-segment(s) of a line segment that fall in the given bounds **/
  * `doSplitByStyles` **(Many-Argument Workhorses)** (Impact: 27.4)
    * *Intent:* /** */
  * `findStartAndEnd` **(Many-Argument Workhorses)** (Impact: 24.0)
    * *Intent:* /** * Find start and end index of a line. */
  * `solidSegments` **(Many-Argument Workhorses)** (Impact: 21.7)
    * *Intent:* /** * Compute solid segments from Points, when spanGaps === false */
  * `addStyle` **(Many-Argument Workhorses)** (Impact: 14.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *State Mutation (weighted view):* 138
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 46`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.392
  * `Betweenness (structural):` 9e-06 | `Closeness (structural):` 0.035513
  * `Imports (Out-Degree: 3):` helpers.color.js, helpers.math.js, helpers.options.js
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/core/core.layouts.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.606)
- **Top Global Matches:** file_cluster_15: 6.606, file_cluster_10: 7.548, file_cluster_12: 8.222
- **Magnitude:** 319.36 | **LOC:** 456 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **2**; blast radius 1.787; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.4%), Complexity Load (formerly Cognitive Load) (53.1%)
- **Documentation Coverage:** 65.3846% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `placeBoxes` **(Many-Argument Workhorses)** (Impact: 33.4)
  * `fitBoxes` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `update` **(Many-Argument Workhorses)** (Impact: 21.2)
    * *Intent:* /** * Fits boxes of the given chart into the given size by having each box measure itself * then run...
  * `updateDims` **(Many-Argument Workhorses)** (Impact: 17.3)
  * `setLayoutDims` **(Compute Cores)** (Impact: 16.5)
    * *Intent:* /** * store dimensions used instead of available chartArea in fitBoxes **/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 61`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.787
  * `Betweenness (structural):` 1.6e-05 | `Closeness (structural):` 0.034098
  * `Imports (Out-Degree: 2):` helpers.core.js, helpers.options.js
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/helpers/helpers.config.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.707)
- **Top Global Matches:** file_cluster_15: 6.707, file_cluster_10: 7.757, file_cluster_0: 7.768
- **Magnitude:** 318.48 | **LOC:** 457 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 1.253; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.7%), Connectivity (formerly Api Exposure) (36.2%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addScopes` **(Many-Argument Workhorses)** (Impact: 25.7)
  * `_createResolver` **(Many-Argument Workhorses)** (Impact: 18.8)
    * *Intent:* /** * Creates a Proxy for resolving raw values for options. * @param scopes - The option scopes to l...
  * `_resolveArray` **(Many-Argument Workhorses)** (Impact: 16.8)
  * `_attachContext` **(Many-Argument Workhorses)** (Impact: 15.1)
    * *Intent:* /** * Returns an Proxy for resolving option values with context. * @param proxy - The Proxy returned...
  * `_resolveWithContext` **(Many-Argument Workhorses)** (Impact: 15.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 37`
* *Risk/State:* State Mutation `state_mutation: 27`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.253
  * `Betweenness (structural):` 0.000167 | `Closeness (structural):` 0.035439
  * `Imports (Out-Degree: 4):` basic.js, index.js, helpers.config.types.js, helpers.core.js
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/elements/element.line.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.17)
- **Top Global Matches:** file_cluster_15: 6.17, file_cluster_11: 7.613, file_cluster_12: 7.696
- **Magnitude:** 306.32 | **LOC:** 446 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 1.532; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.1%), Connectivity (formerly Api Exposure) (41.6%)
- **Documentation Coverage:** 51.6129% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fastPathSegment` **(Many-Argument Workhorses)** (Impact: 29.9)
    * *Intent:* * Create path from points, grouping by truncated x-coordinate * Points need to be in order by x-coor...
  * `pathSegment` **(Many-Argument Workhorses)** (Impact: 23.9)
    * *Intent:* * Create path from points, grouping by truncated x-coordinate * Points need to be in order by x-coor...
  * `draw` **(Many-Argument Workhorses)** (Impact: 14.3)
    * *Intent:* /** * Draw */
  * `pathVars` **(Compute Cores)** (Impact: 12.8)
  * `_getSegmentMethod` **(Compute Cores)** (Impact: 11.6)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 45`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.532
  * `Betweenness (structural):` 6.3e-05 | `Closeness (structural):` 0.025857
  * `Imports (Out-Degree: 7):` core.element.js, helpers.canvas.js, helpers.curve.js, helpers.interpolation.js, helpers.segment.js, index.js
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/scales/scale.linearbase.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.894)
- **Top Global Matches:** file_cluster_4: 5.894, file_cluster_6: 10.702, file_cluster_12: 10.931
- **Magnitude:** 289.48 | **LOC:** 314 | **CtrlFlow:** 32.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 0.946; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.1%), Complexity Load (formerly Cognitive Load) (63.4%)
- **Documentation Coverage:** 55.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generateTicks` **(Many-Argument Workhorses)** (Impact: 75.3)
    * *Intent:* * * 2. If generationOptions.min, generationOptions.max, and generationOptions.count is defined * spa...
  * `handleTickRangeOptions` **(Callbacks & Closures)** (Impact: 13.6)
  * `parse` **(Compute Cores)** (Impact: 9.2)
  * `buildTicks` **(I/O & Config Routines)** (Impact: 8.2)
  * `getTickLimit` **(I/O & Config Routines)** (Impact: 7.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 144
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 54`, Commented-Out Code `dead_code: 2`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.946
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.021343
  * `Imports (Out-Degree: 4):` core.scale.js, helpers.core.js, helpers.intl.js, helpers.math.js
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/core/core.config.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.657)
- **Top Global Matches:** file_cluster_15: 6.657, file_cluster_10: 7.046, file_cluster_11: 7.851
- **Magnitude:** 288.4 | **LOC:** 419 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 1.085; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.5%), Connectivity (formerly Api Exposure) (49.7%)
- **Documentation Coverage:** 68.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mergeScaleConfig` **(Compute Cores)** (Impact: 22.9)
  * `needContext` **(Compute Cores)** (Impact: 16.3)
  * `getOptionScopes` **(Callbacks & Closures)** (Impact: 13.5)
    * *Intent:* /** * Resolves the objects from options and defaults for option value resolution. */
  * `determineAxis` **(Compute Cores)** (Impact: 12.8)
  * `getIndexAxis` **(Compute Cores)** (Impact: 12.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 36`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.085
  * `Betweenness (structural):` 2.2e-05 | `Closeness (structural):` 0.032419
  * `Imports (Out-Degree: 3):` helpers.config.js, helpers.core.js, core.defaults.js
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/core/core.interaction.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.769)
- **Top Global Matches:** file_cluster_15: 6.769, file_cluster_9: 7.553, file_cluster_16: 8.459
- **Magnitude:** 260.92 | **LOC:** 388 | **CtrlFlow:** 29.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 1.221; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.1%), Complexity Load (formerly Cognitive Load) (24.1%)
- **Documentation Coverage:** 11.1111% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `binarySearch` **(Many-Argument Workhorses)** (Impact: 35.7)
    * *Intent:* */ /** * Helper function to do binary search when possible */
  * `getNearestCartesianItems` **(Many-Argument Workhorses)** (Impact: 25.3)
    * *Intent:* /** * Helper function to get the items nearest to the event position for a cartesian chart */
  * `evaluationFunc` **(Compute Cores)** (Impact: 19.1)
  * `getAxisItems` **(Many-Argument Workhorses)** (Impact: 18.1)
    * *Intent:* /** * Helper function to get the items matching along the given X or Y axis */
  * `index` **(Many-Argument Workhorses)** (Impact: 17.0)
    * *Intent:* /** * Returns items at the same index. If the options.intersect parameter is true, we only return it...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 17`
* *Risk/State:* State Mutation `state_mutation: 16`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.221
  * `Betweenness (structural):` 2.8e-05 | `Closeness (structural):` 0.033237
  * `Imports (Out-Degree: 6):` helpers.collection.js, helpers.dom.js, helpers.math.js, index.js
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `test/specs/core.controller.tests.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.177)
- **Top Global Matches:** file_cluster_10: 6.177, file_cluster_11: 7.933, file_cluster_2: 8.095
- **Magnitude:** 256.68 | **LOC:** 2340 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (51.0%), Guard Balance (formerly Safety Score) (44.6%), Complexity Load (formerly Cognitive Load) (7.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `color` **(Callbacks & Closures)** (Impact: 3.1)
  * `iterateOptions` **(I/O & Config Routines)** (Impact: 2.3)
  * `onResize` **(State Mutators)** (Impact: 2.0)
  * `beforeDatasetDraw` **(State Mutators)** (Impact: 1.9)
  * `afterDatasetDraw` **(State Mutators)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 52
* *State Mutation (weighted view):* 144
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 181`, Calls & Signatures With Arguments `args: 166`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 140`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 22`
* *Defense:* Test Assertions `test: 365`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.61
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/helpers/helpers.dom.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.901)
- **Top Global Matches:** file_cluster_15: 6.901, file_cluster_11: 8.299, file_cluster_10: 8.367
- **Magnitude:** 243.4 | **LOC:** 287 | **CtrlFlow:** 26.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **4**; blast radius 2.364; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.9%), Complexity Load (formerly Cognitive Load) (47.5%)
- **Documentation Coverage:** 39.1304% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getMaximumSize` **(Many-Argument Workhorses)** (Impact: 35.4)
    * *Intent:* // eslint-disable-next-line complexity
  * `retinaScale` **(Many-Argument Workhorses)** (Impact: 21.8)
    * *Intent:* /** * @param chart * @param forceRatio * @param forceStyle * @returns True if the canvas context siz...
  * `getContainerSize` **(Many-Argument Workhorses)** (Impact: 17.3)
  * `getPositionedStyle` **(Type Conversions)** (Impact: 10.6)
  * `getRelativePosition` **(Compute Cores)** (Impact: 10.0)
    * *Intent:* /** * Gets an event's x, y coordinates, relative to the chart area * @param event * @param chart * @...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 90
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`
* *Risk/State:* State Mutation `state_mutation: 36`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.364
  * `Betweenness (structural):` 0.001605 | `Closeness (structural):` 0.038466
  * `Imports (Out-Degree: 4):` core.controller.js, types.js, index.js, helpers.math.js
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/helpers/helpers.curve.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.978)
- **Top Global Matches:** file_cluster_9: 6.978, file_cluster_15: 7.126, file_cluster_16: 8.474
- **Magnitude:** 242.18 | **LOC:** 224 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 1.132; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (60.5%)
- **Documentation Coverage:** 58.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_updateBezierControlPoints` **(Many-Argument Workhorses)** (Impact: 21.5)
    * *Intent:* /** * @private */
  * `splineCurveMonotone` **(Compute Cores)** (Impact: 15.6)
    * *Intent:* /** * This function calculates Bézier control points in a similar way than |splineCurve|, * but pres...
  * `monotoneAdjust` **(Many-Argument Workhorses)** (Impact: 13.4)
    * *Intent:* /** * Adjust tangents to ensure monotonic properties */
  * `splineCurve` **(Many-Argument Workhorses)** (Impact: 13.2)
  * `monotoneCompute` **(Many-Argument Workhorses)** (Impact: 11.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *State Mutation (weighted view):* 139
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 47`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.132
  * `Betweenness (structural):` 2.2e-05 | `Closeness (structural):` 0.035366
  * `Imports (Out-Degree: 4):` geometric.js, index.js, helpers.canvas.js, helpers.math.js
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/controllers/controller.doughnut.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.876)
- **Top Global Matches:** file_cluster_15: 5.876, file_cluster_10: 6.873, file_cluster_11: 7.134
- **Magnitude:** 239.12 | **LOC:** 400 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 1.481; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.3%), Connectivity (formerly Api Exposure) (46.9%)
- **Documentation Coverage:** 67.6471% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `updateElements` **(Many-Argument Workhorses)** (Impact: 22.1)
  * `getMaxBorderWidth` **(Compute Cores)** (Impact: 14.2)
  * `_circumference` **(Compute Cores)** (Impact: 10.8)
    * *Intent:* /** */
  * `parse` **(Callbacks & Closures)** (Impact: 9.7)
    * *Intent:* /** * Override data parsing, since we are not using scales */
  * `getRatioAndOffset` **(Compute Cores)** (Impact: 9.3)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 87
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 39`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.481
  * `Betweenness (structural):` 8.8e-05 | `Closeness (structural):` 0.025172
  * `Imports (Out-Degree: 4):` core.datasetController.js, helpers.core.js, helpers.intl.js, helpers.math.js
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/plugins/plugin.decimation.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.289)
- **Top Global Matches:** file_cluster_15: 7.289, file_cluster_10: 7.898, file_cluster_9: 8.16
- **Magnitude:** 232.52 | **LOC:** 288 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 0.828; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.7%), Complexity Load (formerly Cognitive Load) (69.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `minMaxDecimation` **(Many-Argument Workhorses)** (Impact: 37.2)
  * `beforeElementsUpdate` **(Many-Argument Workhorses)** (Impact: 33.9)
  * `lttbDecimation` **(Many-Argument Workhorses)** (Impact: 21.0)
  * `getStartAndCountOfVisiblePointsSimplified` **(Compute Cores)** (Impact: 7.9)
  * `cleanDecimatedDataset` **(Compute Cores)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 114
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 42`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.828
  * `Betweenness (structural):` 7e-06 | `Closeness (structural):` 0.024844
  * `Imports (Out-Degree: 5):` index.js
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/elements/element.arc.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.135)
- **Top Global Matches:** file_cluster_4: 6.135, file_cluster_15: 8.879, file_cluster_16: 10.292
- **Magnitude:** 230.06 | **LOC:** 422 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 3.438; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.8%), Connectivity (formerly Api Exposure) (39.2%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `drawBorder` **(Many-Argument Workhorses)** (Impact: 44.1)
  * `pathArc` **(Many-Argument Workhorses)** (Impact: 36.8)
    * *Intent:* /** * Path the arc, respecting border radius by separating into left and right halves. * * Start End...
  * `draw` **(Compute Cores)** (Impact: 14.1)
  * `clipSelf` **(Many-Argument Workhorses)** (Impact: 13.6)
  * `drawArc` **(Many-Argument Workhorses)** (Impact: 13.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.438
  * `Betweenness (structural):` 0.00083 | `Closeness (structural):` 0.045045
  * `Imports (Out-Degree: 6):` core.element.js, helpers.math.js, helpers.options.js, index.js, index.js
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `test/specs/plugin.tooltip.tests.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.102)
- **Top Global Matches:** file_cluster_11: 6.102, file_cluster_10: 6.342, file_cluster_15: 7.009
- **Magnitude:** 229.1 | **LOC:** 1952 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (95.4%), Guard Balance (formerly Safety Score) (45.5%), Complexity Load (formerly Cognitive Load) (8.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testSlice` **(Compute Cores)** (Impact: 8.4)
  * `recursive` **(Compute Cores)** (Impact: 6.7)
  * `makeView` **(Many-Argument Workhorses)** (Impact: 5.0)
  * `itemSort` **(Parameter Forwarders)** (Impact: 3.6)
  * `filter` **(Parameter Forwarders)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 108
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 183`, Calls & Signatures With Arguments `args: 92`, Function Declarations `func_start: 49`
* *Risk/State:* State Mutation `state_mutation: 10`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Async & Concurrency `concurrency: 63`
* *Defense:* Test Assertions `test: 166`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.61
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/platform/platform.dom.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.665)
- **Top Global Matches:** file_cluster_15: 6.665, file_cluster_12: 6.906, file_cluster_10: 7.594
- **Magnitude:** 198.98 | **LOC:** 390 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 0.995; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.6%), Connectivity (formerly Api Exposure) (34.2%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `initCanvas` **(Many-Argument Workhorses)** (Impact: 19.9)
    * *Intent:* /** * Initializes the canvas style and render size without modifying the canvas display size, * sinc...
  * `createResizeObserver` **(Many-Argument Workhorses)** (Impact: 13.9)
  * `createAttachObserver` **(Compute Cores)** (Impact: 10.8)
  * `createDetachObserver` **(Compute Cores)** (Impact: 10.8)
  * `acquireContext` **(Compute Cores)** (Impact: 9.8)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 17`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.995
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.028153
  * `Imports (Out-Degree: 4):` helpers.core.js, helpers.dom.js, helpers.extras.js, platform.base.js
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `test/specs/controller.line.tests.js` (JAVASCRIPT) | Magnitude: 89.42 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1064), Test Assertions (test: 199), Structural Keywords (return/def/void/export) (structural_boundaries: 94), Variable Declarations (core_var_decl: 81)
- `test/specs/controller.scatter.tests.js` (JAVASCRIPT) | Magnitude: 29.82 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 189), Test Assertions (test: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 10)
- `src/core/core.animations.js` (JAVASCRIPT) | Magnitude: 118.5 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 110), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Variable Declarations (core_var_decl: 22), Branches & Conditionals (branch: 21)
- `test/fixtures/controller.line/segments/range.js` (JAVASCRIPT) | Magnitude: 0.03 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Short-Circuit Boolean Operators (short_circuit: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Calls & Signatures With Arguments (args: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `src/scales/scale.linear.js` (JAVASCRIPT) | Magnitude: 24.14 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Variable Declarations (core_var_decl: 7), Branches & Conditionals (branch: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/scales/scale.time.js` (JAVASCRIPT) | Magnitude: 400.12 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 360), Variable Declarations (core_var_decl: 109), snake_case Names (design_snake_case: 90), Branches & Conditionals (branch: 64)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `test/integration/react-browser/public/index.html` (HTML) | Magnitude: 19.34 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `test/fixtures/core.interaction/nearest-point-behind-scale.js` (JAVASCRIPT) | Magnitude: 0.01 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Async & Concurrency (concurrency: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1)
- `test/fixtures/scale.radialLinear/ticks-below-zero.js` (JAVASCRIPT) | Magnitude: 0.01 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Branches & Conditionals (branch: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 1)
- `test/fixtures/controller.doughnut/backgroundColor/scriptable.js` (JAVASCRIPT) | Magnitude: 0.02 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Branches & Conditionals (branch: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Short-Circuit Boolean Operators (short_circuit: 2)
- `test/specs/plugin.legend.tests.js` (JAVASCRIPT) | Magnitude: 73.76 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1111), Test Assertions (test: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 52), Variable Declarations (core_var_decl: 49)
- `test/fixtures/controller.bubble/radius-scriptable.js` (JAVASCRIPT) | Magnitude: 0.0 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/plugins/index.js` (JAVASCRIPT) | Magnitude: 20.64 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Branches & Conditionals (branch: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `src/controllers/index.js` (JAVASCRIPT) | Magnitude: 22.16 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Branches & Conditionals (branch: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 8), Imports & Includes (import: 8)
- `src/core/index.ts` (TYPESCRIPT) | Magnitude: 30.3 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Public / Exported Surface (api: 15), Imports & Includes (import: 15), Branches & Conditionals (branch: 14)
- `src/helpers/index.ts` (TYPESCRIPT) | Magnitude: 31.32 | Delta: **0.186** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Public / Exported Surface (api: 16), Imports & Includes (import: 16), Branches & Conditionals (branch: 1)
- `src/index.umd.ts` (TYPESCRIPT) | Magnitude: 40.78 | Delta: **0.285** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 19), Imports & Includes (import: 18), State Mutation (state_mutation: 16), Branches & Conditionals (branch: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `test/integration/react-browser/src/App.tsx` (TYPESCRIPT) | Magnitude: 4.96 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 7), UI Components (ui_framework: 3), Imports & Includes (import: 3)
- `test/integration/react-browser/src/AppAuto.tsx` (TYPESCRIPT) | Magnitude: 4.94 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 7), UI Components (ui_framework: 3), Imports & Includes (import: 3)
- `test/fixtures/controller.radar/borderColor/scriptable.js` (JAVASCRIPT) | Magnitude: 0.01 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Branches & Conditionals (branch: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 2)
- `src/scales/index.js` (JAVASCRIPT) | Magnitude: 19.12 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Branches & Conditionals (branch: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Public / Exported Surface (api: 6), Imports & Includes (import: 6)
- `test/fixtures/controller.doughnut/borderDash/scriptable.js` (JAVASCRIPT) | Magnitude: 0.01 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Branches & Conditionals (branch: 1), Short-Circuit Boolean Operators (short_circuit: 1)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/plugins/plugin.colors.ts` -> **Severity: 0.268** (Bridge: 0.0027 * Flux: 98.4181%)
- `src/core/core.controller.js` -> **Severity: 0.253** (Bridge: 0.0025 * Flux: 99.9867%)
- `src/helpers/helpers.core.ts` -> **Severity: 0.162** (Bridge: 0.0016 * Flux: 100.0%)
- `src/helpers/helpers.dom.ts` -> **Severity: 0.161** (Bridge: 0.0016 * Flux: 100.0%)
- `src/plugins/plugin.filler/index.js` -> **Severity: 0.084** (Bridge: 0.0008 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/helpers/helpers.core.ts` -> **Severity: 3.756** (Embedded: 0.0607 * Error Risk: 61.885%)
- `src/helpers/helpers.canvas.ts` -> **Severity: 3.544** (Embedded: 0.0498 * Error Risk: 71.2145%)
- `src/helpers/helpers.options.ts` -> **Severity: 3.336** (Embedded: 0.0499 * Error Risk: 66.8519%)
- `src/helpers/helpers.math.ts` -> **Severity: 3.257** (Embedded: 0.052 * Error Risk: 62.5994%)
- `src/types/index.d.ts` -> **Severity: 3.187** (Embedded: 0.0666 * Error Risk: 47.8574%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/types/index.d.ts` -> **Severity: 2109.533** (Blast Radius: 33.649 * Doc Risk: 62.6923%)
- `src/helpers/helpers.core.ts` -> **Severity: 782.352** (Blast Radius: 21.811 * Doc Risk: 35.8696%)
- `src/core/core.controller.js` -> **Severity: 526.417** (Blast Radius: 9.516 * Doc Risk: 55.3191%)
- `src/helpers/helpers.math.ts` -> **Severity: 436.834** (Blast Radius: 12.741 * Doc Risk: 34.2857%)
- `src/types/animation.d.ts` -> **Severity: 423.7** (Blast Radius: 4.237 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 15 literal sites + 7 sites through wrappers = 22

- `abstract` (function, panics_and_aborts, primitive): 7 call sites in 1 files -- `src/core/core.adapters.ts`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 4454 call pairs -- scoped 35.8%, unique 0.0%, ambiguous 14.3%, external 49.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 3881 | 35.1% | 0.0% | 15.7% | 49.2% |
| typescript | 549 | 41.2% | 0.0% | 5.6% | 53.2% |
| shell | 18 | 33.3% | 0.0% | 0.0% | 66.7% |
| html | 6 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 267 source files by call graph, 0 headers by include count, 783 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/core/core.controller.js` | 57 (+18 possible) | 66 | 82 |
| `src/helpers/helpers.core.ts` | 45 | 127 | 165 |
| `src/core/core.datasetController.js` | 26 (+3 possible) | 40 | 49 |
| `src/helpers/helpers.math.ts` | 23 | 44 | 52 |
| `src/helpers/helpers.options.ts` | 23 | 52 | 58 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| chart.js | 10 | 20 | 0 |
| react | 3 | 3 | 0 |
| @kurkle/color | 2 | 2 | 0 |
| @rollup/plugin-json | 2 | 2 | 0 |
| @rollup/plugin-node-resolve | 2 | 2 | 0 |
| ts-expect | 2 | 2 | 0 |
| @rollup/plugin-commonjs | 1 | 1 | 0 |
| chartjs-adapter-luxon | 1 | 1 | 0 |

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
