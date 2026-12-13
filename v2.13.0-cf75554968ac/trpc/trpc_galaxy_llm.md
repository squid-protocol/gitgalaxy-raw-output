# ARCHITECTURAL_BRIEF: trpc
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/trpc/trpc.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1308 analyzed artifact(s), 85238 LOC.
- **Load-bearing artifact:** `packages/server/src/unstable-core-do-not-import/initTRPC.ts` -- 177 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `packages/server/src/unstable-core-do-not-import.ts` -- pulls in 36 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `.npmrc` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 1573 |
| Analyzed Artifacts (Scanned) | 1308 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 265 |
| Total LOC | 85238 |
| Volatility Index | 0.007 |
| % Scanned of codebase = | 83.2% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5935 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0351 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 5.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.4038 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 144 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 793 | 75838 | 60.6% |
| MARKDOWN | 273 | 0 | 20.9% |
| JSON | 80 | 6120 | 6.1% |
| PLAINTEXT | 62 | 8 | 4.7% |
| YAML | 35 | 1707 | 2.7% |
| JAVASCRIPT | 26 | 866 | 2.0% |
| XML | 17 | 2 | 1.3% |
| SQLITE | 11 | 40 | 0.8% |
| CSS | 6 | 592 | 0.5% |
| HTML | 3 | 44 | 0.2% |
| POSTGRESQL | 2 | 21 | 0.2% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 1300 |
| unknown | unknown | 8 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 45%, Declarative / Non-Code 15%, Callbacks & Closures Files 10%, Large Core Modules (2) 7%, Parameter Forwarders Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 971 | 74.2% |
| Unknown | 8 | 0.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 327 | 25.0% |
| Static: Minified & Vendor Opaque Mass | 2 | 0.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 265*

**Composition by Extension & Reason:**
- `.ts`: 15x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 10x Excluded (Machine-Generated Source Code Signature: 172 LOC), 9x Excluded (Machine-Generated Source Code Signature: 17 LOC)
- `no_extension`: 34x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: vendor)
- `.json`: 14x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 6x Excluded (ignored directory: .vscode), 1x Excluded (Massive Static Asset Blob: 5063 LOC)
- `.mdc`: 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ico`: 6x Excluded (Explicitly Denied Extension: '.ico')
- `.md`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 3x Excluded (Unsupported Extension: '.toml'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.mdx`: 2x Excluded (Saturation: Line 16 exceeds 500 chars), 1x Excluded (Saturation: Line 21 exceeds 500 chars), 1x Excluded (Saturation: Line 35 exceeds 500 chars)
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Static Asset Blob without Intent: 1770 LOC), 1x Excluded (Massive Static Asset Blob: 41407 LOC)
- `.prisma`: 3x Excluded (Unsupported Extension: '.prisma')
- `.tsx`: 1x Excluded (Saturation: Line 35 exceeds 500 chars), 1x Excluded (Saturation: Line 16 exceeds 500 chars)
- `.example`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.txt`: 1x Excluded (ignored directory: vendor)
- `.snap`: 1x Excluded (Unsupported Extension: '.snap')
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 8.6 | 4.2 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 18.9 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 3.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 1.7 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 16.7 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 32.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 7.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 96.1 | 0.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 5.1 | 0.4 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 77.0 | 3.2 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 47.3 | 33.3 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 61.3 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 279 | 123 | 0 | `packages/server/src/@trpc/server/index.ts` |
| cleanup | 152 | 71 | 0 | `packages/tests/server/websockets.test.ts` |
| guards | 2722 | 417 | 6 | `packages/openapi/test/routers/appRouter.router.ts` |
| danger | 1254 | 291 | 3 | `packages/server/src/unstable-core-do-not-import/procedureBuilder.ts` |
| concurrency | 4937 | 416 | 9 | `packages/tests/server/websockets.test.ts` |
| connectivity | 1951 | 611 | 4 | `packages/server/src/unstable-core-do-not-import.ts` |
| io | 196 | 72 | 0 | `scripts/entrypoints.ts` |
| crypto | 1 | 1 | 0 | `packages/openapi/test/scripts/codegen.ts` |
| ipc | 6 | 2 | 0 | `examples/next-prisma-websockets-starter/src/pages/index.tsx` |
| time | 99 | 55 | 0 | `packages/tests/server/transformer.test.ts` |
| serialization | 303 | 92 | 0 | `packages/react-query/test/withTRPC.test.tsx` |
| regex | 121 | 52 | 0 | `www/scripts/check-twoslash.ts` |
| events | 560 | 104 | 0 | `packages/tests/server/websockets.test.ts` |
| tests | 4166 | 190 | 5 | `packages/tests/server/websockets.test.ts` |
| docs | 1331 | 341 | 2 | `packages/react-query/src/shared/proxy/utilsProxy.ts` |
| debt | 709 | 185 | 1 | `packages/tests/server/streaming.test.ts` |
| mutation | 10407 | 715 | 22 | `packages/tests/server/websockets.test.ts` |
| dead_code | 320 | 198 | 1 | `examples/next-prisma-starter/src/pages/index.tsx` |
| credential | 50 | 4 | 0 | `www/src/components/TwitterWall/script.output.ts` |
| threat | 19 | 10 | 0 | `.github/ISSUE_TEMPLATE/1.bug_report.yml` |
| ml_ai | 90 | 34 | 0 | `packages/tests/server/errorFormatting.test.ts` |
| ui | 1521 | 174 | 2 | `www/src/pages/index.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `scripts/entrypoints.ts` (Hits: 12)
- `packages/openapi/test/cli.test.ts` (Hits: 11)
- `examples/.test/diagnostics-big-router/scripts/codegen.ts` (Hits: 9)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **initTRPC.ts** (`packages/server/src/unstable-core-do-not-import/initTRPC.ts`) — 177 inbound connections
2. **index.ts** (`packages/server/src/index.ts`) — 162 inbound connections
3. **unstable-core-do-not-import.ts** (`packages/server/src/unstable-core-do-not-import.ts`) — 118 inbound connections
4. **index.ts** (`packages/client/src/index.ts`) — 90 inbound connections
5. **index.ts** (`packages/server/src/@trpc/server/index.ts`) — 68 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **unstable-core-do-not-import.ts** (`packages/server/src/unstable-core-do-not-import.ts`) — 36 outbound dependencies
2. **index.tsx** (`www/src/pages/index.tsx`) — 24 outbound dependencies
3. **generate.test.ts** (`packages/openapi/test/generate.test.ts`) — 18 outbound dependencies
4. **setup.mdx** (`www/docs/client/nextjs/pages-router/setup.mdx`) — 16 outbound dependencies
5. **httpSubscriptionLink.test.ts** (`packages/tests/server/httpSubscriptionLink.test.ts`) — 16 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `createRootHooks` **(Defensive Guards)** (@ `packages/react-query/src/shared/hooks/createHooksInternal.tsx`) -> Impact: **211.2** | LOC: 688
  * *Intent:* /** * @internal */
