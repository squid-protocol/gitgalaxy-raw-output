# ARCHITECTURAL_BRIEF: ionic-framework
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/ionic-team/ionic-framework.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2568 analyzed artifact(s), 171766 LOC.
- **Load-bearing artifact:** `core/src/utils/test/playwright/index.ts` -- 417 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `packages/react/src/components/proxies.ts` -- pulls in 74 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `packages/docs/.npmrc` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 9447 |
| Analyzed Artifacts (Scanned) | 2568 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 6879 |
| Total LOC | 171766 |
| Volatility Index | 0.004 |
| % Scanned of codebase = | 27.2% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.8232 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3483 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 2.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.0695 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 168 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 1365 | 97706 | 53.2% |
| HTML | 485 | 50349 | 18.9% |
| CSS | 432 | 15962 | 16.8% |
| JAVASCRIPT | 69 | 3488 | 2.7% |
| JSON | 53 | 1774 | 2.1% |
| MARKDOWN | 49 | 0 | 1.9% |
| YAML | 38 | 1990 | 1.5% |
| PLAINTEXT | 26 | 1 | 1.0% |
| XML | 22 | 0 | 0.9% |
| SHELL | 21 | 326 | 0.8% |
| GROOVY | 3 | 67 | 0.1% |
| JAVA | 3 | 37 | 0.1% |
| DOCKERFILE | 1 | 2 | 0.0% |
| BATCH | 1 | 64 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 2567 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 36%, Declarative / Non-Code 35%, Callbacks & Closures Files 8%, Large Core Modules 4%, Large Core Modules (3) 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 2492 | 97.0% |
| Unknown | 1 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 74 | 2.9% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 6879*

**Composition by Extension & Reason:**
- `.png`: 6781x Excluded (Explicitly Denied Extension: '.png')
- `no_extension`: 28x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: docs), 1x Unsupported Format (.undeterminable)
- `.json`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: docs), 1x Excluded (Massive Static Asset Blob: 9833 LOC)
- `.js`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 3x Excluded (ignored directory: docs), 1x Excluded (Lexical Monotony: High structural repetition detected in 4075 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 2740 LOC)
- `.ts`: 1x Excluded (Machine-Generated Source Code Signature: 10123 LOC), 1x Excluded (Saturation: Line 16 exceeds 500 chars), 1x Excluded (Machine-Generated Source Code Signature: 2631 LOC)
- `.map`: 3x Unresolved Ambiguity (No Retainable Structure), 1x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.html`: 1x Excluded (Saturation: Line 61 exceeds 500 chars), 1x Excluded (Saturation: Line 30 exceeds 500 chars), 1x Excluded (Saturation: Line 41 exceeds 500 chars)
- `.jpg`: 3x Excluded (Explicitly Denied Extension: '.jpg')
- `.gradle`: 1x Excluded (Machine-Generated Source Code Signature: 20 LOC), 1x Excluded (Machine-Generated Source Code Signature: 4 LOC)
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.txt`: 1x Excluded (Embedded Array/Matrix Payload: 8000 commas in 2143 LOC)
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')
- `.pro`: 1x Excluded (Unsupported Extension: '.pro')
- `.xml`: 1x Excluded (Saturation: Line 31 exceeds 500 chars)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 7.8 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 91.8 | 19.9 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 2.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 2.4 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 12.4 | 4.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 28.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 13.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 87.3 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.6 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 89.8 | 1.3 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 33.5 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 549 | 175 | 0 | `core/src/components/datetime/test/manipulation.spec.ts` |
| cleanup | 204 | 99 | 0 | `core/src/components/modal/modal.tsx` |
| guards | 3203 | 638 | 3 | `core/src/components/datetime/datetime.tsx` |
| danger | 2068 | 519 | 2 | `core/src/components/range/test/range.spec.ts` |
| concurrency | 11636 | 814 | 12 | `core/src/components/input-otp/test/basic/input-otp.e2e.ts` |
| connectivity | 8142 | 1460 | 8 | `packages/react/test/base/src/theme/variables.css` |
| io | 2159 | 428 | 5 | `core/src/components/breadcrumbs/test/collapsed/index.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 55 | 25 | 0 | `core/src/components/datetime/utils/data.ts` |
| serialization | 45 | 18 | 0 | `packages/angular/test/base/e2e/src/standalone/value-accessors.spec.ts` |
| regex | 300 | 91 | 0 | `packages/angular/test/base/e2e/src/standalone/value-accessors.spec.ts` |
| events | 1539 | 374 | 2 | `packages/vue/test/base/src/views/Overlays.vue` |
| tests | 9999 | 623 | 9 | `packages/vue/test/base/tests/e2e/specs/tabs.cy.js` |
| docs | 4494 | 1109 | 3 | `core/src/components/datetime/datetime.tsx` |
| debt | 781 | 325 | 1 | `core/src/components/action-sheet/test/standalone/index.html` |
| mutation | 38092 | 1622 | 35 | `core/src/components/button/test/perf/index.html` |
| dead_code | 273 | 127 | 0 | `core/src/components/nav/test/nav-controller.spec.ts` |
| credential | 16 | 5 | 0 | `core/src/components/chip/test/states/index.html` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 163 | 39 | 0 | `core/src/utils/animation/cubic-bezier.ts` |
| ui | 5201 | 803 | 5 | `packages/react/test/base/src/pages/Inputs.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `core/src/components/breadcrumbs/test/collapsed/index.html` (Hits: 50)
- `core/src/themes/test/css-variables/index.html` (Hits: 42)
- `core/src/components/button/test/anchor/index.html` (Hits: 27)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **index.ts** (`core/src/utils/test/playwright/index.ts`) — 417 inbound connections
2. **generator.ts** (`core/src/utils/test/playwright/generator.ts`) — 402 inbound connections
3. **scripts.js** (`core/scripts/testing/scripts.js`) — 339 inbound connections
4. **styles.css** (`core/scripts/testing/styles.css`) — 339 inbound connections
5. **event-spy.ts** (`core/src/utils/test/playwright/page/event-spy.ts`) — 126 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **proxies.ts** (`packages/react/src/components/proxies.ts`) — 74 outbound dependencies
2. **app.routes.ts** (`packages/angular/test/base/src/app/standalone/app-standalone/app.routes.ts`) — 50 outbound dependencies
3. **index.ts** (`packages/vue/test/base/src/router/index.ts`) — 41 outbound dependencies
4. **interface.d.ts** (`core/src/interface.d.ts`) — 40 outbound dependencies
5. **app.routes.ts** (`packages/angular/test/base/src/app/lazy/app-lazy/app.routes.ts`) — 36 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `createSheetGesture` **(Many-Argument Workhorses)** (@ `core/src/components/modal/gestures/sheet.ts`) -> Impact: **396.4** | LOC: 725
- `createIonRouter` **(Many-Argument Workhorses)** (@ `packages/vue-router/src/router.ts`) -> Impact: **210.2** | LOC: 671
  * *Intent:* // TODO(FW-2969): types
