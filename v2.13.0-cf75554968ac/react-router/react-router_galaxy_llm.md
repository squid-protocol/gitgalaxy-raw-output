# ARCHITECTURAL_BRIEF: react-router
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/remix-run/react-router.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1123 analyzed artifact(s), 159155 LOC.
- **Load-bearing artifact:** `packages/react-router/lib/components.tsx` -- 71 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `packages/react-router-dev/vite/plugin.ts` -- pulls in 40 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `packages/react-router-dev/vite/route-chunks-test.ts` at magnitude 20410.38 (structural weight, not risk).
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
| Total Artifacts | 1480 |
| Analyzed Artifacts (Scanned) | 1123 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 357 |
| Total LOC | 159155 |
| Volatility Index | 0.021 |
| % Scanned of codebase = | 75.9% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.7194 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1788 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.666 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 113 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 738 | 153837 | 65.7% |
| MARKDOWN | 89 | 0 | 7.9% |
| JAVASCRIPT | 68 | 1814 | 6.1% |
| PLAINTEXT | 66 | 2 | 5.9% |
| JSON | 66 | 1371 | 5.9% |
| CSS | 43 | 798 | 3.8% |
| HTML | 25 | 303 | 2.2% |
| YAML | 23 | 916 | 2.0% |
| SHELL | 5 | 114 | 0.4% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 1122 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 40%, Declarative / Non-Code 19%, Callbacks & Closures Files 10%, Generic / Templated Code Files 7%, Large Core Modules (3) 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 968 | 86.2% |
| Unknown | 1 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 153 | 13.6% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 357*

**Composition by Extension & Reason:**
- `.md`: 204x Excluded (ignored directory: docs), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 74x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 5x Excluded (ignored directory: docs)
- `.json`: 8x Excluded (Static Asset Blob without Intent: 1476 LOC), 5x Excluded (Static Asset Blob without Intent: 1542 LOC), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ico`: 23x Excluded (Explicitly Denied Extension: '.ico')
- `.ts`: 5x Excluded (ignored directory: vendor), 3x Unsupported Format (.undeterminable), 1x Excluded (Machine-Generated Source Code Signature: 426 LOC)
- `.gz`: 3x Excluded (Explicitly Denied Extension: '.gz')
- `.patch`: 3x Excluded (Unsupported Extension: '.patch')
- `.toml`: 2x Excluded (Unsupported Extension: '.toml')
- `.js`: 1x Excluded (ignored directory: docs)
- `.tgz`: 1x Excluded (Explicitly Denied Extension: '.tgz')
- `.jpeg`: 1x Excluded (Explicitly Denied Extension: '.jpeg')
- `.snap`: 1x Excluded (Unsupported Extension: '.snap')
- `.yaml`: 1x Excluded (Massive Static Asset Blob: 19359 LOC)
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')
- `.yml`: 1x Zero-Density Threshold (LOC: 488, Signals: 0)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 13.3 | 5.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 20.6 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 11.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 6.9 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 13.5 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 30.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 15.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 76.1 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 5.8 | 0.4 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 74.7 | 4.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 48.8 | 50.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 376 | 70 | 0 | `packages/react-router/__tests__/router/context-middleware-test.tsx` |
| cleanup | 189 | 96 | 0 | `packages/react-router/__tests__/router/should-revalidate-test.ts` |
| guards | 1928 | 238 | 3 | `packages/react-router-dev/vite/plugin.ts` |
| danger | 1480 | 219 | 2 | `packages/react-router/__tests__/dom/data-browser-router-test.tsx` |
| concurrency | 13490 | 350 | 19 | `integration/single-fetch-test.ts` |
| connectivity | 1854 | 571 | 3 | `packages/react-router/lib/router/utils.ts` |
| io | 473 | 90 | 0 | `packages/react-router/__tests__/router/fetchers-test.ts` |
| crypto | 1 | 1 | 0 | `packages/react-router-dev/vite/plugin.ts` |
| ipc | 0 | 0 | 0 | - |
| time | 38 | 26 | 0 | `packages/react-router/lib/server-runtime/sessions.ts` |
| serialization | 297 | 108 | 0 | `integration/headers-test.ts` |
| regex | 634 | 123 | 1 | `packages/react-router-dev/vite/plugin.ts` |
| events | 443 | 91 | 0 | `integration/single-fetch-test.ts` |
| tests | 13455 | 227 | 21 | `packages/react-router/__tests__/router/lazy-test.ts` |
| docs | 983 | 169 | 1 | `packages/react-router/lib/router/utils.ts` |
| debt | 1797 | 180 | 2 | `packages/react-router/__tests__/dom/data-browser-router-test.tsx` |
| mutation | 22278 | 644 | 45 | `packages/react-router/__tests__/dom/data-browser-router-test.tsx` |
| dead_code | 245 | 120 | 1 | `packages/react-router-dev/vite/route-chunks.ts` |
| credential | 50 | 6 | 0 | `tutorials/address-book/app/data.ts` |
| threat | 10 | 6 | 0 | `packages/react-router-node/__tests__/sessions-test.ts` |
| ml_ai | 53 | 22 | 0 | `packages/create-react-router/index.ts` |
| ui | 7012 | 314 | 12 | `packages/react-router/__tests__/useNavigate-test.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `packages/react-router/__tests__/router/fetchers-test.ts` (Hits: 142)
- `packages/react-router/__tests__/router/lazy-test.ts` (Hits: 26)
- `packages/create-react-router/__tests__/github-mocks.ts` (Hits: 16)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **components.tsx** (`packages/react-router/lib/components.tsx`) — 71 inbound connections
2. **index.ts** (`packages/react-router/index.ts`) — 70 inbound connections
3. **utils.ts** (`packages/react-router/lib/router/utils.ts`) — 68 inbound connections
4. **router.ts** (`packages/react-router/lib/router/router.ts`) — 60 inbound connections
5. **create-fixture.ts** (`integration/helpers/create-fixture.ts`) — 58 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **plugin.ts** (`packages/react-router-dev/vite/plugin.ts`) — 40 outbound dependencies
2. **index.ts** (`packages/react-router/index.ts`) — 39 outbound dependencies
3. **plugin.ts** (`packages/react-router-dev/vite/rsc/plugin.ts`) — 22 outbound dependencies
4. **server.ts** (`packages/react-router/lib/server-runtime/server.ts`) — 20 outbound dependencies
5. **browser-test.ts** (`packages/react-router/__tests__/router/browser-test.ts`) — 17 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `createRouter` **(Many-Argument Workhorses)** (@ `packages/react-router/lib/router/router.ts`) -> Impact: **791.0** | LOC: 2865
  * *Intent:* //#endregion //////////////////////////////////////////////////////////////////////////////// //#region createRouter /////////////////////////////////...
