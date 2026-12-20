# ARCHITECTURAL_BRIEF: element
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/ElemeFE/element.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 774 analyzed artifact(s), 84778 LOC.
- **Load-bearing artifact:** `packages/theme-chalk/src/common/var.scss` -- 88 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/index.js` -- pulls in 91 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/utils/lodash.js` at magnitude 10476.78 (structural weight, not risk).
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
| Total Artifacts | 1144 |
| Analyzed Artifacts (Scanned) | 774 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 370 |
| Total LOC | 84778 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 67.7% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.7415 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4635 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.8163 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 103 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 320 | 43788 | 41.3% |
| CSS | 165 | 12864 | 21.3% |
| HTML | 151 | 24996 | 19.5% |
| TYPESCRIPT | 91 | 1768 | 11.8% |
| MARKDOWN | 14 | 0 | 1.8% |
| XML | 13 | 27 | 1.7% |
| JSON | 12 | 1170 | 1.6% |
| YAML | 5 | 132 | 0.6% |
| PLAINTEXT | 2 | 0 | 0.3% |
| MAKEFILE | 1 | 33 | 0.1% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 773 |
| utf-8 | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 45%, Declarative / Non-Code 33%, Interface Declarations Files 6%, Large Core Modules (3) 5%, State Mutators Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 753 | 97.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 16 | 2.1% |
| Static: Minified & Vendor Opaque Mass | 5 | 0.6% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 370*

**Composition by Extension & Reason:**
- `.md`: 264x Excluded (ignored directory: docs)
- `.png`: 46x Excluded (Explicitly Denied Extension: '.png')
- `.js`: 23x Excluded (ignored directory: build), 1x Excluded (Saturation: Line 13 exceeds 500 chars), 1x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.tpl`: 11x Excluded (Unsupported Extension: '.tpl')
- `no_extension`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.sh`: 4x Excluded (ignored directory: build)
- `.vue`: 4x Excluded (Saturation: Line 4 exceeds 500 chars)
- `.ttf`: 2x Excluded (Explicitly Denied Extension: '.ttf')
- `.woff`: 2x Excluded (Explicitly Denied Extension: '.woff')
- `.json`: 1x Excluded (Static Asset Blob without Intent: 1275 LOC), 1x Excluded (Massive Static Asset Blob: 4196 LOC)
- `.jpeg`: 1x Excluded (Explicitly Denied Extension: '.jpeg')
- `.eot`: 1x Excluded (Explicitly Denied Extension: '.eot')
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 13.8 | 5.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 82.7 | 27.8 | 43.2 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 3.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 7.3 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 9.8 | 3.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 10.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 27.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 7.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 50.5 | 83.6 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 62 | 29 | 0 | `test/unit/specs/date-picker.spec.js` |
| cleanup | 112 | 55 | 0 | `packages/notification/src/main.vue` |
| guards | 320 | 102 | 1 | `packages/date-picker/src/picker.vue` |
| danger | 131 | 59 | 0 | `src/utils/lodash.js` |
| concurrency | 1898 | 106 | 2 | `test/unit/specs/date-picker.spec.js` |
| connectivity | 2064 | 496 | 5 | `packages/theme-chalk/src/common/var.scss` |
| io | 114 | 26 | 0 | `examples/components/footer.vue` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 228 | 27 | 0 | `test/unit/specs/date-picker.spec.js` |
| serialization | 35 | 13 | 0 | `test/unit/specs/upload.spec.js` |
| regex | 252 | 47 | 0 | `src/utils/lodash.js` |
| events | 1156 | 161 | 4 | `packages/date-picker/src/panel/date.vue` |
| tests | 2967 | 65 | 0 | `test/unit/specs/date-picker.spec.js` |
| docs | 1795 | 115 | 3 | `src/utils/lodash.js` |
| debt | 423 | 81 | 1 | `test/unit/specs/table.spec.js` |
| mutation | 15052 | 440 | 48 | `src/utils/lodash.js` |
| dead_code | 197 | 67 | 0 | `src/utils/date-util.js` |
| credential | 5 | 2 | 0 | `examples/components/footer.vue` |
| threat | 34 | 4 | 0 | `src/locale/lang/lo-LA.js` |
| ml_ai | 23 | 6 | 0 | `packages/empty/src/img-empty.vue` |
| ui | 874 | 185 | 3 | `packages/table/src/store/watcher.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `examples/components/footer.vue` (Hits: 34)
- `examples/components/header.vue` (Hits: 12)
- `packages/date-picker/src/basic/year-table.vue` (Hits: 10)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **var.scss** (`packages/theme-chalk/src/common/var.scss`) — 88 inbound connections
2. **component.d.ts** (`types/component.d.ts`) — 84 inbound connections
3. **mixins.scss** (`packages/theme-chalk/src/mixins/mixins.scss`) — 79 inbound connections
4. **util.js** (`test/unit/util.js`) — 62 inbound connections
5. **util.js** (`src/utils/util.js`) — 15 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.js** (`src/index.js`) — 91 outbound dependencies
2. **element-ui.d.ts** (`types/element-ui.d.ts`) — 90 outbound dependencies
3. **index.scss** (`packages/theme-chalk/src/index.scss`) — 87 outbound dependencies
4. **index.scss** (`examples/demo-styles/index.scss`) — 48 outbound dependencies
5. **entry.js** (`examples/entry.js`) — 17 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `runInContext` **(Many-Argument Workhorses)** (@ `src/utils/lodash.js`) -> Impact: **3079.3** | LOC: 16388
  * *Intent:* * * _.isFunction(_.foo); * // => true * _.isFunction(_.bar); * // => false * * lodash.isFunction(lodash.foo); * // => false * lodash.isFunction(lodash...
- `baseClone` **(Many-Argument Workhorses)** (@ `src/utils/lodash.js`) -> Impact: **86.8** | LOC: 96
  * *Intent:* * traversed objects. * * 1 - Deep clone * 2 - Flatten inherited properties * 4 - Clone symbols */
- `baseMergeDeep` **(Many-Argument Workhorses)** (@ `src/utils/lodash.js`) -> Impact: **82.4** | LOC: 65
  * *Intent:* * A specialized version of `baseMerge` for arrays and objects which performs * deep merges and tracks traversed objects enabling objects with circular...
- `createWrap` **(Many-Argument Workhorses)** (@ `src/utils/lodash.js`) -> Impact: **82.0** | LOC: 81
  * *Intent:* * 16 - `_.curryRight` * 32 - `_.partial` * 64 - `_.partialRight` * 128 - `_.rearg` * 256 - `_.ary` * 512 - `_.flip` */
- `createHybrid` **(Many-Argument Workhorses)** (@ `src/utils/lodash.js`) -> Impact: **69.9** | LOC: 72
  * *Intent:* * the new function. * to the new function. */
- `equalByTag` **(Many-Argument Workhorses)** (@ `src/utils/lodash.js`) -> Impact: **69.2** | LOC: 83
  * *Intent:* * * **Note:** This function only supports comparing values with tags of * `Boolean`, `Date`, `Error`, `Number`, `RegExp`, or `String`. * */
- `equalObjects` **(Many-Argument Workhorses)** (@ `src/utils/lodash.js`) -> Impact: **67.4** | LOC: 78
  * *Intent:* /** * A specialized version of `baseIsEqualDeep` for objects with support for * partial deep comparisons. * */
- `orderBy` **(Many-Argument Workhorses)** (@ `packages/table/src/util.js`) -> Impact: **66.5** | LOC: 56
- `parse` **(Compute Cores)** (@ `src/utils/date.js`) -> Impact: **65.0** | LOC: 61
  * *Intent:* /** * Parse a date string into an object, changes - into / */
- `baseIsEqualDeep` **(Many-Argument Workhorses)** (@ `src/utils/lodash.js`) -> Impact: **64.2** | LOC: 66
  * *Intent:* /** * A specialized version of `baseIsEqual` for arrays and objects which performs * deep comparisons and tracks traversed objects enabling objects wi...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/utils` | 18 | 12547.1 | 50.04% | 35.11% |