- `createAnimation` **(Compute Cores)** (@ `core/src/utils/animation/animation.ts`) -> Impact: **203.7** | LOC: 963
- `handleHistoryChange` **(Many-Argument Workhorses)** (@ `packages/vue-router/src/router.ts`) -> Impact: **148.3** | LOC: 283
  * *Intent:* // TODO RouteLocationNormalized
- `iosTransitionAnimation` **(Many-Argument Workhorses)** (@ `core/src/utils/transition/ios.transition.ts`) -> Impact: **129.4** | LOC: 370
- `createSwipeToCloseGesture` **(Many-Argument Workhorses)** (@ `core/src/components/modal/gestures/swipe-to-close.ts`) -> Impact: **128.6** | LOC: 310
- `renderMonth` **(Many-Argument Workhorses)** (@ `core/src/components/datetime/datetime.tsx`) -> Impact: **90.5** | LOC: 216
- `renderKnob` **(Compute Cores)** (@ `core/src/components/range/range.tsx`) -> Impact: **89.7** | LOC: 131
- `setup` **(I/O & Config Routines)** (@ `packages/vue/src/components/IonRouterOutlet.ts`) -> Impact: **87.5** | LOC: 510
- `defineOverlayContainer` **(Many-Argument Workhorses)** (@ `packages/vue/src/utils/overlays.ts`) -> Impact: **86.4** | LOC: 259

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `packages/docs` | 1 | 5000.0 | 0.0% | 0.0% |
| `packages/angular/test/base/e2e/src/lazy` | 23 | 2971.04 | 12.34% | 0.0% |
| `core/src/components/range/test/custom` | 2 | 1955.67 | 5.13% | 0.0% |
| `packages/angular/test/base/e2e/src/standalone` | 23 | 1400.95 | 7.14% | 0.0% |
| `core/src/utils` | 16 | 1362.34 | 20.3% | 20.81% |
| `core/src/components/datetime/utils` | 8 | 1319.46 | 20.74% | 1.35% |
| `packages/vue-router/src` | 6 | 1042.95 | 28.83% | 5.8% |
| `packages/react/src/components` | 26 | 1027.8 | 12.07% | 7.71% |
| `core/src/components/datetime` | 7 | 947.61 | 4.26% | 4.25% |
| `packages/react-router/src/ReactRouter` | 8 | 920.56 | 34.36% | 11.55% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `packages/angular/common/src/directives/navigation/router-link-delegate.ts` -> **99.9999%** Exposure
- `core/src/utils/overlays-interface.ts` -> **99.9447%** Exposure
- `packages/react/src/components/createControllerComponent.tsx` -> **99.8629%** Exposure
- `core/src/components/item-options/item-options.tsx` -> **99.3307%** Exposure
- `core/src/components/route/route.tsx` -> **99.3307%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `core/src/components/accordion-group/accordion-group.tsx` -> **100.0%** Exposure
- `core/src/components/accordion/accordion.tsx` -> **100.0%** Exposure
- `core/src/components/action-sheet/action-sheet.tsx` -> **100.0%** Exposure
- `core/src/components/action-sheet/test/action-sheet-id.spec.tsx` -> **100.0%** Exposure
- `core/src/components/action-sheet/test/basic/fixture.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `core/src/components/menu/menu.tsx` -> **10** Orphaned Functions | **0** Duplicates
- `packages/react/src/components/createControllerComponent.tsx` -> **9** Orphaned Functions | **0** Duplicates
- `core/src/components/tabs/tabs.tsx` -> **8** Orphaned Functions | **0** Duplicates
- `core/src/components/action-sheet/test/standalone/index.html` -> **0** Orphaned Functions | **8** Duplicates
- `core/src/components/item-sliding/item-sliding.tsx` -> **6** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `2970` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `packages/docs/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.171
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `core/src/components/range/test/custom/range.e2e.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.596)
- **Top Global Matches:** file_cluster_12: 5.596, file_cluster_10: 6.223, file_cluster_2: 6.744
- **Magnitude:** 1884.11 | **LOC:** 426 | **CtrlFlow:** 6.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.171; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (85.8%), Guard Balance (formerly Safety Score) (44.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (15.8%), Complexity Load (formerly Cognitive Load) (10.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`
* *Architecture:* Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 15`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 1`, Test Assertions `test: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.171
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` test, playwright
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/angular/test/base/e2e/src/lazy/tabs.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.369)
- **Top Global Matches:** file_cluster_10: 5.369, file_cluster_2: 7.798, file_cluster_13: 8.118
- **Magnitude:** 962.81 | **LOC:** 517 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.171; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (41.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 82 instances
* *Async & Concurrency (weighted view):* 687
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 290`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 24`
* *Risk/State:* State Mutation `state_mutation: 22`
* *Architecture:* Async & Concurrency `concurrency: 277`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 3`, Test Assertions `test: 86`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.171
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` test-utils, test
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `core/src/components/datetime/datetime.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.327)
- **Top Global Matches:** file_cluster_4: 7.327, file_cluster_16: 8.889, file_cluster_12: 9.387
- **Magnitude:** 918.34 | **LOC:** 2764 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **19**; blast radius 0.511; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (72.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (69.7%), Guard Balance (formerly Safety Score) (55.9%)
- **Documentation Coverage:** 56.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `renderMonth` **(Many-Argument Workhorses)** (Impact: 90.5)
  * `processValue` **(Compute Cores)** (Impact: 35.7)
  * `initializeCalendarListener` **(I/O & Config Routines)** (Impact: 34.1)
  * `initializeKeyboardListeners` **(I/O & Config Routines)** (Impact: 26.9)
  * `renderDatetime` **(Stateful Encapsulated Methods)** (Impact: 20.6)
    * *Intent:* /** * Render entry point * All presentation types are rendered from here. */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 69 instances
* *Async & Concurrency (weighted view):* 54
* *State Mutation (weighted view):* 227
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 220`, Structural Keywords (return/def/void/export) `structural_boundaries: 245`, Calls & Signatures With Arguments `args: 134`, Function Declarations `func_start: 80`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 89`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 115`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.511
  * `Betweenness (structural):` 3.2e-05 | `Closeness (structural):` 0.001166
  * `Imports (Out-Degree: 19):` ionic-global, interface, datetime-interface, comparison, data, format, helpers, manipulation...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `core/src/utils/animation/animation.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.044)
- **Top Global Matches:** file_cluster_12: 8.044, file_cluster_10: 8.886, file_cluster_15: 10.503
- **Magnitude:** 677.42 | **LOC:** 996 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **39** in-repo importer(s); it depends on **4**; blast radius 2.603; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.5%), Complexity Load (formerly Cognitive Load) (55.0%), Connectivity (formerly Api Exposure) (22.9%)
- **Documentation Coverage:** 78.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createAnimation` **(Compute Cores)** (Impact: 203.7)
  * `progressEnd` **(Many-Argument Workhorses)** (Impact: 30.2)
  * `play` **(Callbacks & Closures)** (Impact: 15.9)
  * `addElement` **(Type Conversions)** (Impact: 10.6)
  * `from` **(Type Conversions)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 49 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 183
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 98`, Structural Keywords (return/def/void/export) `structural_boundaries: 177`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 85`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 20`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.603
  * `Betweenness (structural):` 8.1e-05 | `Closeness (structural):` 0.031199
  * `Imports (Out-Degree: 4):` browser, animation-interface, animation-utils, logging
  * `Imported By (In-Degree: 39):` (Excluded from Brief to save tokens)

### `core/src/components/nav/nav.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.182)
- **Top Global Matches:** file_cluster_12: 8.182, file_cluster_4: 8.427, file_cluster_5: 9.092
- **Magnitude:** 677.14 | **LOC:** 1101 | **CtrlFlow:** 24.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 0.208; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.7%), Complexity Load (formerly Cognitive Load) (39.5%)
- **Documentation Coverage:** 45.4545% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `postViewInit` **(Many-Argument Workhorses)** (Impact: 45.9)
    * *Intent:* /** * Adds and Removes the views from the navigation stack. * * @param enteringView The view being e...
  * `prepareTI` **(Compute Cores)** (Impact: 28.4)
  * `setRouteId` **(Many-Argument Workhorses)** (Impact: 25.5)
    * *Intent:* /** * Called by the router to update the view. * * @param id The component tag. * @param params The ...
  * `queueTrns` **(Stateful Encapsulated Methods)** (Impact: 24.8)
    * *Intent:* /** * Adds a navigation stack change to the queue and schedules it to run. * * @returns Whether the ...
  * `runTransition` **(Stateful Encapsulated Methods)** (Impact: 24.1)
    * *Intent:* /** Executes all the transition instruction from the queue. */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 57 instances
