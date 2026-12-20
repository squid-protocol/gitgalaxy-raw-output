# ARCHITECTURAL_BRIEF: react
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/facebook/react` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 6484 analyzed artifact(s), 596811 LOC.
- **Load-bearing artifact:** `packages/react/react.react-server.js` -- 1141 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `packages/react-reconciler/src/ReactFiberWorkLoop.js` -- pulls in 59 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `packages/react-devtools-shared/src/backend/fiber/renderer.js` at magnitude 10146.26 (structural weight, not risk).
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
| Total Artifacts | 6840 |
| Analyzed Artifacts (Scanned) | 6484 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 356 |
| Total LOC | 596811 |
| Volatility Index | 0.002 |
| % Scanned of codebase = | 94.8% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.7301 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2561 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 6.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 5.8733 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 306 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 3765 | 523643 | 58.1% |
| MARKDOWN | 1806 | 0 | 27.9% |
| TYPESCRIPT | 518 | 61568 | 8.0% |
| PLAINTEXT | 127 | 2 | 2.0% |
| CSS | 112 | 4332 | 1.7% |
| HTML | 79 | 3116 | 1.2% |
| YAML | 28 | 2746 | 0.4% |
| JSON | 28 | 1213 | 0.4% |
| SHELL | 12 | 183 | 0.2% |
| XML | 9 | 8 | 0.1% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 6482 |
| unknown | unknown | 2 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 44%, Callbacks & Closures Files 15%, Parameter Forwarders Files 7%, Declarative / Non-Code 7%, Compute Cores Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 4543 | 70.1% |
| Unknown | 2 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1931 | 29.8% |
| Static: Minified & Vendor Opaque Mass | 8 | 0.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 356*

**Composition by Extension & Reason:**
- `.map`: 68x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.md`: 55x Excluded (ignored directory: docs), 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 13951 LOC)
- `.js`: 43x Excluded (ignored directory: release), 13x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 9 exceeds 500 chars)
- `no_extension`: 47x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (ignored directory: release), 1x Excluded (Unsupported Extension: '.code-workspace')
- `.lock`: 41x Excluded (Unsupported Extension: '.lock'), 1x Excluded (Machine-Generated Source Code Signature: 1743 LOC), 1x Unsupported Format (.lock)
- `.png`: 33x Excluded (Explicitly Denied Extension: '.png')
- `.json`: 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: .vscode), 1x Excluded (Massive Static Asset Blob: 12828 LOC)
- `.ico`: 10x Excluded (Explicitly Denied Extension: '.ico')
- `.snap`: 5x Unsupported Format (.snap), 1x Excluded (Unsupported Extension: '.snap')
- `.woff2`: 1x Excluded (Explicitly Denied Extension: '.woff2')
- `.wasm`: 1x Excluded (Unsupported Extension: '.wasm')
- `.webmanifest`: 1x Excluded (Unsupported Extension: '.webmanifest')
- `.ts`: 1x Excluded (Saturation: Line 7 exceeds 500 chars)
- `.mjs`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.mp4`: 1x Excluded (Explicitly Denied Extension: '.mp4')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 14.8 | 5.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 92.3 | 32.1 | 50.5 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 12.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 10.2 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 14.5 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 12.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 33.5 | 16.8 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 99.3 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 14.1 | 0.8 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 2.4 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 52.5 | 50.0 | 50.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 542 | 199 | 0 | `compiler/packages/babel-plugin-react-compiler/src/HIR/BuildHIR.ts` |
| cleanup | 766 | 259 | 0 | `packages/react-reconciler/src/ReactFiberHooks.js` |
| guards | 2970 | 694 | 1 | `compiler/packages/babel-plugin-react-compiler/src/HIR/BuildHIR.ts` |
| danger | 8646 | 1143 | 2 | `flow-typed/environments/node.js` |
| concurrency | 21599 | 725 | 1 | `packages/react-dom/src/__tests__/ReactDOMFloat-test.js` |
| connectivity | 11761 | 3287 | 3 | `packages/react-reconciler/src/forks/ReactFiberConfig.custom.js` |
| io | 707 | 162 | 0 | `flow-typed/environments/node.js` |
| crypto | 6 | 6 | 0 | `compiler/packages/babel-plugin-react-compiler/scripts/build-react-hooks-fixures.js` |
| ipc | 119 | 34 | 0 | `flow-typed/environments/node.js` |
| time | 119 | 51 | 0 | `packages/react-server/src/ReactFlightServerConfigDebugNode.js` |
| serialization | 328 | 126 | 0 | `packages/react-reconciler/src/__tests__/ReactIncremental-test.js` |
| regex | 624 | 211 | 0 | `fixtures/flight/config/webpack.config.js` |
| events | 1698 | 321 | 0 | `packages/react-dom/src/__tests__/ReactDOMEventPropagation-test.js` |
| tests | 23944 | 442 | 0 | `packages/react-refresh/src/__tests__/ReactFresh-test.js` |
| docs | 3908 | 2122 | 1 | `packages/react-devtools-extensions/flow-typed/jest.js` |
| debt | 7873 | 964 | 1 | `packages/internal-test-utils/__tests__/ReactInternalTestUtils-test.js` |
| mutation | 114890 | 3934 | 32 | `packages/react-dom/src/__tests__/ReactDOMFloat-test.js` |
| dead_code | 1718 | 821 | 1 | `flow-typed/environments/node.js` |
| credential | 13 | 8 | 0 | `packages/react-devtools-shared/src/__tests__/utils-test.js` |
| threat | 28 | 12 | 0 | `packages/react-devtools-shared/src/hooks/__tests__/updateMockSourceMaps.js` |
| ml_ai | 56 | 28 | 0 | `compiler/packages/babel-plugin-react-compiler/src/ReactiveScopes/InferReactiveScopeVariables.ts` |
| ui | 34788 | 2360 | 6 | `packages/eslint-plugin-react-hooks/__tests__/ESLintRuleExhaustiveDeps-test.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `flow-typed/environments/node.js` (Hits: 44)
- `fixtures/packaging/index.html` (Hits: 38)
- `fixtures/devtools/regression/index.html` (Hits: 37)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **react.react-server.js** (`packages/react/react.react-server.js`) — 1141 inbound connections
2. **shared-runtime.ts** (`compiler/packages/snap/src/sprout/shared-runtime.ts`) — 550 inbound connections
3. **index.js** (`packages/internal-test-utils/index.js`) — 256 inbound connections
4. **ReactTypes.js** (`packages/shared/ReactTypes.js`) — 200 inbound connections
5. **client.js** (`packages/react-dom/client.js`) — 195 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **ReactFiberWorkLoop.js** (`packages/react-reconciler/src/ReactFiberWorkLoop.js`) — 59 outbound dependencies
2. **ReactFiberBeginWork.js** (`packages/react-reconciler/src/ReactFiberBeginWork.js`) — 45 outbound dependencies
3. **ReactFiberConfigDOM.js** (`packages/react-dom-bindings/src/client/ReactFiberConfigDOM.js`) — 42 outbound dependencies
4. **Pipeline.ts** (`compiler/packages/babel-plugin-react-compiler/src/Entrypoint/Pipeline.ts`) — 38 outbound dependencies
5. **DevTools.js** (`packages/react-devtools-shared/src/devtools/views/DevTools.js`) — 34 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `attach` **(Many-Argument Workhorses)** (@ `packages/react-devtools-shared/src/backend/fiber/renderer.js`) -> Impact: **4859.2** | LOC: 7750
- `visitFunctionWithDependencies` **(Many-Argument Workhorses)** (@ `packages/eslint-plugin-react-hooks/src/rules/ExhaustiveDeps.ts`) -> Impact: **713.3** | LOC: 1144
  * *Intent:* /** * Visitor for both function expressions and arrow function expressions. */
- `setProp` **(Many-Argument Workhorses)** (@ `packages/react-dom-bindings/src/client/ReactDOMComponent.js`) -> Impact: **572.3** | LOC: 599
- `create` **(Many-Argument Workhorses)** (@ `packages/eslint-plugin-react-hooks/src/rules/ExhaustiveDeps.ts`) -> Impact: **512.5** | LOC: 1453
- `createChildReconciler` **(Many-Argument Workhorses)** (@ `packages/react-reconciler/src/ReactChildFiber.js`) -> Impact: **510.7** | LOC: 1672
  * *Intent:* // This wrapper function exists because I expect to clone the code in each path // to be able to optimize each path individually by branching early. T...
