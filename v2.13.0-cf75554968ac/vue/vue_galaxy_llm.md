# ARCHITECTURAL_BRIEF: vue
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/vuejs/vue` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 496 analyzed artifact(s), 66636 LOC.
- **Load-bearing artifact:** `src/platforms/web/entry-runtime-with-compiler.ts` -- 101 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `packages/compiler-sfc/src/compileScript.ts` -- pulls in 19 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/types/options.ts` at magnitude 1661.63 (structural weight, not risk).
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
| Total Artifacts | 508 |
| Analyzed Artifacts (Scanned) | 496 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 12 |
| Total LOC | 66636 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 97.6% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5739 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2086 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 21.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.9192 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 30 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 391 | 61925 | 78.8% |
| JAVASCRIPT | 35 | 1623 | 7.1% |
| HTML | 24 | 2027 | 4.8% |
| JSON | 12 | 222 | 2.4% |
| MARKDOWN | 11 | 0 | 2.2% |
| CSS | 10 | 717 | 2.0% |
| PLAINTEXT | 6 | 0 | 1.2% |
| YAML | 5 | 108 | 1.0% |
| SHELL | 2 | 14 | 0.4% |

## 4.1 SOURCE ENCODINGS
All 496 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 20%, Declarative / Non-Code 17%, Large Core Modules (3) 12%, Compute Cores Files 12%, Callbacks & Closures Files 12%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 479 | 96.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 17 | 3.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 12*