* *Async & Concurrency (weighted view):* 71
* *State Mutation (weighted view):* 179
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 137`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 65`
* *Architecture:* Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 41`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 43`, Test Assertions `test: 13`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.208
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.000389
  * `Imports (Out-Degree: 12):` config, ionic-global, interface, swipe-back, interface, constants, nav-interface, view-controller...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `core/src/components/input-otp/test/basic/input-otp.e2e.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.274)
- **Top Global Matches:** file_cluster_10: 7.274, file_cluster_15: 9.304, file_cluster_12: 9.703
- **Magnitude:** 632.66 | **LOC:** 1224 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.171; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (41.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (27.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `simulatePaste` **(Callbacks & Closures)** (Impact: 4.1)
    * *Intent:* /** * Simulates a paste event in an input element with the given value */
  * `verifyInputValues` **(Parameter Forwarders)** (Impact: 4.0)
    * *Intent:* /** * Helper function to verify input values in both the input * boxes and the input-otp component's...
  * `simulateAutofill` **(Type Conversions)** (Impact: 2.0)
    * *Intent:* /** * Simulates an autofill event in an input element with the given value */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 22 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 597
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 562`, Calls & Signatures With Arguments `args: 109`, Function Declarations `func_start: 80`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 7`
* *Architecture:* Async & Concurrency `concurrency: 487`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 6`, Test Assertions `test: 159`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.171
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` test, playwright
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `core/src/components/modal/modal.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.752)
- **Top Global Matches:** file_cluster_12: 7.752, file_cluster_5: 9.032, file_cluster_16: 9.254
- **Magnitude:** 616.1 | **LOC:** 1669 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **25**; blast radius 0.681; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (59.4%), Complexity Load (formerly Cognitive Load) (36.4%)
- **Documentation Coverage:** 51.7241% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dismiss` **(Many-Argument Workhorses)** (Impact: 30.5)
    * *Intent:* /** * Dismiss the modal overlay after it has been presented. * This is a no-op if the overlay has no...
  * `present` **(I/O & Config Routines)** (Impact: 20.5)
    * *Intent:* /** * Present the modal overlay after it has been created. */
  * `initParentRemovalObserver` **(I/O & Config Routines)** (Impact: 20.1)
  * `setupChildRoutePassthrough` **(Defensive Guards)** (Impact: 16.6)
    * *Intent:* /** * For sheet modals that allow background interaction, sets up pointer-events * passthrough on ch...
  * `render` **(I/O & Config Routines)** (Impact: 16.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 51 instances
* *Async & Concurrency (weighted view):* 107
* *State Mutation (weighted view):* 167
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 154`, Structural Keywords (return/def/void/export) `structural_boundaries: 166`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 65`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 37`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 88`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.681
  * `Betweenness (structural):` 5.3e-05 | `Closeness (structural):` 0.001944
  * `Imports (Out-Degree: 24):` config, ionic-global, interface, keyboard, overlays-interface, ios.enter, ios.leave, ios.transition...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `core/src/components/popover/utils.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.568)