| `test/unit/specs` | 63 | 6111.22 | 8.36% | 0.0% |
| `packages/table/src` | 12 | 2035.6 | 49.39% | 13.33% |
| `packages/date-picker/src/panel` | 6 | 1282.88 | 40.39% | 6.16% |
| `packages/tree/src/model` | 3 | 851.58 | 53.5% | 32.46% |
| `packages/select/src` | 5 | 800.82 | 41.33% | 16.11% |
| `packages/date-picker/src/basic` | 4 | 697.38 | 47.37% | 6.7% |
| `packages/table/src/store` | 6 | 650.82 | 68.06% | 24.4% |
| `packages/date-picker/src` | 1 | 593.26 | 41.59% | 0.0% |
| `packages/cascader-panel/src` | 5 | 557.82 | 41.99% | 19.92% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `types/tree.d.ts` -> **100.0%** Exposure
- `src/utils/date-util.js` -> **99.9997%** Exposure
- `src/transitions/collapse-transition.js` -> **99.9818%** Exposure
- `src/utils/types.js` -> **99.9447%** Exposure
- `types/upload.d.ts` -> **99.708%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `examples/components/demo-block.vue` -> **100.0%** Exposure
- `examples/components/footer-nav.vue` -> **100.0%** Exposure
- `examples/components/theme-configurator/editor/color-picker/src/components/alpha-slider.vue` -> **100.0%** Exposure
- `examples/components/theme-configurator/editor/color-picker/src/components/hue-slider.vue` -> **100.0%** Exposure
- `examples/components/theme-configurator/editor/color-picker/src/components/sv-panel.vue` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `test/unit/specs/table.spec.js` -> **0** Orphaned Functions | **48** Duplicates
- `test/unit/specs/autocomplete.spec.js` -> **0** Orphaned Functions | **42** Duplicates
- `test/unit/specs/date-picker.spec.js` -> **2** Orphaned Functions | **40** Duplicates
- `test/unit/specs/form.spec.js` -> **0** Orphaned Functions | **23** Duplicates
- `src/utils/date-util.js` -> **22** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `403` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/utils/lodash.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 12.789)
- **Top Global Matches:** file_cluster_4: 12.789, file_cluster_15: 14.405, file_cluster_16: 15.232
- **Magnitude:** 10476.78 | **LOC:** 18076 | **CtrlFlow:** 24.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.2%), Complexity Load (formerly Cognitive Load) (50.9%)
- **Documentation Coverage:** 6.4851% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runInContext` **(Many-Argument Workhorses)** (Impact: 3079.3)
    * *Intent:* * * _.isFunction(_.foo); * // => true * _.isFunction(_.bar); * // => false * * lodash.isFunction(lod...
  * `baseClone` **(Many-Argument Workhorses)** (Impact: 86.8)
    * *Intent:* * traversed objects. * * 1 - Deep clone * 2 - Flatten inherited properties * 4 - Clone symbols */
  * `baseMergeDeep` **(Many-Argument Workhorses)** (Impact: 82.4)
    * *Intent:* * A specialized version of `baseMerge` for arrays and objects which performs * deep merges and track...
  * `createWrap` **(Many-Argument Workhorses)** (Impact: 82.0)
    * *Intent:* * 16 - `_.curryRight` * 32 - `_.partial` * 64 - `_.partialRight` * 128 - `_.rearg` * 256 - `_.ary` *...
  * `createHybrid` **(Many-Argument Workhorses)** (Impact: 69.9)
    * *Intent:* * the new function. * to the new function. */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 870 instances
* *Async & Concurrency (weighted view):* 59
* *State Mutation (weighted view):* 3107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1158`, Structural Keywords (return/def/void/export) `structural_boundaries: 1547`, Calls & Signatures With Arguments `args: 689`, Function Declarations `func_start: 512`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 1367`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 676`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.769
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/unit/specs/date-picker.spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.303)
- **Top Global Matches:** file_cluster_10: 6.303, file_cluster_11: 7.72, file_cluster_15: 9.169
- **Magnitude:** 884.32 | **LOC:** 2856 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.769; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (45.0%), Complexity Load (formerly Cognitive Load) (30.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `initNavigationTest` **(Callbacks & Closures)** (Impact: 2.4)
  * `testWeek` **(Callbacks & Closures)** (Impact: 2.3)
  * `keyDown` **(Callbacks & Closures)** (Impact: 2.0)
  * `handleChange` **(State Mutators)** (Impact: 1.6)
  * `handleInput` **(State Mutators)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 67 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 574
* *State Mutation (weighted view):* 166
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 495`, Calls & Signatures With Arguments `args: 401`, Function Declarations `func_start: 73`
* *Risk/State:* State Mutation `state_mutation: 138`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 40`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Async & Concurrency `concurrency: 239`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 415`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.769
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` util, date-picker
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/unit/specs/table.spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.136)
- **Top Global Matches:** file_cluster_10: 8.136, file_cluster_11: 8.944, file_cluster_15: 9.005
- **Magnitude:** 651.9 | **LOC:** 2258 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.769; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (44.7%), Complexity Load (formerly Cognitive Load) (35.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createTable` **(Many-Argument Workhorses)** (Impact: 16.7)
  * `tableRowClassName` **(Compute Cores)** (Impact: 6.1)
  * `sortMethod` **(Compute Cores)** (Impact: 5.7)
  * `getSummary` **(Callbacks & Closures)** (Impact: 5.1)
  * `createInstance` **(Parameter Forwarders)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 44 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 363
* *State Mutation (weighted view):* 87
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 342`, Calls & Signatures With Arguments `args: 329`, Function Declarations `func_start: 93`
* *Risk/State:* State Mutation `state_mutation: 83`, Duplicated Logic `duplicate_logic: 48`
* *Architecture:* Async & Concurrency `concurrency: 143`, Imports & Includes `import: 1`
* *Defense:* Test Assertions `test: 299`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.769
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` util
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/utils/popper.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.891)
- **Top Global Matches:** file_cluster_15: 6.891, file_cluster_10: 7.65, file_cluster_11: 8.446
- **Magnitude:** 632.18 | **LOC:** 1277 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 1.414; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.6%), Complexity Load (formerly Cognitive Load) (45.2%)
- **Documentation Coverage:** 17.2414% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Popper` **(Many-Argument Workhorses)** (Impact: 26.2)
    * *Intent:* * then, if even in its new placement, the popper is overlapping its reference element, it will be mo...
  * `_getBoundaries` **(Many-Argument Workhorses)** (Impact: 24.9)
    * *Intent:* /** * Computed the boundaries limits and return them */
  * `parse` **(Compute Cores)** (Impact: 24.3)
    * *Intent:* /** * Helper used to generate poppers from a configuration file */
  * `flip` **(Compute Cores)** (Impact: 22.7)
    * *Intent:* /** * Modifier used to flip the placement of the popper when the latter is starting overlapping its ...
  * `arrow` **(Compute Cores)** (Impact: 21.7)
    * *Intent:* /** * Modifier used to move the arrows on the edge of the popper to make sure them are always betwee...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 79 instances
* *State Mutation (weighted view):* 291
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 108`, Structural Keywords (return/def/void/export) `structural_boundaries: 164`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 44`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 133`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 6`
* *Defense:* Documentation Blocks `doc: 39`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.414
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002911
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/select/src/select.vue` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.387)
- **Top Global Matches:** file_cluster_4: 8.387, file_cluster_15: 8.403, file_cluster_10: 9.047
- **Magnitude:** 631.8 | **LOC:** 901 | **CtrlFlow:** 27.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 1.911; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (71.9%), Guard Balance (formerly Safety Score) (62.5%), Concurrency Surface (formerly Concurrency) (29.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visible` **(Compute Cores)** (Impact: 33.9)
  * `handleQueryChange` **(Compute Cores)** (Impact: 28.7)
  * `value` **(Compute Cores)** (Impact: 21.8)
  * `handleOptionSelect` **(Compute Cores)** (Impact: 20.5)
  * `emptyText` **(Compute Cores)** (Impact: 14.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 77 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 237
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 147`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* State Mutation `state_mutation: 83`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.911
  * `Betweenness (structural):` 9e-06 | `Closeness (structural):` 0.003327
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/date-picker/src/picker.vue` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.712)
- **Top Global Matches:** file_cluster_15: 7.712, file_cluster_10: 8.531, file_cluster_4: 8.786
- **Magnitude:** 593.26 | **LOC:** 957 | **CtrlFlow:** 26.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); blast radius 7.894; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.5%), Complexity Load (formerly Cognitive Load) (41.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mountPicker` **(Callbacks & Closures)** (Impact: 21.2)
  * `handleKeydown` **(Compute Cores)** (Impact: 19.6)
  * `valueEquals` **(Compute Cores)** (Impact: 18.7)
    * *Intent:* /* * Considers: * 1. Date object * 2. date string * 3. array of 1 or 2 */
  * `displayValue` **(Defensive Guards)** (Impact: 16.9)
  * `selectionMode` **(Compute Cores)** (Impact: 12.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 48 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 159
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 146`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 97`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 63`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.894
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.013306
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `packages/tree/src/model/node.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.744)
- **Top Global Matches:** file_cluster_4: 6.744, file_cluster_9: 9.982, file_cluster_15: 10.465
- **Magnitude:** 537.64 | **LOC:** 485 | **CtrlFlow:** 34.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 1.095; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setChecked` **(Many-Argument Workhorses)** (Impact: 40.6)
  * `constructor` **(Compute Cores)** (Impact: 37.5)
  * `insertChild` **(Many-Argument Workhorses)** (Impact: 25.6)
  * `expand` **(Compute Cores)** (Impact: 18.7)
  * `reInitChecked` **(Compute Cores)** (Impact: 16.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 69 instances
* *State Mutation (weighted view):* 215
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 98`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 77`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.095
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.001294
  * `Imports (Out-Degree: 3):` util, merge, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/date-picker/src/panel/date-range.vue` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.9)