**Composition by Extension & Reason:**
- `no_extension`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.js`: 2x Excluded (ignored directory: dist)
- `.snap`: 2x Excluded (Unsupported Extension: '.snap')
- `.mjs`: 1x Excluded (ignored directory: dist)
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')
- `.woff2`: 1x Excluded (Explicitly Denied Extension: '.woff2')
- `.yaml`: 1x Excluded (Massive Static Asset Blob: 7018 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 98.9 | 20.1 | 6.3 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 84.3 | 41.8 | 50.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.6 | 2.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 6.4 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 18.6 | 7.1 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 12.7 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 31.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 30.8 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 65.0 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 99.9 | 0.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 150 | 60 | 1 | `types/test/v3/define-component-test.tsx` |
| cleanup | 34 | 21 | 0 | `test/unit/features/instance/methods-lifecycle.spec.ts` |
| guards | 240 | 71 | 2 | `test/unit/features/v3/reactivity/readonly.spec.ts` |
| danger | 1268 | 218 | 7 | `packages/compiler-sfc/src/compileScript.ts` |
| concurrency | 1090 | 94 | 3 | `test/e2e/todomvc.spec.ts` |
| connectivity | 1286 | 294 | 7 | `types/jsx.d.ts` |
| io | 133 | 33 | 0 | `examples/classic/todomvc/index.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 32 | 12 | 0 | `benchmarks/big-table/index.html` |
| serialization | 59 | 34 | 0 | `test/unit/modules/compiler/compiler-options.spec.ts` |
| regex | 329 | 82 | 2 | `src/compiler/parser/index.ts` |
| events | 310 | 58 | 1 | `test/unit/features/v3/apiWatch.spec.ts` |
| tests | 6907 | 146 | 42 | `test/unit/modules/compiler/parser.spec.ts` |
| docs | 307 | 98 | 1 | `types/jsx.d.ts` |
| debt | 536 | 95 | 3 | `test/unit/features/options/errorCaptured.spec.ts` |
| mutation | 12286 | 399 | 55 | `test/unit/features/v3/apiWatch.spec.ts` |
| dead_code | 226 | 78 | 1 | `types/test/options-test.ts` |
| credential | 3 | 2 | 0 | `test/e2e/commits.mock.ts` |
| threat | 1 | 1 | 0 | `packages/server-renderer/src/util.ts` |
| ml_ai | 19 | 10 | 0 | `test/unit/modules/vdom/patch/children.spec.ts` |
| ui | 298 | 52 | 1 | `types/test/v3/define-component-test.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `examples/classic/todomvc/index.html` (Hits: 14)
- `examples/composition/todomvc.html` (Hits: 11)
- `benchmarks/dbmon/index.html` (Hits: 8)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **entry-runtime-with-compiler.ts** (`src/platforms/web/entry-runtime-with-compiler.ts`) — 101 inbound connections
2. **util.ts** (`src/shared/util.ts`) — 98 inbound connections
3. **index.ts** (`src/core/util/index.ts`) — 68 inbound connections
4. **vnode.ts** (`src/core/vdom/vnode.ts`) — 49 inbound connections
5. **component.ts** (`src/types/component.ts`) — 44 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **compileScript.ts** (`packages/compiler-sfc/src/compileScript.ts`) — 19 outbound dependencies
2. **index.ts** (`src/v3/index.ts`) — 18 outbound dependencies
3. **index.d.ts** (`types/index.d.ts`) — 18 outbound dependencies
4. **lifecycle.ts** (`src/core/instance/lifecycle.ts`) — 14 outbound dependencies
5. **config.js** (`scripts/config.js`) — 12 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `compileScript` **(Many-Argument Workhorses)** (@ `packages/compiler-sfc/src/compileScript.ts`) -> Impact: **538.6** | LOC: 1176
  * *Intent:* /** * Compile `<script setup>` * It requires the whole SFC descriptor because we need to handle and merge * normal `<script>` + `<script setup>` if bo...
- `createPatchFunction` **(Compute Cores)** (@ `src/core/vdom/patch.ts`) -> Impact: **378.7** | LOC: 842
- `parse` **(Many-Argument Workhorses)** (@ `src/compiler/parser/index.ts`) -> Impact: **200.4** | LOC: 337
  * *Intent:* /** * Convert HTML string to AST. */
- `parseHTML` **(Many-Argument Workhorses)** (@ `src/compiler/parser/html-parser.ts`) -> Impact: **157.3** | LOC: 271
- `doWatch` **(Many-Argument Workhorses)** (@ `src/v3/apiWatch.ts`) -> Impact: **140.0** | LOC: 200
- `defineReactive` **(Many-Argument Workhorses)** (@ `src/core/observer/index.ts`) -> Impact: **114.7** | LOC: 87
  * *Intent:* /** * Define a reactive property on an Object. */
- `_createElement` **(Many-Argument Workhorses)** (@ `src/core/vdom/create-element.ts`) -> Impact: **107.6** | LOC: 95
- `addHandler` **(Many-Argument Workhorses)** (@ `src/compiler/helpers.ts`) -> Impact: **106.0** | LOC: 79
- `isReferenced` **(Many-Argument Workhorses)** (@ `packages/compiler-sfc/src/babelUtils.ts`) -> Impact: **104.4** | LOC: 168
  * *Intent:* /** * Copied from https://github.com/babel/babel/blob/main/packages/babel-types/src/validators/isReferenced.ts * To avoid runtime dependency on @babel...
- `patchVnode` **(Many-Argument Workhorses)** (@ `src/core/vdom/patch.ts`) -> Impact: **104.3** | LOC: 76

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `packages/compiler-sfc/src` | 13 | 2713.31 | 29.48% | 1.37% |
| `src/core/vdom` | 5 | 1935.1 | 74.04% | 1.82% |
| `src/types` | 8 | 1773.06 | 11.25% | 11.48% |
| `src/compiler/parser` | 5 | 1643.56 | 60.46% | 10.79% |
| `test/unit/features/v3` | 7 | 1527.9 | 38.06% | 0.0% |
| `src/core/instance` | 8 | 1305.06 | 62.86% | 1.42% |
| `src/core/util` | 9 | 1028.34 | 48.83% | 0.0% |
| `test/unit/features/directives` | 21 | 908.28 | 2.17% | 0.0% |
| `src/core/observer` | 6 | 888.32 | 49.48% | 0.0% |
| `src/compiler` | 7 | 848.28 | 48.91% | 3.93% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `types/v3-manual-apis.d.ts` -> **99.593%** Exposure
- `packages/server-renderer/src/webpack-plugin/client.ts` -> **97.9147%** Exposure
- `packages/server-renderer/types/index.d.ts` -> **97.0688%** Exposure
- `packages/server-renderer/src/webpack-plugin/server.ts` -> **93.5379%** Exposure
- `packages/server-renderer/src/create-basic-renderer.ts` -> **81.7574%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `benchmarks/dbmon/ENV.js` -> **100.0%** Exposure
- `benchmarks/dbmon/lib/memory-stats.js` -> **100.0%** Exposure
- `benchmarks/dbmon/lib/monitor.js` -> **100.0%** Exposure
- `packages/server-renderer/src/template-renderer/template-stream.ts` -> **100.0%** Exposure
- `src/compiler/codeframe.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `test/unit/features/options/errorCaptured.spec.ts` -> **0** Orphaned Functions | **43** Duplicates
- `test/unit/features/options/inject.spec.ts` -> **1** Orphaned Functions | **31** Duplicates
- `types/test/options-test.ts` -> **23** Orphaned Functions | **2** Duplicates
- `packages/server-renderer/test/ssr-string.spec.ts` -> **1** Orphaned Functions | **20** Duplicates
- `types/test/v3/define-component-test.tsx` -> **6** Orphaned Functions | **15** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `examples/classic/firebase/app.js` -> **99.9399%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `725` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/types/options.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.502)
- **Top Global Matches:** file_cluster_5: 6.502, file_cluster_7: 7.318, file_cluster_12: 9.369
- **Magnitude:** 1661.63 | **LOC:** 115 | **CtrlFlow:** 69.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **4**; blast radius 13.769; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (70.7%), Connectivity (formerly Api Exposure) (45.3%), Complexity Load (formerly Cognitive Load) (23.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.769
  * `Betweenness (structural):` 0.000776 | `Closeness (structural):` 0.170534
  * `Imports (Out-Degree: 4):` component, vnode, apiSetup, debug
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `packages/compiler-sfc/src/compileScript.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.973)
- **Top Global Matches:** file_cluster_6: 8.973, file_cluster_4: 9.764, file_cluster_12: 15.513
- **Magnitude:** 1565.04 | **LOC:** 1917 | **CtrlFlow:** 31.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **19**; blast radius 4.574; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.1%), Guard Balance (formerly Safety Score) (62.9%), Complexity Load (formerly Cognitive Load) (62.7%), Connectivity (formerly Api Exposure) (35.1%)
- **Documentation Coverage:** 86.7925% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compileScript` **(Many-Argument Workhorses)** (Impact: 538.6)
    * *Intent:* /** * Compile `<script setup>` * It requires the whole SFC descriptor because we need to handle and ...
  * `inferRuntimeType` **(Compute Cores)** (Impact: 80.5)
  * `walkDeclaration` **(Many-Argument Workhorses)** (Impact: 63.2)
  * `analyzeBindingsFromOptions` **(Compute Cores)** (Impact: 40.5)
  * `walkPattern` **(Many-Argument Workhorses)** (Impact: 39.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 91 instances
* *State Mutation (weighted view):* 283
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 374`, Structural Keywords (return/def/void/export) `structural_boundaries: 271`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 54`, State Mutation `state_mutation: 101`, Commented-Out Code `dead_code: 14`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 8`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.574
  * `Betweenness (structural):` 0.028452 | `Closeness (structural):` 0.101529
  * `Imports (Out-Degree: 14):` babelUtils, cssVars, parseComponent, rewriteDefault, types, warn, parser, types...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/core/vdom/patch.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.196)
- **Top Global Matches:** file_cluster_6: 6.196, file_cluster_8: 11.837, file_cluster_4: 13.336
- **Magnitude:** 1303.9 | **LOC:** 908 | **CtrlFlow:** 33.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 1.547; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createPatchFunction` **(Compute Cores)** (Impact: 378.7)
  * `patchVnode` **(Many-Argument Workhorses)** (Impact: 104.3)
  * `hydrate` **(Many-Argument Workhorses)** (Impact: 92.5)
    * *Intent:* // Note: this is a browser-only function so we can assume elms are DOM nodes.
  * `updateChildren` **(Many-Argument Workhorses)** (Impact: 78.3)
  * `patch` **(Many-Argument Workhorses)** (Impact: 65.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 86 instances
* *State Mutation (weighted view):* 260
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 185`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 88`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.547
  * `Betweenness (structural):` 0.001313 | `Closeness (structural):` 0.053876
  * `Imports (Out-Degree: 9):` config, lifecycle, traverse, index, template-ref, vnode, constants, element
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/compiler/parser/index.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.75)
- **Top Global Matches:** file_cluster_6: 5.75, file_cluster_4: 10.792, file_cluster_8: 14.589
- **Magnitude:** 1079.94 | **LOC:** 1000 | **CtrlFlow:** 30.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **9**; blast radius 2.574; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.0%), Guard Balance (formerly Safety Score) (69.0%)
- **Documentation Coverage:** 95.3488% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 200.4)
    * *Intent:* /** * Convert HTML string to AST. */
  * `chars` **(Many-Argument Workhorses)** (Impact: 75.8)
  * `processAttrs` **(Compute Cores)** (Impact: 66.8)
  * `start` **(Many-Argument Workhorses)** (Impact: 65.8)
  * `processSlotContent` **(Compute Cores)** (Impact: 52.4)
    * *Intent:* // handle content being passed to a component as slot, // e.g. <template slot="xxx">, <div slot-scop...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 106 instances
* *State Mutation (weighted view):* 335
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 187`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 35`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 123`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.574
  * `Betweenness (structural):` 0.004203 | `Closeness (structural):` 0.107555
  * `Imports (Out-Degree: 8):` model, helpers, filter-parser, html-parser, text-parser, env, he, util...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `test/unit/features/v3/apiWatch.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.02)