- **Top Global Matches:** file_cluster_4: 6.568, file_cluster_15: 9.421, file_cluster_9: 9.843
- **Magnitude:** 612.12 | **LOC:** 1028 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **2**; blast radius 0.418; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (69.9%), Debt Markers (formerly Tech Debt) (61.6%), Guard Balance (formerly Safety Score) (55.3%)
- **Documentation Coverage:** 29.7872% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `calculateWindowAdjustment` **(Many-Argument Workhorses)** (Impact: 58.1)
    * *Intent:* /** * Adjusts popover positioning coordinates * such that popover does not appear offscreen * or ove...
  * `getPopoverPosition` **(Many-Argument Workhorses)** (Impact: 54.4)
    * *Intent:* /** * Positions a popover by taking into account * the reference point, preferred side, alignment * ...
  * `calculateArrowPosition` **(Many-Argument Workhorses)** (Impact: 35.2)
    * *Intent:* /** * Calculates where the arrow positioning * should be relative to the popover content. */
  * `configureKeyboardInteraction` **(Compute Cores)** (Impact: 35.1)
  * `callback` **(Compute Cores)** (Impact: 34.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 30 instances
* *Async & Concurrency (weighted view):* 15
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 128`, Structural Keywords (return/def/void/export) `structural_boundaries: 143`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 31`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 53`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.418
  * `Betweenness (structural):` 1.1e-05 | `Closeness (structural):` 0.00175
  * `Imports (Out-Degree: 2):` popover-interface, helpers
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `core/src/components/modal/gestures/sheet.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.653)
- **Top Global Matches:** file_cluster_6: 8.653, file_cluster_8: 9.718, file_cluster_4: 16.384
- **Magnitude:** 608.46 | **LOC:** 769 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 0.195; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.3%), Complexity Load (formerly Cognitive Load) (25.0%)
- **Documentation Coverage:** 42.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createSheetGesture` **(Many-Argument Workhorses)** (Impact: 396.4)
  * `moveSheetToBreakpoint` **(Compute Cores)** (Impact: 47.3)
  * `onMove` **(Compute Cores)** (Impact: 32.6)
  * `swapFooterPosition` **(Compute Cores)** (Impact: 18.5)
    * *Intent:* /** * Toggles the footer to an absolute position while moving to prevent * it from shaking while the...
  * `onStart` **(Compute Cores)** (Impact: 15.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 17`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 47`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.195
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.001272
  * `Imports (Out-Degree: 7):` interface, gesture, utils, utils, content, gesture, helpers, overlays
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/vue-router/src/router.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.176)
- **Top Global Matches:** file_cluster_6: 8.176, file_cluster_4: 9.158, file_cluster_12: 15.109
- **Magnitude:** 572.46 | **LOC:** 695 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.22; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (63.7%), Complexity Load (formerly Cognitive Load) (42.9%), Connectivity (formerly Api Exposure) (12.9%)
- **Documentation Coverage:** 93.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createIonRouter` **(Many-Argument Workhorses)** (Impact: 210.2)
    * *Intent:* // TODO(FW-2969): types
  * `handleHistoryChange` **(Many-Argument Workhorses)** (Impact: 148.3)
    * *Intent:* // TODO RouteLocationNormalized
  * `handleNavigateBack` **(Many-Argument Workhorses)** (Impact: 27.7)
  * `handleNavigate` **(Many-Argument Workhorses)** (Impact: 17.9)
  * `changeTab` **(Compute Cores)** (Impact: 13.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 111
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 77`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 39`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 22`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.22
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000389
  * `Imports (Out-Degree: 3):` locationHistory, types, utils, vue, vue-router
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `core/src/components/range/range.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.853)
- **Top Global Matches:** file_cluster_12: 7.853, file_cluster_4: 8.351, file_cluster_16: 9.162
- **Magnitude:** 570.74 | **LOC:** 1258 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **11**; blast radius 0.536; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.2%), Concurrency Surface (formerly Concurrency) (37.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (27.0%)
- **Documentation Coverage:** 55.7377% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `renderKnob` **(Compute Cores)** (Impact: 89.7)
  * `renderRangeSlider` **(I/O & Config Routines)** (Impact: 24.1)
  * `render` **(I/O & Config Routines)** (Impact: 23.1)
  * `getKnobPosition` **(Compute Cores)** (Impact: 16.4)
    * *Intent:* /** * Returns whether the given knob is at the lower or upper position based * on current ratios for...
  * `handleKeyboard` **(Compute Cores)** (Impact: 9.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 62 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 197
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 73`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 54`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.536
  * `Betweenness (structural):` 2.9e-05 | `Closeness (structural):` 0.001166
  * `Imports (Out-Degree: 12):` ionic-global, interface, floating-point, gesture, range-interface, core, content, helpers...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `core/src/components/refresher/refresher.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.175)
- **Top Global Matches:** file_cluster_4: 8.175, file_cluster_12: 10.889, file_cluster_6: 12.037
- **Magnitude:** 564.6 | **LOC:** 928 | **CtrlFlow:** 20.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.171; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.7%), Complexity Load (formerly Cognitive Load) (45.5%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setupiOSNativeRefresher` **(Many-Argument Workhorses)** (Impact: 48.9)
  * `setupMDNativeRefresher` **(Many-Argument Workhorses)** (Impact: 33.2)
  * `onMove` **(Compute Cores)** (Impact: 27.8)
  * `scrollListenerCallback` **(I/O & Config Routines)** (Impact: 21.1)
  * `setCss` **(Many-Argument Workhorses)** (Impact: 18.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 50 instances
* *Async & Concurrency (weighted view):* 92
* *State Mutation (weighted view):* 174
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 74`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 22`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 34`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.171
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` ionic-global, interface, gesture, refresher-interface, refresher.utils, core, cubic-bezier, content...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `core/src/utils/overlays.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.731)
- **Top Global Matches:** file_cluster_4: 9.731, file_cluster_5: 11.105, file_cluster_12: 11.218
- **Magnitude:** 515.82 | **LOC:** 1003 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **11**; blast radius 0.777; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (95.1%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (60.0%)
- **Documentation Coverage:** 50.8772% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dismiss` **(Many-Argument Workhorses)** (Impact: 55.8)
  * `present` **(Many-Argument Workhorses)** (Impact: 46.4)
  * `trapKeyboardFocus` **(Many-Argument Workhorses)** (Impact: 45.8)
    * *Intent:* /** * Traps keyboard focus inside of overlay components. * Based on https://w3c.github.io/aria-pract...
  * `createDelegateController` **(Compute Cores)** (Impact: 22.2)
    * *Intent:* /** * Creates a delegate controller. * * Requires that the component has the following properties: *...
  * `overlayAnimation` **(Many-Argument Workhorses)** (Impact: 17.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 22 instances
* *Async & Concurrency (weighted view):* 32
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 92`, Structural Keywords (return/def/void/export) `structural_boundaries: 150`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 39`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 25`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 29`, Async & Concurrency `concurrency: 22`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 50`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.777
  * `Betweenness (structural):` 5.4e-05 | `Closeness (structural):` 0.029922
  * `Imports (Out-Degree: 9):` config, ionic-global, interface, framework-delegate, gesture-controller, hardware-back-button, helpers, browser...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `core/src/components/select/test/basic/select.e2e.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.712)
- **Top Global Matches:** file_cluster_10: 4.712, file_cluster_2: 6.859, file_cluster_13: 7.441
- **Magnitude:** 480.53 | **LOC:** 608 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.171; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (43.1%), Mutation Surface (formerly State Flux) (12.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Async & Concurrency (weighted view):* 193
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 24`
* *Risk/State:* State Mutation `state_mutation: 4`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Async & Concurrency `concurrency: 153`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 3`, Test Assertions `test: 67`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.171
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` test, playwright
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `core/src/components/checkbox/test/bottom-content/checkbox.e2e.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.45)
- **Top Global Matches:** file_cluster_10: 4.45, file_cluster_2: 7.007, file_cluster_13: 7.457
- **Magnitude:** 472.11 | **LOC:** 208 | **CtrlFlow:** 3.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.171; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.9%), Connectivity (formerly Api Exposure) (6.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 14`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 44`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 3`, Test Assertions `test: 33`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.171
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` test, playwright
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `core/src/components/toggle/test/bottom-content/toggle.e2e.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.52)
- **Top Global Matches:** file_cluster_10: 4.52, file_cluster_2: 7.142, file_cluster_13: 7.548
- **Magnitude:** 467.43 | **LOC:** 199 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.171; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (54.2%), Connectivity (formerly Api Exposure) (6.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 14`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 44`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 3`, Test Assertions `test: 33`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.171
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` test, playwright
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/angular/test/base/e2e/src/standalone/value-accessors.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.911)
- **Top Global Matches:** file_cluster_10: 6.911, file_cluster_2: 9.274, file_cluster_13: 9.48
- **Magnitude:** 453.44 | **LOC:** 248 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 0.179; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (30.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (18.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 31 instances
* *Async & Concurrency (weighted view):* 284
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 140`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 16`
* *Architecture:* Async & Concurrency `concurrency: 129`, Imports & Includes `import: 1`
* *Defense:* Test Assertions `test: 100`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.179
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000622
  * `Imports (Out-Degree: 0):` test
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `core/src/components/datetime/utils/data.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.347)
- **Top Global Matches:** file_cluster_6: 7.347, file_cluster_4: 12.998, file_cluster_8: 14.053
- **Magnitude:** 452.48 | **LOC:** 666 | **CtrlFlow:** 28.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 0.282; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (65.0%), Connectivity (formerly Api Exposure) (48.8%), Complexity Load (formerly Cognitive Load) (37.0%)
- **Documentation Coverage:** 20.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generateTime` **(Many-Argument Workhorses)** (Impact: 85.2)
    * *Intent:* /** * Given a local, reference datetime parts and option * max/min bound datetime parts, calculate t...
  * `getDayColumnData` **(Many-Argument Workhorses)** (Impact: 55.4)
    * *Intent:* /** * Returns information regarding * selectable dates (i.e 1st, 2nd, 3rd, etc) * within a reference...
  * `getMonthColumnData` **(Many-Argument Workhorses)** (Impact: 43.0)
  * `getYearColumnData` **(Defensive Guards)** (Impact: 38.3)
  * `getDaysOfMonth` **(Many-Argument Workhorses)** (Impact: 26.0)
    * *Intent:* /** * Returns an array containing all of the * days in a month for a given year. Values are * aligne...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 132
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 48`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 28`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.282
  * `Betweenness (structural):` 1.1e-05 | `Closeness (structural):` 0.001555
  * `Imports (Out-Degree: 6):` interface, datetime-interface, comparison, format, helpers, manipulation
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `core/src/components/datetime/test/custom/datetime.e2e.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 3.895)
- **Top Global Matches:** file_cluster_10: 3.895, file_cluster_2: 4.003, file_cluster_17: 5.36
- **Magnitude:** 440.44 | **LOC:** 394 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.171; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (47.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (23.7%), Complexity Load (formerly Cognitive Load) (13.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Async & Concurrency (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 17`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Test Assertions `test: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.171
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` test, playwright
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `core/src/components/select/select.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.732)
- **Top Global Matches:** file_cluster_12: 6.732, file_cluster_5: 8.875, file_cluster_16: 8.963
- **Magnitude:** 436.68 | **LOC:** 1332 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **16**; blast radius 0.317; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (58.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (23.1%)
- **Documentation Coverage:** 74.1379% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `open` **(Compute Cores)** (Impact: 27.4)
    * *Intent:* /** * Open the select overlay. The overlay is either an alert, action sheet, or popover, * depending...
  * `render` **(I/O & Config Routines)** (Impact: 17.9)
  * `openPopover` **(I/O & Config Routines)** (Impact: 14.8)
  * `createOverlay` **(Stateful Encapsulated Methods)** (Impact: 14.1)
  * `generateText` **(Callbacks & Closures)** (Impact: 12.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 32 instances
* *Async & Concurrency (weighted view):* 49
* *State Mutation (weighted view):* 105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 105`, Structural Keywords (return/def/void/export) `structural_boundaries: 153`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 41`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 63`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.317
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.000389
  * `Imports (Out-Degree: 19):` ionic-global, interface, action-sheet-interface, alert-interface, select-popover-interface, select-interface, core, forms...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `core/src/components/segment/test/segment-events.e2e.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.13)
- **Top Global Matches:** file_cluster_10: 4.13, file_cluster_2: 6.411, file_cluster_13: 7.062
- **Magnitude:** 435.51 | **LOC:** 285 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.171; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (73.1%), Guard Balance (formerly Safety Score) (44.5%), Mutation Surface (formerly State Flux) (12.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Async & Concurrency (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Async & Concurrency `concurrency: 50`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.171
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` test, playwright
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/angular/test/base/e2e/src/lazy/form.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.224)
- **Top Global Matches:** file_cluster_12: 8.224, file_cluster_10: 8.531, file_cluster_15: 9.373
- **Magnitude:** 432.92 | **LOC:** 298 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 0.179; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (50.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testData` **(Parameter Forwarders)** (Impact: 2.0)
  * `testStatus` **(Parameter Forwarders)** (Impact: 1.9)
    * *Intent:* // Helper functions
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 56 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 392
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 116`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 30`
* *Architecture:* Async & Concurrency `concurrency: 112`, Imports & Includes `import: 1`
* *Defense:* Test Assertions `test: 40`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.179
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000622
  * `Imports (Out-Degree: 0):` test
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `core/src/components/modal/test/safe-area/modal.e2e.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.773)
- **Top Global Matches:** file_cluster_10: 4.773, file_cluster_2: 7.748, file_cluster_13: 8.027
- **Magnitude:** 415.52 | **LOC:** 371 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.171; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (50.4%), Guard Balance (formerly Safety Score) (45.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (12.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 23 instances
* *Async & Concurrency (weighted view):* 201
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 157`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 14`
* *Architecture:* Async & Concurrency `concurrency: 86`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 2`, Test Assertions `test: 40`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.171
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` test, playwright
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `core/src/components/input-otp/input-otp.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.412)
- **Top Global Matches:** file_cluster_4: 7.412, file_cluster_16: 11.344, file_cluster_6: 11.805
- **Magnitude:** 407.76 | **LOC:** 881 | **CtrlFlow:** 26.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.171; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.8%), Concurrency Surface (formerly Concurrency) (58.9%)
- **Documentation Coverage:** 27.5862% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onInput` **(Compute Cores)** (Impact: 48.8)
    * *Intent:* /** * Processes all input scenarios for each input box. * * This function manages: * 1. Autofill han...
  * `onKeyDown` **(Compute Cores)** (Impact: 44.4)
    * *Intent:* /** * Handles keyboard navigation for the OTP component. * * Navigation: * - Backspace: Clears curre...
  * `processSeparators` **(Callbacks & Closures)** (Impact: 13.6)
    * *Intent:* /** * Processes the separators prop into an array of numbers. * * If the separators prop is not prov...
  * `onPaste` **(Defensive Guards)** (Impact: 13.4)
    * *Intent:* /** * Handles pasting text into the input OTP component. * This function prevents the default paste ...
  * `onFocus` **(Callbacks & Closures)** (Impact: 11.4)
    * *Intent:* /** * Handles the focus behavior for the input OTP component. * * Focus behavior: * 1. Keyboard navi...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 52 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 166
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 91`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 62`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 40`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.171
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` ionic-global, interface, input-otp-interface, core, helpers, logging, rtl, theme...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `core/src/utils/browser/index.ts` (TYPESCRIPT) | Magnitude: 44.12 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 51), Space Indentation (indent_spaces: 48), Calls & Signatures With Arguments (args: 13), Branches & Conditionals (branch: 12)
- `packages/angular/src/ionic-module.ts` (TYPESCRIPT) | Magnitude: 5.84 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Imports & Includes (import: 17), Variable Declarations (core_var_decl: 3)
- `packages/angular/standalone/src/directives/select.ts` (TYPESCRIPT) | Magnitude: 10.66 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Documentation Blocks (doc: 6), Imports & Includes (import: 6)
- `core/src/components/card-content/card-content.tsx` (TYPESCRIPT) | Magnitude: 3.06 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 9), UI Components (ui_framework: 3), Imports & Includes (import: 3)
- `packages/react/test/base/src/pages/overlay-hooks/ModalHook.tsx` (TYPESCRIPT) | Magnitude: 19.66 | Delta: **0.14** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 137), UI Components (ui_framework: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Variable Declarations (core_var_decl: 25)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `core/src/components/toast/test/trigger/index.html` (HTML) | Magnitude: 50.25 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 13), Class / Struct Declarations (class_start: 7)
- `core/src/components/alert/test/trigger/index.html` (HTML) | Magnitude: 58.81 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 13), Class / Struct Declarations (class_start: 7)
- `packages/react/test/base/src/pages/overlay-hooks/ActionSheetHook.tsx` (TYPESCRIPT) | Magnitude: 12.34 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 13), UI Components (ui_framework: 10), Calls & Signatures With Arguments (args: 8)
- `core/src/components/picker/test/keyboard-entry/picker.e2e.ts` (TYPESCRIPT) | Magnitude: 238.34 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 314), Variable Declarations (core_var_decl: 61), State Mutation (state_mutation: 39), camelCase Names (design_camel_case: 32)
- `core/src/utils/input-shims/hacks/scroll-data.ts` (TYPESCRIPT) | Magnitude: 17.0 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Variable Declarations (core_var_decl: 19), camelCase Names (design_camel_case: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `core/src/components/button/test/perf/index.html` (HTML) | Magnitude: 111.96 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4440), Class / Struct Declarations (class_start: 4415), Variable Declarations (core_var_decl: 4409), snake_case Names (design_snake_case: 4405)
- `core/src/components/item/test/reorder/index.html` (HTML) | Magnitude: 62.34 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 129), Variable Declarations (core_var_decl: 39), snake_case Names (design_snake_case: 31), Class / Struct Declarations (class_start: 18)
- `core/src/components/breadcrumbs/test/collapsed/index.html` (HTML) | Magnitude: 50.74 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 204), Class / Struct Declarations (class_start: 72), Variable Declarations (core_var_decl: 67), snake_case Names (design_snake_case: 64)
- `packages/vue/test/base/tests/unit/page.spec.ts` (TYPESCRIPT) | Magnitude: 20.56 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 11), Test Assertions (test: 10)
- `packages/react/src/contexts/IonContext.tsx` (TYPESCRIPT) | Magnitude: 4.48 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 8), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `core/src/utils/test/playwright/matchers/toHaveReceivedEventDetail.ts` (TYPESCRIPT) | Magnitude: 18.62 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Calls & Signatures With Arguments (args: 6), Branches & Conditionals (branch: 5)
- `packages/angular/standalone/src/directives/input.ts` (TYPESCRIPT) | Magnitude: 18.58 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Documentation Blocks (doc: 6), Imports & Includes (import: 6)
- `packages/angular/standalone/src/directives/input-otp.ts` (TYPESCRIPT) | Magnitude: 18.16 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Documentation Blocks (doc: 7), Imports & Includes (import: 6)
- `packages/angular/test/base/src/app/app.module.ts` (TYPESCRIPT) | Magnitude: 5.72 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 7), Short-Circuit Boolean Operators (short_circuit: 2)
- `core/src/components/item-options/item-options.tsx` (TYPESCRIPT) | Magnitude: 6.14 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Decorators, Annotations & Attributes (decorators: 5), Imports & Includes (import: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `core/src/components/datetime/test/readonly/index.html` (HTML) | Magnitude: 12.06 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Variable Declarations (core_var_decl: 19), snake_case Names (design_snake_case: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 10)
- `core/src/components/toggle/test/basic/index.html` (HTML) | Magnitude: 56.06 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Class / Struct Declarations (class_start: 13), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 12)
- `core/src/components/tab-bar/test/custom/index.html` (HTML) | Magnitude: 181.44 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 171), Class / Struct Declarations (class_start: 82), Variable Declarations (core_var_decl: 47), snake_case Names (design_snake_case: 47)
- `core/src/components/skeleton-text/skeleton-text.tsx` (TYPESCRIPT) | Magnitude: 9.32 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 6), Variable Declarations (core_var_decl: 6)
- `core/src/components/textarea/test/autogrow/index.html` (HTML) | Magnitude: 51.42 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 15), Class / Struct Declarations (class_start: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `core/src/utils/floating-point/floating-point.spec.ts` (TYPESCRIPT) | Magnitude: 48.08 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Test Assertions (test: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Calls & Signatures With Arguments (args: 8)
- `core/src/components/datetime/test/a11y/datetime.spec.ts` (TYPESCRIPT) | Magnitude: 70.46 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Calls & Signatures With Arguments (args: 9), Variable Declarations (core_var_decl: 9)
- `packages/angular/test/base/src/app/lazy/tabs-basic/tabs-basic.component.css` (CSS) | Magnitude: 0.63 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3), Class / Struct Declarations (class_start: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1), UI Components (ui_framework: 1)
- `packages/angular/test/base/src/app/lazy/tabs/tabs.component.css` (CSS) | Magnitude: 0.63 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3), Class / Struct Declarations (class_start: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1), UI Components (ui_framework: 1)
- `packages/angular/test/base/src/app/standalone/tabs-basic/tabs-basic.component.css` (CSS) | Magnitude: 0.63 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3), Class / Struct Declarations (class_start: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1), UI Components (ui_framework: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `core/src/components/segment/test/basic/index.html` (HTML) | Magnitude: 72.26 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 280), Class / Struct Declarations (class_start: 120), Variable Declarations (core_var_decl: 92), snake_case Names (design_snake_case: 82)
- `core/src/components/picker-legacy-column/test/standalone/index.html` (HTML) | Magnitude: 33.98 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Variable Declarations (core_var_decl: 19), snake_case Names (design_snake_case: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 13)
- `core/src/components/datetime/test/multiple/datetime.e2e.ts` (TYPESCRIPT) | Magnitude: 60.2 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 251), Variable Declarations (core_var_decl: 59), Calls & Signatures With Arguments (args: 33), snake_case Names (design_snake_case: 30)
- `core/src/components/modal/test/sheet/index.html` (HTML) | Magnitude: 55.04 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 234), Variable Declarations (core_var_decl: 60), snake_case Names (design_snake_case: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 24)
- `core/src/components/popover/test/adjustment/index.html` (HTML) | Magnitude: 9.5 | Delta: **0.127** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `core/src/components/select-popover/select-popover.tsx` (TYPESCRIPT) | Magnitude: 45.46 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 126), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Variable Declarations (core_var_decl: 22), Calls & Signatures With Arguments (args: 20)
- `core/src/components/backdrop/backdrop.tsx` (TYPESCRIPT) | Magnitude: 12.76 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Decorators, Annotations & Attributes (decorators: 6), Variable Declarations (core_var_decl: 5)
- `packages/angular/common/src/directives/navigation/back-button.ts` (TYPESCRIPT) | Magnitude: 21.1 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Imports & Includes (import: 6), Private Scope (private/static/_name) (encapsulation: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `packages/react/src/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `packages/react/src/routing/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `packages/react-router/test/base/src/react-app-env.d.ts` (TYPESCRIPT) | Magnitude: 1.35 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 35), Space Indentation (indent_spaces: 28), Branches & Conditionals (branch: 11), Public / Exported Surface (api: 11)
- `core/src/css/text-alignment.scss` (CSS) | Magnitude: 0.78 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Class / Struct Declarations (class_start: 8), Immutability (const/readonly/final) (immutability_locks: 8), Imports & Includes (import: 2)
- `.github/workflows/assign-issues.yml` (YAML) | Magnitude: 16.32 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Calls & Signatures With Arguments (args: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Class / Struct Declarations (class_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `packages/angular/test/base/src/app/standalone/modal-child-route/modal-child-route-parent.component.ts` (TYPESCRIPT) | Magnitude: 6.82 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `core/src/components/button/test/form-reference/button.e2e.ts` (TYPESCRIPT) | Magnitude: 131.26 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 159), Variable Declarations (core_var_decl: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 21), snake_case Names (design_snake_case: 19)
- `core/src/components/progress-bar/test/basic/index.html` (HTML) | Magnitude: 81.84 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Class / Struct Declarations (class_start: 42), Variable Declarations (core_var_decl: 22), snake_case Names (design_snake_case: 22)
- `core/src/css/float-elements.scss` (CSS) | Magnitude: 0.77 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Class / Struct Declarations (class_start: 4), Immutability (const/readonly/final) (immutability_locks: 4), Imports & Includes (import: 2)
- `packages/angular/test/base/src/app/lazy/router-link/router-link.component.html` (HTML) | Magnitude: 33.68 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Public / Exported Surface (api: 18), Variable Declarations (core_var_decl: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `core/src/components/datetime/test/prefer-wheel/datetime.spec.ts` (TYPESCRIPT) | Magnitude: 47.94 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Calls & Signatures With Arguments (args: 6), Test Assertions (test: 4)
- `packages/react/src/lifecycle/IonLifeCycleHOC.tsx` (TYPESCRIPT) | Magnitude: 35.38 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Calls & Signatures With Arguments (args: 9), Closures & Lambdas (closures: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `core/src/components/breadcrumb/test/aria.spec.ts` (TYPESCRIPT) | Magnitude: 27.12 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 3), Test Assertions (test: 3)
- `core/src/components/menu/test/multiple/menu.e2e.ts` (TYPESCRIPT) | Magnitude: 205.44 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Async & Concurrency (concurrency: 21), Calls & Signatures With Arguments (args: 17)
- `core/src/components/nav/nav-interface.ts` (TYPESCRIPT) | Magnitude: 18.94 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Branches & Conditionals (branch: 32), Public / Exported Surface (api: 13)
- `packages/angular/common/src/providers/angular-delegate.ts` (TYPESCRIPT) | Magnitude: 140.86 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 179), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Variable Declarations (core_var_decl: 25), Branches & Conditionals (branch: 23)
- `packages/angular/common/src/providers/dom-controller.ts` (TYPESCRIPT) | Magnitude: 19.8 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `core/src/components/refresher-content/refresher-content.tsx` (TYPESCRIPT) | Magnitude: 36.72 | Delta: **0.161** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 76), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Variable Declarations (core_var_decl: 24), snake_case Names (design_snake_case: 19)
- `core/src/utils/test/playwright/page/utils/set-ion-viewport.ts` (TYPESCRIPT) | Magnitude: 26.06 | Delta: **0.217** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Branches & Conditionals (branch: 9), Variable Declarations (core_var_decl: 7)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `core/src/components/range/test/custom/range.e2e.ts` -> **Brandy Smith** (100.0% isolated ownership) | Magnitude: 1884.11
- `core/src/components/input-otp/test/basic/input-otp.e2e.ts` -> **Kanhaiya Pandey** (100.0% isolated ownership) | Magnitude: 632.66
- `core/src/components/popover/utils.ts` -> **Shane** (100.0% isolated ownership) | Magnitude: 612.12
- `core/src/components/modal/gestures/sheet.ts` -> **Maria Hutt** (100.0% isolated ownership) | Magnitude: 608.46
- `core/src/components/range/range.tsx` -> **Brandy Smith** (100.0% isolated ownership) | Magnitude: 570.74

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `core/src/global/ionic-global.ts` -> **Severity: 0.034** (Bridge: 0.0003 * Flux: 100.0%)
- `core/src/global/config.ts` -> **Severity: 0.026** (Bridge: 0.0006 * Flux: 42.568%)
- `core/src/utils/test/playwright/playwright-page.ts` -> **Severity: 0.024** (Bridge: 0.0002 * Flux: 100.0%)
- `core/src/utils/hardware-back-button.ts` -> **Severity: 0.018** (Bridge: 0.0002 * Flux: 100.0%)
- `core/src/utils/helpers.ts` -> **Severity: 0.017** (Bridge: 0.0002 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `core/src/utils/test/playwright/page/event-spy.ts` -> **Severity: 7.761** (Embedded: 0.0976 * Error Risk: 79.5495%)
- `core/src/utils/test/playwright/generator.ts` -> **Severity: 7.148** (Embedded: 0.1549 * Error Risk: 46.1522%)
- `core/scripts/testing/scripts.js` -> **Severity: 6.797** (Embedded: 0.1318 * Error Risk: 51.5709%)
- `core/src/utils/test/playwright/playwright-page.ts` -> **Severity: 5.072** (Embedded: 0.0815 * Error Risk: 62.2718%)
- `core/src/utils/test/playwright/drag-element.ts` -> **Severity: 4.506** (Embedded: 0.084 * Error Risk: 53.6686%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `core/src/interface.d.ts` -> **Severity: 2598.4** (Blast Radius: 25.984 * Doc Risk: 100.0%)
- `core/src/utils/test/playwright/page/event-spy.ts` -> **Severity: 1729.006** (Blast Radius: 26.721 * Doc Risk: 64.7059%)
- `core/src/global/config.ts` -> **Severity: 1350.3** (Blast Radius: 13.503 * Doc Risk: 100.0%)
- `core/src/utils/test/playwright/generator.ts` -> **Severity: 1273.899** (Blast Radius: 38.217 * Doc Risk: 33.3333%)
- `core/src/global/ionic-global.ts` -> **Severity: 517.9** (Blast Radius: 5.179 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 447 literal sites + 5 sites through wrappers = 452
- **`panics_and_aborts`:** 149 literal sites + 4 sites through wrappers = 153

- `error` (function, debug_prints, primitive): 4 call sites in 1 files -- `core/scripts/treeshaking.js`
- `error` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `core/scripts/treeshaking.js`
- `printRequiredElementError` (function, debug_prints, primitive): 1 call sites in 1 files -- `core/src/utils/logging/index.ts`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 19620 call pairs -- scoped 21.8%, unique 0.0%, ambiguous 8.2%, external 70.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 17320 | 23.3% | 0.0% | 9.0% | 67.7% |
| html | 1728 | 11.7% | 0.0% | 0.0% | 88.3% |
| javascript | 507 | 7.5% | 0.0% | 10.8% | 81.7% |
| shell | 57 | 0.0% | 0.0% | 0.0% | 100.0% |
| java | 6 | 0.0% | 0.0% | 0.0% | 100.0% |
| groovy | 2 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1016 source files by call graph, 0 headers by include count, 1552 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `core/src/global/ionic-global.ts` | 94 | 133 | 31 |
| `core/src/utils/helpers.ts` | 66 (+20 possible) | 120 | 77 |
| `core/src/utils/theme.ts` | 56 | 68 | 21 |
| `core/src/utils/logging/index.ts` | 41 | 58 | 64 |
| `core/src/utils/animation/animation.ts` | 39 | 49 | 26 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @playwright/test | 469 | 469 | 0 |
| @utils/test | 415 | 416 | 0 |
| @angular/core | 241 | 241 | 0 |
| @stencil/core | 163 | 187 | 0 |
| @ionic/angular | 161 | 163 | 0 |
| @ionic/core | 120 | 257 | 0 |
| @ionic/react | 73 | 93 | 0 |
| @utils/helpers | 72 | 72 | 0 |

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