- `testDomRouter` **(Many-Argument Workhorses)** (@ `packages/react-router/__tests__/dom/data-browser-router-test.tsx`) -> Impact: **651.5** | LOC: 8790
- `reactRouterVitePlugin` **(I/O & Config Routines)** (@ `packages/react-router-dev/vite/plugin.ts`) -> Impact: **402.7** | LOC: 2194
  * *Intent:* /** * React Router [Vite plugin.](https://vitejs.dev/guide/using-plugins.html) */
- `getMatchesToLoad` **(Many-Argument Workhorses)** (@ `packages/react-router/lib/router/router.ts`) -> Impact: **277.7** | LOC: 300
- `createStaticHandler` **(Many-Argument Workhorses)** (@ `packages/react-router/lib/router/router.ts`) -> Impact: **260.2** | LOC: 944
- `handleLoaders` **(Many-Argument Workhorses)** (@ `packages/react-router/lib/router/router.ts`) -> Impact: **192.8** | LOC: 265
  * *Intent:* // Call all applicable loaders for the given matches, handling redirects, // errors, etc.
- `reactRouterRSCVitePlugin` **(I/O & Config Routines)** (@ `packages/react-router-dev/vite/rsc/plugin.ts`) -> Impact: **180.9** | LOC: 818
- `createClientRoutes` **(Many-Argument Workhorses)** (@ `packages/react-router/lib/dom/ssr/routes.tsx`) -> Impact: **164.5** | LOC: 350
- `useRoutesImpl` **(Many-Argument Workhorses)** (@ `packages/react-router/lib/hooks.tsx`) -> Impact: **137.5** | LOC: 1235
  * *Intent:* // Internal implementation with accept optional param for RouterProvider usage
- `handleFetcherAction` **(Many-Argument Workhorses)** (@ `packages/react-router/lib/router/router.ts`) -> Impact: **135.3** | LOC: 318
  * *Intent:* // Call the action for the matched fetcher.submit(), and then handle redirects, // errors, and revalidation