- **Top Global Matches:** file_cluster_10: 7.02, file_cluster_12: 8.69, file_cluster_11: 9.122
- **Magnitude:** 731.36 | **LOC:** 1235 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.643; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Guard Balance (formerly Safety Score) (49.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setup` **(Callbacks & Closures)** (Impact: 2.8)
  * `setup` **(Callbacks & Closures)** (Impact: 2.6)
  * `render` **(Interface Declarations)** (Impact: 2.1)
  * `render` **(Interface Declarations)** (Impact: 2.1)
  * `setup` **(Callbacks & Closures)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 83 instances
* *Amplified Cascading Flux:* 21 instances
* *Async & Concurrency (weighted view):* 521
* *State Mutation (weighted view):* 147
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 230`, Calls & Signatures With Arguments `args: 170`, Function Declarations `func_start: 77`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 105`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* Async & Concurrency `concurrency: 106`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 182`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.643
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` observer, util, component, v3, vue
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/compiler/codegen/index.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.385)
- **Top Global Matches:** file_cluster_6: 5.385, file_cluster_4: 10.929, file_cluster_8: 14.18
- **Magnitude:** 682.12 | **LOC:** 669 | **CtrlFlow:** 36.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **7**; blast radius 1.213; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.7%), Guard Balance (formerly Safety Score) (66.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `genElement` **(Compute Cores)** (Impact: 66.6)
  * `genScopedSlots` **(Many-Argument Workhorses)** (Impact: 42.8)
  * `genChildren` **(Many-Argument Workhorses)** (Impact: 40.8)
  * `genData` **(Many-Argument Workhorses)** (Impact: 40.5)
  * `genScopedSlot` **(Compute Cores)** (Impact: 32.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 59 instances
* *State Mutation (weighted view):* 187
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 147`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 69`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.213
  * `Betweenness (structural):` 0.00311 | `Closeness (structural):` 0.055086
  * `Imports (Out-Degree: 7):` index, helpers, index, events, types, util, compiler
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/core/instance/lifecycle.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.329)
- **Top Global Matches:** file_cluster_6: 6.329, file_cluster_4: 11.83, file_cluster_8: 14.144
- **Magnitude:** 442.14 | **LOC:** 422 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **14**; blast radius 1.859; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (77.9%), Guard Balance (formerly Safety Score) (73.4%), Connectivity (formerly Api Exposure) (66.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `updateChildComponent` **(Many-Argument Workhorses)** (Impact: 71.4)
  * `mountComponent` **(Many-Argument Workhorses)** (Impact: 42.9)
  * `lifecycleMixin` **(Compute Cores)** (Impact: 29.7)
  * `callHook` **(Many-Argument Workhorses)** (Impact: 21.5)
  * `_update` **(Many-Argument Workhorses)** (Impact: 19.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 54 instances
* *State Mutation (weighted view):* 169
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 61`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 14`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.859
  * `Betweenness (structural):` 0.004006 | `Closeness (structural):` 0.139612
  * `Imports (Out-Degree: 16):` config, dep, index, watcher, index, perf, vnode, events...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/core/util/options.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.191)
- **Top Global Matches:** file_cluster_5: 8.191, file_cluster_7: 9.531, file_cluster_12: 9.712
- **Magnitude:** 407.28 | **LOC:** 490 | **CtrlFlow:** 29.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **9**; blast radius 4.331; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.4%), Connectivity (formerly Api Exposure) (62.0%)
- **Documentation Coverage:** 42.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `watch` **(Many-Argument Workhorses)** (Impact: 28.3)
    * *Intent:* /** * Watchers. * * Watchers hashes should not overwrite one * another, so we merge them as arrays. ...
  * `mergeOptions` **(Many-Argument Workhorses)** (Impact: 26.4)
    * *Intent:* /** * Merge two option objects into a new one. * Core utility used in both instantiation and inherit...
  * `mergeDataOrFn` **(Many-Argument Workhorses)** (Impact: 26.1)
    * *Intent:* /** * Data */
  * `normalizeProps` **(Compute Cores)** (Impact: 25.8)
    * *Intent:* /** * Ensure all props option syntax are normalized into the * Object-based format. */
  * `resolveAsset` **(Many-Argument Workhorses)** (Impact: 25.8)
    * *Intent:* /** * Resolve an asset. * This function is used because child instances need access * to assets defi...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 110
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 94`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, State Mutation `state_mutation: 38`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.331
  * `Betweenness (structural):` 0.002287 | `Closeness (structural):` 0.166576
  * `Imports (Out-Degree: 9):` config, index, debug, env, lang, constants, util, component...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `packages/server-renderer/src/render.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.061)
- **Top Global Matches:** file_cluster_6: 7.061, file_cluster_4: 9.892, file_cluster_12: 16.416
- **Magnitude:** 383.34 | **LOC:** 460 | **CtrlFlow:** 25.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 1.055; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (62.7%), Complexity Load (formerly Cognitive Load) (58.5%), Concurrency Surface (formerly Concurrency) (56.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `renderComponent` **(Many-Argument Workhorses)** (Impact: 45.1)
  * `renderAsyncComponent` **(Many-Argument Workhorses)** (Impact: 37.2)
  * `renderStartingTag` **(Many-Argument Workhorses)** (Impact: 36.2)
  * `renderNode` **(Compute Cores)** (Impact: 25.1)
  * `renderElement` **(Many-Argument Workhorses)** (Impact: 21.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 30 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 97
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 78`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 37`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.055
  * `Betweenness (structural):` 0.003124 | `Closeness (structural):` 0.012121
  * `Imports (Out-Degree: 12):` compiler, runtime-helpers, render-context, util, debug, options, create-component, vnode...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/compiler-sfc/src/babelUtils.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.163)
- **Top Global Matches:** file_cluster_6: 9.163, file_cluster_8: 9.861, file_cluster_4: 17.011
- **Magnitude:** 374.64 | **LOC:** 424 | **CtrlFlow:** 42.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 1.315; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (83.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.6%), Connectivity (formerly Api Exposure) (50.1%)
- **Documentation Coverage:** 95.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `isReferenced` **(Many-Argument Workhorses)** (Impact: 104.4)
    * *Intent:* /** * Copied from https://github.com/babel/babel/blob/main/packages/babel-types/src/validators/isRef...
  * `walkIdentifiers` **(Many-Argument Workhorses)** (Impact: 61.5)
  * `enter` **(Compute Cores)** (Impact: 36.5)
  * `extractIdentifiers` **(Compute Cores)** (Impact: 24.7)
  * `walkBlockDeclarations` **(Compute Cores)** (Impact: 20.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 101`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.315
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.087844
  * `Imports (Out-Degree: 0):` types, estree-walker
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/core/observer/index.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.627)
- **Top Global Matches:** file_cluster_8: 10.627, file_cluster_6: 19.036, file_cluster_3: 21.616
- **Magnitude:** 365.0 | **LOC:** 340 | **CtrlFlow:** 36.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **5**; blast radius 7.924; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Connectivity (formerly Api Exposure) (81.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.5%)
- **Documentation Coverage:** 21.875% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `defineReactive` **(Many-Argument Workhorses)** (Impact: 114.7)
    * *Intent:* /** * Define a reactive property on an Object. */
  * `set` **(Many-Argument Workhorses)** (Impact: 42.7)
  * `observe` **(Compute Cores)** (Impact: 31.0)
    * *Intent:* // helpers /** * Attempt to create an observer instance for a value, * returns the new observer if s...
  * `del` **(Compute Cores)** (Impact: 29.8)
  * `reactiveSetter` **(Compute Cores)** (Impact: 25.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.924
  * `Betweenness (structural):` 0.006718 | `Closeness (structural):` 0.188052
  * `Imports (Out-Degree: 9):` v3, index, vnode, array, dep
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `src/compiler/parser/html-parser.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 11.744)
- **Top Global Matches:** file_cluster_3: 11.744, file_cluster_8: 14.225, file_cluster_6: 26.581
- **Magnitude:** 357.76 | **LOC:** 342 | **CtrlFlow:** 32.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 4.144; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.0%), Guard Balance (formerly Safety Score) (67.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseHTML` **(Many-Argument Workhorses)** (Impact: 157.3)
  * `parseEndTag` **(Many-Argument Workhorses)** (Impact: 52.4)
  * `handleStartTag` **(Compute Cores)** (Impact: 26.5)
  * `parseStartTag` **(I/O & Config Routines)** (Impact: 7.3)
  * `shouldIgnoreFirstNewline` **(Callbacks & Closures)** (Impact: 5.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 95
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 33`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.144
  * `Betweenness (structural):` 0.000891 | `Closeness (structural):` 0.109592
  * `Imports (Out-Degree: 4):` lang, util, compiler, util
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/compiler/helpers.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.466)
- **Top Global Matches:** file_cluster_4: 7.466, file_cluster_12: 10.847, file_cluster_6: 11.783
- **Magnitude:** 324.36 | **LOC:** 244 | **CtrlFlow:** 35.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **3**; blast radius 2.9; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addHandler` **(Many-Argument Workhorses)** (Impact: 106.0)
  * `addDirective` **(Many-Argument Workhorses)** (Impact: 19.2)
  * `addAttr` **(Many-Argument Workhorses)** (Impact: 15.3)
  * `getBindingAttr` **(Compute Cores)** (Impact: 14.8)
  * `getAndRemoveAttr` **(Compute Cores)** (Impact: 13.0)
    * *Intent:* // note: this only removes the attr from the Array (attrsList) so that it // doesn't get processed b...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 88
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 30`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.9
  * `Betweenness (structural):` 0.00013 | `Closeness (structural):` 0.095579
  * `Imports (Out-Degree: 3):` filter-parser, util, compiler
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/v3/apiWatch.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.487)
- **Top Global Matches:** file_cluster_5: 8.487, file_cluster_12: 10.001, file_cluster_7: 11.448
- **Magnitude:** 319.86 | **LOC:** 354 | **CtrlFlow:** 28.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **9**; blast radius 2.072; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Complexity Load (formerly Cognitive Load) (71.4%), Guard Balance (formerly Safety Score) (64.9%), Connectivity (formerly Api Exposure) (53.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `doWatch` **(Many-Argument Workhorses)** (Impact: 140.0)
  * `run` **(I/O & Config Routines)** (Impact: 11.7)
    * *Intent:* // overwrite default run
  * `watch` **(Generic / Templated Code)** (Impact: 8.7)
    * *Intent:* // implementation
  * `getter` **(Callbacks & Closures)** (Impact: 8.7)
  * `call` **(Callbacks & Closures)** (Impact: 8.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 62
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 9`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.072
  * `Betweenness (structural):` 0.00129 | `Closeness (structural):` 0.153466
  * `Imports (Out-Degree: 13):` scheduler, watcher, currentInstance, debug, computed, reactive, ref, traverse...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/core/instance/state.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.967)
- **Top Global Matches:** file_cluster_12: 7.967, file_cluster_4: 9.409, file_cluster_7: 10.017
- **Magnitude:** 298.08 | **LOC:** 394 | **CtrlFlow:** 23.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 0.877; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (84.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.5%), Complexity Load (formerly Cognitive Load) (58.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `initComputed` **(Compute Cores)** (Impact: 31.5)
  * `initData` **(Compute Cores)** (Impact: 23.2)
  * `initProps` **(Many-Argument Workhorses)** (Impact: 21.8)
  * `defineComputed` **(Many-Argument Workhorses)** (Impact: 21.4)
  * `initMethods` **(Compute Cores)** (Impact: 16.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 77
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.877
  * `Betweenness (structural):` 0.000227 | `Closeness (structural):` 0.100113
  * `Imports (Out-Degree: 15):` config, dep, index, watcher, index, lifecycle, component, v3...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `packages/server-renderer/test/ssr-string.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.107)
- **Top Global Matches:** file_cluster_10: 6.107, file_cluster_11: 7.729, file_cluster_15: 8.22
- **Magnitude:** 297.14 | **LOC:** 2167 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.643; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (88.7%), Guard Balance (formerly Safety Score) (48.5%), Complexity Load (formerly Cognitive Load) (7.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `nestedPrefetch` **(Callbacks & Closures)** (Impact: 2.4)
  * `testAsync` **(Callbacks & Closures)** (Impact: 2.2)
  * `Foo` **(Callbacks & Closures)** (Impact: 2.2)
  * `Bar` **(Callbacks & Closures)** (Impact: 2.2)
  * `testAsync` **(Callbacks & Closures)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 106
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 299`, Calls & Signatures With Arguments `args: 280`, Function Declarations `func_start: 73`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 27`, Duplicated Logic `duplicate_logic: 20`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 31`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 111`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.643
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` utils, index, vm, vue
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `benchmarks/dbmon/ENV.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.669)
- **Top Global Matches:** file_cluster_15: 5.669, file_cluster_11: 7.398, file_cluster_16: 7.665
- **Magnitude:** 260.64 | **LOC:** 212 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.753; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generateRow` **(Many-Argument Workhorses)** (Impact: 32.4)
  * `getData` **(Compute Cores)** (Impact: 20.3)
  * `getElapsedClassName` **(Compute Cores)** (Impact: 7.7)
  * `countClassName` **(Compute Cores)** (Impact: 7.7)
  * `updateQuery` **(Compute Cores)** (Impact: 6.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 52 instances
* *State Mutation (weighted view):* 166
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 10`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 62`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.753
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00202
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/shared/util.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 10.319)
- **Top Global Matches:** file_cluster_14: 10.319, file_cluster_5: 10.536, file_cluster_7: 10.957
- **Magnitude:** 251.04 | **LOC:** 379 | **CtrlFlow:** 30.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **98** in-repo importer(s); blast radius 58.33; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 22.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `looseEqual` **(Defensive Guards)** (Impact: 34.9)
    * *Intent:* /** * Check if two values are loosely equal - that is, * if they are plain objects, do they have the...
  * `hasChanged` **(Compute Cores)** (Impact: 9.0)
    * *Intent:* // https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/is#polyfi...
  * `noop` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* /* eslint-disable no-unused-vars */ /** * Perform no operation. * Stubbing args to make Flow happy w...
  * `no` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* /** * Always return false. */
  * `remove` **(Compute Cores)** (Impact: 7.6)
    * *Intent:* /** * Remove an item from an array. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 33`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 46`, State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 38`, Async & Concurrency `concurrency: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 27`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 58.33
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.343011
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 98):` (Excluded from Brief to save tokens)

### `src/platforms/web/runtime/modules/transition.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.556)
- **Top Global Matches:** file_cluster_8: 9.556, file_cluster_6: 10.986, file_cluster_4: 18.803
- **Magnitude:** 240.2 | **LOC:** 342 | **CtrlFlow:** 35.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 1.11; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (65.8%), Guard Balance (formerly Safety Score) (58.0%), Connectivity (formerly Api Exposure) (36.4%), Complexity Load (formerly Cognitive Load) (31.2%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `enter` **(Many-Argument Workhorses)** (Impact: 100.7)
  * `leave` **(Compute Cores)** (Impact: 60.8)
  * `performLeave` **(I/O & Config Routines)** (Impact: 15.8)
  * `getHookArgumentsLength` **(Compute Cores)** (Impact: 9.3)
    * *Intent:* /** * Normalize a transition hook's argument length. The hook may be: * - a merged hook (invoker) wi...
  * `checkDuration` **(State Mutators)** (Impact: 8.8)
    * *Intent:* // only used in dev mode
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.11
  * `Betweenness (structural):` 0.000666 | `Closeness (structural):` 0.043812
  * `Imports (Out-Degree: 8):` lifecycle, index, index, vnode, util, vnode, transition-util
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/compiler-sfc/src/parseComponent.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.536)
- **Top Global Matches:** file_cluster_6: 7.536, file_cluster_4: 9.953, file_cluster_9: 16.372
- **Magnitude:** 227.68 | **LOC:** 221 | **CtrlFlow:** 26.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **6**; blast radius 17.396; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.1%), Complexity Load (formerly Cognitive Load) (57.5%), Connectivity (formerly Api Exposure) (54.5%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseComponent` **(Many-Argument Workhorses)** (Impact: 67.8)
    * *Intent:* /** * Parse a single-file component (*.vue) file into an SFC Descriptor Object. */
  * `start` **(Many-Argument Workhorses)** (Impact: 34.2)
  * `end` **(Compute Cores)** (Impact: 18.6)
  * `checkAttrs` **(Compute Cores)** (Impact: 11.1)
  * `padContent` **(Compute Cores)** (Impact: 9.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 25`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.396
  * `Betweenness (structural):` 0.028003 | `Closeness (structural):` 0.1213
  * `Imports (Out-Degree: 5):` compileScript, types, html-parser, de-indent, util, compiler
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `src/core/util/props.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.163)
- **Top Global Matches:** file_cluster_4: 8.163, file_cluster_6: 11.069, file_cluster_12: 11.66
- **Magnitude:** 213.26 | **LOC:** 255 | **CtrlFlow:** 30.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **4**; blast radius 3.019; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (63.7%), Complexity Load (formerly Cognitive Load) (48.2%), Connectivity (formerly Api Exposure) (14.2%)
- **Documentation Coverage:** 69.2308% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assertProp` **(Many-Argument Workhorses)** (Impact: 43.8)
    * *Intent:* /** * Assert whether a prop is valid. */
  * `validateProp` **(Many-Argument Workhorses)** (Impact: 28.7)
  * `getPropDefaultValue` **(Many-Argument Workhorses)** (Impact: 23.9)
    * *Intent:* /** * Get the default value of a prop. */
  * `assertType` **(Many-Argument Workhorses)** (Impact: 21.7)
  * `getInvalidTypeMessage` **(Many-Argument Workhorses)** (Impact: 13.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 17`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.019
  * `Betweenness (structural):` 0.000431 | `Closeness (structural):` 0.160324
  * `Imports (Out-Degree: 4):` index, debug, util, component
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `test/unit/features/v3/setupTemplateRef.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.683)
- **Top Global Matches:** file_cluster_12: 7.683, file_cluster_7: 9.027, file_cluster_10: 9.848
- **Magnitude:** 210.88 | **LOC:** 502 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.643; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (49.0%), Complexity Load (formerly Cognitive Load) (48.0%), Dead Code Surface (formerly Dead Code) (6.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `render` **(Compute Cores)** (Impact: 4.5)
  * `render` **(Compute Cores)** (Impact: 3.2)
  * `render` **(Compute Cores)** (Impact: 3.0)
  * `render` **(Compute Cores)** (Impact: 3.0)
  * `render` **(Compute Cores)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 18 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 120
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 48`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 16`, Commented-Out Code `dead_code: 2`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* Async & Concurrency `concurrency: 30`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 66`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.643
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` index, vue
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/server-renderer/src/optimizing-compiler/codegen.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.713)
- **Top Global Matches:** file_cluster_4: 6.713, file_cluster_15: 9.459, file_cluster_9: 10.233
- **Magnitude:** 209.88 | **LOC:** 261 | **CtrlFlow:** 30.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 0.961; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Complexity Load (formerly Cognitive Load) (60.7%), Guard Balance (formerly Safety Score) (59.9%), Connectivity (formerly Api Exposure) (41.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `genSSRElement` **(Compute Cores)** (Impact: 34.4)
  * `elementToSegments` **(Compute Cores)** (Impact: 22.3)
  * `elementToOpenTagSegments` **(Compute Cores)** (Impact: 21.4)
  * `nodesToSegments` **(Compute Cores)** (Impact: 14.9)
  * `flattenSegments` **(Compute Cores)** (Impact: 12.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`
* *Risk/State:* State Mutation `state_mutation: 16`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.961
  * `Betweenness (structural):` 0.000388 | `Closeness (structural):` 0.011773
  * `Imports (Out-Degree: 5):` util, modules, optimizer, index, compiler
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/core/observer/watcher.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.023)
- **Top Global Matches:** file_cluster_4: 8.023, file_cluster_6: 9.474, file_cluster_12: 12.797
- **Magnitude:** 205.0 | **LOC:** 279 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **7**; blast radius 12.281; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.5%), Connectivity (formerly Api Exposure) (57.0%), Complexity Load (formerly Cognitive Load) (40.5%)
- **Documentation Coverage:** 11.7647% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Many-Argument Workhorses)** (Impact: 44.7)
  * `run` **(I/O & Config Routines)** (Impact: 8.4)
    * *Intent:* /** * Scheduler job interface. * Will be called by the scheduler. */
  * `teardown` **(I/O & Config Routines)** (Impact: 6.8)
    * *Intent:* /** * Remove self from all dependencies' subscriber list. */
  * `update` **(I/O & Config Routines)** (Impact: 5.5)
    * *Intent:* /** * Subscriber interface. * Will be called when a dependency changes. */
  * `get` **(Defensive Guards)** (Impact: 5.2)
    * *Intent:* /** * Evaluate the getter, and re-collect dependencies. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 110
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 42`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.281
  * `Betweenness (structural):` 0.004119 | `Closeness (structural):` 0.170859
  * `Imports (Out-Degree: 10):` index, dep, scheduler, traverse, component, debug, effectScope
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/core/vdom/create-element.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.309)
- **Top Global Matches:** file_cluster_8: 10.309, file_cluster_6: 11.83, file_cluster_4: 19.485
- **Magnitude:** 202.58 | **LOC:** 173 | **CtrlFlow:** 36.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 1.447; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.3%), Guard Balance (formerly Safety Score) (71.1%), Connectivity (formerly Api Exposure) (27.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_createElement` **(Many-Argument Workhorses)** (Impact: 107.6)
  * `applyNS` **(Many-Argument Workhorses)** (Impact: 18.9)
  * `createElement` **(Many-Argument Workhorses)** (Impact: 11.5)
    * *Intent:* // wrapper function for providing a more flexible interface // without getting yelled at by flow
  * `registerDeepBindings` **(Compute Cores)** (Impact: 4.6)
    * *Intent:* // ref #5318 // necessary to ensure parent re-render when deep bindings like :style and // :class ar...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.447
  * `Betweenness (structural):` 0.006137 | `Closeness (structural):` 0.127779
  * `Imports (Out-Degree: 11):` config, traverse, index, create-component, index, vnode, component, vnode
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `src/types/ssr.ts` (TYPESCRIPT) | Magnitude: 19.46 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Public / Exported Surface (api: 4), Variable Declarations (core_var_decl: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `test/unit/features/v3/reactivity/shallowReactive.spec.ts` (TYPESCRIPT) | Magnitude: 19.0 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Test Assertions (test: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Calls & Signatures With Arguments (args: 7)
- `test/unit/features/v3/apiInject.spec.ts` (TYPESCRIPT) | Magnitude: 96.5 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 265), Structural Keywords (return/def/void/export) (structural_boundaries: 76), Calls & Signatures With Arguments (args: 70), Variable Declarations (core_var_decl: 61)
- `scripts/gen-release-note.js` (JAVASCRIPT) | Magnitude: 2.9 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Variable Declarations (core_var_decl: 4), snake_case Names (design_snake_case: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `test/unit/features/global-api/observable.spec.ts` (TYPESCRIPT) | Magnitude: 4.92 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 5), Test Assertions (test: 4)
- `test/unit/features/options/computed.spec.ts` (TYPESCRIPT) | Magnitude: 29.36 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 229), Test Assertions (test: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Calls & Signatures With Arguments (args: 36)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `test/unit/features/v3/reactivity/reactive.spec.ts` (TYPESCRIPT) | Magnitude: 17.78 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 194), Test Assertions (test: 72), Variable Declarations (core_var_decl: 51), snake_case Names (design_snake_case: 45)
- `packages/compiler-sfc/test/compileScript.spec.ts` (TYPESCRIPT) | Magnitude: 125.1 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1253), Structural Keywords (return/def/void/export) (structural_boundaries: 190), Calls & Signatures With Arguments (args: 130), Variable Declarations (core_var_decl: 126)
- `src/v3/index.ts` (TYPESCRIPT) | Magnitude: 23.1 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Public / Exported Surface (api: 20), Imports & Includes (import: 18)
- `test/unit/features/v3/useCssVars.spec.ts` (TYPESCRIPT) | Magnitude: 25.84 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Calls & Signatures With Arguments (args: 13), Closures & Lambdas (closures: 8)
- `src/platforms/web/runtime/modules/events.ts` (TYPESCRIPT) | Magnitude: 79.82 | Delta: **0.103** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Short-Circuit Boolean Operators (short_circuit: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Variable Declarations (core_var_decl: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `benchmarks/svg/index.html` (HTML) | Magnitude: 58.72 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Structural Keywords (return/def/void/export) (structural_boundaries: 13), State Mutation (state_mutation: 12), Variable Declarations (core_var_decl: 11)
- `examples/composition/svg.html` (HTML) | Magnitude: 36.92 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 138), Variable Declarations (core_var_decl: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 20), snake_case Names (design_snake_case: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/core/vdom/helpers/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `packages/compiler-sfc/src/index.ts` (TYPESCRIPT) | Magnitude: 29.44 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Public / Exported Surface (api: 14), Imports & Includes (import: 14), Space Indentation (indent_spaces: 6)
- `src/core/util/index.ts` (TYPESCRIPT) | Magnitude: 23.68 | Delta: **0.157** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 9), Imports & Includes (import: 9)
- `types/index.d.ts` (TYPESCRIPT) | Magnitude: 1.72 | Delta: **0.18** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Imports & Includes (import: 20), Public / Exported Surface (api: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `test/unit/modules/vdom/modules/directive.spec.ts` (TYPESCRIPT) | Magnitude: 16.16 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Test Assertions (test: 5), Variable Declarations (core_var_decl: 5)
- `src/platforms/web/compiler/directives/html.ts` (TYPESCRIPT) | Magnitude: 4.84 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Space Indentation (indent_spaces: 3), Branches & Conditionals (branch: 2), Imports & Includes (import: 2)
- `src/platforms/web/compiler/directives/text.ts` (TYPESCRIPT) | Magnitude: 4.84 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Space Indentation (indent_spaces: 3), Branches & Conditionals (branch: 2), Imports & Includes (import: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `packages/server-renderer/src/optimizing-compiler/optimizer.ts` (TYPESCRIPT) | Magnitude: 117.04 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 94), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Branches & Conditionals (branch: 18), Short-Circuit Boolean Operators (short_circuit: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `src/core/global-api/index.ts` (TYPESCRIPT) | Magnitude: 27.24 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Imports & Includes (import: 11), State Mutation (state_mutation: 10)
- `src/core/instance/render-helpers/resolve-scoped-slots.ts` (TYPESCRIPT) | Magnitude: 39.4 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Branches & Conditionals (branch: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 5), State Mutation (state_mutation: 4)
- `types/v3-setup-context.d.ts` (TYPESCRIPT) | Magnitude: 1.08 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 31), Space Indentation (indent_spaces: 20), Generics & Type Parameters (generics: 13), Calls & Signatures With Arguments (args: 8)
- `types/test/v3/reactivity-test.ts` (TYPESCRIPT) | Magnitude: 44.7 | Delta: **0.153** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 223), Generics & Type Parameters (generics: 60), Variable Declarations (core_var_decl: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `src/core/instance/render.ts` (TYPESCRIPT) | Magnitude: 121.96 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 120), Structural Keywords (return/def/void/export) (structural_boundaries: 22), State Mutation (state_mutation: 20), Variable Declarations (core_var_decl: 17)
- `src/core/vdom/helpers/merge-hook.ts` (TYPESCRIPT) | Magnitude: 41.7 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), State Mutation (state_mutation: 7), Branches & Conditionals (branch: 5), Variable Declarations (core_var_decl: 5)
- `src/core/util/env.ts` (TYPESCRIPT) | Magnitude: 55.76 | Delta: **0.124** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Variable Declarations (core_var_decl: 22), Public / Exported Surface (api: 20)
- `test/helpers/shim-done.ts` (TYPESCRIPT) | Magnitude: 33.42 | Delta: **0.147** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Calls & Signatures With Arguments (args: 5), Closures & Lambdas (closures: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `packages/compiler-sfc/src/templateCompilerModules/srcset.ts` (TYPESCRIPT) | Magnitude: 27.82 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Branches & Conditionals (branch: 8), Calls & Signatures With Arguments (args: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/platforms/web/runtime-with-compiler.ts` -> **Severity: 4.187** (Bridge: 0.0419 * Flux: 99.9743%)
- `packages/compiler-sfc/src/compileScript.ts` -> **Severity: 2.819** (Bridge: 0.0285 * Flux: 99.0882%)
- `packages/compiler-sfc/src/parseComponent.ts` -> **Severity: 2.8** (Bridge: 0.028 * Flux: 99.9998%)
- `src/platforms/web/entry-runtime-with-compiler.ts` -> **Severity: 2.742** (Bridge: 0.0548 * Flux: 50.0%)
- `src/core/vdom/create-component.ts` -> **Severity: 2.202** (Bridge: 0.0221 * Flux: 99.7795%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/shared/util.ts` -> **Severity: 27.441** (Embedded: 0.343 * Error Risk: 80.0%)
- `src/types/component.ts` -> **Severity: 16.402** (Embedded: 0.205 * Error Risk: 80.0%)
- `src/types/vnode.ts` -> **Severity: 14.586** (Embedded: 0.1823 * Error Risk: 80.0%)
- `src/core/util/next-tick.ts` -> **Severity: 14.43** (Embedded: 0.1867 * Error Risk: 77.2973%)
- `src/core/util/error.ts` -> **Severity: 13.721** (Embedded: 0.1715 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/types/component.ts` -> **Severity: 3856.1** (Blast Radius: 38.561 * Doc Risk: 100.0%)
- `packages/compiler-sfc/src/types.ts` -> **Severity: 3541.4** (Blast Radius: 35.414 * Doc Risk: 100.0%)
- `src/core/vdom/vnode.ts` -> **Severity: 2503.1** (Blast Radius: 25.031 * Doc Risk: 100.0%)
- `src/core/util/env.ts` -> **Severity: 1337.1** (Blast Radius: 13.371 * Doc Risk: 100.0%)
- `src/shared/util.ts` -> **Severity: 1322.149** (Blast Radius: 58.33 * Doc Risk: 22.6667%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 96 literal sites + 15 sites through wrappers = 111

- `step` (function, debug_prints, primitive): 9 call sites in 1 files -- `scripts/release.js`
- `warn` (function, debug_prints, primitive): 3 call sites in 1 files -- `packages/server-renderer/src/webpack-plugin/util.ts`
- `warn` (function, debug_prints, primitive): 2 call sites in 1 files -- `packages/compiler-sfc/src/warn.ts`
- `tip` (function, debug_prints, primitive): 1 call sites in 1 files -- `packages/server-renderer/src/webpack-plugin/util.ts`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 7228 call pairs -- scoped 28.0%, unique 0.0%, ambiguous 12.2%, external 59.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 6690 | 29.4% | 0.0% | 12.5% | 58.1% |
| javascript | 330 | 12.7% | 0.0% | 13.3% | 73.9% |
| html | 204 | 7.8% | 0.0% | 0.0% | 92.2% |
| shell | 4 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 341 source files by call graph, 0 headers by include count, 155 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/shared/util.ts` | 73 (+15 possible) | 143 | 136 |
| `src/v3/h.ts` | 49 | 293 | 1 |
| `src/v3/reactivity/ref.ts` | 26 | 29 | 43 |
| `src/v3/reactivity/reactive.ts` | 22 | 15 | 23 |
| `src/core/util/env.ts` | 14 | 11 | 25 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| vue | 104 | 104 | 0 |
| postcss | 5 | 5 | 0 |
| @babel/parser | 4 | 4 | 0 |
| hash-sum | 4 | 4 | 0 |
| source-map | 4 | 4 | 0 |
| vitest | 4 | 4 | 0 |
| webpack | 4 | 4 | 0 |
| @vue/compiler-sfc | 3 | 3 | 0 |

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