- **Top Global Matches:** file_cluster_15: 7.9, file_cluster_11: 7.965, file_cluster_13: 8.456
- **Magnitude:** 486.58 | **LOC:** 681 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 1.131; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (68.5%), Guard Balance (formerly Safety Score) (63.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleDateInput` **(Compute Cores)** (Impact: 20.3)
  * `value` **(Compute Cores)** (Impact: 19.7)
  * `handleMinTimePick` **(Compute Cores)** (Impact: 14.7)
  * `handleMaxTimePick` **(Compute Cores)** (Impact: 14.7)
  * `isValidValue` **(Defensive Guards)** (Impact: 14.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 68 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 219
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* State Mutation `state_mutation: 83`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.131
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0023
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/table/src/table-header.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.363)
- **Top Global Matches:** file_cluster_10: 7.363, file_cluster_15: 7.365, file_cluster_11: 8.138
- **Magnitude:** 417.32 | **LOC:** 512 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.769; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleSortClick` **(Many-Argument Workhorses)** (Impact: 32.2)
  * `handleMouseMove` **(Compute Cores)** (Impact: 27.4)
  * `getHeaderCellClass` **(Many-Argument Workhorses)** (Impact: 19.4)
  * `render` **(Callbacks & Closures)** (Impact: 18.0)
  * `handleFilterClick` **(Compute Cores)** (Impact: 17.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 48 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 161
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 32`
* *Risk/State:* State Mutation `state_mutation: 65`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 6`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.769
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` filter-panel.vue, layout-observer, helper, checkbox, dom, vue
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/date-picker/src/basic/date-table.vue` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.502)
- **Top Global Matches:** file_cluster_6: 7.502, file_cluster_4: 8.968, file_cluster_15: 15.925
- **Magnitude:** 340.48 | **LOC:** 442 | **CtrlFlow:** 32.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.5%), Guard Balance (formerly Safety Score) (66.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getCellClasses` **(Compute Cores)** (Impact: 34.9)
  * `rows` **(I/O & Config Routines)** (Impact: 32.3)
  * `handleClick` **(Compute Cores)** (Impact: 30.8)
  * `markRange` **(Compute Cores)** (Impact: 20.2)
  * `isWeekActive` **(Compute Cores)** (Impact: 14.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 137
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 53`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.769
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/date-picker/src/panel/date.vue` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.813)
- **Top Global Matches:** file_cluster_10: 7.813, file_cluster_15: 7.814, file_cluster_11: 7.909
- **Magnitude:** 338.54 | **LOC:** 610 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 1.131; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.2%), Complexity Load (formerly Cognitive Load) (34.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `selectionMode` **(Compute Cores)** (Impact: 14.8)
  * `value` **(Compute Cores)** (Impact: 13.2)
  * `emit` **(Defensive Guards)** (Impact: 12.7)
  * `handleDatePick` **(Compute Cores)** (Impact: 12.2)
  * `handleTimePick` **(Many-Argument Workhorses)** (Impact: 10.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 112
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 80`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* State Mutation `state_mutation: 46`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.131
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0023
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/table/src/table-body.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.509)
- **Top Global Matches:** file_cluster_4: 6.509, file_cluster_15: 9.864, file_cluster_10: 10.064
- **Magnitude:** 336.28 | **LOC:** 470 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.769; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.7%), Guard Balance (formerly Safety Score) (59.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wrappedRowRender` **(Compute Cores)** (Impact: 54.7)
  * `traverse` **(Compute Cores)** (Impact: 29.5)
  * `getRowClass` **(Compute Cores)** (Impact: 22.5)
  * `handleCellMouseEnter` **(Compute Cores)** (Impact: 20.8)
  * `getCellClass` **(Many-Argument Workhorses)** (Impact: 12.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 27 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 88
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 28`
* *Risk/State:* State Mutation `state_mutation: 34`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.769
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` layout-observer, helper, table-row.js, util, checkbox, tooltip, dom, util...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/color-picker/src/color.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.886)
- **Top Global Matches:** file_cluster_4: 6.886, file_cluster_15: 8.84, file_cluster_10: 9.534
- **Magnitude:** 326.88 | **LOC:** 318 | **CtrlFlow:** 32.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.7%), Guard Balance (formerly Safety Score) (75.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fromString` **(Compute Cores)** (Impact: 50.7)
  * `rgb2hsv` **(Many-Argument Workhorses)** (Impact: 19.6)
    * *Intent:* // `rgbToHsv` // Converts an RGB color value to HSV // *Assumes:* r, g, and b are contained in the s...
  * `doOnChange` **(I/O & Config Routines)** (Impact: 13.7)
  * `set` **(Compute Cores)** (Impact: 9.4)
  * `toHex` **(Callbacks & Closures)** (Impact: 9.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 155
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 61`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.769
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/components/theme-configurator/editor/color-picker/src/color.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.866)
- **Top Global Matches:** file_cluster_4: 6.866, file_cluster_15: 8.817, file_cluster_10: 9.507
- **Magnitude:** 325.46 | **LOC:** 317 | **CtrlFlow:** 32.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.5%), Guard Balance (formerly Safety Score) (75.7%), Connectivity (formerly Api Exposure) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fromString` **(Compute Cores)** (Impact: 49.3)
  * `rgb2hsv` **(Many-Argument Workhorses)** (Impact: 19.6)
    * *Intent:* // `rgbToHsv` // Converts an RGB color value to HSV // *Assumes:* r, g, and b are contained in the s...
  * `doOnChange` **(I/O & Config Routines)** (Impact: 13.7)
  * `set` **(Compute Cores)** (Impact: 9.4)
  * `toHex` **(Callbacks & Closures)** (Impact: 9.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 155
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 61`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.769
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/cascader/src/cascader.vue` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.571)
- **Top Global Matches:** file_cluster_15: 7.571, file_cluster_10: 7.66, file_cluster_11: 8.033
- **Magnitude:** 306.84 | **LOC:** 664 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 1.706; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.2%), Guard Balance (formerly Safety Score) (56.5%), Complexity Load (formerly Cognitive Load) (29.4%), Concurrency Surface (formerly Concurrency) (22.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleSuggestionKeyDown` **(Compute Cores)** (Impact: 13.7)
  * `mounted` **(I/O & Config Routines)** (Impact: 13.5)
  * `handleInput` **(Compute Cores)** (Impact: 10.9)
  * `checkedValue` **(State Mutators)** (Impact: 9.3)
  * `handleKeyDown` **(Compute Cores)** (Impact: 9.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 28 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 92
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 36`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.706
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002329
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/unit/specs/select.spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.536)
- **Top Global Matches:** file_cluster_10: 6.536, file_cluster_11: 8.03, file_cluster_15: 8.914
- **Magnitude:** 296.66 | **LOC:** 911 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.769; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (48.3%), Complexity Load (formerly Cognitive Load) (39.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getSelectVm` **(Many-Argument Workhorses)** (Impact: 16.0)
  * `data` **(I/O & Config Routines)** (Impact: 4.9)
  * `getSelectComponentVm` **(Callbacks & Closures)** (Impact: 3.0)
  * `data` **(I/O & Config Routines)** (Impact: 2.0)
  * `data` **(I/O & Config Routines)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 24 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 158
* *State Mutation (weighted view):* 68
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 96`, Function Declarations `func_start: 23`
* *Risk/State:* State Mutation `state_mutation: 56`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Async & Concurrency `concurrency: 38`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 97`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.769
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` util, select
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/utils/date.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.761)
- **Top Global Matches:** file_cluster_10: 7.761, file_cluster_15: 7.791, file_cluster_12: 9.076
- **Magnitude:** 296.4 | **LOC:** 369 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 1.095; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.8%)
- **Documentation Coverage:** 89.1892% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Compute Cores)** (Impact: 65.0)
    * *Intent:* /** * Parse a date string into an object, changes - into / */
  * `format` **(Many-Argument Workhorses)** (Impact: 17.4)
    * *Intent:* /*** * Format a date */
  * `pad` **(Type Conversions)** (Impact: 5.6)
  * `shorten` **(Parameter Forwarders)** (Impact: 3.8)
  * `a` **(Parameter Forwarders)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 135
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 53`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.095
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001294
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/unit/specs/tree.spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.523)
- **Top Global Matches:** file_cluster_10: 6.523, file_cluster_15: 8.323, file_cluster_2: 9.16
- **Magnitude:** 294.54 | **LOC:** 894 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.769; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (46.7%), Complexity Load (formerly Cognitive Load) (33.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadNode` **(Callbacks & Closures)** (Impact: 5.9)
  * `loadNode` **(Callbacks & Closures)** (Impact: 5.9)
  * `loadNode` **(Callbacks & Closures)** (Impact: 5.9)
  * `loadNode` **(Callbacks & Closures)** (Impact: 5.8)
  * `loadNode` **(Callbacks & Closures)** (Impact: 5.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 10 instances
* *Async & Concurrency (weighted view):* 114
* *State Mutation (weighted view):* 98
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 118`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 23`
* *Risk/State:* State Mutation `state_mutation: 78`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Async & Concurrency `concurrency: 39`, Imports & Includes `import: 1`
* *Defense:* Test Assertions `test: 154`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.769
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` util
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/table/src/util.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.823)
- **Top Global Matches:** file_cluster_4: 7.823, file_cluster_15: 8.528, file_cluster_10: 8.588
- **Magnitude:** 291.1 | **LOC:** 274 | **CtrlFlow:** 29.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **1**; blast radius 4.049; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (91.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `orderBy` **(Many-Argument Workhorses)** (Impact: 66.5)
  * `toggleRowStatus` **(Compute Cores)** (Impact: 21.4)
  * `walkTreeNode` **(Many-Argument Workhorses)** (Impact: 14.8)
  * `getRowIdentity` **(Compute Cores)** (Impact: 12.9)
  * `mergeOptions` **(Compute Cores)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 65
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 22`
* *Risk/State:* State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.049
  * `Betweenness (structural):` 1.5e-05 | `Closeness (structural):` 0.008745
  * `Imports (Out-Degree: 1):` util
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `packages/tree/src/model/tree-store.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.768)
- **Top Global Matches:** file_cluster_10: 6.768, file_cluster_15: 7.602, file_cluster_11: 8.387
- **Magnitude:** 287.96 | **LOC:** 341 | **CtrlFlow:** 25.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.769; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (97.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_setCheckedKeys` **(Many-Argument Workhorses)** (Impact: 24.1)
  * `filter` **(Callbacks & Closures)** (Impact: 15.6)
  * `traverse` **(Compute Cores)** (Impact: 15.3)
  * `getCheckedNodes` **(Callbacks & Closures)** (Impact: 14.8)
  * `traverse` **(Compute Cores)** (Impact: 11.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 82
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 30`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.769
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` node, util
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/tree/src/tree.vue` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.18)
- **Top Global Matches:** file_cluster_15: 7.18, file_cluster_11: 7.655, file_cluster_10: 8.399
- **Magnitude:** 277.18 | **LOC:** 497 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 1.428; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (79.6%), Guard Balance (formerly Safety Score) (61.7%), Connectivity (formerly Api Exposure) (20.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `created` **(I/O & Config Routines)** (Impact: 61.1)
  * `handleKeydown` **(Compute Cores)** (Impact: 15.4)
  * `getNodePath` **(Compute Cores)** (Impact: 7.7)
  * `setCheckedNodes` **(State Mutators)** (Impact: 3.7)
  * `setCheckedKeys` **(State Mutators)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 109
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 47`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.428
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001725
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/unit/specs/form.spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.236)
- **Top Global Matches:** file_cluster_10: 6.236, file_cluster_11: 7.667, file_cluster_2: 8.548
- **Magnitude:** 266.88 | **LOC:** 994 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.769; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.7%), Guard Balance (formerly Safety Score) (48.7%), Complexity Load (formerly Cognitive Load) (20.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `checkName` **(Callbacks & Closures)** (Impact: 6.3)
  * `checkName` **(Callbacks & Closures)** (Impact: 6.3)
  * `checkName` **(Callbacks & Closures)** (Impact: 6.3)
  * `validator` **(Callbacks & Closures)** (Impact: 4.2)
  * `data` **(Callbacks & Closures)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 99
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 100`, Function Declarations `func_start: 40`
* *Risk/State:* State Mutation `state_mutation: 52`, Duplicated Logic `duplicate_logic: 23`
* *Architecture:* Async & Concurrency `concurrency: 24`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 89`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.769
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` util, es6-promise
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/table/src/store/watcher.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.094)
- **Top Global Matches:** file_cluster_10: 7.094, file_cluster_15: 7.604, file_cluster_11: 8.611
- **Magnitude:** 257.92 | **LOC:** 382 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 1.568; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.0%), Complexity Load (formerly Cognitive Load) (81.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `clearFilter` **(Callbacks & Closures)** (Impact: 15.0)
  * `updateAllSelected` **(I/O & Config Routines)** (Impact: 14.9)
  * `_toggleAllSelection` **(I/O & Config Routines)** (Impact: 11.4)
  * `updateColumns` **(Callbacks & Closures)** (Impact: 9.2)
    * *Intent:* // 更新列
  * `toggleRowSelection` **(State Mutators)** (Impact: 8.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 23`
* *Risk/State:* State Mutation `state_mutation: 45`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.568
  * `Betweenness (structural):` 4e-05 | `Closeness (structural):` 0.002695
  * `Imports (Out-Degree: 5):` util, current, expand, tree, merge, vue
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/unit/specs/cascader.spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.059)
- **Top Global Matches:** file_cluster_10: 6.059, file_cluster_11: 6.516, file_cluster_15: 7.821
- **Magnitude:** 238.14 | **LOC:** 417 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.769; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (49.9%), Guard Balance (formerly Safety Score) (44.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `filterMethod` **(Parameter Forwarders)** (Impact: 3.7)
  * `getOptions` **(Callbacks & Closures)** (Impact: 1.8)
  * `getMenus` **(Callbacks & Closures)** (Impact: 1.5)
  * `getCloseButton` **(Callbacks & Closures)** (Impact: 1.5)
  * `data` **(Interface Declarations)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 29 instances
* *Async & Concurrency (weighted view):* 186
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 15`
* *Risk/State:* State Mutation `state_mutation: 21`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* Async & Concurrency `concurrency: 41`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 63`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.769
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` util, cascader
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/utils/util.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.549)
- **Top Global Matches:** file_cluster_15: 7.549, file_cluster_10: 7.817, file_cluster_11: 8.765
- **Magnitude:** 233.72 | **LOC:** 246 | **CtrlFlow:** 30.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **2**; blast radius 12.743; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `isEmpty` **(Compute Cores)** (Impact: 18.5)
  * `getPropByPath` **(Compute Cores)** (Impact: 17.2)
  * `valueEquals` **(Compute Cores)** (Impact: 12.7)
  * `looseEqual` **(Type Conversions)** (Impact: 12.7)
  * `arrayEquals` **(Compute Cores)** (Impact: 11.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 18 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 25`
* *Risk/State:* State Mutation `state_mutation: 18`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 24`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.743
  * `Betweenness (structural):` 6.4e-05 | `Closeness (structural):` 0.027829
  * `Imports (Out-Degree: 1):` types, vue
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `packages/empty/src/index.vue` (HTML) | Magnitude: 11.26 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Decorators, Annotations & Attributes (decorators: 8), Branches & Conditionals (branch: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `packages/date-picker/src/panel/date.vue` (HTML) | Magnitude: 338.54 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 528), Branches & Conditionals (branch: 80), Calls & Signatures With Arguments (args: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 61)
- `packages/table/src/table-header.js` (JAVASCRIPT) | Magnitude: 417.32 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 424), Structural Keywords (return/def/void/export) (structural_boundaries: 86), Variable Declarations (core_var_decl: 80), Branches & Conditionals (branch: 70)
- `packages/image/src/main.vue` (HTML) | Magnitude: 145.3 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 211), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Branches & Conditionals (branch: 32), State Mutation (state_mutation: 27)
- `src/utils/date.js` (JAVASCRIPT) | Magnitude: 296.4 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 288), Structural Keywords (return/def/void/export) (structural_boundaries: 77), Calls & Signatures With Arguments (args: 57), State Mutation (state_mutation: 53)
- `examples/components/theme-configurator/editor/color-picker/src/components/color-list.vue` (HTML) | Magnitude: 18.46 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 102), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Calls & Signatures With Arguments (args: 11), Decorators, Annotations & Attributes (decorators: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `packages/date-picker/src/basic/time-spinner.vue` (HTML) | Magnitude: 114.66 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 274), Calls & Signatures With Arguments (args: 51), Decorators, Annotations & Attributes (decorators: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 46)
- `test/unit/specs/image.spec.js` (JAVASCRIPT) | Magnitude: 93.94 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 116), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Test Assertions (test: 21), Variable Declarations (core_var_decl: 18)
- `src/utils/menu/aria-menuitem.js` (JAVASCRIPT) | Magnitude: 37.4 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Branches & Conditionals (branch: 9), State Mutation (state_mutation: 8)
- `examples/components/theme-configurator/editor/color-picker/src/components/sv-panel.vue` (HTML) | Magnitude: 25.18 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Variable Declarations (core_var_decl: 17), snake_case Names (design_snake_case: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 14)
- `packages/color-picker/src/components/sv-panel.vue` (HTML) | Magnitude: 25.18 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Variable Declarations (core_var_decl: 17), snake_case Names (design_snake_case: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `examples/demo-styles/container.scss` (CSS) | Magnitude: 0.79 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Class / Struct Declarations (class_start: 14), Closures & Lambdas (closures: 3), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)
- `examples/entry.js` (JAVASCRIPT) | Magnitude: 11.8 | Delta: **0.183** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Imports & Includes (import: 17), State Mutation (state_mutation: 4)
- `types/element-ui.d.ts` (TYPESCRIPT) | Magnitude: 5.04 | Delta: **0.224** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 355), Public / Exported Surface (api: 94), Documentation Blocks (doc: 93), Imports & Includes (import: 90)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `packages/date-picker/src/panel/month-range.vue` (HTML) | Magnitude: 180.76 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 254), Calls & Signatures With Arguments (args: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Branches & Conditionals (branch: 30)
- `packages/avatar/src/main.vue` (HTML) | Magnitude: 37.84 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 88), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Branches & Conditionals (branch: 12), Variable Declarations (core_var_decl: 10)
- `packages/drawer/src/main.vue` (HTML) | Magnitude: 79.68 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 191), Branches & Conditionals (branch: 31), Calls & Signatures With Arguments (args: 20), Decorators, Annotations & Attributes (decorators: 17)
- `packages/date-picker/src/panel/date-range.vue` (HTML) | Magnitude: 486.58 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 610), Calls & Signatures With Arguments (args: 101), Branches & Conditionals (branch: 83), State Mutation (state_mutation: 83)
- `packages/collapse/src/collapse.vue` (HTML) | Magnitude: 40.0 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Branches & Conditionals (branch: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Calls & Signatures With Arguments (args: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `types/step.d.ts` (TYPESCRIPT) | Magnitude: 0.92 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Space Indentation (indent_spaces: 9), Documentation Blocks (doc: 8), Public / Exported Surface (api: 3)
- `packages/theme-chalk/src/index.scss` (CSS) | Magnitude: 0.84 | Delta: **0.155** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Imports & Includes (import: 87)
- `examples/demo-styles/index.scss` (CSS) | Magnitude: 0.8 | Delta: **0.165** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Imports & Includes (import: 48)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `packages/theme-chalk/src/descriptions-item.scss` (CSS) | Magnitude: 0.79 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Class / Struct Declarations (class_start: 6), Closures & Lambdas (closures: 4), UI Components (ui_framework: 3)
- `packages/theme-chalk/src/date-picker/year-table.scss` (CSS) | Magnitude: 0.79 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Class / Struct Declarations (class_start: 9), Closures & Lambdas (closures: 5), Branches & Conditionals (branch: 1)
- `packages/row/src/row.js` (JAVASCRIPT) | Magnitude: 16.06 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Branches & Conditionals (branch: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 2)
- `packages/theme-chalk/src/breadcrumb.scss` (CSS) | Magnitude: 0.8 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Closures & Lambdas (closures: 5), Class / Struct Declarations (class_start: 4), Imports & Includes (import: 3)
- `packages/theme-chalk/src/date-picker.scss` (CSS) | Magnitude: 0.76 | Delta: **0.162** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Imports & Includes (import: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `packages/select/src/select.vue` (HTML) | Magnitude: 631.8 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 821), Branches & Conditionals (branch: 147), Structural Keywords (return/def/void/export) (structural_boundaries: 103), Calls & Signatures With Arguments (args: 85)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `packages/col/src/col.js` (JAVASCRIPT) | Magnitude: 40.3 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Branches & Conditionals (branch: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 11), State Mutation (state_mutation: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/utils/popup/index.js` -> **Severity: 0.009** (Bridge: 0.0001 * Flux: 100.0%)
- `packages/main/index.js` -> **Severity: 0.006** (Bridge: 0.0001 * Flux: 50.0%)
- `src/utils/util.js` -> **Severity: 0.006** (Bridge: 0.0001 * Flux: 100.0%)
- `packages/pagination/src/pagination.js` -> **Severity: 0.005** (Bridge: 0.0001 * Flux: 99.8793%)
- `packages/table/src/store/index.js` -> **Severity: 0.004** (Bridge: 0.0 * Flux: 84.9999%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `test/unit/util.js` -> **Severity: 5.034** (Embedded: 0.0802 * Error Risk: 62.7604%)
- `packages/main/index.js` -> **Severity: 2.451** (Embedded: 0.047 * Error Risk: 52.1415%)
- `src/utils/util.js` -> **Severity: 1.677** (Embedded: 0.0278 * Error Risk: 60.2595%)
- `src/utils/dom.js` -> **Severity: 1.233** (Embedded: 0.0213 * Error Risk: 57.7931%)
- `src/utils/types.js` -> **Severity: 1.215** (Embedded: 0.023 * Error Risk: 52.7116%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `packages/main/index.js` -> **Severity: 2699.0** (Blast Radius: 26.99 * Doc Risk: 100.0%)
- `src/utils/util.js` -> **Severity: 1274.3** (Blast Radius: 12.743 * Doc Risk: 100.0%)
- `src/utils/types.js` -> **Severity: 1164.618** (Blast Radius: 13.199 * Doc Risk: 88.2353%)
- `src/utils/dom.js` -> **Severity: 685.3** (Blast Radius: 6.853 * Doc Risk: 100.0%)
- `packages/table/src/util.js` -> **Severity: 404.9** (Blast Radius: 4.049 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 49 literal sites + 2 sites through wrappers = 51

- `loadFromLocal` (function, debug_prints, primitive): 2 call sites in 1 files -- `examples/components/theme/localstorage.js`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 7813 call pairs -- scoped 21.2%, unique 0.1%, ambiguous 2.8%, external 76.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 4887 | 32.2% | 0.0% | 4.4% | 63.4% |
| html | 2923 | 2.7% | 0.2% | 0.0% | 97.1% |
| typescript | 3 | 33.3% | 0.0% | 0.0% | 66.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 400 source files by call graph, 0 headers by include count, 374 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/tree/src/model/node.js` | 52 (+1 possible) | 17 | 31 |
| `src/utils/lodash.js` | 26 | 31 | 349 |
| `src/utils/util.js` | 12 (+3 possible) | 14 | 5 |
| `packages/table/src/util.js` | 7 | 29 | 14 |
| `packages/date-picker/src/picker.vue` | 3 | 4 | 6 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| vue | 60 | 60 | 0 |
| element-ui | 41 | 70 | 0 |
| throttle-debounce | 5 | 5 | 0 |
| es6-promise | 3 | 3 | 0 |
| deepmerge | 2 | 2 | 0 |
| babel-regenerator-runtime | 1 | 1 | 0 |
| gulp | 1 | 1 | 0 |
| gulp-autoprefixer | 1 | 1 | 0 |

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