- `lowerStatement` **(Many-Argument Workhorses)** (@ `compiler/packages/babel-plugin-react-compiler/src/HIR/BuildHIR.ts`) -> Impact: **487.0** | LOC: 1300
  * *Intent:* // Helper to lower a statement
- `completeWork` **(Many-Argument Workhorses)** (@ `packages/react-reconciler/src/ReactFiberCompleteWork.js`) -> Impact: **446.6** | LOC: 1012
- `commitMutationEffectsOnFiber` **(Many-Argument Workhorses)** (@ `packages/react-reconciler/src/ReactFiberCommitWork.js`) -> Impact: **411.4** | LOC: 707
- `updateProperties` **(Many-Argument Workhorses)** (@ `packages/react-dom-bindings/src/client/ReactDOMComponent.js`) -> Impact: **398.7** | LOC: 506
- `attach` **(Many-Argument Workhorses)** (@ `packages/react-devtools-shared/src/backend/legacy/renderer.js`) -> Impact: **394.1** | LOC: 1174

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `packages/react-dom/src/__tests__` | 129 | 32032.78 | 45.28% | 46.85% |
| `packages/react-reconciler/src` | 81 | 27475.4 | 29.76% | 9.61% |
| `packages/react-reconciler/src/__tests__` | 76 | 18461.62 | 55.09% | 63.48% |
| `packages/react-server/src` | 37 | 12305.56 | 34.93% | 6.14% |
| `packages/react-devtools-shared/src/backend/fiber` | 2 | 10301.68 | 68.46% | 9.87% |
| `packages/react-dom-bindings/src/client` | 28 | 9882.04 | 24.86% | 5.74% |
| `compiler/packages/babel-plugin-react-compiler/src/HIR` | 28 | 7437.95 | 20.15% | 6.49% |
| `packages/react-devtools-shared/src/__tests__` | 34 | 6159.52 | 24.85% | 59.42% |
| `packages/react-dom-bindings/src/server` | 7 | 5590.04 | 26.55% | 3.8% |
| `compiler/packages/babel-plugin-react-compiler/src/ReactiveScopes` | 30 | 5305.04 | 29.03% | 2.3% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `compiler/packages/babel-plugin-react-compiler/src/__tests__/fixtures/compiler/rules-of-hooks/todo.bail.rules-of-hooks-e0a5db3ae21e.js` -> **100.0%** Exposure
- `compiler/packages/babel-plugin-react-compiler/src/__tests__/fixtures/compiler/rules-of-hooks/todo.bail.rules-of-hooks-fadd52c1e460.js` -> **100.0%** Exposure
- `packages/react-dom/src/__tests__/ReactComponentLifeCycle-test.js` -> **100.0%** Exposure
- `packages/react-dom/src/__tests__/ReactDOMServerIntegrationLegacyContextDisabled-test.internal.js` -> **100.0%** Exposure
- `packages/react-dom/src/events/plugins/__tests__/BeforeInputEventPlugin-test.js` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `compiler/packages/babel-plugin-react-compiler/src/__tests__/fixtures/compiler/conditional-early-return.js` -> **100.0%** Exposure
- `compiler/packages/babel-plugin-react-compiler/src/__tests__/fixtures/compiler/propagate-scope-deps-hir-fork/conditional-early-return.js` -> **100.0%** Exposure
- `compiler/packages/babel-plugin-react-compiler/src/__tests__/fixtures/compiler/sequentially-constant-progagatable-if-test-conditions.js` -> **100.0%** Exposure
- `fixtures/concurrent/time-slicing/src/Clock.js` -> **100.0%** Exposure
- `fixtures/dom/src/components/Fixture.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `flow-typed/environments/node.js` -> **187** Orphaned Functions | **4** Duplicates
- `packages/react-refresh/src/__tests__/ReactFresh-test.js` -> **1** Orphaned Functions | **124** Duplicates
- `packages/react-dom/src/__tests__/ReactDOMEventPropagation-test.js` -> **3** Orphaned Functions | **115** Duplicates
- `packages/react-dom/src/__tests__/ReactDOMServerPartialHydration-test.internal.js` -> **1** Orphaned Functions | **109** Duplicates
- `packages/react-server-dom-webpack/src/__tests__/ReactFlightDOMBrowser-test.js` -> **1** Orphaned Functions | **108** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `scripts/tasks/danger.js` -> **100.0%** Exposure
- `compiler/packages/react-mcp-server/src/utils/algolia.ts` -> **99.9946%** Exposure
- `packages/react-client/src/__tests__/ReactFlight-test.js` -> **19.6339%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `82` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `6071` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `packages/react-devtools-shared/src/backend/fiber/renderer.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.23)
- **Top Global Matches:** file_cluster_6: 8.23, file_cluster_8: 13.675, file_cluster_4: 13.873
- **Magnitude:** 10146.26 | **LOC:** 8154 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 58.8%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **25**; blast radius 0.087; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 98.2759% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `attach` **(Many-Argument Workhorses)** (Impact: 4859.2)
  * `updateFiberRecursively` **(Many-Argument Workhorses)** (Impact: 359.9)
    * *Intent:* // Returns whether closest unfiltered fiber parent needs to reset its child list.
  * `mountFiberRecursively` **(Many-Argument Workhorses)** (Impact: 156.0)
  * `updateVirtualChildrenRecursively` **(Many-Argument Workhorses)** (Impact: 139.2)
  * `inspectFiberInstanceRaw` **(Compute Cores)** (Impact: 129.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 542 instances
* *Async & Concurrency (weighted view):* 21
* *State Mutation (weighted view):* 1743
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1250`, Structural Keywords (return/def/void/export) `structural_boundaries: 682`, Calls & Signatures With Arguments `args: 193`, Function Declarations `func_start: 169`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 63`, State Mutation `state_mutation: 659`, TODO / Stub Markers `planned_debt: 36`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.087
  * `Betweenness (structural):` 5.6e-05 | `Closeness (structural):` 0.00037
  * `Imports (Out-Degree: 23):` constants, utils, profilingHooks, DevToolsOwnerStack, DevToolsServerComponentLogs, ReactSymbols, types, utils...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/react-dom-bindings/src/server/ReactFizzConfigDOM.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.526)