*Function archetypes referenced above:*
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `packages/react-router-dev/vite` | 27 | 24587.82 | 18.95% | 1.74% |
| `integration` | 88 | 20842.36 | 26.32% | 6.0% |
| `packages/react-router/__tests__/router` | 28 | 9153.59 | 28.62% | 36.94% |
| `packages/react-router/lib/router` | 5 | 6841.2 | 27.3% | 11.26% |
| `integration/rsc` | 4 | 6103.7 | 37.17% | 0.0% |
| `__monolith__` | 18 | 5176.68 | 0.37% | 0.0% |
| `packages/react-router/__tests__/dom` | 25 | 3593.22 | 6.5% | 40.28% |
| `packages/react-router/__tests__` | 40 | 2284.62 | 8.64% | 22.45% |
| `packages/react-router/lib/dom/ssr` | 16 | 1895.78 | 34.48% | 1.58% |
| `packages/create-react-router` | 16 | 1712.54 | 32.82% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `packages/react-router/__tests__/dom/client-on-error-test.tsx` -> **100.0%** Exposure
- `packages/react-router/__tests__/dom/ssr/links-test.tsx` -> **99.9999%** Exposure
- `packages/react-router/__tests__/router/instrumentation-test.ts` -> **99.9998%** Exposure
- `packages/react-router/__tests__/dom/partial-hydration-test.tsx` -> **99.9997%** Exposure
- `packages/react-router/__tests__/dom/navigate-encode-params-test.tsx` -> **99.9961%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `integration/helpers/playwright-fixture.ts` -> **100.0%** Exposure
- `integration/helpers/vite-plugin-cloudflare-template/app/entry.server.tsx` -> **100.0%** Exposure
- `packages/create-react-router/prompts-text.ts` -> **100.0%** Exposure
- `packages/react-router-dev/config/format.ts` -> **100.0%** Exposure
- `packages/react-router-dev/vite/rsc/virtual-route-config.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `packages/react-router/__tests__/dom/data-browser-router-test.tsx` -> **0** Orphaned Functions | **229** Duplicates
- `packages/react-router/__tests__/router/context-middleware-test.tsx` -> **0** Orphaned Functions | **157** Duplicates
- `packages/react-router/__tests__/router/instrumentation-test.ts` -> **0** Orphaned Functions | **89** Duplicates
- `packages/react-router/__tests__/data-memory-router-test.tsx` -> **0** Orphaned Functions | **56** Duplicates
- `packages/react-router/__tests__/react-transitions-test.tsx` -> **0** Orphaned Functions | **56** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `9` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1343` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `packages/react-router-dev/vite/route-chunks-test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.704)
- **Top Global Matches:** file_cluster_10: 4.704, file_cluster_2: 5.428, file_cluster_17: 6.572
- **Magnitude:** 20410.38 | **LOC:** 1636 | **CtrlFlow:** 7.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.529; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (6.3%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 115`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 285`, Function Declarations `func_start: 202`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 115`, Test Assertions `test: 308`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.529
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` cache, route-chunks, dedent
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration/rsc/rsc-test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.796)
- **Top Global Matches:** file_cluster_10: 4.796, file_cluster_2: 5.427, file_cluster_17: 6.522
- **Magnitude:** 5674.65 | **LOC:** 2729 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.529; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (46.1%), Complexity Load (formerly Cognitive Load) (34.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (28.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 427
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 383`, Calls & Signatures With Arguments `args: 259`, Function Declarations `func_start: 203`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 8`
* *Architecture:* File & Network I/O `io: 3`, Async & Concurrency `concurrency: 352`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Test Assertions `test: 164`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.529
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` utils, test, get-port
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/react-router/lib/router/router.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.136)
- **Top Global Matches:** file_cluster_6: 9.136, file_cluster_4: 9.741, file_cluster_12: 17.054
- **Magnitude:** 5317.28 | **LOC:** 7322 | **CtrlFlow:** 19.9% | **Authorship Centralization:** 87.5%
- **Blast Radius:** changing it is visible to **60** in-repo importer(s); it depends on **3**; blast radius 14.039; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.1%), Concurrency Surface (formerly Concurrency) (96.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (70.5%)
- **Documentation Coverage:** 82.8283% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createRouter` **(Many-Argument Workhorses)** (Impact: 791.0)
    * *Intent:* //#endregion //////////////////////////////////////////////////////////////////////////////// //#reg...
  * `getMatchesToLoad` **(Many-Argument Workhorses)** (Impact: 277.7)
  * `createStaticHandler` **(Many-Argument Workhorses)** (Impact: 260.2)
  * `handleLoaders` **(Many-Argument Workhorses)** (Impact: 192.8)
    * *Intent:* // Call all applicable loaders for the given matches, handling redirects, // errors, etc.
  * `handleFetcherAction` **(Many-Argument Workhorses)** (Impact: 135.3)
    * *Intent:* // Call the action for the matched fetcher.submit(), and then handle redirects, // errors, and reval...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 36 instances
* *Amplified Cascading Flux:* 248 instances
* *Async & Concurrency (weighted view):* 362
* *State Mutation (weighted view):* 806
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 775`, Structural Keywords (return/def/void/export) `structural_boundaries: 765`, Calls & Signatures With Arguments `args: 305`, Function Declarations `func_start: 188`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 310`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 34`, Async & Concurrency `concurrency: 182`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 105`, Documentation Blocks `doc: 76`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 14.039
  * `Betweenness (structural):` 0.000955 | `Closeness (structural):` 0.080009
  * `Imports (Out-Degree: 3):` history, instrumentation, utils
  * `Imported By (In-Degree: 60):` (Excluded from Brief to save tokens)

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.529
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/react-router-dev/vite/plugin.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.874)
- **Top Global Matches:** file_cluster_4: 7.874, file_cluster_6: 11.26, file_cluster_15: 13.62
- **Magnitude:** 2685.62 | **LOC:** 4372 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 30.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **40**; blast radius 1.079; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.7%), Complexity Load (formerly Cognitive Load) (63.3%)
- **Documentation Coverage:** 98.1707% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `reactRouterVitePlugin` **(I/O & Config Routines)** (Impact: 402.7)
    * *Intent:* /** * React Router [Vite plugin.](https://vitejs.dev/guide/using-plugins.html) */
  * `getEnvironmentOptionsResolvers` **(Defensive Guards)** (Impact: 98.9)
  * `handlePrerender` **(Many-Argument Workhorses)** (Impact: 61.8)
  * `handler` **(I/O & Config Routines)** (Impact: 48.5)
    * *Intent:* // After the SSR build is finished, we inspect the Vite manifest for // the SSR build and move serve...
  * `config` **(Many-Argument Workhorses)** (Impact: 42.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 40 instances
* *Amplified Cascading Flux:* 73 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 434
* *State Mutation (weighted view):* 238
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 469`, Structural Keywords (return/def/void/export) `structural_boundaries: 589`, Calls & Signatures With Arguments `args: 218`, Function Declarations `func_start: 141`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 92`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 36`, Async & Concurrency `concurrency: 234`, Imports & Includes `import: 52`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 132`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.079
  * `Betweenness (structural):` 0.000103 | `Closeness (structural):` 0.003967
  * `Imports (Out-Degree: 24):` config, routes, invariant, manifest, typegen, babel, cache, combine-urls...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/react-router/__tests__/dom/data-browser-router-test.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 13.089)
- **Top Global Matches:** file_cluster_12: 13.089, file_cluster_5: 13.866, file_cluster_10: 13.98
- **Magnitude:** 2090.7 | **LOC:** 8843 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.529; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.0%), Concurrency Surface (formerly Concurrency) (98.7%), Guard Balance (formerly Safety Score) (48.3%), Complexity Load (formerly Cognitive Load) (19.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testDomRouter` **(Many-Argument Workhorses)** (Impact: 651.5)
  * `assertLocation` **(Compute Cores)** (Impact: 12.7)
    * *Intent:* // Utility to assert location info based on the type of router
  * `setupTest` **(Many-Argument Workhorses)** (Impact: 9.7)
  * `FetcherComponent` **(Callbacks & Closures)** (Impact: 5.3)
  * `Component` **(Callbacks & Closures)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 38 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 645
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 91`, Structural Keywords (return/def/void/export) `structural_boundaries: 1201`, Calls & Signatures With Arguments `args: 871`, Function Declarations `func_start: 533`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 111`, State Mutation `state_mutation: 45`, Duplicated Logic `duplicate_logic: 229`
* *Architecture:* Async & Concurrency `concurrency: 455`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 59`, Test Assertions `test: 553`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.529
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` index, utils, getHtml, getWindow, react, react
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration/single-fetch-test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.348)
- **Top Global Matches:** file_cluster_10: 5.348, file_cluster_2: 7.428, file_cluster_13: 8.26
- **Magnitude:** 1943.42 | **LOC:** 4669 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.529; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (90.1%), Guard Balance (formerly Safety Score) (47.3%), Mutation Surface (formerly State Flux) (36.1%)
- **Documentation Coverage:** 92.724% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `error` **(Callbacks & Closures)** (Impact: 1.1)
  * `error` **(Callbacks & Closures)** (Impact: 1.1)
  * `error` **(Callbacks & Closures)** (Impact: 1.1)
  * `error` **(Callbacks & Closures)** (Impact: 1.1)
  * `error` **(Callbacks & Closures)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 200 instances