- `transform` **(Many-Argument Workhorses)** (@ `packages/upgrade/src/transforms/hooksToOptions.ts`) -> Impact: **181.2** | LOC: 383
- `resolveResponse` **(Defensive Guards)** (@ `packages/server/src/unstable-core-do-not-import/http/resolveResponse.ts`) -> Impact: **139.6** | LOC: 558
- `pluginLlmsTxt` **(Defensive Guards)** (@ `www/docusaurus.config.ts`) -> Impact: **118.5** | LOC: 305
  * *Intent:* /** * Thank you to prisma docs for this plugin <3 * https://github.com/prisma/docs/blob/22208d52e4168028dbbe8b020b10682e6b526e50/docusaurus.config.ts#...
- `postBuild` **(Defensive Guards)** (@ `www/docusaurus.config.ts`) -> Impact: **100.9** | LOC: 237
- `createClient` **(Compute Cores)** (@ `examples/openapi-codegen/src/client/generated/client/client.gen.ts`) -> Impact: **88.4** | LOC: 269
- `getWSConnectionHandler` **(Many-Argument Workhorses)** (@ `packages/server/src/adapters/ws.ts`) -> Impact: **85.3** | LOC: 462
- `migrateUseUtils` **(Compute Cores)** (@ `packages/upgrade/src/transforms/hooksToOptions.ts`) -> Impact: **69.3** | LOC: 169
  * *Intent:* // Migrate trpc.useUtils() to useQueryClient()
- `request` **(Compute Cores)** (@ `examples/openapi-codegen/src/client/generated/client/client.gen.ts`) -> Impact: **69.2** | LOC: 168
- `createSseClient` **(Defensive Guards)** (@ `examples/openapi-codegen/src/client/generated/core/serverSentEvents.gen.ts`) -> Impact: **57.6** | LOC: 162

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `examples/next-prisma-websockets-starter` | 14 | 10141.37 | 1.41% | 0.0% |
| `examples/next-prisma-starter` | 13 | 10128.19 | 1.83% | 0.0% |
| `www` | 17 | 5539.98 | 4.46% | 5.56% |
| `__monolith__` | 14 | 5161.78 | 1.29% | 4.67% |
| `examples/next-prisma-todomvc` | 7 | 5051.4 | 0.92% | 0.0% |
| `examples/.experimental/next-app-dir` | 2 | 5001.0 | 0.0% | 0.0% |
| `packages/openapi/test` | 12 | 4748.86 | 3.75% | 0.0% |
| `packages/tests/server` | 42 | 4650.31 | 9.76% | 0.0% |
| `packages/react-query/test` | 44 | 2440.58 | 10.87% | 0.0% |
| `packages/server/src/unstable-core-do-not-import/stream` | 6 | 1157.74 | 52.78% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/ISSUE_TEMPLATE/1.bug_report.yml` -> **100.0%** Exposure
- `packages/client/src/internals/transformer.ts` -> **100.0%** Exposure
- `packages/server/src/unstable-core-do-not-import/transformer.ts` -> **100.0%** Exposure
- `packages/server/src/adapters/next-app-dir/nextAppDirCaller.ts` -> **99.9993%** Exposure
- `packages/server/src/adapters/aws-lambda/index.ts` -> **99.997%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `examples/next-prisma-websockets-starter/src/pages/api/auth/[...nextauth].ts` -> **100.0%** Exposure
- `packages/server/src/unstable-core-do-not-import/stream/utils/asyncIterable.ts` -> **100.0%** Exposure
- `packages/server/src/unstable-core-do-not-import/stream/utils/disposable.ts` -> **100.0%** Exposure
- `packages/server/src/unstable-core-do-not-import/stream/utils/mergeAsyncIterables.test.ts` -> **100.0%** Exposure
- `packages/server/src/unstable-core-do-not-import/stream/utils/mergeAsyncIterables.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `packages/tests/server/streaming.test.ts` -> **0** Orphaned Functions | **44** Duplicates
- `packages/react-query/test/withTRPC.test.tsx` -> **0** Orphaned Functions | **40** Duplicates
- `packages/tests/server/transformer.test.ts` -> **3** Orphaned Functions | **22** Duplicates
- `packages/tests/server/websockets.test.ts` -> **0** Orphaned Functions | **20** Duplicates
- `packages/client/src/links/localLink.test.ts` -> **1** Orphaned Functions | **17** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `www/docusaurus.config.ts` -> **61.3063%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### 📡 API Network Audit (Set Theory)
- **Shadow APIs (Critical):** `1` undocumented endpoints actively listening.
- **Ghost APIs (Bloat):** `3` endpoints documented but missing from code.
- **Known Shadow Routes:** `GET /`

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `3` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `2265` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/.experimental/next-app-dir/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/next-prisma-starter/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/next-prisma-starter/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/next-prisma-todomvc/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/next-prisma-websockets-starter/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/next-prisma-websockets-starter/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `www/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/openapi/test/cyclicTypes.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.568)
- **Top Global Matches:** file_cluster_10: 4.568, file_cluster_2: 6.249, file_cluster_13: 6.977
- **Magnitude:** 3300.64 | **LOC:** 423 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (71.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (27.8%), Guard Balance (formerly Safety Score) (23.1%), Complexity Load (formerly Cognitive Load) (7.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Async & Concurrency (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Async & Concurrency `concurrency: 4`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 54`, Test Assertions `test: 120`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` generate, types, types, validateOpenApi, node:path, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/openapi/test/edgeCases.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.825)
- **Top Global Matches:** file_cluster_10: 4.825, file_cluster_2: 7.474, file_cluster_13: 7.694
- **Magnitude:** 1107.1 | **LOC:** 338 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (40.7%), Guard Balance (formerly Safety Score) (31.1%), Complexity Load (formerly Cognitive Load) (13.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Async & Concurrency (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Async & Concurrency `concurrency: 14`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Test Assertions `test: 94`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` generate, types, types.gen, types, validateOpenApi, node:path, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/openapi/src/generate.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.277)
- **Top Global Matches:** file_cluster_4: 6.277, file_cluster_15: 9.436, file_cluster_9: 9.533
- **Magnitude:** 787.72 | **LOC:** 1539 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **5**; blast radius 0.933; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.2%), Guard Balance (formerly Safety Score) (53.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (40.7%), Complexity Load (formerly Cognitive Load) (21.1%)
- **Documentation Coverage:** 64.7059% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `convertPlainObject` **(Many-Argument Workhorses)** (Impact: 42.2)
  * `extractProcedure` **(Many-Argument Workhorses)** (Impact: 41.1)
  * `convertUnionType` **(Many-Argument Workhorses)** (Impact: 36.6)
    * *Intent:* // --------------------------------------------------------------------------- // Union type convers...
  * `typeToJsonSchema` **(Many-Argument Workhorses)** (Impact: 32.8)
    * *Intent:* // --------------------------------------------------------------------------- // Type → JSON Schema...
  * `convertPrimitiveOrLiteral` **(Many-Argument Workhorses)** (Impact: 32.3)
    * *Intent:* // --------------------------------------------------------------------------- // Primitive & litera...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 157
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 204`, Structural Keywords (return/def/void/export) `structural_boundaries: 340`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 55`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 26`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.933
  * `Betweenness (structural):` 0.000118 | `Closeness (structural):` 0.004686
  * `Imports (Out-Degree: 2):` schemaExtraction, types, node:fs, node:path, typescript
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `packages/react-query/src/shared/hooks/createHooksInternal.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.937)
- **Top Global Matches:** file_cluster_6: 8.937, file_cluster_4: 11.618, file_cluster_12: 17.422
- **Magnitude:** 590.98 | **LOC:** 780 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **14**; blast radius 1.189; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (44.3%), Connectivity (formerly Api Exposure) (44.2%), Mutation Surface (formerly State Flux) (22.4%), Complexity Load (formerly Cognitive Load) (17.0%)
- **Documentation Coverage:** 88.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createRootHooks` **(Defensive Guards)** (Impact: 211.2)
    * *Intent:* /** * @internal */
  * `useQuery` **(Defensive Guards)** (Impact: 47.6)
  * `useSubscription` **(Many-Argument Workhorses)** (Impact: 45.4)
    * *Intent:* /* istanbul ignore next -- @preserve */
  * `useInfiniteQuery` **(Defensive Guards)** (Impact: 43.6)
  * `usePrefetchQuery` **(Defensive Guards)** (Impact: 21.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 159`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 11`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 75`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.189
  * `Betweenness (structural):` 0.000283 | `Closeness (structural):` 0.030382
  * `Imports (Out-Degree: 14):` context, getClientArgs, getQueryKey, trpcResult, useQueries, createUtilityFunctions, useQueriesProxy, types...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `packages/tests/server/websockets.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.269)