- **Top Global Matches:** file_cluster_6: 6.526, file_cluster_8: 12.432, file_cluster_4: 13.155
- **Magnitude:** 5042.54 | **LOC:** 7160 | **CtrlFlow:** 23.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **26**; blast radius 0.435; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (71.8%), Guard Balance (formerly Safety Score) (62.2%)
- **Documentation Coverage:** 99.0826% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pushAttribute` **(Many-Argument Workhorses)** (Impact: 263.8)
  * `pushStartInstance` **(Many-Argument Workhorses)** (Impact: 193.6)
  * `pushLink` **(Many-Argument Workhorses)** (Impact: 147.3)
  * `pushImg` **(Many-Argument Workhorses)** (Impact: 140.4)
  * `createRenderState` **(Many-Argument Workhorses)** (Impact: 124.2)
    * *Intent:* // Allows us to keep track of what we've already written so we can refer back to it. // if passed ex...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 400 instances
* *Async & Concurrency (weighted view):* 23
* *State Mutation (weighted view):* 1289
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1125`, Structural Keywords (return/def/void/export) `structural_boundaries: 606`, Calls & Signatures With Arguments `args: 155`, Function Declarations `func_start: 147`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 66`, State Mutation `state_mutation: 489`, TODO / Stub Markers `planned_debt: 22`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 64`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.435
  * `Betweenness (structural):` 9.5e-05 | `Closeness (structural):` 0.006069
  * `Imports (Out-Degree: 25):` ReactControlledValuePropTypes, ReactDOMFormActions, ReactDOMInvalidARIAHook, ReactDOMNullInputValuePropHook, ReactDOMResourceValidation, ReactDOMUnknownPropertyHook, crossOriginStrings, getAttributeAlias...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `fixtures/fiber-debugger/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.074
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fixtures/nesting/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.074
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/react-server/src/ReactFlightServer.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.174)
- **Top Global Matches:** file_cluster_4: 8.174, file_cluster_6: 9.322, file_cluster_12: 13.927
- **Magnitude:** 4452.3 | **LOC:** 6445 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 42.9%
- **Blast Radius:** changing it is visible to **47** in-repo importer(s); it depends on **23**; blast radius 1.765; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.9%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (71.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `renderModelDestructive` **(Many-Argument Workhorses)** (Impact: 381.0)
  * `renderDebugModel` **(Many-Argument Workhorses)** (Impact: 290.5)
    * *Intent:* // This is a forked version of renderModel which should never error, never suspend and is limited //...
  * `visitAsyncNodeImpl` **(Many-Argument Workhorses)** (Impact: 179.1)
  * `renderElement` **(Many-Argument Workhorses)** (Impact: 100.8)
  * `serializeAsyncIterable` **(Many-Argument Workhorses)** (Impact: 85.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 413 instances
* *Async & Concurrency (weighted view):* 103
* *State Mutation (weighted view):* 1349
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 891`, Structural Keywords (return/def/void/export) `structural_boundaries: 583`, Calls & Signatures With Arguments `args: 202`, Function Declarations `func_start: 163`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 119`, State Mutation `state_mutation: 523`, TODO / Stub Markers `planned_debt: 33`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 38`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 52`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.765
  * `Betweenness (structural):` 0.000304 | `Closeness (structural):` 0.008226
  * `Imports (Out-Degree: 23):` ReactFlightAsyncSequence, ReactFlightCallUserSpace, ReactFlightHooks, ReactFlightServerConfig, ReactFlightServerTemporaryReferences, ReactFlightThenable, ReactServerStreamConfig, ReactSharedInternalsServer...
  * `Imported By (In-Degree: 47):` (Excluded from Brief to save tokens)

### `packages/react-dom-bindings/src/client/ReactFiberConfigDOM.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.135)
- **Top Global Matches:** file_cluster_4: 7.135, file_cluster_12: 10.974, file_cluster_6: 11.528
- **Magnitude:** 4345.54 | **LOC:** 6652 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 41.7%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **42**; blast radius 0.229; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (88.7%), Connectivity (formerly Api Exposure) (86.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 99.7543% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `isHostHoistableType` **(Many-Argument Workhorses)** (Impact: 136.8)
  * `canHydrateInstance` **(Many-Argument Workhorses)** (Impact: 116.8)
  * `animateGesture` **(Many-Argument Workhorses)** (Impact: 94.5)
  * `hydrateHoistable` **(Many-Argument Workhorses)** (Impact: 88.5)
  * `getResource` **(Many-Argument Workhorses)** (Impact: 84.7)
    * *Intent:* // This function is called in begin work and we should always have a currentDocument set
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 331 instances
* *Async & Concurrency (weighted view):* 101
* *State Mutation (weighted view):* 1117
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 981`, Structural Keywords (return/def/void/export) `structural_boundaries: 771`, Calls & Signatures With Arguments `args: 287`, Function Declarations `func_start: 266`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 120`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 455`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 36`, FIXME / HACK Markers `fragile_debt: 7`
* *Architecture:* Public / Exported Surface `api: 187`, Async & Concurrency `concurrency: 46`, Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.229
  * `Betweenness (structural):` 0.000313 | `Closeness (structural):` 0.008347
  * `Imports (Out-Degree: 41):` DOMEventNames, DOMPluginEventSystem, ReactDOMEventListener, ReactDOMEventReplaying, ReactDOMFormActions, ReactDOMResourceValidation, DOMAccessibilityRoles, DOMNamespaces...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `packages/react-server/src/ReactFizzServer.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.154)
- **Top Global Matches:** file_cluster_4: 8.154, file_cluster_6: 8.49, file_cluster_12: 13.901
- **Magnitude:** 3990.54 | **LOC:** 6256 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **24**; blast radius 0.825; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.7%), Connectivity (formerly Api Exposure) (58.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `finishedTask` **(Many-Argument Workhorses)** (Impact: 102.9)
  * `retryNode` **(Many-Argument Workhorses)** (Impact: 99.1)
  * `renderSuspenseListRows` **(Many-Argument Workhorses)** (Impact: 94.9)
  * `abortTask` **(Many-Argument Workhorses)** (Impact: 88.5)
  * `renderElement` **(Many-Argument Workhorses)** (Impact: 88.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 467 instances
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 1543
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 690`, Structural Keywords (return/def/void/export) `structural_boundaries: 335`, Calls & Signatures With Arguments `args: 155`, Function Declarations `func_start: 127`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 132`, State Mutation `state_mutation: 609`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 23`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.825
  * `Betweenness (structural):` 0.000136 | `Closeness (structural):` 0.007074
  * `Imports (Out-Degree: 24):` ReactFizzAsyncDispatcher, ReactFizzCallUserSpace, ReactFizzClassComponent, ReactFizzComponentStack, ReactFizzConfig, ReactFizzCurrentTask, ReactFizzHooks, ReactFizzLegacyContext...
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `packages/react-client/src/ReactFlightClient.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.438)
- **Top Global Matches:** file_cluster_6: 8.438, file_cluster_4: 8.532, file_cluster_12: 14.384
- **Magnitude:** 3305.24 | **LOC:** 5407 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **19**; blast radius 0.742; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (83.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.6%)
- **Documentation Coverage:** 99.2647% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `flushComponentPerformance` **(Many-Argument Workhorses)** (Impact: 151.0)
  * `fulfillReference` **(Many-Argument Workhorses)** (Impact: 144.5)
  * `parseModelString` **(Many-Argument Workhorses)** (Impact: 137.4)
  * `processBinaryChunk` **(Many-Argument Workhorses)** (Impact: 100.2)
  * `processStringChunk` **(Many-Argument Workhorses)** (Impact: 93.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 424 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Async & Concurrency (weighted view):* 120
* *State Mutation (weighted view):* 1315
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 774`, Structural Keywords (return/def/void/export) `structural_boundaries: 456`, Calls & Signatures With Arguments `args: 157`, Function Declarations `func_start: 108`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 118`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 467`, TODO / Stub Markers `planned_debt: 27`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 25`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.742
  * `Betweenness (structural):` 0.000134 | `Closeness (structural):` 0.004232
  * `Imports (Out-Degree: 19):` ReactFlightClientConfig, ReactFlightClientDevToolsHook, ReactFlightPerformanceTrack, ReactFlightReplyClient, ReactFlightTemporaryReferences, react, ReactFlightServerConfig, ReactLazy...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `packages/react-reconciler/src/ReactFiberCommitWork.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.28)