* *Amplified Cascading Flux:* 38 instances
* *Async & Concurrency (weighted view):* 1653
* *State Mutation (weighted view):* 189
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 716`, Calls & Signatures With Arguments `args: 454`, Function Declarations `func_start: 400`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 113`, Duplicated Logic `duplicate_logic: 17`
* *Architecture:* Async & Concurrency `concurrency: 653`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 416`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.529
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` create-fixture.js, playwright-fixture.js, vite.js, test, get-port, react-router
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration/vite-spa-mode-test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.72)
- **Top Global Matches:** file_cluster_10: 4.72, file_cluster_2: 5.228, file_cluster_17: 6.435
- **Magnitude:** 1673.0 | **LOC:** 1284 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.529; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (56.8%), Guard Balance (formerly Safety Score) (46.5%), Mutation Surface (formerly State Flux) (14.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 34 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 301
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 149`, Calls & Signatures With Arguments `args: 115`, Function Declarations `func_start: 96`
* *Risk/State:* State Mutation `state_mutation: 16`
* *Architecture:* File & Network I/O `io: 3`, Async & Concurrency `concurrency: 131`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 88`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.529
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` create-fixture.js, playwright-fixture.js, vite.js, test, node:fs, node:path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/react-router/__tests__/router/context-middleware-test.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.33)
- **Top Global Matches:** file_cluster_10: 8.33, file_cluster_11: 8.838, file_cluster_15: 9.282
- **Magnitude:** 1672.36 | **LOC:** 3924 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.529; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Complexity Load (formerly Cognitive Load) (96.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `respondWithJson` **(Defensive Guards)** (Impact: 4.9)
  * `pushOrderContext` **(Generic / Templated Code)** (Impact: 3.7)
  * `dataStrategy` **(Callbacks & Closures)** (Impact: 3.6)
  * `dataStrategy` **(Generic / Templated Code)** (Impact: 3.2)
  * `getOrderMiddleware` **(Callbacks & Closures)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 149 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 1213
* *State Mutation (weighted view):* 143
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 702`, Calls & Signatures With Arguments `args: 407`, Function Declarations `func_start: 357`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 137`, Duplicated Logic `duplicate_logic: 157`
* *Architecture:* File & Network I/O `io: 3`, Async & Concurrency `concurrency: 468`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 260`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.529
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` components, history, router, utils, data-router-setup, utils, react
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration/vite-prerender-test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.757)
- **Top Global Matches:** file_cluster_10: 6.757, file_cluster_15: 8.449, file_cluster_2: 8.478
- **Magnitude:** 1370.28 | **LOC:** 3072 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.529; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (92.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (49.8%), Guard Balance (formerly Safety Score) (44.5%)
- **Documentation Coverage:** 92.724% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `listAllFiles` **(Callbacks & Closures)** (Impact: 6.8)
  * `recurse` **(Callbacks & Closures)** (Impact: 6.3)
  * `captureRequests` **(Callbacks & Closures)** (Impact: 4.9)
  * `createFixture` **(Defensive Guards)** (Impact: 4.7)
  * `clearRequests` **(State Mutators)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 134 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 1182
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 541`, Calls & Signatures With Arguments `args: 262`, Function Declarations `func_start: 239`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 97`
* *Architecture:* File & Network I/O `io: 8`, Async & Concurrency `concurrency: 512`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Test Assertions `test: 317`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.529
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` create-fixture.js, playwright-fixture.js, vite.js, test, node:fs, node:path, node:stream
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/react-router/__tests__/router/ssr-test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.694)
- **Top Global Matches:** file_cluster_10: 7.694, file_cluster_11: 7.931, file_cluster_12: 8.443
- **Magnitude:** 967.6 | **LOC:** 2292 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.529; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (97.8%), Debt Markers (formerly Tech Debt) (86.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loader` **(Callbacks & Closures)** (Impact: 7.1)
  * `queryRoute` **(Many-Argument Workhorses)** (Impact: 5.7)
  * `setupFlexRouteTest` **(I/O & Config Routines)** (Impact: 4.9)
  * `[type]` **(Interface Declarations)** (Impact: 2.1)
  * `resolveLoader` **(I/O & Config Routines)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 93 instances
* *Async & Concurrency (weighted view):* 751
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 379`, Calls & Signatures With Arguments `args: 197`, Function Declarations `func_start: 151`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 76`, Duplicated Logic `duplicate_logic: 35`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 286`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 66`, Documentation Blocks `doc: 1`, Test Assertions `test: 341`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.529
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` router, utils, data-router-setup, urlDataStrategy, utils
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/react-router/__tests__/router/lazy-discovery-test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.808)
- **Top Global Matches:** file_cluster_15: 6.808, file_cluster_11: 7.008, file_cluster_10: 7.291
- **Magnitude:** 949.24 | **LOC:** 2617 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.529; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Debt Markers (formerly Tech Debt) (89.5%), Complexity Load (formerly Cognitive Load) (84.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `patchRoutesOnNavigation` **(Compute Cores)** (Impact: 7.6)
  * `patchRoutesOnNavigation` **(Compute Cores)** (Impact: 6.9)
  * `patchRoutesOnNavigation` **(Compute Cores)** (Impact: 6.9)
  * `patchRoutesOnNavigation` **(Compute Cores)** (Impact: 6.9)
  * `patchRoutesOnNavigation` **(Compute Cores)** (Impact: 6.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 67 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 605
* *State Mutation (weighted view):* 80
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 301`, Calls & Signatures With Arguments `args: 201`, Function Declarations `func_start: 138`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 64`, Duplicated Logic `duplicate_logic: 45`
* *Architecture:* File & Network I/O `io: 6`, Async & Concurrency `concurrency: 270`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 251`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.529
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` history, router, utils, data-router-setup, utils
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration/redirects-test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.338)
- **Top Global Matches:** file_cluster_10: 4.338, file_cluster_2: 5.957, file_cluster_13: 6.711
- **Magnitude:** 913.94 | **LOC:** 309 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.529; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (85.4%), Guard Balance (formerly Safety Score) (46.9%), Mutation Surface (formerly State Flux) (27.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 96
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 22`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Async & Concurrency `concurrency: 46`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 22`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.529
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` create-fixture.js, playwright-fixture.js, vite.js, test
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration/middleware-test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.872)
- **Top Global Matches:** file_cluster_10: 5.872, file_cluster_2: 7.858, file_cluster_12: 8.024
- **Magnitude:** 830.48 | **LOC:** 2959 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.529; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (57.3%), Guard Balance (formerly Safety Score) (47.2%), Mutation Surface (formerly State Flux) (20.0%)
- **Documentation Coverage:** 92.724% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `log` **(Callbacks & Closures)** (Impact: 1.5)
  * `error` **(Callbacks & Closures)** (Impact: 1.5)
  * `error` **(Callbacks & Closures)** (Impact: 1.5)
  * `error` **(Callbacks & Closures)** (Impact: 1.5)
  * `error` **(Callbacks & Closures)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 74 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 688
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 355`, Calls & Signatures With Arguments `args: 386`, Function Declarations `func_start: 299`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 55`, Duplicated Logic `duplicate_logic: 11`
* *Architecture:* Async & Concurrency `concurrency: 318`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Test Assertions `test: 227`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.529
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` create-fixture.js, playwright-fixture.js, vite.js, test, react-router
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration/fetcher-test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.417)
- **Top Global Matches:** file_cluster_10: 4.417, file_cluster_2: 5.818, file_cluster_13: 6.74
- **Magnitude:** 785.89 | **LOC:** 594 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.529; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (99.6%), Guard Balance (formerly Safety Score) (49.2%), Mutation Surface (formerly State Flux) (19.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 46 instances
* *Async & Concurrency (weighted view):* 346
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 37`
* *Risk/State:* State Mutation `state_mutation: 12`
* *Architecture:* Async & Concurrency `concurrency: 116`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 20`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.529
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` create-fixture.js, playwright-fixture.js, test
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/react-router-dev/vite/rsc/plugin.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.627)
- **Top Global Matches:** file_cluster_4: 5.627, file_cluster_15: 10.348, file_cluster_6: 11.335
- **Magnitude:** 763.38 | **LOC:** 982 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **22**; blast radius 0.754; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (68.3%), Complexity Load (formerly Cognitive Load) (67.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `reactRouterRSCVitePlugin` **(I/O & Config Routines)** (Impact: 180.9)
  * `config` **(Many-Argument Workhorses)** (Impact: 85.2)
  * `postProcess` **(Many-Argument Workhorses)** (Impact: 57.7)
  * `transform` **(Many-Argument Workhorses)** (Impact: 26.0)
  * `validateConfig` **(Defensive Guards)** (Impact: 20.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 21 instances
* *Async & Concurrency (weighted view):* 100
* *State Mutation (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 122`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 43`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 28`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 40`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.754
  * `Betweenness (structural):` 8e-06 | `Closeness (structural):` 0.00089
  * `Imports (Out-Degree: 14):` config, invariant, typegen, has-dependency, load-dotenv, optimize-deps-entries, plugin, prerender...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/react-router/lib/router/utils.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.502)
- **Top Global Matches:** file_cluster_4: 8.502, file_cluster_0: 10.541, file_cluster_12: 10.746
- **Magnitude:** 746.04 | **LOC:** 2199 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **68** in-repo importer(s); it depends on **4**; blast radius 21.701; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (96.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.0%)
- **Documentation Coverage:** 66.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolveTo` **(Many-Argument Workhorses)** (Impact: 51.0)
  * `flattenRoutes` **(Many-Argument Workhorses)** (Impact: 43.7)
  * `compilePath` **(Many-Argument Workhorses)** (Impact: 35.5)
  * `flattenRoute` **(Many-Argument Workhorses)** (Impact: 28.1)
  * `matchRouteBranch` **(Many-Argument Workhorses)** (Impact: 23.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 54 instances
* *State Mutation (weighted view):* 165
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 166`, Structural Keywords (return/def/void/export) `structural_boundaries: 352`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 57`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 87`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 108`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.701
  * `Betweenness (structural):` 0.000155 | `Closeness (structural):` 0.085582
  * `Imports (Out-Degree: 3):` future, utils, history, react
  * `Imported By (In-Degree: 68):` (Excluded from Brief to save tokens)

### `integration/fog-of-war-test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.21)
- **Top Global Matches:** file_cluster_12: 8.21, file_cluster_10: 8.547, file_cluster_7: 9.197
- **Magnitude:** 733.52 | **LOC:** 1702 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.529; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (91.8%), Guard Balance (formerly Safety Score) (50.5%), Mutation Surface (formerly State Flux) (30.5%)
- **Documentation Coverage:** 92.724% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getFiles` **(I/O & Config Routines)** (Impact: 2.0)
  * `error` **(Callbacks & Closures)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 71 instances
* *Amplified Cascading Flux:* 15 instances
* *Async & Concurrency (weighted view):* 640
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 344`, Calls & Signatures With Arguments `args: 168`, Function Declarations `func_start: 98`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 36`, State Mutation `state_mutation: 30`
* *Architecture:* Async & Concurrency `concurrency: 285`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 147`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.529
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` create-fixture.js, playwright-fixture.js, vite.js, test, node:stream
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/react-router/__tests__/router/fetchers-test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.738)
- **Top Global Matches:** file_cluster_11: 7.738, file_cluster_10: 8.047, file_cluster_12: 8.16
- **Magnitude:** 708.02 | **LOC:** 3707 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.529; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (62.7%), Guard Balance (formerly Safety Score) (39.3%), Debt Markers (formerly Tech Debt) (37.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `initializeTest` **(I/O & Config Routines)** (Impact: 13.9)
  * `patchRoutesOnNavigation` **(Parameter Forwarders)** (Impact: 3.4)
  * `loader` **(Interface Declarations)** (Impact: 1.2)
  * `action` **(Interface Declarations)** (Impact: 1.2)
  * `loader` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Async & Concurrency (weighted view):* 609
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 649`, Calls & Signatures With Arguments `args: 156`, Function Declarations `func_start: 112`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 4`, TODO / Stub Markers `planned_debt: 25`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 10`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 142`, Async & Concurrency `concurrency: 589`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 65`, Test Assertions `test: 637`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.529
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` history, router, utils, data-router-setup, utils
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/react-router/lib/rsc/server.rsc.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.871)
- **Top Global Matches:** file_cluster_4: 6.871, file_cluster_12: 9.873, file_cluster_15: 11.239
- **Magnitude:** 683.76 | **LOC:** 1502 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **14**; blast radius 1.308; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Mutation Surface (formerly State Flux) (89.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.3%)
- **Documentation Coverage:** 95.9184% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processServerAction` **(Many-Argument Workhorses)** (Impact: 77.2)
  * `generateMiddlewareResponse` **(Defensive Guards)** (Impact: 30.7)
  * `getRSCRouteMatch` **(Compute Cores)** (Impact: 30.1)
  * `getRenderPayload` **(Many-Argument Workhorses)** (Impact: 25.8)
  * `generateResourceResponse` **(Many-Argument Workhorses)** (Impact: 24.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 44 instances
* *Async & Concurrency (weighted view):* 147
* *State Mutation (weighted view):* 141
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 174`, Structural Keywords (return/def/void/export) `structural_boundaries: 260`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 40`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 53`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* Public / Exported Surface `api: 24`, Async & Concurrency `concurrency: 72`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.308
  * `Betweenness (structural):` 0.000214 | `Closeness (structural):` 0.035434
  * `Imports (Out-Degree: 11):` actions, components, routeModules, single-fetch, errors, history, router, utils...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `packages/react-router/__tests__/router/utils/data-router-setup.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.692)
- **Top Global Matches:** file_cluster_4: 7.692, file_cluster_12: 10.072, file_cluster_0: 10.454
- **Magnitude:** 677.46 | **LOC:** 763 | **CtrlFlow:** 15.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **4**; blast radius 2.888; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setup` **(Compute Cores)** (Impact: 130.0)
  * `getFetcherHelpers` **(Many-Argument Workhorses)** (Impact: 39.8)
  * `fetch` **(Many-Argument Workhorses)** (Impact: 30.7)
  * `navigate` **(Many-Argument Workhorses)** (Impact: 24.7)
  * `enhanceRoutes` **(Compute Cores)** (Impact: 22.0)
    * *Intent:* // Enhance routes with loaders/actions as requested that will call the // active navigation loader/a...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 49 instances
* *Async & Concurrency (weighted view):* 104
* *State Mutation (weighted view):* 158
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 122`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 34`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 60`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 39`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.888
  * `Betweenness (structural):` 0.000153 | `Closeness (structural):` 0.017809
  * `Imports (Out-Degree: 4):` history, router, utils, utils
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `integration/client-data-test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.507)
- **Top Global Matches:** file_cluster_10: 6.507, file_cluster_11: 7.569, file_cluster_15: 7.996
- **Magnitude:** 639.42 | **LOC:** 1680 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 33.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.529; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (96.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (60.4%), Guard Balance (formerly Safety Score) (45.4%)
- **Documentation Coverage:** 92.724% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getFiles` **(Compute Cores)** (Impact: 20.9)
  * `clientLoader` **(Callbacks & Closures)** (Impact: 1.8)
  * `clientLoader` **(Callbacks & Closures)** (Impact: 1.8)
  * `HydrateFallback` **(Interface Declarations)** (Impact: 1.1)
  * `HydrateFallback` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 67 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 530
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 221`, Calls & Signatures With Arguments `args: 141`, Function Declarations `func_start: 114`
* *Risk/State:* State Mutation `state_mutation: 36`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 195`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Test Assertions `test: 180`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.529
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` create-fixture.js, playwright-fixture.js, vite.js, test, react-router
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/react-router/__tests__/data-memory-router-test.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.255)
- **Top Global Matches:** file_cluster_0: 8.255, file_cluster_10: 9.231, file_cluster_11: 10.046
- **Magnitude:** 635.72 | **LOC:** 3445 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.529; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Debt Markers (formerly Tech Debt) (87.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (47.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setupDeferredTest` **(Generic / Templated Code)** (Impact: 14.0)
  * `AwaitCounter` **(Generic / Templated Code)** (Impact: 4.9)
  * `Component` **(Callbacks & Closures)** (Impact: 3.8)
  * `Component` **(Callbacks & Closures)** (Impact: 3.8)
  * `Bar` **(Callbacks & Closures)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 41 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 357
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 340`, Calls & Signatures With Arguments `args: 278`, Function Declarations `func_start: 164`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 42`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 56`
* *Architecture:* Async & Concurrency `concurrency: 152`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Test Assertions `test: 180`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.529
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` index, urlDataStrategy, utils, MemoryNavigate, getHtml, jest-dom, react, react...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/react-router/lib/server-runtime/server.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.257)
- **Top Global Matches:** file_cluster_6: 5.257, file_cluster_4: 10.158, file_cluster_8: 14.717
- **Magnitude:** 617.28 | **LOC:** 767 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **20**; blast radius 2.36; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (97.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `derive` **(Many-Argument Workhorses)** (Impact: 101.3)
  * `requestHandler` **(Many-Argument Workhorses)** (Impact: 85.5)
  * `handleDocumentRequest` **(Many-Argument Workhorses)** (Impact: 57.6)
  * `handleResourceRequest` **(Many-Argument Workhorses)** (Impact: 26.3)
  * `renderHtml` **(Many-Argument Workhorses)** (Impact: 24.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 30 instances
* *Async & Concurrency (weighted view):* 106
* *State Mutation (weighted view):* 97
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 37`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 31`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.36
  * `Betweenness (structural):` 0.001452 | `Closeness (structural):` 0.050328
  * `Imports (Out-Degree: 20):` actions, entry, fog-of-war, routes, instrumentation, router, utils, future...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `packages/react-router-dev/config/config.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.133)
- **Top Global Matches:** file_cluster_6: 7.133, file_cluster_4: 10.0, file_cluster_8: 16.64
- **Magnitude:** 614.4 | **LOC:** 1198 | **CtrlFlow:** 22.8% | **Authorship Centralization:** 42.9%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **14**; blast radius 3.506; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Mutation Surface (formerly State Flux) (99.1%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (64.6%)
- **Documentation Coverage:** 97.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolveConfig` **(Defensive Guards)** (Impact: 127.1)
  * `createConfigLoader` **(Defensive Guards)** (Impact: 54.6)
  * `onChange` **(Compute Cores)** (Impact: 41.3)
  * `findEntry` **(Defensive Guards)** (Impact: 35.7)
  * `resolveEntryFiles` **(Compute Cores)** (Impact: 21.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 26 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 99
* *State Mutation (weighted view):* 82
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 155`, Structural Keywords (return/def/void/export) `structural_boundaries: 169`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 30`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 39`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 61`, Documentation Blocks `doc: 32`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.506
  * `Betweenness (structural):` 4.9e-05 | `Closeness (structural):` 0.010855
  * `Imports (Out-Degree: 3):` detectPackageManager, vite-node, routes, chokidar, cloneDeep, isEqual, omit, pick...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `examples/auth-router-provider/src/App.tsx` (TYPESCRIPT) | Magnitude: 45.46 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 144), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Variable Declarations (core_var_decl: 23), snake_case Names (design_snake_case: 18)
- `integration/helpers/vite-plugin-cloudflare-template/workers/app.ts` (TYPESCRIPT) | Magnitude: 6.66 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 14), Public / Exported Surface (api: 3), Calls & Signatures With Arguments (args: 2)
- `playground/vite-plugin-cloudflare/workers/app.ts` (TYPESCRIPT) | Magnitude: 6.66 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 14), Public / Exported Surface (api: 3), Calls & Signatures With Arguments (args: 2)
- `packages/react-router/__tests__/dom/static-navigate-test.tsx` (TYPESCRIPT) | Magnitude: 16.58 | Delta: **0.138** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Calls & Signatures With Arguments (args: 5), Test Assertions (test: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `integration/link-test.ts` (TYPESCRIPT) | Magnitude: 479.58 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 587), Variable Declarations (core_var_decl: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 52), Calls & Signatures With Arguments (args: 52)
- `integration/helpers/cleanup.mjs` (JAVASCRIPT) | Magnitude: 21.48 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Branches & Conditionals (branch: 4), Print / Console Output (debug_prints: 3)
- `playground/rsc-vite-7-framework/start-vite-middleware.js` (JAVASCRIPT) | Magnitude: 18.58 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Imports & Includes (import: 4), Branches & Conditionals (branch: 3)
- `playground/rsc-vite-framework/start-vite-middleware.js` (JAVASCRIPT) | Magnitude: 18.58 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Imports & Includes (import: 4), Branches & Conditionals (branch: 3)
- `packages/react-router/__tests__/use-revalidator-test.tsx` (TYPESCRIPT) | Magnitude: 48.36 | Delta: **0.124** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 293), Structural Keywords (return/def/void/export) (structural_boundaries: 61), Variable Declarations (core_var_decl: 48), Calls & Signatures With Arguments (args: 39)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `packages/react-router-dev/vite/vite.ts` (TYPESCRIPT) | Magnitude: 33.4 | Delta: **0.095** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Variable Declarations (core_var_decl: 8), Imports & Includes (import: 6)
- `packages/react-router/__tests__/dom/partial-hydration-test.tsx` (TYPESCRIPT) | Magnitude: 183.32 | Delta: **0.131** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 846), Structural Keywords (return/def/void/export) (structural_boundaries: 116), Calls & Signatures With Arguments (args: 96), Function Declarations (func_start: 72)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `packages/react-router/lib/rsc/html-stream/browser.ts` (TYPESCRIPT) | Magnitude: 38.78 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Branches & Conditionals (branch: 7), Calls & Signatures With Arguments (args: 5)
- `packages/create-react-router/prompts-confirm.ts` (TYPESCRIPT) | Magnitude: 88.02 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 142), Structural Keywords (return/def/void/export) (structural_boundaries: 24), State Mutation (state_mutation: 21), Branches & Conditionals (branch: 20)
- `packages/create-react-router/prompts-multi-select.ts` (TYPESCRIPT) | Magnitude: 90.26 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 158), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Branches & Conditionals (branch: 24), Calls & Signatures With Arguments (args: 21)
- `packages/react-router-dev/vite/profiler.ts` (TYPESCRIPT) | Magnitude: 23.62 | Delta: **0.145** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 29), Space Indentation (indent_spaces: 24), Variable Declarations (core_var_decl: 8), Calls & Signatures With Arguments (args: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `packages/react-router/__tests__/router/TestSequences/Listen.ts` (TYPESCRIPT) | Magnitude: 2.94 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Variable Declarations (core_var_decl: 2), snake_case Names (design_snake_case: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `packages/create-react-router/__tests__/github-mocks.ts` (TYPESCRIPT) | Magnitude: 59.98 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 300), Structural Keywords (return/def/void/export) (structural_boundaries: 82), Variable Declarations (core_var_decl: 40), Calls & Signatures With Arguments (args: 24)
- `packages/react-router-dev/vite/styles.ts` (TYPESCRIPT) | Magnitude: 181.64 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 187), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Variable Declarations (core_var_decl: 32), Branches & Conditionals (branch: 25)
- `packages/react-router/lib/dom/ssr/routes.tsx` (TYPESCRIPT) | Magnitude: 479.1 | Delta: **0.137** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 528), Structural Keywords (return/def/void/export) (structural_boundaries: 144), Branches & Conditionals (branch: 76), Calls & Signatures With Arguments (args: 54)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `packages/react-router/lib/dom/ssr/fallback.tsx` (TYPESCRIPT) | Magnitude: 4.26 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Imports & Includes (import: 3), Variable Declarations (core_var_decl: 2)
- `integration/vite-dot-client-test.ts` (TYPESCRIPT) | Magnitude: 35.14 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Variable Declarations (core_var_decl: 5), Test Assertions (test: 3)
- `integration/blocking-test.ts` (TYPESCRIPT) | Magnitude: 153.62 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 17), snake_case Names (design_snake_case: 14)
- `packages/react-router/__tests__/router/TestSequences/ListenPopOnly.ts` (TYPESCRIPT) | Magnitude: 4.22 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Test Assertions (test: 3), Variable Declarations (core_var_decl: 2)
- `eslint.config.ts` (TYPESCRIPT) | Magnitude: 9.9 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 236), Variable Declarations (core_var_decl: 21), camelCase Names (design_camel_case: 19), Documentation Blocks (doc: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `packages/react-router/lib/types/route-data.ts` (TYPESCRIPT) | Magnitude: 27.68 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 239), Structural Keywords (return/def/void/export) (structural_boundaries: 145), Generics & Type Parameters (generics: 121), Calls & Signatures With Arguments (args: 56)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `examples/ssr/server.js` (JAVASCRIPT) | Magnitude: 78.44 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 13)
- `packages/react-router/lib/href.ts` (TYPESCRIPT) | Magnitude: 35.68 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Branches & Conditionals (branch: 11), Generics & Type Parameters (generics: 9)
- `examples/ssr-data-router/server.js` (JAVASCRIPT) | Magnitude: 88.0 | Delta: **0.147** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 13)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `packages/react-router-dev/vite/plugin.ts` -> Churn: **74.73%** | Cog Load: 63.3086% | Debt: 8.3%
- `packages/react-router/lib/rsc/server.rsc.ts` -> Churn: **74.73%** | Cog Load: 75.317% | Debt: 48.0825%
- `integration/client-data-test.ts` -> Churn: **60.42%** | Cog Load: 96.7219% | Debt: 13.6497%
- `packages/react-router/lib/router/router.ts` -> Churn: **58.48%** | Cog Load: 61.7782% | Debt: 10.905%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `integration/rsc/rsc-test.ts` -> **Jacob Ebey** (100.0% isolated ownership) | Magnitude: 5674.65
- `packages/react-router/lib/router/router.ts` -> **Matt Brophy** (87.5% isolated ownership) | Magnitude: 5317.28
- `packages/react-router/__tests__/dom/data-browser-router-test.tsx` -> **Matt Brophy** (100.0% isolated ownership) | Magnitude: 2090.7
- `integration/vite-spa-mode-test.ts` -> **Matt Brophy** (100.0% isolated ownership) | Magnitude: 1673.0
- `packages/react-router/__tests__/router/ssr-test.ts` -> **Matt Brophy** (100.0% isolated ownership) | Magnitude: 967.6

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `packages/react-router/lib/server-runtime/server.ts` -> **Severity: 0.141** (Bridge: 0.0015 * Flux: 97.0336%)
- `packages/react-router/lib/router/instrumentation.ts` -> **Severity: 0.1** (Bridge: 0.0011 * Flux: 93.0148%)
- `packages/react-router/lib/router/router.ts` -> **Severity: 0.093** (Bridge: 0.001 * Flux: 97.1311%)
- `packages/react-router/lib/dom/ssr/routes.tsx` -> **Severity: 0.038** (Bridge: 0.0008 * Flux: 48.621%)
- `packages/react-router/lib/components.tsx` -> **Severity: 0.035** (Bridge: 0.0008 * Flux: 44.692%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/react-router/lib/router/history.ts` -> **Severity: 5.411** (Embedded: 0.0905 * Error Risk: 59.7684%)
- `packages/react-router/lib/router/utils.ts` -> **Severity: 4.879** (Embedded: 0.0856 * Error Risk: 57.005%)
- `packages/react-router/lib/router/router.ts` -> **Severity: 4.489** (Embedded: 0.08 * Error Risk: 56.1077%)
- `packages/react-router/lib/router/instrumentation.ts` -> **Severity: 3.37** (Embedded: 0.061 * Error Risk: 55.2658%)
- `packages/react-router/lib/types/utils.ts` -> **Severity: 3.368** (Embedded: 0.0561 * Error Risk: 60.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `integration/helpers/vite.ts` -> **Severity: 3596.5** (Blast Radius: 35.965 * Doc Risk: 100.0%)
- `integration/helpers/create-fixture.ts` -> **Severity: 1857.273** (Blast Radius: 22.7 * Doc Risk: 81.8182%)
- `packages/react-router/lib/router/history.ts` -> **Severity: 1687.935** (Blast Radius: 29.07 * Doc Risk: 58.0645%)
- `packages/react-router/lib/router/utils.ts` -> **Severity: 1437.691** (Blast Radius: 21.701 * Doc Risk: 66.25%)
- `packages/react-router/lib/router/router.ts` -> **Severity: 1162.827** (Blast Radius: 14.039 * Doc Risk: 82.8283%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 374 literal sites + 12 sites through wrappers = 386
- **`panics_and_aborts`:** 513 literal sites + 7 sites through wrappers = 520

- `warn` (function, debug_prints, primitive): 8 call sites in 1 files -- `scripts/docs.ts`
- `cleanupCallbacks` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `packages/react-router/lib/server-runtime/single-fetch.ts`
- `notSupportedInRR` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `packages/react-router-fs-routes/flatRoutes.ts`
- `preventEmptyChunkSnippet` (function, debug_prints, primitive): 2 call sites in 1 files -- `packages/react-router-dev/vite/plugin.ts`
- `importWrangler` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `packages/react-router-dev/vite/cloudflare-dev-proxy.ts`
- `log` (function, debug_prints, primitive): 1 call sites in 1 files -- `playground/rsc-vite-7-framework/app/routes/_index/actions.ts`
- `log` (function, debug_prints, primitive): 1 call sites in 1 files -- `playground/rsc-vite-framework/app/routes/_index/actions.ts`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 15321 call pairs -- scoped 30.2%, unique 0.0%, ambiguous 7.2%, external 62.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 14869 | 30.8% | 0.0% | 7.2% | 62.0% |
| javascript | 430 | 12.3% | 0.0% | 7.4% | 80.2% |
| shell | 22 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 518 source files by call graph, 0 headers by include count, 605 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/react-router/lib/components.tsx` | 90 (+133 possible) | 225 | 40 |
| `integration/helpers/playwright-fixture.ts` | 73 | 14 | 14 |
| `packages/react-router/lib/router/utils.ts` | 52 (+35 possible) | 98 | 186 |
| `integration/helpers/create-fixture.ts` | 49 (+6 possible) | 0 | 1 |
| `packages/react-router/lib/hooks.tsx` | 47 | 371 | 378 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| react | 132 | 132 | 0 |
| @playwright/test | 91 | 91 | 0 |
| @react-router/dev | 63 | 64 | 0 |
| react-dom | 54 | 54 | 0 |
| react-test-renderer | 31 | 31 | 0 |
| @testing-library/react | 28 | 28 | 0 |
| @vitejs/plugin-react | 25 | 25 | 0 |
| @rollup/plugin-replace | 22 | 22 | 0 |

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