- **Top Global Matches:** file_cluster_10: 8.269, file_cluster_12: 9.536, file_cluster_0: 10.007
- **Magnitude:** 564.18 | **LOC:** 2227 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (44.0%), Complexity Load (formerly Cognitive Load) (34.8%), Dead Code Surface (formerly Dead Code) (4.9%)
- **Documentation Coverage:** 97.6744% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `factory` **(Defensive Guards)** (Impact: 30.8)
  * `waitForClientState` **(Type Conversions)** (Impact: 4.9)
  * `createContext` **(Defensive Guards)** (Impact: 4.7)
  * `next` **(State Mutators)** (Impact: 4.5)
  * `next` **(State Mutators)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 23 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 386
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 500`, Calls & Signatures With Arguments `args: 242`, Function Declarations `func_start: 87`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 21`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 20`
* *Architecture:* Async & Concurrency `concurrency: 271`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 2`, Test Assertions `test: 241`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 20):` react, client, testClientResource, unstable-internals, server, trpcServerResource, waitError, ws...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/tests/server/streaming.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.489)
- **Top Global Matches:** file_cluster_10: 6.489, file_cluster_15: 7.788, file_cluster_2: 8.72
- **Magnitude:** 506.84 | **LOC:** 1467 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 25.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (47.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (40.7%), Complexity Load (formerly Cognitive Load) (30.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `client` **(Parameter Forwarders)** (Impact: 2.7)
  * `client` **(Parameter Forwarders)** (Impact: 2.7)
  * `client` **(Parameter Forwarders)** (Impact: 2.7)
  * `client` **(Parameter Forwarders)** (Impact: 2.6)
  * `client` **(Parameter Forwarders)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 34 instances
* *Amplified Cascading Flux:* 20 instances
* *Async & Concurrency (weighted view):* 321
* *State Mutation (weighted view):* 65
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 318`, Calls & Signatures With Arguments `args: 122`, Function Declarations `func_start: 76`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 25`, Duplicated Logic `duplicate_logic: 44`
* *Architecture:* File & Network I/O `io: 3`, Async & Concurrency `concurrency: 151`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Test Assertions `test: 76`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 16):` zAsyncIterable, react, client, testClientResource, server, waitError, observable, unstable-core-do-not-import...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/server/src/unstable-core-do-not-import/stream/utils/mergeAsyncIterables.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.268)
- **Top Global Matches:** file_cluster_10: 4.268, file_cluster_2: 6.724, file_cluster_13: 7.378
- **Magnitude:** 502.14 | **LOC:** 163 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (49.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 25 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 151
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 13`
* *Architecture:* Async & Concurrency `concurrency: 26`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` utils, createDeferred, mergeAsyncIterables
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/server/src/unstable-core-do-not-import/stream/jsonl.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.328)
- **Top Global Matches:** file_cluster_4: 7.328, file_cluster_12: 9.22, file_cluster_15: 10.515
- **Magnitude:** 411.48 | **LOC:** 655 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **8**; blast radius 4.719; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (98.5%), Mutation Surface (formerly State Flux) (86.2%), Connectivity (formerly Api Exposure) (53.8%), Guard Balance (formerly Safety Score) (53.1%)
- **Documentation Coverage:** 71.9298% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `jsonlStreamConsumer` **(Defensive Guards)** (Impact: 46.5)
    * *Intent:* /** * JSON Lines stream consumer * @see https://jsonlines.org/ */
  * `createBatchStreamProducer` **(Defensive Guards)** (Impact: 41.0)
  * `decodeChunkDefinition` **(Defensive Guards)** (Impact: 24.9)
  * `createStreamsManager` **(Compute Cores)** (Impact: 12.3)
    * *Intent:* /** * Creates a handler for managing stream controllers and their lifecycle */
  * `encodeAsyncIterable` **(Defensive Guards)** (Impact: 11.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 18 instances
* *Async & Concurrency (weighted view):* 33
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 154`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 22`
* *Architecture:* Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 18`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 11`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.719
  * `Betweenness (structural):` 0.000713 | `Closeness (structural):` 0.125933
  * `Imports (Out-Degree: 7):` utils, asyncIterable, createDeferred, disposable, mergeAsyncIterables, readableStreamFrom, withPing, is-plain-object
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `packages/tests/server/httpSubscriptionLink.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.939)
- **Top Global Matches:** file_cluster_10: 6.939, file_cluster_15: 8.078, file_cluster_12: 8.242
- **Magnitude:** 400.96 | **LOC:** 1640 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (45.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (28.1%), Complexity Load (formerly Cognitive Load) (27.4%)
- **Documentation Coverage:** 97.2973% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getCtx` **(Callbacks & Closures)** (Impact: 16.0)
  * `createContext` **(Defensive Guards)** (Impact: 15.1)
  * `next` **(Defensive Guards)** (Impact: 7.7)
  * `getCtxResource` **(I/O & Config Routines)** (Impact: 7.1)
    * *Intent:* /** * Test resource */
  * `linkSpy` **(Callbacks & Closures)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 16 instances
* *Async & Concurrency (weighted view):* 203
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 367`, Calls & Signatures With Arguments `args: 170`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 22`, Duplicated Logic `duplicate_logic: 9`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 133`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 1`, Test Assertions `test: 134`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 21):` iterableEventEmitter, zAsyncIterable, client, testClientResource, unstable-internals, server, fakeTimersResource, suppressLogs...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/tests/server/batching.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.469)
- **Top Global Matches:** file_cluster_10: 4.469, file_cluster_2: 6.867, file_cluster_13: 7.214
- **Magnitude:** 394.89 | **LOC:** 210 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (38.3%), Complexity Load (formerly Cognitive Load) (28.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (21.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Async & Concurrency (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Async & Concurrency `concurrency: 27`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Test Assertions `test: 27`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` client, testClientResource, server, waitError, superjson, zod
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/upgrade/src/transforms/hooksToOptions.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.439)
- **Top Global Matches:** file_cluster_8: 9.439, file_cluster_3: 16.322, file_cluster_6: 21.134
- **Magnitude:** 388.64 | **LOC:** 448 | **CtrlFlow:** 22.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 0.408; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.1%), Complexity Load (formerly Cognitive Load) (31.1%)
- **Documentation Coverage:** 93.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `transform` **(Many-Argument Workhorses)** (Impact: 181.2)
  * `migrateUseUtils` **(Compute Cores)** (Impact: 69.3)
    * *Intent:* // Migrate trpc.useUtils() to useQueryClient()
  * `removeSuspenseDestructuring` **(Defensive Guards)** (Impact: 41.5)
  * `ensureUseTRPCCall` **(Compute Cores)** (Impact: 8.2)
  * `replaceHooksWithOptions` **(Compute Cores)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 62
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.408
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000765
  * `Imports (Out-Degree: 2):` modifiers, walkers, jscodeshift
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/server/src/unstable-core-do-not-import/stream/jsonl.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.999)
- **Top Global Matches:** file_cluster_10: 7.999, file_cluster_12: 8.215, file_cluster_0: 8.836
- **Magnitude:** 380.94 | **LOC:** 738 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (47.3%), Mutation Surface (formerly State Flux) (41.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `[Symbol.asyncIterator]` **(Callbacks & Closures)** (Impact: 3.3)
  * `[Symbol.asyncIterator]` **(Callbacks & Closures)** (Impact: 3.2)
  * `[Symbol.asyncIterator]` **(I/O & Config Routines)** (Impact: 2.3)
  * `serverResourceForStream` **(Generic / Templated Code)** (Impact: 2.2)
  * `start` **(State Mutators)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 33 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 294
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 154`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 35`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 12`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 17`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 6`, Async & Concurrency `concurrency: 129`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 76`, Immutability (const/readonly/final) `immutability_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` utils, jsonl, createDeferred, disposable, react, fetchServerResource, superjson
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `www/docusaurus.config.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.322)
- **Top Global Matches:** file_cluster_8: 7.322, file_cluster_6: 17.593, file_cluster_3: 20.031
- **Magnitude:** 349.46 | **LOC:** 579 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (88.6%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (77.5%), Credential Material (formerly Secrets Risk) (61.3%)
- **Documentation Coverage:** 41.9147% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pluginLlmsTxt` **(Defensive Guards)** (Impact: 118.5)
    * *Intent:* /** * Thank you to prisma docs for this plugin <3 * https://github.com/prisma/docs/blob/22208d52e416...
  * `postBuild` **(Defensive Guards)** (Impact: 100.9)
  * `getAllMdxContent` **(Defensive Guards)** (Impact: 18.5)
    * *Intent:* // Helper function to get all MDX content from a specific directory (relative to siteDir)
  * `findMdxFilesRecursively` **(Defensive Guards)** (Impact: 18.0)
    * *Intent:* // Recursive function to find all .md/.mdx files
  * `configurePostCss` **(Compute Cores)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 15 instances
* *Async & Concurrency (weighted view):* 28
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 18`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` docusaurus.typedoc.js, mdxToJsx, shikiTwoslash.config, env, preset-classic, types, autoprefixer, cssnano...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/openapi-codegen/src/client/generated/client/client.gen.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 10.27)
- **Top Global Matches:** file_cluster_6: 10.27, file_cluster_8: 12.339, file_cluster_4: 16.816
- **Magnitude:** 336.86 | **LOC:** 291 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 0.523; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (61.4%), Connectivity (formerly Api Exposure) (23.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createClient` **(Compute Cores)** (Impact: 88.4)
  * `request` **(Compute Cores)** (Impact: 69.2)
  * `beforeRequest` **(Defensive Guards)** (Impact: 14.4)
  * `onRequest` **(Callbacks & Closures)** (Impact: 5.6)
  * `makeSseFn` **(Type Conversions)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 18 instances
* *Async & Concurrency (weighted view):* 90
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 19`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 20`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.523
  * `Betweenness (structural):` 8e-06 | `Closeness (structural):` 0.002499
  * `Imports (Out-Degree: 5):` serverSentEvents.gen, types.gen, utils.gen, types.gen, utils.gen
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/tests/server/middlewares.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.426)
- **Top Global Matches:** file_cluster_10: 4.426, file_cluster_2: 6.12, file_cluster_17: 6.521
- **Magnitude:** 327.36 | **LOC:** 546 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (36.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 5`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 9`, Imports & Includes `import: 1`
* *Defense:* Test Assertions `test: 21`, Immutability (const/readonly/final) `immutability_locks: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` server
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/server/src/unstable-core-do-not-import/http/resolveResponse.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.448)
- **Top Global Matches:** file_cluster_4: 8.448, file_cluster_6: 9.719, file_cluster_12: 13.552
- **Magnitude:** 323.36 | **LOC:** 776 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 28.6%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **13**; blast radius 1.89; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (95.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (52.6%), Guard Balance (formerly Safety Score) (46.5%), Complexity Load (formerly Cognitive Load) (35.0%)
- **Documentation Coverage:** 89.4737% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolveResponse` **(Defensive Guards)** (Impact: 139.6)
  * `initResponse` **(Defensive Guards)** (Impact: 36.0)
  * `formatError` **(Defensive Guards)** (Impact: 11.2)
  * `formatError` **(Defensive Guards)** (Impact: 10.9)
  * `caughtErrorToData` **(Generic / Templated Code)** (Impact: 9.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 43
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 101`, Structural Keywords (return/def/void/export) `structural_boundaries: 143`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 23`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 50`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.89
  * `Betweenness (structural):` 0.000221 | `Closeness (structural):` 0.117623
  * `Imports (Out-Degree: 13):` observable, TRPCError, getErrorShape, procedure, router, rpc, jsonl, sse...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `packages/server/src/adapters/ws.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.902)
- **Top Global Matches:** file_cluster_6: 7.902, file_cluster_4: 11.513, file_cluster_8: 15.985
- **Magnitude:** 323.3 | **LOC:** 645 | **CtrlFlow:** 10.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **12**; blast radius 1.279; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (65.2%), Connectivity (formerly Api Exposure) (61.6%), Complexity Load (formerly Cognitive Load) (57.3%)
- **Documentation Coverage:** 77.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getWSConnectionHandler` **(Many-Argument Workhorses)** (Impact: 85.3)
  * `handleRequest` **(Many-Argument Workhorses)** (Impact: 57.3)
  * `applyWSSHandler` **(Defensive Guards)** (Impact: 11.3)
  * `createCtxPromise` **(Defensive Guards)** (Impact: 8.5)
  * `handleKeepAlive` **(Callbacks & Closures)** (Impact: 3.9)
    * *Intent:* /** * Handle WebSocket keep-alive messages */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 84
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 130`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 17`
* *Architecture:* Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 19`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 13`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.279
  * `Betweenness (structural):` 0.00073 | `Closeness (structural):` 0.037406
  * `Imports (Out-Degree: 19):` server, http, rpc, http, observable, unstable-core-do-not-import, asyncIterable, unpromise...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `examples/next-prisma-websockets-starter/src/utils/trpc.ts` (TYPESCRIPT) | Magnitude: 31.2 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Documentation Blocks (doc: 9), Imports & Includes (import: 9)
- `www/src/pages/index.tsx` (TYPESCRIPT) | Magnitude: 39.8 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 351), Variable Declarations (core_var_decl: 126), UI Components (ui_framework: 84), snake_case Names (design_snake_case: 63)
- `examples/minimal-content-types/client/src/App.tsx` (TYPESCRIPT) | Magnitude: 4.2 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 10), UI Components (ui_framework: 7), Imports & Includes (import: 6)
- `examples/openapi-codegen/src/client/generated/core/bodySerializer.gen.ts` (TYPESCRIPT) | Magnitude: 44.66 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Branches & Conditionals (branch: 17), Variable Declarations (core_var_decl: 14)
- `packages/react-query/test/octetStreams.test.tsx` (TYPESCRIPT) | Magnitude: 26.46 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 99), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Variable Declarations (core_var_decl: 19), snake_case Names (design_snake_case: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `examples/next-sse-chat/src/app/channels/[channelId]/utils.ts` (TYPESCRIPT) | Magnitude: 15.2 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 11), Branches & Conditionals (branch: 4), Calls & Signatures With Arguments (args: 3)
- `packages/react-query/test/regression/issue-5808-proxy-in-dep-array.test.tsx` (TYPESCRIPT) | Magnitude: 26.22 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 153), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Variable Declarations (core_var_decl: 26), Calls & Signatures With Arguments (args: 24)
- `www/src/components/CompaniesUsing.tsx` (TYPESCRIPT) | Magnitude: 17.36 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 77), Variable Declarations (core_var_decl: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 13), UI Components (ui_framework: 12)
- `packages/openapi/test/routers/errorFormatterRouter.router.ts` (TYPESCRIPT) | Magnitude: 11.7 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Branches & Conditionals (branch: 4), Defensive Checks (assert/try/guards) (safety: 4)
- `examples/next-prisma-websockets-starter/src/pages/_app.tsx` (TYPESCRIPT) | Magnitude: 9.12 | Delta: **0.095** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Space Indentation (indent_spaces: 10), Imports & Includes (import: 5), Calls & Signatures With Arguments (args: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `packages/react-query/test/regression/issue-4486-initialData-types.test.tsx` (TYPESCRIPT) | Magnitude: 20.68 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 169), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Calls & Signatures With Arguments (args: 32), Closures & Lambdas (closures: 21)
- `packages/react-query/test/regression/issue-4360-useInfiniteQuery-placeHolderData.test.tsx` (TYPESCRIPT) | Magnitude: 13.72 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Calls & Signatures With Arguments (args: 13), Function Declarations (func_start: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `examples/next-prisma-todomvc/src/utils/use-click-outside.tsx` (TYPESCRIPT) | Magnitude: 16.26 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Calls & Signatures With Arguments (args: 4), UI Components (ui_framework: 4)
- `packages/tests/server/httpSubscriptionLink.memory.test.ts` (TYPESCRIPT) | Magnitude: 11.86 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Calls & Signatures With Arguments (args: 9), Variable Declarations (core_var_decl: 9)
- `packages/tests/server/websockets.memory.test.ts` (TYPESCRIPT) | Magnitude: 13.74 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Calls & Signatures With Arguments (args: 11), Variable Declarations (core_var_decl: 10)
- `examples/next-prisma-starter/src/server/routers/post.ts` (TYPESCRIPT) | Magnitude: 30.64 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Defensive Checks (assert/try/guards) (safety: 10), Variable Declarations (core_var_decl: 9)
- `www/src/components/TwitterWall/script.ts` (TYPESCRIPT) | Magnitude: 42.08 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Variable Declarations (core_var_decl: 17), snake_case Names (design_snake_case: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `examples/nuxt/app.vue` (HTML) | Magnitude: 15.36 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), UI Components (ui_framework: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Function Declarations (func_start: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `packages/openapi/test/routers/mongoEjsonRouter.router.ts` (TYPESCRIPT) | Magnitude: 8.78 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Defensive Checks (assert/try/guards) (safety: 9), Variable Declarations (core_var_decl: 6)
- `examples/next-websockets-encoder/src/utils/trpc.ts` (TYPESCRIPT) | Magnitude: 20.02 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Imports & Includes (import: 7), Branches & Conditionals (branch: 4)
- `packages/client/src/internals/inputWithTrackedEventId.ts` (TYPESCRIPT) | Magnitude: 10.7 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Branches & Conditionals (branch: 3), Short-Circuit Boolean Operators (short_circuit: 1)
- `examples/.test/diagnostics-big-router/scripts/codegen.ts` (TYPESCRIPT) | Magnitude: 8.16 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: File & Network I/O (io: 9), Variable Declarations (core_var_decl: 8), Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `examples/next-big-router/scripts/codegen.ts` (TYPESCRIPT) | Magnitude: 8.16 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: File & Network I/O (io: 9), Variable Declarations (core_var_decl: 8), Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `packages/server/src/unstable-core-do-not-import.ts` (TYPESCRIPT) | Magnitude: 51.72 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 36), Public / Exported Surface (api: 36), Imports & Includes (import: 36), Documentation Blocks (doc: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `www/src/components/sponsors/script.push.ts` (TYPESCRIPT) | Magnitude: 46.94 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 120), Variable Declarations (core_var_decl: 20), Branches & Conditionals (branch: 13), snake_case Names (design_snake_case: 12)
- `packages/openapi/tsdown.config.ts` (TYPESCRIPT) | Magnitude: 5.86 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Branches & Conditionals (branch: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 1)
- `examples/minimal-content-types/client/src/SendMultipartFormDataButton.tsx` (TYPESCRIPT) | Magnitude: 6.64 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 5), State Mutation (state_mutation: 3), Variable Declarations (core_var_decl: 3)
- `vitest.config.ts` (TYPESCRIPT) | Magnitude: 26.14 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Documentation Blocks (doc: 9), Variable Declarations (core_var_decl: 7)
- `examples/next-sse-chat/src/server/db/migrations/0000_lyrical_khan.sql` (POSTGRESQL) | Magnitude: 0.47 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Defensive Checks (assert/try/guards) (safety: 11), Tab Indentation (indent_tabs: 10), Time & Date Logic (time_date_logic: 4), Branches & Conditionals (branch: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `packages/client/src/links/loggerLink.ts` (TYPESCRIPT) | Magnitude: 95.52 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 184), Structural Keywords (return/def/void/export) (structural_boundaries: 54), Branches & Conditionals (branch: 31), Generics & Type Parameters (generics: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `www/src/theme/DocVersionBanner/index.tsx` (TYPESCRIPT) | Magnitude: 20.94 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Branches & Conditionals (branch: 11), Variable Declarations (core_var_decl: 6)
- `www/src/components/QuickIntro.tsx` (TYPESCRIPT) | Magnitude: 9.3 | Delta: **0.124** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 102), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 20), UI Components (ui_framework: 16)
- `packages/next/src/app-dir/server.ts` (TYPESCRIPT) | Magnitude: 117.08 | Delta: **0.161** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 148), Structural Keywords (return/def/void/export) (structural_boundaries: 52), Variable Declarations (core_var_decl: 20), Branches & Conditionals (branch: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `packages/openapi/test/heyapi.test.ts` (TYPESCRIPT) | Magnitude: 51.66 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 328), Structural Keywords (return/def/void/export) (structural_boundaries: 97), Test Assertions (test: 72), Variable Declarations (core_var_decl: 53)
- `examples/.experimental/next-app-dir/src/app/server-action/FormWithUseActionExample.tsx` (TYPESCRIPT) | Magnitude: 4.98 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 5)
- `packages/client/src/getFetch.ts` (TYPESCRIPT) | Magnitude: 13.54 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 11), Branches & Conditionals (branch: 4), Global State (globals: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `packages/client/src/internals/signals.ts` (TYPESCRIPT) | Magnitude: 35.08 | Delta: **0.131** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Branches & Conditionals (branch: 12), Calls & Signatures With Arguments (args: 7)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `packages/openapi/test/cyclicTypes.test.ts` -> **Nick Lucas** (100.0% isolated ownership) | Magnitude: 3300.64
- `packages/openapi/test/edgeCases.test.ts` -> **Nick Lucas** (100.0% isolated ownership) | Magnitude: 1107.1
- `packages/openapi/src/generate.ts` -> **Nick Lucas** (100.0% isolated ownership) | Magnitude: 787.72
- `www/docusaurus.config.ts` -> **Nick Lucas** (100.0% isolated ownership) | Magnitude: 349.46
- `examples/openapi-codegen/src/client/generated/client/client.gen.ts` -> **Nick Lucas** (100.0% isolated ownership) | Magnitude: 336.86

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `packages/server/src/unstable-core-do-not-import/stream/jsonl.ts` -> **Severity: 0.061** (Bridge: 0.0007 * Flux: 86.2025%)
- `packages/server/src/adapters/ws.ts` -> **Severity: 0.048** (Bridge: 0.0007 * Flux: 65.2291%)
- `packages/server/src/unstable-core-do-not-import/stream/sse.ts` -> **Severity: 0.044** (Bridge: 0.0006 * Flux: 78.4685%)
- `packages/server/src/observable/observable.ts` -> **Severity: 0.037** (Bridge: 0.0004 * Flux: 92.732%)
- `packages/server/src/unstable-core-do-not-import/router.ts` -> **Severity: 0.037** (Bridge: 0.0009 * Flux: 43.0919%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/server/src/unstable-core-do-not-import/rootConfig.ts` -> **Severity: 11.898** (Embedded: 0.1487 * Error Risk: 80.0%)
- `packages/server/src/unstable-core-do-not-import/transformer.ts` -> **Severity: 11.707** (Embedded: 0.1523 * Error Risk: 76.875%)
- `packages/server/src/unstable-core-do-not-import/procedureBuilder.ts` -> **Severity: 9.435** (Embedded: 0.1497 * Error Risk: 63.0435%)
- `packages/server/src/unstable-core-do-not-import/utils.ts` -> **Severity: 9.404** (Embedded: 0.1638 * Error Risk: 57.3973%)
- `packages/server/src/unstable-core-do-not-import/types.ts` -> **Severity: 8.945** (Embedded: 0.1532 * Error Risk: 58.4091%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `packages/server/src/unstable-core-do-not-import/error/TRPCError.ts` -> **Severity: 1162.787** (Blast Radius: 13.289 * Doc Risk: 87.5%)
- `packages/server/src/unstable-core-do-not-import/utils.ts` -> **Severity: 791.001** (Blast Radius: 27.12 * Doc Risk: 29.1667%)
- `packages/server/src/unstable-core-do-not-import/error/formatter.ts` -> **Severity: 682.4** (Blast Radius: 6.824 * Doc Risk: 100.0%)
- `packages/server/src/unstable-core-do-not-import/parser.ts` -> **Severity: 615.2** (Blast Radius: 6.152 * Doc Risk: 100.0%)
- `packages/server/src/unstable-core-do-not-import/router.ts` -> **Severity: 584.512** (Blast Radius: 9.133 * Doc Risk: 64.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 263 literal sites + 2 sites through wrappers = 265
- **`panics_and_aborts`:** 305 literal sites + 6 sites through wrappers = 311

- `errorToAsyncIterable` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `packages/server/src/unstable-core-do-not-import/http/resolveResponse.ts`
- `cancel` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `packages/server/src/unstable-core-do-not-import/http/resolveResponse.ts`
- `next` (function, debug_prints, primitive): 2 call sites in 1 files -- `examples/express-server/src/client.ts`
- `throwAbortError` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `packages/server/src/unstable-core-do-not-import/http/abortError.ts`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 11339 call pairs -- scoped 21.3%, unique 0.0%, ambiguous 8.8%, external 69.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 11243 | 21.5% | 0.0% | 8.8% | 69.7% |
| javascript | 94 | 5.3% | 0.0% | 1.1% | 93.6% |
| html | 2 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 548 source files by call graph, 0 headers by include count, 760 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/client/src/__tests__/testClientResource.ts` | 53 | 12 | 1 |
| `packages/client/src/createTRPCClient.ts` | 47 | 32 | 38 |
| `packages/server/src/unstable-core-do-not-import/initTRPC.ts` | 46 (+131 possible) | 7 | 0 |
| `packages/server/src/unstable-core-do-not-import/router.ts` | 46 | 44 | 59 |
| `packages/server/src/unstable-core-do-not-import/error/TRPCError.ts` | 44 | 44 | 65 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @trpc/server | 319 | 501 | 0 |
| zod | 149 | 150 | 0 |
| @trpc/client | 139 | 189 | 0 |
| @tanstack/react-query | 90 | 90 | 0 |
| ~ | 64 | 96 | 0 |
| @testing-library/react | 55 | 55 | 0 |
| konn | 41 | 41 | 0 |
| vitest | 41 | 41 | 0 |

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