- **Top Global Matches:** file_cluster_8: 6.28, file_cluster_6: 11.013, file_cluster_4: 19.653
- **Magnitude:** 3191.5 | **LOC:** 5350 | **CtrlFlow:** 25.1% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **30**; blast radius 0.082; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (92.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (42.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `commitMutationEffectsOnFiber` **(Many-Argument Workhorses)** (Impact: 411.4)
  * `commitPassiveMountOnFiber` **(Many-Argument Workhorses)** (Impact: 378.4)
  * `commitLayoutEffectOnFiber` **(Many-Argument Workhorses)** (Impact: 190.7)
  * `commitDeletionEffectsOnFiber` **(Many-Argument Workhorses)** (Impact: 153.3)
  * `reconnectPassiveEffects` **(Many-Argument Workhorses)** (Impact: 119.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 166 instances
* *State Mutation (weighted view):* 538
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 777`, Structural Keywords (return/def/void/export) `structural_boundaries: 329`, Calls & Signatures With Arguments `args: 79`, Function Declarations `func_start: 67`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 206`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 72`
* *Architecture:* Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.082
  * `Betweenness (structural):` 0.000195 | `Closeness (structural):` 0.049889
  * `Imports (Out-Degree: 30):` ReactFiberActivityComponent, ReactFiberCacheComponent, ReactFiberClassUpdateQueue, ReactFiberCommitEffects, ReactFiberCommitHostEffects, ReactFiberCommitViewTransitions, ReactFiberConfig, ReactFiberDevToolsHook...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/react-reconciler/src/ReactFiberWorkLoop.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.643)
- **Top Global Matches:** file_cluster_4: 6.643, file_cluster_6: 8.328, file_cluster_12: 13.442
- **Magnitude:** 3026.12 | **LOC:** 5622 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 44.4%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **59**; blast radius 0.52; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Connectivity (formerly Api Exposure) (81.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (79.7%)
- **Documentation Coverage:** 98.4375% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `completeRoot` **(Many-Argument Workhorses)** (Impact: 158.7)
  * `commitRoot` **(Many-Argument Workhorses)** (Impact: 117.4)
  * `renderRootConcurrent` **(Many-Argument Workhorses)** (Impact: 98.6)
  * `prepareFreshStack` **(Many-Argument Workhorses)** (Impact: 98.4)
  * `performWorkOnRoot` **(Many-Argument Workhorses)** (Impact: 91.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 304 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 1021
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 628`, Structural Keywords (return/def/void/export) `structural_boundaries: 412`, Calls & Signatures With Arguments `args: 141`, Function Declarations `func_start: 125`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 42`, State Mutation `state_mutation: 413`, TODO / Stub Markers `planned_debt: 48`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 68`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 65`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.52
  * `Betweenness (structural):` 0.002209 | `Closeness (structural):` 0.058701
  * `Imports (Out-Degree: 59):` ReactCapturedValue, ReactChildFiber, ReactCurrentFiber, ReactEventPriorities, ReactFiber, ReactFiberAct, ReactFiberActivityComponent, ReactFiberApplyGesture...
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `packages/react-dom-bindings/src/client/ReactDOMComponent.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.804)
- **Top Global Matches:** file_cluster_8: 10.804, file_cluster_3: 13.336, file_cluster_6: 23.355
- **Magnitude:** 2839.7 | **LOC:** 3380 | **CtrlFlow:** 31.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **25**; blast radius 0.131; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (73.9%), Guard Balance (formerly Safety Score) (55.4%), Connectivity (formerly Api Exposure) (34.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setProp` **(Many-Argument Workhorses)** (Impact: 572.3)
  * `updateProperties` **(Many-Argument Workhorses)** (Impact: 398.7)
  * `diffHydratedGenericElement` **(Many-Argument Workhorses)** (Impact: 354.7)
  * `setInitialProperties` **(Many-Argument Workhorses)** (Impact: 233.3)
  * `setPropOnCustomElement` **(Many-Argument Workhorses)** (Impact: 111.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 84 instances
* *State Mutation (weighted view):* 258
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 792`, Structural Keywords (return/def/void/export) `structural_boundaries: 365`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 35`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 90`, TODO / Stub Markers `planned_debt: 38`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.131
  * `Betweenness (structural):` 0.00013 | `Closeness (structural):` 0.007354
  * `Imports (Out-Degree: 25):` DOMPluginEventSystem, EventRegistry, ReactControlledValuePropTypes, ReactDOMInvalidARIAHook, ReactDOMNullInputValuePropHook, ReactDOMUnknownPropertyHook, getAttributeAlias, isCustomElement...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/react-dom/src/__tests__/ReactDOMFizzServer-test.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 10.616)
- **Top Global Matches:** file_cluster_10: 10.616, file_cluster_15: 10.854, file_cluster_11: 10.978
- **Magnitude:** 2437.82 | **LOC:** 9605 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 42.9%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 0.074; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (71.9%), Complexity Load (formerly Cognitive Load) (57.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `act` **(Compute Cores)** (Impact: 41.8)
  * `expectErrors` **(Compute Cores)** (Impact: 14.8)
  * `readText` **(Compute Cores)** (Impact: 14.3)
  * `rejectText` **(Compute Cores)** (Impact: 7.7)
  * `resolveText` **(Callbacks & Closures)** (Impact: 6.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 156 instances
* *Amplified Cascading Flux:* 51 instances
* *Async & Concurrency (weighted view):* 1335
* *State Mutation (weighted view):* 328
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 118`, Structural Keywords (return/def/void/export) `structural_boundaries: 1133`, Calls & Signatures With Arguments `args: 1008`, Function Declarations `func_start: 433`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 226`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Async & Concurrency `concurrency: 555`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 1`, Test Assertions `test: 464`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.074
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` FizzTestUtils, immutable, internal-test-utils, jsdom, prop-types, react, react-dom, client...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/react-reconciler/src/ReactFiberBeginWork.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 4.895)
- **Top Global Matches:** file_cluster_6: 4.895, file_cluster_4: 10.199, file_cluster_8: 14.368
- **Magnitude:** 2361.84 | **LOC:** 4449 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **45**; blast radius 0.092; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (48.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `beginWork` **(Many-Argument Workhorses)** (Impact: 126.2)
  * `updateDehydratedSuspenseComponent` **(Many-Argument Workhorses)** (Impact: 101.3)
  * `attemptEarlyBailoutIfNoScheduledUpdate` **(Many-Argument Workhorses)** (Impact: 93.3)
  * `updateSuspenseComponent` **(Many-Argument Workhorses)** (Impact: 81.2)
  * `updateOffscreenComponent` **(Many-Argument Workhorses)** (Impact: 76.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 225 instances
* *State Mutation (weighted view):* 755
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 466`, Structural Keywords (return/def/void/export) `structural_boundaries: 307`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 71`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 305`, TODO / Stub Markers `planned_debt: 25`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 54`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.092
  * `Betweenness (structural):` 0.000237 | `Closeness (structural):` 0.04991
  * `Imports (Out-Degree: 45):` ReactCapturedValue, ReactChildFiber, ReactCurrentFiber, ReactFiber, ReactFiberActivityComponent, ReactFiberCacheComponent, ReactFiberCallUserSpace, ReactFiberClassComponent...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `compiler/packages/babel-plugin-react-compiler/src/HIR/BuildHIR.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.359)
- **Top Global Matches:** file_cluster_6: 6.359, file_cluster_8: 12.373, file_cluster_4: 13.009
- **Magnitude:** 2229.14 | **LOC:** 4556 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 0.254; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (65.6%), Guard Balance (formerly Safety Score) (49.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (41.3%)
- **Documentation Coverage:** 97.9167% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lowerStatement` **(Many-Argument Workhorses)** (Impact: 487.0)
    * *Intent:* // Helper to lower a statement
  * `lowerExpression` **(Many-Argument Workhorses)** (Impact: 392.0)
  * `lowerAssignment` **(Many-Argument Workhorses)** (Impact: 328.3)
  * `isReorderableExpression` **(Many-Argument Workhorses)** (Impact: 98.5)
  * `lower` **(Many-Argument Workhorses)** (Impact: 90.1)
    * *Intent:* * ************************************* Lowering to HIR ************************************* * ****...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 102 instances
* *State Mutation (weighted view):* 317
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 680`, Structural Keywords (return/def/void/export) `structural_boundaries: 401`, Calls & Signatures With Arguments `args: 90`, Function Declarations `func_start: 41`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 113`, TODO / Stub Markers `planned_debt: 59`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 209`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.254
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.00872
  * `Imports (Out-Degree: 7):` CompilerError, utils, Environment, HIR, HIRBuilder, ObjectShape, traverse, types...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `packages/react-reconciler/src/ReactChildFiber.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.373)
- **Top Global Matches:** file_cluster_6: 8.373, file_cluster_8: 9.097, file_cluster_4: 16.416
- **Magnitude:** 2141.68 | **LOC:** 2253 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **18**; blast radius 0.086; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.9%)
- **Documentation Coverage:** 97.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createChildReconciler` **(Many-Argument Workhorses)** (Impact: 510.7)
    * *Intent:* // This wrapper function exists because I expect to clone the code in each path // to be able to opt...
  * `reconcileChildrenIterator` **(Many-Argument Workhorses)** (Impact: 91.7)
  * `reconcileChildrenArray` **(Many-Argument Workhorses)** (Impact: 87.9)
  * `updateFromMap` **(Many-Argument Workhorses)** (Impact: 86.0)
  * `updateSlot` **(Many-Argument Workhorses)** (Impact: 67.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 178 instances
* *State Mutation (weighted view):* 549
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 294`, Structural Keywords (return/def/void/export) `structural_boundaries: 209`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 43`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 193`, TODO / Stub Markers `planned_debt: 14`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.086
  * `Betweenness (structural):` 3e-05 | `Closeness (structural):` 0.0499
  * `Imports (Out-Degree: 18):` ReactCurrentFiber, ReactFiber, ReactFiberFlags, ReactFiberHotReloading, ReactFiberHydrationContext, ReactFiberLane, ReactFiberNewContext, ReactFiberThenable...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `packages/eslint-plugin-react-hooks/src/rules/ExhaustiveDeps.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.392)
- **Top Global Matches:** file_cluster_8: 5.392, file_cluster_6: 15.222, file_cluster_3: 21.536
- **Magnitude:** 2115.0 | **LOC:** 2139 | **CtrlFlow:** 26.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 0.175; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.2%), Complexity Load (formerly Cognitive Load) (49.3%)
- **Documentation Coverage:** 87.1795% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visitFunctionWithDependencies` **(Many-Argument Workhorses)** (Impact: 713.3)
    * *Intent:* /** * Visitor for both function expressions and arrow function expressions. */
  * `create` **(Many-Argument Workhorses)** (Impact: 512.5)
  * `isStableKnownHookValue` **(Compute Cores)** (Impact: 81.9)
    * *Intent:* // tell if some values don't have to be declared as deps. // Some are known to be stable based on Ho...
  * `visitCallExpression` **(Compute Cores)** (Impact: 76.5)
  * `gatherDependenciesRecursively` **(Compute Cores)** (Impact: 47.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 78 instances
* *State Mutation (weighted view):* 244
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 298`, Structural Keywords (return/def/void/export) `structural_boundaries: 309`, Calls & Signatures With Arguments `args: 72`, Function Declarations `func_start: 39`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 88`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 7`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.175
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00037
  * `Imports (Out-Degree: 1):` Utils, eslint, estree
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/react-dom/src/__tests__/ReactDOMServerPartialHydration-test.internal.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.62)
- **Top Global Matches:** file_cluster_10: 7.62, file_cluster_11: 8.474, file_cluster_15: 8.489
- **Magnitude:** 2079.5 | **LOC:** 4231 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.074; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Complexity Load (formerly Cognitive Load) (89.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dispatchMouseEvent` **(Many-Argument Workhorses)** (Impact: 11.2)
  * `Child` **(Compute Cores)** (Impact: 7.7)
  * `Sibling` **(Compute Cores)** (Impact: 6.0)
  * `Component` **(Compute Cores)** (Impact: 5.1)
  * `Component` **(Compute Cores)** (Impact: 5.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 176 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 1182
* *State Mutation (weighted view):* 300
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 163`, Structural Keywords (return/def/void/export) `structural_boundaries: 681`, Calls & Signatures With Arguments `args: 389`, Function Declarations `func_start: 200`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 60`, State Mutation `state_mutation: 272`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 109`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 302`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 312`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.074
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` internal-test-utils, react, react-dom, client, server, constants, scheduler, ReactFeatureFlags
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `compiler/packages/babel-plugin-react-compiler/src/Inference/InferMutationAliasingEffects.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.623)
- **Top Global Matches:** file_cluster_8: 5.623, file_cluster_6: 13.396, file_cluster_4: 22.075
- **Magnitude:** 2056.52 | **LOC:** 2976 | **CtrlFlow:** 23.8% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **10**; blast radius 0.122; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (62.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (62.0%)
- **Documentation Coverage:** 35.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `applyEffect` **(Many-Argument Workhorses)** (Impact: 355.1)
  * `computeSignatureForInstruction` **(Many-Argument Workhorses)** (Impact: 223.1)
    * *Intent:* /** * Computes an effect signature for the instruction _without_ looking at the inference state, * a...
  * `computeEffectsForSignature` **(Many-Argument Workhorses)** (Impact: 202.0)
  * `computeEffectsForLegacySignature` **(Many-Argument Workhorses)** (Impact: 99.1)
    * *Intent:* /** * Creates a set of aliasing effects given a legacy FunctionSignature. This makes all of the * ol...
  * `findNonMutatedDestructureSpreads` **(Compute Cores)** (Impact: 67.5)
    * *Intent:* * The primary use case for this is props spreading: * * ``` * function Component({prop, ...otherProp...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 168 instances
* *State Mutation (weighted view):* 530
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 510`, Structural Keywords (return/def/void/export) `structural_boundaries: 222`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 194`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 31`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.122
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.005615
  * `Imports (Out-Degree: 11):` .., CompilerError, HIR, HIRBuilder, ObjectShape, PrintHIR, visitors, utils...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `compiler/packages/snap/src/minimize.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.631)
- **Top Global Matches:** file_cluster_4: 5.631, file_cluster_9: 9.631, file_cluster_15: 9.951
- **Magnitude:** 1658.9 | **LOC:** 2143 | **CtrlFlow:** 23.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.083; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.1%), Complexity Load (formerly Cognitive Load) (55.3%)
- **Documentation Coverage:** 50.9615% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `simplifyForStatements` **(Compute Cores)** (Impact: 37.6)
    * *Intent:* /** * Generator that simplifies for statements: * - Replace with init (if expression) * - Replace wi...
  * `simplifyCallExpressions` **(Compute Cores)** (Impact: 34.0)
    * *Intent:* /** * Generator that simplifies call expressions by replacing them with their arguments. * For singl...
  * `simplifySinglePropertyObjects` **(Compute Cores)** (Impact: 28.6)
    * *Intent:* /** * Generator that replaces single-property objects with the property value. * For regular propert...
  * `minimize` **(Many-Argument Workhorses)** (Impact: 27.3)
    * *Intent:* /** * Core minimization loop that attempts to reduce the input source code * while preserving the co...
  * `simplifyForInStatements` **(Compute Cores)** (Impact: 26.6)
    * *Intent:* /** * Generator that simplifies for-in statements: * - Replace with left (variable declaration or ex...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 215 instances
* *State Mutation (weighted view):* 658
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 319`, Structural Keywords (return/def/void/export) `structural_boundaries: 146`, Calls & Signatures With Arguments `args: 98`, Function Declarations `func_start: 84`
* *Risk/State:* State Mutation `state_mutation: 228`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 42`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.083
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000154
  * `Imports (Out-Degree: 3):` compiler.js, constants.js, core, generator, traverse, types, TestUtils
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/react-reconciler/src/ReactFiberHooks.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.196)
- **Top Global Matches:** file_cluster_7: 8.196, file_cluster_12: 8.356, file_cluster_5: 10.095
- **Magnitude:** 1504.86 | **LOC:** 5238 | **CtrlFlow:** 12.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **34**; blast radius 0.255; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.2%), Complexity Load (formerly Cognitive Load) (71.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `useMemoCache` **(Compute Cores)** (Impact: 28.2)
  * `areHookInputsEqual` **(Compute Cores)** (Impact: 19.7)
  * `updateWorkInProgressHook` **(I/O & Config Routines)** (Impact: 17.5)
  * `warnOnHookMismatchInDev` **(Compute Cores)** (Impact: 12.2)
  * `requestFormReset` **(I/O & Config Routines)** (Impact: 12.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 318 instances
* *Async & Concurrency (weighted view):* 18
* *State Mutation (weighted view):* 1124
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 439`, Structural Keywords (return/def/void/export) `structural_boundaries: 679`, Calls & Signatures With Arguments `args: 330`, Function Declarations `func_start: 186`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 282`, State Mutation `state_mutation: 488`, Commented-Out Code `dead_code: 8`, TODO / Stub Markers `planned_debt: 25`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 17`
* *Architecture:* Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 29`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.255
  * `Betweenness (structural):` 0.000328 | `Closeness (structural):` 0.058586
  * `Imports (Out-Degree: 34):` ReactEventPriorities, ReactFiberAsyncAction, ReactFiberBeginWork, ReactFiberCacheComponent, ReactFiberCallUserSpace, ReactFiberClassUpdateQueue, ReactFiberConcurrentUpdates, ReactFiberConfig...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `packages/react-dom/src/__tests__/ReactDOMServerPartialHydrationActivity-test.internal.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.448)
- **Top Global Matches:** file_cluster_10: 7.448, file_cluster_15: 8.351, file_cluster_11: 8.424
- **Magnitude:** 1486.26 | **LOC:** 2980 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.074; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Debt Markers (formerly Tech Debt) (99.5%), Complexity Load (formerly Cognitive Load) (90.2%), Mutation Surface (formerly State Flux) (81.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dispatchMouseEvent` **(Many-Argument Workhorses)** (Impact: 11.2)
  * `Child` **(Compute Cores)** (Impact: 7.7)
  * `Child2` **(Compute Cores)** (Impact: 6.0)
  * `Child` **(Compute Cores)** (Impact: 6.0)
  * `Component` **(Compute Cores)** (Impact: 5.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 125 instances
* *Amplified Cascading Flux:* 9 instances
* *Async & Concurrency (weighted view):* 833
* *State Mutation (weighted view):* 228
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 125`, Structural Keywords (return/def/void/export) `structural_boundaries: 491`, Calls & Signatures With Arguments `args: 265`, Function Declarations `func_start: 131`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 38`, State Mutation `state_mutation: 210`, Duplicated Logic `duplicate_logic: 72`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 208`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 215`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.074
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` internal-test-utils, react, react-dom, client, server, constants, scheduler, ReactFeatureFlags
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `compiler/packages/babel-plugin-react-compiler/src/ReactiveScopes/CodegenReactiveFunction.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.715)
- **Top Global Matches:** file_cluster_6: 5.715, file_cluster_4: 7.951, file_cluster_15: 16.058
- **Magnitude:** 1394.26 | **LOC:** 2480 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 85.7%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **15**; blast radius 0.115; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.5%), Complexity Load (formerly Cognitive Load) (57.5%)
- **Documentation Coverage:** 95.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `codegenInstructionValue` **(Many-Argument Workhorses)** (Impact: 244.2)
  * `codegenTerminal` **(Many-Argument Workhorses)** (Impact: 122.4)
  * `codegenInstructionNullable` **(Many-Argument Workhorses)** (Impact: 83.9)
  * `codegenFunction` **(Many-Argument Workhorses)** (Impact: 51.0)
  * `codegenReactiveScope` **(Many-Argument Workhorses)** (Impact: 35.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 129 instances
* *Async & Concurrency (weighted view):* 23
* *State Mutation (weighted view):* 414
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 364`, Structural Keywords (return/def/void/export) `structural_boundaries: 288`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 156`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.115
  * `Betweenness (structural):` 9e-06 | `Closeness (structural):` 0.006447
  * `Imports (Out-Degree: 18):` , CompilerError, Entrypoint, HIR, Environment, HIR, PrintHIR, visitors...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `scripts/bench/benchmarks/pe-functional-components/benchmark.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.247)
- **Top Global Matches:** file_cluster_15: 8.247, file_cluster_4: 8.943, file_cluster_10: 8.945
- **Magnitude:** 1385.18 | **LOC:** 5180 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.106; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (64.7%), Guard Balance (formerly Safety Score) (50.0%), Connectivity (formerly Api Exposure) (11.0%), Mutation Surface (formerly State Flux) (8.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TransitionCell142` **(I/O & Config Routines)** (Impact: 72.4)
  * `FixedDataTableCell143` **(Compute Cores)** (Impact: 66.1)
  * `ReactImage0` **(Compute Cores)** (Impact: 58.2)
  * `AbstractButton3` **(Compute Cores)** (Impact: 55.2)
  * `AdsPETableHeader141` **(Compute Cores)** (Impact: 52.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 498`, Structural Keywords (return/def/void/export) `structural_boundaries: 682`, Calls & Signatures With Arguments `args: 280`, Function Declarations `func_start: 248`
* *Risk/State:* State Mutation `state_mutation: 1`, Duplicated Logic `duplicate_logic: 62`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.106
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000154
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/react-dom/src/__tests__/ReactDOMFloat-test.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.177)
- **Top Global Matches:** file_cluster_10: 8.177, file_cluster_15: 8.241, file_cluster_11: 8.76
- **Magnitude:** 1372.38 | **LOC:** 9641 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.074; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (48.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (34.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `act` **(Compute Cores)** (Impact: 41.9)
  * `getMeaningfulChildren` **(Compute Cores)** (Impact: 33.6)
  * `readText` **(Compute Cores)** (Impact: 14.3)
  * `resolveLoadables` **(Many-Argument Workhorses)** (Impact: 14.2)
  * `resolveText` **(Callbacks & Closures)** (Impact: 6.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 29 instances
* *Amplified Cascading Flux:* 31 instances
* *Async & Concurrency (weighted view):* 757
* *State Mutation (weighted view):* 152
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 829`, Calls & Signatures With Arguments `args: 489`, Function Declarations `func_start: 94`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 10`, State Mutation `state_mutation: 90`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 612`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 6`, Test Assertions `test: 422`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.074
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` FizzTestUtils, internal-test-utils, jsdom, react, react-dom, client, server, unstable_mock...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scripts/bench/benchmarks/pe-no-components/benchmark.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.902)
- **Top Global Matches:** file_cluster_15: 7.902, file_cluster_4: 8.625, file_cluster_10: 8.67
- **Magnitude:** 1370.76 | **LOC:** 4944 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.106; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (68.1%), Guard Balance (formerly Safety Score) (50.0%), Connectivity (formerly Api Exposure) (11.1%), Mutation Surface (formerly State Flux) (8.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TransitionCell142` **(I/O & Config Routines)** (Impact: 72.4)
  * `FixedDataTableCell143` **(Compute Cores)** (Impact: 66.1)
  * `ReactImage0` **(Compute Cores)** (Impact: 58.2)
  * `AbstractButton3` **(Compute Cores)** (Impact: 55.2)
  * `AdsPETableHeader141` **(Compute Cores)** (Impact: 52.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 498`, Structural Keywords (return/def/void/export) `structural_boundaries: 682`, Calls & Signatures With Arguments `args: 280`, Function Declarations `func_start: 248`
* *Risk/State:* State Mutation `state_mutation: 1`, Duplicated Logic `duplicate_logic: 62`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.106
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000154
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `compiler/packages/babel-plugin-react-compiler/src/__tests__/fixtures/compiler/component-inner-function-with-many-args.tsx` (TYPESCRIPT) | Magnitude: 0.0 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 4), Variable Declarations (core_var_decl: 3), Calls & Signatures With Arguments (args: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `compiler/packages/babel-plugin-react-compiler/src/__tests__/fixtures/compiler/jsx-outlining-separate-nested.js` (JAVASCRIPT) | Magnitude: 0.01 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 6)
- `fixtures/flight/src/index.js` (JAVASCRIPT) | Magnitude: 0.09 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 124), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 16), Calls & Signatures With Arguments (args: 14)
- `scripts/bench/runner.js` (JAVASCRIPT) | Magnitude: 78.56 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Async & Concurrency (concurrency: 24), Variable Declarations (core_var_decl: 21)
- `packages/react-devtools-shared/src/devtools/views/Settings/DebuggingSettings.js` (JAVASCRIPT) | Magnitude: 17.14 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 137), Variable Declarations (core_var_decl: 42), UI Components (ui_framework: 28), camelCase Names (design_camel_case: 24)
- `packages/react-debug-tools/src/__tests__/ReactHooksInspection-test.js` (JAVASCRIPT) | Magnitude: 91.9 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 833), Calls & Signatures With Arguments (args: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Variable Declarations (core_var_decl: 33)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `packages/react-reconciler/src/__tests__/ReactIncrementalErrorLogging-test.js` (JAVASCRIPT) | Magnitude: 77.38 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 274), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Test Assertions (test: 38), Calls & Signatures With Arguments (args: 32)
- `scripts/rollup/modules.js` (JAVASCRIPT) | Magnitude: 21.86 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Variable Declarations (core_var_decl: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 6)
- `compiler/packages/babel-plugin-react-compiler/src/__tests__/fixtures/compiler/jsx-outlining-with-non-jsx-children.js` (JAVASCRIPT) | Magnitude: 0.01 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Calls & Signatures With Arguments (args: 6), Function Declarations (func_start: 5)
- `.github/workflows/runtime_build_and_test.yml` (YAML) | Magnitude: 165.0 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 829), Calls & Signatures With Arguments (args: 183), Function Declarations (func_start: 85), Imports & Includes (import: 83)
- `packages/react/src/__tests__/ReactCreateRef-test.js` (JAVASCRIPT) | Magnitude: 6.68 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Calls & Signatures With Arguments (args: 7), Variable Declarations (core_var_decl: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `packages/react-server/src/ReactFizzThenable.js` (JAVASCRIPT) | Magnitude: 112.16 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 175), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Branches & Conditionals (branch: 32), Variable Declarations (core_var_decl: 28)
- `packages/react-devtools-extensions/src/contentScripts/messages.js` (JAVASCRIPT) | Magnitude: 14.24 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Public / Exported Surface (api: 10), Variable Declarations (core_var_decl: 8)
- `packages/react-server-dom-turbopack/src/server/ReactFlightServerConfigTurbopackBundler.js` (JAVASCRIPT) | Magnitude: 30.74 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Public / Exported Surface (api: 12), Variable Declarations (core_var_decl: 12)
- `packages/react-server-dom-unbundled/src/server/ReactFlightServerConfigUnbundledBundler.js` (JAVASCRIPT) | Magnitude: 30.74 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Public / Exported Surface (api: 12), Variable Declarations (core_var_decl: 12)
- `packages/react-server-dom-webpack/src/server/ReactFlightServerConfigWebpackBundler.js` (JAVASCRIPT) | Magnitude: 30.74 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Public / Exported Surface (api: 12), Variable Declarations (core_var_decl: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `packages/react-devtools/app.html` (HTML) | Magnitude: 41.08 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 216), Variable Declarations (core_var_decl: 42), snake_case Names (design_snake_case: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 23)
- `packages/shared/noop.js` (JAVASCRIPT) | Magnitude: 2.12 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Branches & Conditionals (branch: 1), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `fixtures/flight-parcel/types.d.ts` (TYPESCRIPT) | Magnitude: 0.03 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 26), Calls & Signatures With Arguments (args: 12), Space Indentation (indent_spaces: 12), Public / Exported Surface (api: 10)
- `packages/react-server/src/forks/ReactFizzConfig.dom-legacy.js` (JAVASCRIPT) | Magnitude: 16.6 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Public / Exported Surface (api: 4), Imports & Includes (import: 3), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)
- `packages/react-server/src/forks/ReactFizzConfig.dom.js` (JAVASCRIPT) | Magnitude: 16.6 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Public / Exported Surface (api: 4), Imports & Includes (import: 3), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)
- `packages/react-server/src/forks/ReactFizzConfig.markup.js` (JAVASCRIPT) | Magnitude: 16.6 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Public / Exported Surface (api: 4), Imports & Includes (import: 3), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `packages/react-devtools-shell/src/app/InspectableElements/InspectableElements.js` (JAVASCRIPT) | Magnitude: 3.66 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Imports & Includes (import: 14), UI Components (ui_framework: 13)
- `packages/scheduler/src/SchedulerProfiling.js` (JAVASCRIPT) | Magnitude: 91.04 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 102), Variable Declarations (core_var_decl: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Branches & Conditionals (branch: 19)
- `compiler/packages/babel-plugin-react-compiler/src/Utils/Keyword.ts` (TYPESCRIPT) | Magnitude: 6.72 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Documentation Blocks (doc: 6), Variable Declarations (core_var_decl: 3), UPPER_CASE Names (design_upper_case: 3)
- `packages/react-reconciler/src/ReactFiberConcurrentUpdates.js` (JAVASCRIPT) | Magnitude: 136.96 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 144), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Variable Declarations (core_var_decl: 39), State Mutation (state_mutation: 27)
- `packages/react-dom/src/__tests__/ReactWrongReturnPointer-test.js` (JAVASCRIPT) | Magnitude: 130.62 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 146), Variable Declarations (core_var_decl: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Calls & Signatures With Arguments (args: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `packages/shared/forks/ReactFeatureFlags.readonly.js` (JAVASCRIPT) | Magnitude: 13.04 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Public / Exported Surface (api: 1), State Mutation (state_mutation: 1), Documentation Blocks (doc: 1), Imports & Includes (import: 1)
- `packages/react/src/ReactServer.js` (JAVASCRIPT) | Magnitude: 18.1 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 12), UI Components (ui_framework: 4)
- `packages/react-client/src/forks/ReactFlightClientConfig.dom-browser-turbopack.js` (JAVASCRIPT) | Magnitude: 25.2 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Public / Exported Surface (api: 10), Imports & Includes (import: 8), Variable Declarations (core_var_decl: 2)
- `packages/react-client/src/forks/ReactFlightClientConfig.dom-browser.js` (JAVASCRIPT) | Magnitude: 25.2 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Public / Exported Surface (api: 10), Imports & Includes (import: 8), Variable Declarations (core_var_decl: 2)
- `packages/react-client/src/forks/ReactFlightClientConfig.dom-edge-turbopack.js` (JAVASCRIPT) | Magnitude: 25.2 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Public / Exported Surface (api: 10), Imports & Includes (import: 8), Variable Declarations (core_var_decl: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `compiler/packages/babel-plugin-react-compiler/src/__tests__/fixtures/compiler/propagate-scope-deps-hir-fork/reduce-reactive-deps/merge-uncond-optional-chain-and-cond.ts` (TYPESCRIPT) | Magnitude: 0.01 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Branches & Conditionals (branch: 2), Calls & Signatures With Arguments (args: 1)
- `compiler/packages/babel-plugin-react-compiler/src/__tests__/fixtures/compiler/reduce-reactive-deps/edge-case-merge-uncond-optional-chain-and-cond.ts` (TYPESCRIPT) | Magnitude: 0.01 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Branches & Conditionals (branch: 2), Documentation Blocks (doc: 2)
- `.github/workflows/runtime_commit_artifacts.yml` (YAML) | Magnitude: 172.46 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 423), Global State (globals: 90), Short-Circuit Boolean Operators (short_circuit: 62), Print / Console Output (debug_prints: 58)
- `fixtures/attribute-behavior/public/index.html` (HTML) | Magnitude: 0.02 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 5)
- `compiler/packages/babel-plugin-react-compiler/src/__tests__/fixtures/compiler/allocating-logical-expression-instruction-scope.ts` (TYPESCRIPT) | Magnitude: 0.0 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Variable Declarations (core_var_decl: 2), Branches & Conditionals (branch: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `packages/react-dom/src/server/ReactDOMFizzServerBrowser.js` (JAVASCRIPT) | Magnitude: 136.86 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 172), Branches & Conditionals (branch: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Variable Declarations (core_var_decl: 21)
- `packages/react-dom/src/server/ReactDOMFizzServerEdge.js` (JAVASCRIPT) | Magnitude: 136.86 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 172), Branches & Conditionals (branch: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Variable Declarations (core_var_decl: 21)
- `packages/react-devtools-shared/src/devtools/views/Profiler/SnapshotCommitList.js` (JAVASCRIPT) | Magnitude: 103.46 | Delta: **0.173** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 239), Variable Declarations (core_var_decl: 63), camelCase Names (design_camel_case: 50), UI Components (ui_framework: 47)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `compiler/packages/babel-plugin-react-compiler/src/__tests__/fixtures/compiler/new-mutability/transitivity-phi-assign-or-capture.tsx` (TYPESCRIPT) | Magnitude: 0.01 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Variable Declarations (core_var_decl: 5), snake_case Names (design_snake_case: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `packages/react-devtools-shared/src/hook.js` (JAVASCRIPT) | Magnitude: 558.6 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 479), Branches & Conditionals (branch: 76), Variable Declarations (core_var_decl: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 58)
- `packages/shared/ReactComponentStackFrame.js` (JAVASCRIPT) | Magnitude: 229.86 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 181), Branches & Conditionals (branch: 42), Variable Declarations (core_var_decl: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 31)
- `packages/react-client/src/ReactFlightClient.js` (JAVASCRIPT) | Magnitude: 3305.24 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4076), Branches & Conditionals (branch: 774), Variable Declarations (core_var_decl: 561), State Mutation (state_mutation: 467)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `packages/react-noop-renderer/src/ReactNoopServer.js` (JAVASCRIPT) | Magnitude: 182.08 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 304), Function Declarations (func_start: 49), Public / Exported Surface (api: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 35)
- `packages/react-reconciler/src/ReactProfilerTimer.js` (JAVASCRIPT) | Magnitude: 702.52 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 394), Structural Keywords (return/def/void/export) (structural_boundaries: 206), Variable Declarations (core_var_decl: 198), camelCase Names (design_camel_case: 143)
- `packages/react-reconciler/src/ReactFiberDevToolsHook.js` (JAVASCRIPT) | Magnitude: 292.92 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 348), Branches & Conditionals (branch: 79), Structural Keywords (return/def/void/export) (structural_boundaries: 55), Public / Exported Surface (api: 32)
- `packages/use-sync-external-store/src/useSyncExternalStoreShim.js` (JAVASCRIPT) | Magnitude: 95.64 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 4), Closures & Lambdas (closures: 4), Imports & Includes (import: 4)
- `packages/react-reconciler/src/ReactFiberHooks.js` (JAVASCRIPT) | Magnitude: 1504.86 | Delta: **0.16** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3757), Structural Keywords (return/def/void/export) (structural_boundaries: 679), Variable Declarations (core_var_decl: 590), State Mutation (state_mutation: 488)

### Mixed-Responsibility Refactoring Targets for: file_cluster_8
- `packages/react-reconciler/src/ReactFiberCompleteWork.js` (JAVASCRIPT) | Magnitude: 1287.6 | Delta: **0.191** (centroid distance) | Secondary Pull: `file_cluster_3`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1430), Branches & Conditionals (branch: 304), Variable Declarations (core_var_decl: 178), Structural Keywords (return/def/void/export) (structural_boundaries: 161)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `packages/react-server-dom-turbopack/src/client/ReactFlightClientConfigBundlerTurbopackBrowser.js` (JAVASCRIPT) | Magnitude: 73.68 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Variable Declarations (core_var_decl: 16), State Mutation (state_mutation: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 11)
- `packages/react-dom/src/__tests__/ReactMultiChildText-test.js` (JAVASCRIPT) | Magnitude: 93.6 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 190), Variable Declarations (core_var_decl: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Test Assertions (test: 21)
- `scripts/error-codes/transform-error-messages.js` (JAVASCRIPT) | Magnitude: 77.38 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 89), Variable Declarations (core_var_decl: 22), camelCase Names (design_camel_case: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 13)
- `scripts/eslint-rules/no-production-logging.js` (JAVASCRIPT) | Magnitude: 62.42 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Branches & Conditionals (branch: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Calls & Signatures With Arguments (args: 6)
- `packages/react-devtools-shared/src/devtools/views/WarnIfLegacyBackendDetected.js` (JAVASCRIPT) | Magnitude: 37.2 | Delta: **0.137** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Branches & Conditionals (branch: 15), UI Components (ui_framework: 8)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `packages/react-devtools-shared/src/backend/fiber/renderer.js` -> Churn: **100.0%** | Cog Load: 88.2653% | Debt: 9.9717%
- `packages/react-dom-bindings/src/client/ReactFiberConfigDOM.js` -> Churn: **88.74%** | Cog Load: 72.0929% | Debt: 12.1817%
- `packages/react-client/src/__tests__/ReactFlight-test.js` -> Churn: **85.97%** | Cog Load: 51.2256% | Debt: 99.7536%
- `packages/react-client/src/ReactFlightClient.js` -> Churn: **82.96%** | Cog Load: 66.0094% | Debt: 15.7088%
- `packages/react-devtools-shared/src/__tests__/store-test.js` -> Churn: **79.66%** | Cog Load: 65.1654% | Debt: 99.9873%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `packages/react-dom-bindings/src/client/ReactDOMComponent.js` -> **Sebastian Markbåge** (100.0% isolated ownership) | Magnitude: 2839.7
- `compiler/packages/babel-plugin-react-compiler/src/HIR/BuildHIR.ts` -> **Joseph Savona** (100.0% isolated ownership) | Magnitude: 2229.14
- `packages/react-reconciler/src/ReactChildFiber.js` -> **Sebastian "Sebbie" Silbermann** (100.0% isolated ownership) | Magnitude: 2141.68
- `packages/eslint-plugin-react-hooks/src/rules/ExhaustiveDeps.ts` -> **Jorge Cabiedes** (100.0% isolated ownership) | Magnitude: 2115.0
- `compiler/packages/snap/src/minimize.ts` -> **Joseph Savona** (100.0% isolated ownership) | Magnitude: 1658.9

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `packages/react-reconciler/src/ReactFiberWorkLoop.js` -> **Severity: 0.221** (Bridge: 0.0022 * Flux: 99.9384%)
- `packages/react/src/ReactSharedInternalsServer.js` -> **Severity: 0.149** (Bridge: 0.0015 * Flux: 99.997%)
- `compiler/packages/snap/src/sprout/shared-runtime.ts` -> **Severity: 0.092** (Bridge: 0.0012 * Flux: 79.7777%)
- `packages/react-reconciler/src/ReactFiberConcurrentUpdates.js` -> **Severity: 0.089** (Bridge: 0.0009 * Flux: 99.9993%)
- `packages/react-reconciler/src/ReactFiberReconciler.js` -> **Severity: 0.063** (Bridge: 0.0006 * Flux: 99.8447%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/shared/ReactTypes.js` -> **Severity: 7.13** (Embedded: 0.0967 * Error Risk: 73.7318%)
- `packages/react/src/ReactHooks.js` -> **Severity: 6.907** (Embedded: 0.0863 * Error Risk: 80.0%)
- `packages/react-reconciler/src/ReactInternalTypes.js` -> **Severity: 6.712** (Embedded: 0.0839 * Error Risk: 80.0%)
- `packages/react/src/ReactLazy.js` -> **Severity: 6.62** (Embedded: 0.099 * Error Risk: 66.8708%)
- `packages/react/src/jsx/ReactJSXElement.js` -> **Severity: 5.619** (Embedded: 0.0865 * Error Risk: 64.9601%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `packages/shared/ReactSymbols.js` -> **Severity: 3199.8** (Blast Radius: 31.998 * Doc Risk: 100.0%)
- `packages/shared/ReactTypes.js` -> **Severity: 1535.2** (Blast Radius: 15.352 * Doc Risk: 100.0%)
- `compiler/packages/snap/src/sprout/shared-runtime.ts` -> **Severity: 1425.501** (Blast Radius: 30.429 * Doc Risk: 46.8468%)
- `packages/react/src/ReactLazy.js` -> **Severity: 566.7** (Blast Radius: 5.667 * Doc Risk: 100.0%)
- `packages/react-reconciler/src/ReactInternalTypes.js` -> **Severity: 562.2** (Blast Radius: 5.622 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1930 literal sites + 77 sites through wrappers = 2007
- **`panics_and_aborts`:** 2296 literal sites + 56 sites through wrappers = 2352

- `logError` (function, debug_prints, primitive): 20 call sites in 1 files -- `scripts/jest/jest-cli.js`
- `logBright` (function, debug_prints, primitive): 10 call sites in 1 files -- `scripts/ci/run_devtools_e2e_tests.js`
- `throwInput` (function, panics_and_aborts, primitive): 9 call sites in 9 files -- `compiler/packages/snap/src/sprout/shared-runtime.ts`
- `useHook4` (function, debug_prints, primitive): 7 call sites in 7 files -- `compiler/packages/babel-plugin-react-compiler/src/__tests__/fixtures/compiler/exhaustive-deps/exhaustive-deps.js`
- `throwTaintViolation` (function, panics_and_aborts, primitive): 6 call sites in 1 files -- `packages/react-server/src/ReactFlightServer.js`
- `warnInvalidHookAccess` (function, debug_prints, primitive): 6 call sites in 1 files -- `packages/react-reconciler/src/ReactFiberHooks.js`
- `throwErrorWithMessage` (function, panics_and_aborts, primitive): 5 call sites in 5 files -- `compiler/packages/snap/src/sprout/shared-runtime.ts`
- `createCancelHandler` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `packages/react-dom/src/server/ReactDOMFizzServerNode.js`
- `log` (function, debug_prints, primitive): 3 call sites in 1 files -- `packages/react-devtools-core/src/standalone.js`
- `useDispatch` (function, debug_prints, primitive): 3 call sites in 3 files -- `compiler/packages/babel-plugin-react-compiler/src/__tests__/fixtures/compiler/repro-dispatch-spread-event-marks-event-frozen.js`
- `assertExhaustive` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `compiler/packages/eslint-plugin-react-compiler/src/rules/ReactCompilerRule.ts`
- `assertExhaustive` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `packages/eslint-plugin-react-hooks/src/shared/ReactCompiler.ts`
*(+38 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 59464 call pairs -- scoped 33.0%, unique 0.0%, ambiguous 24.2%, external 42.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 52298 | 31.8% | 0.0% | 24.5% | 43.7% |
| typescript | 6822 | 43.0% | 0.0% | 22.8% | 34.1% |
| html | 302 | 22.8% | 1.3% | 0.0% | 75.8% |
| shell | 42 | 14.3% | 0.0% | 0.0% | 85.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 3561 source files by call graph, 0 headers by include count, 2923 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `fixtures/ssr2/src/App.js` | 490 (+2 possible) | 1116 | 738 |
| `compiler/packages/snap/src/sprout/shared-runtime.ts` | 455 (+80 possible) | 469 | 7 |
| `fixtures/fiber-debugger/src/App.js` | 318 (+34 possible) | 230 | 38 |
| `compiler/packages/babel-plugin-react-compiler/src/Utils/DisjointSet.ts` | 227 (+191 possible) | 310 | 205 |
| `compiler/apps/playground/lib/createContext.ts` | 100 | 150 | 75 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @babel/types | 32 | 32 | 0 |
| @babel/core | 31 | 31 | 0 |
| chalk | 30 | 30 | 0 |
| prop-types | 28 | 28 | 0 |
| semver | 20 | 20 | 0 |
| jsdom | 17 | 19 | 0 |
| invariant | 15 | 15 | 0 |
| web-streams-polyfill | 15 | 15 | 0 |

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
