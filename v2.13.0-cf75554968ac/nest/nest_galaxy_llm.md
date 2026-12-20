# ARCHITECTURAL_BRIEF: nest
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/nestjs/nest.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2042 analyzed artifact(s), 94896 LOC.
- **Load-bearing artifact:** `packages/common/index.ts` -- 460 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `packages/core/router/router-explorer.ts` -- pulls in 35 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `integration/microservices/src/tcp-tls/privkey.pem` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 2109 |
| Analyzed Artifacts (Scanned) | 2042 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 67 |
| Total LOC | 94896 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 96.8% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6587 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1037 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 9.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.2635 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 162 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 1660 | 89405 | 81.3% |
| JSON | 197 | 2884 | 9.6% |
| PLAINTEXT | 52 | 1 | 2.5% |
| JAVASCRIPT | 49 | 1759 | 2.4% |
| MARKDOWN | 44 | 0 | 2.2% |
| YAML | 17 | 653 | 0.8% |
| PROTO | 12 | 106 | 0.6% |
| HTML | 6 | 80 | 0.3% |
| SHELL | 4 | 8 | 0.2% |
| XML | 1 | 0 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 2041 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 34%, Declarative / Non-Code 27%, Callbacks & Closures Files 6%, State Mutators Files 6%, Encapsulated Accessors Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1946 | 95.3% |
| Unknown | 1 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 95 | 4.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 67*

**Composition by Extension & Reason:**
- `no_extension`: 49x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Massive Static Asset Blob: 3142 LOC), 1x Excluded (Massive Static Asset Blob: 2595 LOC)
- `.graphql`: 5x Unsupported Format (.graphql)
- `.gql`: 3x Excluded (Unsupported Extension: '.gql')
- `.pem`: 1x Unsupported Format (.pem)
- `.conf`: 1x Excluded (Unsupported Extension: '.conf')
- `.prisma`: 1x Excluded (Unsupported Extension: '.prisma')
- `.env`: 1x Excluded (Unsupported Extension: '.env')
- `.jpg`: 1x Excluded (Explicitly Denied Extension: '.jpg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 5.3 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 96.0 | 23.1 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 1.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 1.8 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 23.9 | 22.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 24.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 9.1 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 72.9 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 3.2 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 54.7 | 0.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 41.6 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 93.2 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 507 | 149 | 0 | `packages/common/test/pipes/file/file-type.validator.spec.ts` |
| cleanup | 268 | 151 | 0 | `integration/websockets/e2e/ws-gateway.spec.ts` |
| guards | 2623 | 500 | 3 | `packages/core/injector/injector.ts` |
| danger | 3612 | 587 | 4 | `packages/common/services/logger.service.ts` |
| concurrency | 5153 | 572 | 6 | `packages/core/test/nest-application-context.spec.ts` |
| connectivity | 5348 | 1340 | 6 | `packages/microservices/external/kafka.interface.ts` |
| io | 41 | 20 | 0 | `sample/24-serve-static/client/index.html` |
| crypto | 11 | 11 | 0 | `integration/send-files/src/app.service.ts` |
| ipc | 14 | 10 | 0 | `packages/microservices/test/helpers/kafka-reply-partition-assigner.spec.ts` |
| time | 50 | 29 | 0 | `packages/common/test/pipes/validation.pipe.spec.ts` |
| serialization | 155 | 56 | 0 | `integration/websockets/e2e/ws-gateway.spec.ts` |
| regex | 109 | 53 | 0 | `packages/common/pipes/parse-uuid.pipe.ts` |
| events | 753 | 115 | 0 | `integration/websockets/e2e/ws-gateway.spec.ts` |
| tests | 11068 | 433 | 12 | `packages/core/test/injector/instance-wrapper.spec.ts` |
| docs | 1231 | 330 | 1 | `packages/microservices/external/mqtt-options.interface.ts` |
| debt | 876 | 187 | 0 | `packages/common/test/decorators/route-params.decorator.spec.ts` |
| mutation | 12202 | 1021 | 14 | `packages/common/test/services/logger.service.spec.ts` |
| dead_code | 206 | 100 | 0 | `packages/core/test/middleware/builder.spec.ts` |
| credential | 3 | 3 | 0 | `integration/injector/e2e/optional-factory-provider-dep.spec.ts` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 27 | 14 | 0 | `packages/common/test/pipes/parse-array.pipe.spec.ts` |
| ui | 293 | 231 | 1 | `integration/scopes/e2e/transient-scope.spec.ts` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `sample/24-serve-static/client/index.html` (Hits: 8)
- `integration/send-files/src/app.service.ts` (Hits: 5)
- `.circleci/config.yml` (Hits: 3)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **index.ts** (`packages/common/index.ts`) — 460 inbound connections
2. **injectable.decorator.ts** (`packages/common/decorators/core/injectable.decorator.ts`) — 171 inbound connections
3. **test.ts** (`packages/testing/test.ts`) — 165 inbound connections
4. **module.decorator.ts** (`packages/common/decorators/modules/module.decorator.ts`) — 128 inbound connections
5. **testing-module.builder.ts** (`packages/testing/testing-module.builder.ts`) — 121 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **router-explorer.ts** (`packages/core/router/router-explorer.ts`) — 35 outbound dependencies
2. **index.ts** (`packages/common/interfaces/index.ts`) — 30 outbound dependencies
3. **middleware-module.ts** (`packages/core/middleware/middleware-module.ts`) — 26 outbound dependencies
4. **nest-factory.ts** (`packages/core/nest-factory.ts`) — 26 outbound dependencies
5. **listeners-controller.ts** (`packages/microservices/listeners-controller.ts`) — 26 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `applyVersionFilter` **(Many-Argument Workhorses)** (@ `packages/platform-express/adapters/express-adapter.ts`) -> Impact: **93.3** | LOC: 146
- `middie` **(Many-Argument Workhorses)** (@ `packages/platform-fastify/adapters/middie/fastify-middie.ts`) -> Impact: **70.6** | LOC: 164
  * *Intent:* /** * A clone of `@fastify/middie` engine https://github.com/fastify/middie * with an extra vulnerability fix. Path is now decoded before matching to ...
- `resolveConstructorParams` **(Many-Argument Workhorses)** (@ `packages/core/injector/injector.ts`) -> Impact: **50.2** | LOC: 99
- `exchangeKeyForValue` **(Compute Cores)** (@ `packages/core/router/route-params-factory.ts`) -> Impact: **50.1** | LOC: 42
- `lookupComponentInImports` **(Many-Argument Workhorses)** (@ `packages/core/injector/injector.ts`) -> Impact: **42.3** | LOC: 66
- `transform` **(Defensive Guards)** (@ `packages/common/pipes/parse-array.pipe.ts`) -> Impact: **41.9** | LOC: 76
  * *Intent:* /** * Method that accesses and performs optional transformation on argument for * in-flight requests. * * @param value currently processed route argum...
- `Holder` **(Defensive Guards)** (@ `packages/platform-fastify/adapters/middie/fastify-middie.ts`) -> Impact: **39.5** | LOC: 82
- `done` **(Defensive Guards)** (@ `packages/platform-fastify/adapters/middie/fastify-middie.ts`) -> Impact: **38.5** | LOC: 62
- `applyCallbackToRouter` **(Many-Argument Workhorses)** (@ `packages/core/router/router-explorer.ts`) -> Impact: **37.7** | LOC: 119
- `fastifyMiddie` **(Many-Argument Workhorses)** (@ `packages/platform-fastify/adapters/middie/fastify-middie.ts`) -> Impact: **37.0** | LOC: 99

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `integration/microservices/src/tcp-tls` | 3 | 5091.94 | 10.85% | 0.0% |
| `packages/core/injector` | 14 | 2135.84 | 30.25% | 0.0% |
| `packages/microservices/server` | 10 | 1837.72 | 37.72% | 0.0% |
| `packages/microservices/client` | 10 | 1629.3 | 46.38% | 0.0% |
| `integration/microservices/e2e` | 18 | 1571.71 | 17.97% | 5.92% |
| `packages/microservices/test/client` | 11 | 1557.36 | 14.87% | 0.0% |
| `integration/hello-world/e2e` | 21 | 1550.74 | 22.63% | 25.52% |
| `packages/microservices/test/server` | 11 | 1503.68 | 12.17% | 0.0% |
| `packages/core` | 13 | 1405.24 | 18.81% | 0.0% |
| `packages/core/router` | 13 | 962.34 | 20.5% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `integration/injector/e2e/circular-custom-providers.spec.ts` -> **100.0%** Exposure
- `integration/injector/src/scoped/scoped.module.ts` -> **99.9996%** Exposure
- `packages/common/interfaces/features/arguments-host.interface.ts` -> **99.9447%** Exposure
- `integration/hello-world/e2e/middleware-run-match-route.ts` -> **98.8757%** Exposure
- `packages/microservices/external/kafka.interface.ts` -> **98.5454%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `packages/common/decorators/core/inject.decorator.ts` -> **100.0%** Exposure
- `packages/common/file-stream/streamable-file.ts` -> **100.0%** Exposure
- `packages/common/module-utils/configurable-module.builder.ts` -> **100.0%** Exposure
- `packages/common/module-utils/utils/get-injection-providers.util.ts` -> **100.0%** Exposure
- `packages/common/pipes/parse-array.pipe.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `packages/common/test/decorators/route-params.decorator.spec.ts` -> **0** Orphaned Functions | **54** Duplicates
- `packages/microservices/external/kafka.interface.ts` -> **0** Orphaned Functions | **31** Duplicates
- `packages/core/test/router/router-response-controller.spec.ts` -> **0** Orphaned Functions | **19** Duplicates
- `packages/microservices/test/client/client-grpc.spec.ts` -> **2** Orphaned Functions | **14** Duplicates
- `packages/microservices/test/decorators/message-pattern.decorator.spec.ts` -> **0** Orphaned Functions | **15** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `integration/injector/e2e/optional-factory-provider-dep.spec.ts` -> **93.201%** Exposure
- `packages/common/module-utils/configurable-module.builder.ts` -> **50.5287%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `20` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3062` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `integration/microservices/src/tcp-tls/privkey.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.206
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/core/injector/injector.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.812)
- **Top Global Matches:** file_cluster_5: 6.812, file_cluster_12: 8.686, file_cluster_7: 10.084
- **Magnitude:** 743.3 | **LOC:** 1110 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **26** in-repo importer(s); it depends on **17**; blast radius 3.162; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Connectivity (formerly Api Exposure) (57.5%), Guard Balance (formerly Safety Score) (56.2%), Mutation Surface (formerly State Flux) (42.7%)
- **Documentation Coverage:** 96.5116% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolveConstructorParams` **(Many-Argument Workhorses)** (Impact: 50.2)
  * `lookupComponentInImports` **(Many-Argument Workhorses)** (Impact: 42.3)
  * `instantiateClass` **(Many-Argument Workhorses)** (Impact: 36.5)
  * `resolveComponentHost` **(Many-Argument Workhorses)** (Impact: 36.1)
  * `resolveProperties` **(Many-Argument Workhorses)** (Impact: 33.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 105
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 120`, Structural Keywords (return/def/void/export) `structural_boundaries: 165`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 46`, State Mutation `state_mutation: 23`
* *Architecture:* Public / Exported Surface `api: 33`, Async & Concurrency `concurrency: 70`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 12`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.162
  * `Betweenness (structural):` 0.001188 | `Closeness (structural):` 0.064072
  * `Imports (Out-Degree: 11):` exceptions, runtime.exception, undefined-dependency.exception, unknown-dependencies.exception, barrier, constants, inquirer, instance-wrapper...
  * `Imported By (In-Degree: 26):` (Excluded from Brief to save tokens)

### `packages/platform-fastify/adapters/fastify-adapter.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.456)
- **Top Global Matches:** file_cluster_5: 6.456, file_cluster_12: 7.77, file_cluster_7: 9.215
- **Magnitude:** 558.82 | **LOC:** 918 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **23**; blast radius 0.43; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (88.0%), Mutation Surface (formerly State Flux) (86.7%), Guard Balance (formerly Safety Score) (62.3%), Connectivity (formerly Api Exposure) (53.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `reply` **(Many-Argument Workhorses)** (Impact: 33.0)
  * `deriveConstraint` **(Defensive Guards)** (Impact: 27.1)
  * `injectRouteOptions` **(Many-Argument Workhorses)** (Impact: 24.1)
  * `createMiddlewareFactory` **(Defensive Guards)** (Impact: 19.8)
  * `constructor` **(Type Conversions)** (Impact: 17.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 27 instances
* *Async & Concurrency (weighted view):* 42
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 100`, Structural Keywords (return/def/void/export) `structural_boundaries: 172`, Calls & Signatures With Arguments `args: 88`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 47`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 32`
* *Architecture:* Public / Exported Surface `api: 64`, Async & Concurrency `concurrency: 17`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 3`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.43
  * `Betweenness (structural):` 9e-05 | `Closeness (structural):` 0.000653
  * `Imports (Out-Degree: 7):` constants, interfaces, external, fastify-middie, cors, static, view, common...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/microservices/server/server-grpc.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.457)
- **Top Global Matches:** file_cluster_5: 7.457, file_cluster_12: 7.808, file_cluster_7: 9.041
- **Magnitude:** 495.28 | **LOC:** 808 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **15**; blast radius 0.311; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (98.6%), Guard Balance (formerly Safety Score) (64.1%), Complexity Load (formerly Cognitive Load) (62.7%)
- **Documentation Coverage:** 81.5789% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `writeObservableToGrpc` **(Many-Argument Workhorses)** (Impact: 27.4)
    * *Intent:* /** * Writes an observable to a GRPC call. * * This function will ensure that backpressure is manage...
  * `collectDeepServices` **(Stateful Encapsulated Methods)** (Impact: 23.9)
    * *Intent:* /** * Recursively fetch all of the service methods available on loaded * protobuf descriptor object,...
  * `createService` **(Many-Argument Workhorses)** (Impact: 15.0)
    * *Intent:* /** * Will create service mapping from gRPC generated Object to handlers * defined with @GrpcMethod ...
  * `createRequestStreamMethod` **(Callbacks & Closures)** (Impact: 13.7)
  * `createServiceMethod` **(Many-Argument Workhorses)** (Impact: 13.3)
    * *Intent:* /** * Will return async function which will handle gRPC call * with Rx streams or as a direct call p...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 33 instances
* *Async & Concurrency (weighted view):* 92
* *State Mutation (weighted view):* 105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 133`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 39`, Commented-Out Code `dead_code: 2`
* *Architecture:* Public / Exported Surface `api: 25`, Async & Concurrency `concurrency: 47`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 8`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.311
  * `Betweenness (structural):` 5e-05 | `Closeness (structural):` 0.010744
  * `Imports (Out-Degree: 12):` constants, decorators, enums, invalid-grpc-package.exception, invalid-proto-definition.exception, grpc-options.interface, helpers, interfaces...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/platform-express/adapters/express-adapter.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.945)
- **Top Global Matches:** file_cluster_5: 8.945, file_cluster_12: 9.028, file_cluster_7: 9.555
- **Magnitude:** 410.76 | **LOC:** 519 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **18**; blast radius 0.822; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (70.0%), Concurrency Surface (formerly Concurrency) (64.4%), Connectivity (formerly Api Exposure) (55.1%), Complexity Load (formerly Cognitive Load) (34.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `applyVersionFilter` **(Many-Argument Workhorses)** (Impact: 93.3)
  * `reply` **(Many-Argument Workhorses)** (Impact: 34.4)
  * `handlerForMediaTypeVersioning` **(Many-Argument Workhorses)** (Impact: 29.9)
  * `handlerForHeaderVersioning` **(Defensive Guards)** (Impact: 27.3)
  * `handlerForCustomVersioning` **(Compute Cores)** (Impact: 25.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 15
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 130`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 12`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 38`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.822
  * `Betweenness (structural):` 1.9e-05 | `Closeness (structural):` 0.005914
  * `Imports (Out-Degree: 6):` nest-express-body-parser-options.interface, nest-express-body-parser.interface, serve-static-options.interface, get-body-parser-options.util, common, interfaces, cors-options.interface, nest-application-options.interface...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `packages/platform-fastify/adapters/middie/fastify-middie.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 12.816)
- **Top Global Matches:** file_cluster_6: 12.816, file_cluster_8: 15.77, file_cluster_4: 17.885
- **Magnitude:** 393.48 | **LOC:** 431 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 0.258; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.7%), Complexity Load (formerly Cognitive Load) (69.8%)
- **Documentation Coverage:** 95.2381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `middie` **(Many-Argument Workhorses)** (Impact: 70.6)
    * *Intent:* /** * A clone of `@fastify/middie` engine https://github.com/fastify/middie * with an extra vulnerab...
  * `Holder` **(Defensive Guards)** (Impact: 39.5)
  * `done` **(Defensive Guards)** (Impact: 38.5)
  * `fastifyMiddie` **(Many-Argument Workhorses)** (Impact: 37.0)
  * `use` **(Generic / Templated Code)** (Impact: 15.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 108
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 46`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.258
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000735
  * `Imports (Out-Degree: 0):` fastify, fastify-plugin, url-sanitizer, node:http, path-to-regexp, reusify
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `integration/microservices/e2e/orders-grpc.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.188)
- **Top Global Matches:** file_cluster_12: 7.188, file_cluster_10: 7.949, file_cluster_7: 7.988
- **Magnitude:** 391.17 | **LOC:** 230 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.206; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (50.2%), Complexity Load (formerly Cognitive Load) (25.9%), Mutation Surface (formerly State Flux) (14.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Async & Concurrency (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 3`
* *Architecture:* Async & Concurrency `concurrency: 18`, Imports & Includes `import: 12`
* *Defense:* Test Assertions `test: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.206
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` advanced.grpc.controller, grpc-js, proto-loader, common, microservices, platform-express, testing, assert...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/core/injector/instance-wrapper.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.112)
- **Top Global Matches:** file_cluster_5: 7.112, file_cluster_12: 7.262, file_cluster_7: 10.032
- **Magnitude:** 378.56 | **LOC:** 545 | **CtrlFlow:** 25.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **57** in-repo importer(s); it depends on **12**; blast radius 9.191; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Connectivity (formerly Api Exposure) (86.5%), Guard Balance (formerly Safety Score) (61.9%), Complexity Load (formerly Cognitive Load) (43.9%)
- **Documentation Coverage:** 97.2603% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `isStatic` **(Defensive Guards)** (Impact: 31.2)
  * `introspectDepsAttribute` **(Compute Cores)** (Impact: 19.0)
  * `isDependencyTreeDurable` **(Compute Cores)** (Impact: 12.9)
  * `getInstanceByContextId` **(Compute Cores)** (Impact: 11.3)
  * `isInRequestScope` **(Compute Cores)** (Impact: 11.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 33`
* *Architecture:* Public / Exported Surface `api: 48`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.191
  * `Betweenness (structural):` 0.000788 | `Closeness (structural):` 0.066081
  * `Imports (Out-Degree: 5):` uuid-factory, constants, provider-classifier, module, settlement-signal, common, constants, interfaces...
  * `Imported By (In-Degree: 57):` (Excluded from Brief to save tokens)

### `packages/core/injector/module.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 5.955)
- **Top Global Matches:** file_cluster_5: 5.955, file_cluster_12: 8.136, file_cluster_7: 9.799
- **Magnitude:** 376.32 | **LOC:** 681 | **CtrlFlow:** 11.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **43** in-repo importer(s); it depends on **15**; blast radius 6.649; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (79.0%), Connectivity (formerly Api Exposure) (72.2%), Guard Balance (formerly Safety Score) (59.8%), Complexity Load (formerly Cognitive Load) (32.7%)
- **Documentation Coverage:** 99.1071% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addCustomProvider` **(Compute Cores)** (Impact: 19.0)
  * `addInjectable` **(Many-Argument Workhorses)** (Impact: 15.7)
  * `addProvider` **(Type Conversions)** (Impact: 15.7)
  * `addCustomValue` **(Defensive Guards)** (Impact: 15.2)
  * `addCustomClass` **(Many-Argument Workhorses)** (Impact: 13.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 16 instances
* *Async & Concurrency (weighted view):* 10
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 43`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.649
  * `Betweenness (structural):` 0.002253 | `Closeness (structural):` 0.06627
  * `Imports (Out-Degree: 13):` application-config, exceptions, context-id-factory, get-class-scope, is-durable, uuid-factory, constants, container...
  * `Imported By (In-Degree: 43):` (Excluded from Brief to save tokens)

### `packages/core/nest-application-context.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.018)
- **Top Global Matches:** file_cluster_5: 6.018, file_cluster_12: 8.947, file_cluster_7: 10.431
- **Magnitude:** 369.02 | **LOC:** 513 | **CtrlFlow:** 12.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **16**; blast radius 0.528; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (94.5%), Guard Balance (formerly Safety Score) (60.1%), Complexity Load (formerly Cognitive Load) (49.0%)
- **Documentation Coverage:** 12.037% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `select` **(Type Conversions)** (Impact: 12.3)
    * *Intent:* /** * Allows navigating through the modules tree, for example, to pull out a specific instance from ...
  * `listenToShutdownSignals` **(Stateful Encapsulated Methods)** (Impact: 10.9)
    * *Intent:* /** * Listens to shutdown signals by listening to * process events * * @param {string[]} signals The...
  * `resolve` **(Generic / Templated Code)** (Impact: 10.5)
    * *Intent:* /** * Resolves transient or request-scoped instance of either injectable or controller, otherwise, t...
  * `cleanup` **(Defensive Guards)** (Impact: 8.7)
  * `resolve` **(Generic / Templated Code)** (Impact: 8.5)
    * *Intent:* /** * Resolves transient or request-scoped instances of either injectables or controllers, otherwise...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 22 instances
* *Amplified Cascading Flux:* 15 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 154
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 44`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 25`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.528
  * `Betweenness (structural):` 0.001888 | `Closeness (structural):` 0.026949
  * `Imports (Out-Degree: 18):` constants, exceptions, context-id-factory, hooks, abstract-instance-resolver, compiler, container, injector...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `packages/common/test/pipes/validation.pipe.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.607)
- **Top Global Matches:** file_cluster_10: 7.607, file_cluster_12: 8.642, file_cluster_13: 8.914
- **Magnitude:** 361.56 | **LOC:** 742 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.206; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (45.5%), Guard Balance (formerly Safety Score) (41.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (9.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(State Mutators)** (Impact: 1.1)
  * `constructor` **(State Mutators)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 44 instances
* *Async & Concurrency (weighted view):* 296
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 177`, Calls & Signatures With Arguments `args: 100`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 33`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 76`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 161`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.206
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` enums, exceptions, interfaces, validation.pipe, chai, chai-as-promised, class-transformer, class-validator
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/common/services/console-logger.service.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.739)
- **Top Global Matches:** file_cluster_12: 7.739, file_cluster_7: 7.805, file_cluster_5: 9.13
- **Magnitude:** 337.48 | **LOC:** 622 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **6**; blast radius 4.186; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (30.1%)
- **Documentation Coverage:** 43.1373% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `printMessages` **(Many-Argument Workhorses)** (Impact: 24.1)
  * `constructor` **(Defensive Guards)** (Impact: 23.8)
  * `printAsJson` **(Stateful Encapsulated Methods)** (Impact: 18.6)
  * `getJsonLogObject` **(Stateful Encapsulated Methods)** (Impact: 13.8)
  * `getColorByLogLevel` **(Stateful Encapsulated Methods)** (Impact: 12.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 116`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, State Mutation `state_mutation: 21`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 30`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.186
  * `Betweenness (structural):` 0.000303 | `Closeness (structural):` 0.10271
  * `Imports (Out-Degree: 7):` core, cli-colors.util, shared.utils, logger.service, is-log-level-enabled.util, util
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `integration/microservices/e2e/math-grpc.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.018)
- **Top Global Matches:** file_cluster_12: 8.018, file_cluster_7: 8.263, file_cluster_10: 9.097
- **Magnitude:** 336.7 | **LOC:** 205 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.206; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (64.1%), Guard Balance (formerly Safety Score) (48.8%), Mutation Surface (formerly State Flux) (25.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Async & Concurrency (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 5`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 26`, Imports & Includes `import: 12`
* *Defense:* Test Assertions `test: 24`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.206
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` grpc.controller, grpc-js, proto-loader, common, microservices, testing, assert, chai...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/microservices/test/server/server-mqtt.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.352)
- **Top Global Matches:** file_cluster_12: 7.352, file_cluster_7: 7.614, file_cluster_10: 8.181
- **Magnitude:** 325.44 | **LOC:** 364 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.206; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (44.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (5.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Async & Concurrency (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 21`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Async & Concurrency `concurrency: 24`, Imports & Includes `import: 7`
* *Defense:* Test Assertions `test: 93`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.206
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` constants, ctx-host, base-rpc.context, server-mqtt, object-to-map, chai, sinon
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration/websockets/e2e/ws-gateway.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.478)
- **Top Global Matches:** file_cluster_10: 8.478, file_cluster_12: 10.576, file_cluster_2: 11.16
- **Magnitude:** 323.26 | **LOC:** 280 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.206; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (63.7%), Guard Balance (formerly Safety Score) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createNestApp` **(Generic / Templated Code)** (Impact: 1.8)
  * `messageParser` **(Callbacks & Closures)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 46 instances
* *Async & Concurrency (weighted view):* 297
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 18`
* *Architecture:* Async & Concurrency `concurrency: 67`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 20`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.206
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` app.gateway, core.gateway, example-path.gateway, server.gateway, ws-path.gateway, ws-path2.gateway, common, platform-ws...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration/hello-world/e2e/middleware-fastify.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.921)
- **Top Global Matches:** file_cluster_12: 7.921, file_cluster_10: 8.289, file_cluster_13: 9.159
- **Magnitude:** 322.14 | **LOC:** 797 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.206; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (94.4%), Guard Balance (formerly Safety Score) (46.6%), Mutation Surface (formerly State Flux) (28.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `data` **(Defensive Guards)** (Impact: 8.8)
  * `use` **(Compute Cores)** (Impact: 6.4)
  * `pong` **(Defensive Guards)** (Impact: 5.8)
  * `validateExecutionCount` **(Stateful Encapsulated Methods)** (Impact: 3.7)
  * `configure` **(Callbacks & Closures)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 24 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 202
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 205`, Calls & Signatures With Arguments `args: 114`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 14`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 82`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Test Assertions `test: 91`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.206
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` app.module, common, platform-fastify, testing, chai, fastify, supertest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/core/scanner.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.754)
- **Top Global Matches:** file_cluster_5: 6.754, file_cluster_12: 7.223, file_cluster_7: 9.264
- **Magnitude:** 313.58 | **LOC:** 756 | **CtrlFlow:** 9.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **22**; blast radius 0.309; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (91.8%), Guard Balance (formerly Safety Score) (57.0%), Connectivity (formerly Api Exposure) (48.1%), Mutation Surface (formerly State Flux) (30.9%)
- **Documentation Coverage:** 45.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `scanForModules` **(Type Conversions)** (Impact: 24.7)
  * `reflectKeyMetadata` **(Many-Argument Workhorses)** (Impact: 15.2)
  * `insertProvider` **(Type Conversions)** (Impact: 12.8)
  * `insertInjectable` **(Many-Argument Workhorses)** (Impact: 11.5)
  * `insertModule` **(Compute Cores)** (Impact: 9.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 9 instances
* *Async & Concurrency (weighted view):* 38
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 145`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 29`, Async & Concurrency `concurrency: 23`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.309
  * `Betweenness (structural):` 0.000932 | `Closeness (structural):` 0.038153
  * `Imports (Out-Degree: 17):` application-config, constants, circular-dependency.exception, invalid-class-module.exception, invalid-module.exception, undefined-module.exception, get-class-scope, container...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `packages/microservices/test/client/client-rmq.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.739)
- **Top Global Matches:** file_cluster_12: 8.739, file_cluster_10: 9.449, file_cluster_7: 10.062
- **Magnitude:** 311.26 | **LOC:** 508 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.206; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (47.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `on` **(Parameter Forwarders)** (Impact: 1.8)
  * `subscribe` **(Callbacks & Closures)** (Impact: 1.5)
  * `error` **(Annotated & Test Methods)** (Impact: 1.5)
  * `addListener` **(Interface Declarations)** (Impact: 1.1)
  * `removeListener` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 34 instances
* *Async & Concurrency (weighted view):* 225
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 114`, Function Declarations `func_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 67`, TODO / Stub Markers `planned_debt: 15`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Async & Concurrency `concurrency: 55`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Test Assertions `test: 116`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.206
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` client-rmq, interfaces, record-builders, chai, events, rxjs, sinon
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration/nest-application/global-prefix/e2e/global-prefix.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.334)
- **Top Global Matches:** file_cluster_10: 5.334, file_cluster_2: 7.63, file_cluster_13: 7.777
- **Magnitude:** 297.32 | **LOC:** 149 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.206; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (71.2%), Guard Balance (formerly Safety Score) (38.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 30 instances
* *Async & Concurrency (weighted view):* 197
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Async & Concurrency `concurrency: 47`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 38`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.206
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` app.module, common, testing, supertest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/core/nest-application.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.341)
- **Top Global Matches:** file_cluster_12: 7.341, file_cluster_5: 7.387, file_cluster_7: 8.884
- **Magnitude:** 292.04 | **LOC:** 498 | **CtrlFlow:** 13.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **23**; blast radius 0.495; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (58.8%), Connectivity (formerly Api Exposure) (52.1%), Mutation Surface (formerly State Flux) (50.2%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `listen` **(Defensive Guards)** (Impact: 21.4)
  * `formatAddress` **(Stateful Encapsulated Methods)** (Impact: 13.8)
  * `setGlobalPrefix` **(Defensive Guards)** (Impact: 9.3)
  * `init` **(Defensive Guards)** (Impact: 7.1)
  * `connectMicroservice` **(Compute Cores)** (Impact: 6.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 59
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 37`, Async & Concurrency `concurrency: 39`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.495
  * `Betweenness (structural):` 0.000781 | `Closeness (structural):` 0.018033
  * `Imports (Out-Degree: 13):` adapters, application-config, constants, optional-require, container, injector, graph-inspector, container...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/microservices/test/server/server-redis.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.473)
- **Top Global Matches:** file_cluster_12: 7.473, file_cluster_7: 7.953, file_cluster_10: 8.062
- **Magnitude:** 291.32 | **LOC:** 313 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.206; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Guard Balance (formerly Safety Score) (45.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (25.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Async & Concurrency (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 33`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Async & Concurrency `concurrency: 10`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 80`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.206
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` constants, ctx-host, base-rpc.context, server-redis, object-to-map, chai, sinon
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/microservices/client/client-rmq.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.046)
- **Top Global Matches:** file_cluster_5: 7.046, file_cluster_12: 8.549, file_cluster_7: 9.535
- **Magnitude:** 290.76 | **LOC:** 493 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **15**; blast radius 0.408; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (84.7%), Complexity Load (formerly Cognitive Load) (66.5%), Guard Balance (formerly Safety Score) (62.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setupChannel` **(Compute Cores)** (Impact: 19.4)
  * `handleMessage` **(Defensive Guards)** (Impact: 15.4)
  * `publish` **(Defensive Guards)** (Impact: 13.9)
  * `dispatchEvent` **(Stateful Encapsulated Methods)** (Impact: 10.5)
  * `mergeHeaders` **(Stateful Encapsulated Methods)** (Impact: 9.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 87
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 22`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 32`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.408
  * `Betweenness (structural):` 6.7e-05 | `Closeness (structural):` 0.020117
  * `Imports (Out-Degree: 6):` constants, rmq.events, interfaces, record-builders, rmq-record.serializer, client-proxy, logger.service, load-package.util...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/common/services/logger.service.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 8.256)
- **Top Global Matches:** file_cluster_14: 8.256, file_cluster_7: 11.055, file_cluster_5: 12.823
- **Magnitude:** 284.22 | **LOC:** 345 | **CtrlFlow:** 36.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **30** in-repo importer(s); it depends on **4**; blast radius 14.092; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.0%), Connectivity (formerly Api Exposure) (32.7%), Complexity Load (formerly Cognitive Load) (29.8%)
- **Documentation Coverage:** 26.7606% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `overrideLogger` **(Defensive Guards)** (Impact: 13.5)
  * `error` **(Defensive Guards)** (Impact: 7.4)
  * `debug` **(Defensive Guards)** (Impact: 7.2)
  * `verbose` **(Defensive Guards)** (Impact: 7.2)
  * `fatal` **(Defensive Guards)** (Impact: 7.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 80`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 84`, State Mutation `state_mutation: 16`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 27`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 14.092
  * `Betweenness (structural):` 0.005885 | `Closeness (structural):` 0.119436
  * `Imports (Out-Degree: 7):` core, shared.utils, console-logger.service, utils
  * `Imported By (In-Degree: 30):` (Excluded from Brief to save tokens)

### `packages/microservices/test/client/client-kafka.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.388)
- **Top Global Matches:** file_cluster_12: 8.388, file_cluster_10: 8.819, file_cluster_7: 9.167
- **Magnitude:** 278.28 | **LOC:** 912 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.206; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (47.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `error` **(Callbacks & Closures)** (Impact: 1.6)
  * `heartbeat` **(Callbacks & Closures)** (Impact: 1.1)
  * `pause` **(Callbacks & Closures)** (Impact: 1.1)
  * `logCreator` **(Callbacks & Closures)** (Impact: 1.1)
  * `next` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 27 instances
* *Async & Concurrency (weighted view):* 195
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 143`, Calls & Signatures With Arguments `args: 109`, Function Declarations `func_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 61`, TODO / Stub Markers `planned_debt: 21`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 60`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 169`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.206
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` client-kafka, constants, enums, invalid-kafka-client-topic.exception, kafka.interface, chai, kafkajs, rxjs...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/core/test/helpers/barrier.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.34)
- **Top Global Matches:** file_cluster_7: 7.34, file_cluster_12: 8.137, file_cluster_5: 9.621
- **Magnitude:** 275.01 | **LOC:** 94 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.206; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (52.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 32
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 6`
* *Architecture:* Async & Concurrency `concurrency: 12`, Imports & Includes `import: 6`
* *Defense:* Test Assertions `test: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.206
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` barrier, chai, chai-as-promised, sinon, promises
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `sample/31-graphql-federation-code-first/users-application/src/users/users.module.ts` (TYPESCRIPT) | Magnitude: 16.44 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 6), Class / Struct Declarations (class_start: 1)
- `sample/31-graphql-federation-code-first/gateway/src/app.module.ts` (TYPESCRIPT) | Magnitude: 16.44 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 4), Class / Struct Declarations (class_start: 1)
- `sample/32-graphql-federation-schema-first/gateway/src/app.module.ts` (TYPESCRIPT) | Magnitude: 16.44 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 4), Class / Struct Declarations (class_start: 1)
- `sample/13-mongo-typeorm/src/photo/photo.controller.ts` (TYPESCRIPT) | Magnitude: 8.82 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Public / Exported Surface (api: 5), Space Indentation (indent_spaces: 5), Imports & Includes (import: 3)
- `integration/injector/e2e/core-injectables.spec.ts` (TYPESCRIPT) | Magnitude: 28.62 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Test Assertions (test: 10), Calls & Signatures With Arguments (args: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `integration/hooks/e2e/on-module-init.spec.ts` (TYPESCRIPT) | Magnitude: 56.8 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Async & Concurrency (concurrency: 15), Calls & Signatures With Arguments (args: 13)
- `packages/core/test/pipes/params-token-factory.spec.ts` (TYPESCRIPT) | Magnitude: 16.78 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Test Assertions (test: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Calls & Signatures With Arguments (args: 12)
- `integration/repl/src/repl.ts` (TYPESCRIPT) | Magnitude: 3.28 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Calls & Signatures With Arguments (args: 2), Async & Concurrency (concurrency: 2)
- `packages/common/test/decorators/redirect.decorator.spec.ts` (TYPESCRIPT) | Magnitude: 2.5 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Test Assertions (test: 6), Calls & Signatures With Arguments (args: 4)
- `integration/hello-world/e2e/exclude-middleware-fastify.spec.ts` (TYPESCRIPT) | Magnitude: 41.84 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 119), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Calls & Signatures With Arguments (args: 23), Test Assertions (test: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `integration/lazy-modules/src/eager.module.ts` (TYPESCRIPT) | Magnitude: 8.0 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 7), Public / Exported Surface (api: 4), Calls & Signatures With Arguments (args: 2)
- `integration/scopes/src/inject-inquirer/hello-request/request-logger.service.ts` (TYPESCRIPT) | Magnitude: 17.64 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Dependency Injection (dependency_injection: 5), Calls & Signatures With Arguments (args: 3)
- `integration/scopes/src/hello/hello.service.ts` (TYPESCRIPT) | Magnitude: 5.76 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Dependency Injection (dependency_injection: 4), Space Indentation (indent_spaces: 4), Public / Exported Surface (api: 3)
- `integration/scopes/src/msvc/hello.service.ts` (TYPESCRIPT) | Magnitude: 5.76 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Dependency Injection (dependency_injection: 4), Space Indentation (indent_spaces: 4), Public / Exported Surface (api: 3)
- `integration/scopes/src/transient/hello.service.ts` (TYPESCRIPT) | Magnitude: 5.76 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Dependency Injection (dependency_injection: 4), Space Indentation (indent_spaces: 4), Public / Exported Surface (api: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `integration/scopes/e2e/msvc-request-scope.spec.ts` (TYPESCRIPT) | Magnitude: 41.68 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Calls & Signatures With Arguments (args: 16), Closures & Lambdas (closures: 15)
- `packages/core/test/injector/opaque-key-factory/by-reference-module-opaque-key-factory.spec.ts` (TYPESCRIPT) | Magnitude: 18.94 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 92), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Test Assertions (test: 17), Variable Declarations (core_var_decl: 15)
- `integration/scopes/e2e/inject-inquirer.spec.ts` (TYPESCRIPT) | Magnitude: 89.05 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Async & Concurrency (concurrency: 9), Test Assertions (test: 8)
- `packages/common/test/pipes/parse-enum.pipe.spec.ts` (TYPESCRIPT) | Magnitude: 18.38 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Test Assertions (test: 16), Calls & Signatures With Arguments (args: 14)
- `packages/microservices/server/server-tcp.ts` (TYPESCRIPT) | Magnitude: 99.3 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 176), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Calls & Signatures With Arguments (args: 24), Branches & Conditionals (branch: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `packages/core/errors/exception-handler.ts` (TYPESCRIPT) | Magnitude: 3.74 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `sample/26-queues/src/app.module.ts` (TYPESCRIPT) | Magnitude: 16.4 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 4), Short-Circuit Boolean Operators (short_circuit: 2)
- `packages/platform-fastify/test/decorators/router-constraints.decorator.spec.ts` (TYPESCRIPT) | Magnitude: 4.9 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Test Assertions (test: 9), Calls & Signatures With Arguments (args: 7)
- `integration/inspector/src/app.module.ts` (TYPESCRIPT) | Magnitude: 5.48 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Imports & Includes (import: 16), Class / Struct Declarations (class_start: 2)
- `sample/24-serve-static/src/app.module.ts` (TYPESCRIPT) | Magnitude: 16.34 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 4), Class / Struct Declarations (class_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `packages/core/router/interfaces/resolver.interface.ts` (TYPESCRIPT) | Magnitude: 8.1 | Delta: **0.122** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Public / Exported Surface (api: 4), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `packages/common/interfaces/modules/provider.interface.ts` (TYPESCRIPT) | Magnitude: 21.66 | Delta: **0.183** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Documentation Blocks (doc: 20), Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Generics & Type Parameters (generics: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `integration/microservices/src/app.module.ts` (TYPESCRIPT) | Magnitude: 15.6 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Calls & Signatures With Arguments (args: 6), Function Declarations (func_start: 6)
- `integration/hello-world/e2e/guards.spec.ts` (TYPESCRIPT) | Magnitude: 25.04 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 5), Calls & Signatures With Arguments (args: 4)
- `sample/20-cache/src/common/http-cache.interceptor.ts` (TYPESCRIPT) | Magnitude: 7.9 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Variable Declarations (core_var_decl: 3), Short-Circuit Boolean Operators (short_circuit: 2)
- `sample/10-fastify/src/common/pipes/parse-int.pipe.ts` (TYPESCRIPT) | Magnitude: 7.04 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Public / Exported Surface (api: 2), Imports & Includes (import: 2)
- `packages/core/repl/native-functions/methods-repl-fn.ts` (TYPESCRIPT) | Magnitude: 8.54 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 5), Variable Declarations (core_var_decl: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `sample/19-auth-jwt/src/auth/auth.service.ts` (TYPESCRIPT) | Magnitude: 14.0 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 3), Async & Concurrency (concurrency: 3)
- `packages/core/injector/instance-loader.ts` (TYPESCRIPT) | Magnitude: 55.1 | Delta: **0.134** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 94), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Async & Concurrency (concurrency: 24), Calls & Signatures With Arguments (args: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `packages/microservices/ctx-host/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `packages/microservices/deserializers/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `packages/common/decorators/http/index.ts` (TYPESCRIPT) | Magnitude: 22.16 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 8), Imports & Includes (import: 8)
- `packages/common/interfaces/modules/index.ts` (TYPESCRIPT) | Magnitude: 22.16 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 8), Imports & Includes (import: 8)
- `packages/core/errors/exceptions/index.ts` (TYPESCRIPT) | Magnitude: 22.16 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 8), Imports & Includes (import: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `integration/typeorm/src/async-class-options.module.ts` (TYPESCRIPT) | Magnitude: 4.36 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Imports & Includes (import: 4), Class / Struct Declarations (class_start: 2)
- `packages/microservices/errors/invalid-grpc-package.exception.ts` (TYPESCRIPT) | Magnitude: 3.72 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `packages/microservices/errors/invalid-grpc-service.exception.ts` (TYPESCRIPT) | Magnitude: 3.72 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `packages/microservices/errors/invalid-proto-definition.exception.ts` (TYPESCRIPT) | Magnitude: 3.72 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `packages/common/pipes/file/index.ts` (TYPESCRIPT) | Magnitude: 19.12 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Public / Exported Surface (api: 6), Imports & Includes (import: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `packages/core/helpers/external-proxy.ts` (TYPESCRIPT) | Magnitude: 9.2 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 4), Imports & Includes (import: 3)
- `packages/core/injector/compiler.ts` (TYPESCRIPT) | Magnitude: 43.14 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Public / Exported Surface (api: 7), Generics & Type Parameters (generics: 6)
- `packages/microservices/server/server-redis.ts` (TYPESCRIPT) | Magnitude: 159.54 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 239), Structural Keywords (return/def/void/export) (structural_boundaries: 75), Calls & Signatures With Arguments (args: 37), Branches & Conditionals (branch: 26)
- `packages/platform-express/adapters/express-adapter.ts` (TYPESCRIPT) | Magnitude: 410.76 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 410), Structural Keywords (return/def/void/export) (structural_boundaries: 130), Branches & Conditionals (branch: 68), Calls & Signatures With Arguments (args: 61)
- `integration/microservices/src/rmq/rmq.controller.ts` (TYPESCRIPT) | Magnitude: 67.46 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 115), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Decorators, Annotations & Attributes (decorators: 27), Calls & Signatures With Arguments (args: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `packages/websockets/gateway-metadata-explorer.ts` (TYPESCRIPT) | Magnitude: 28.76 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Variable Declarations (core_var_decl: 11), Calls & Signatures With Arguments (args: 9)
- `packages/microservices/interfaces/microservice-configuration.interface.ts` (TYPESCRIPT) | Magnitude: 32.28 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 176), Branches & Conditionals (branch: 140), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Documentation Blocks (doc: 34)
- `packages/common/pipes/parse-int.pipe.ts` (TYPESCRIPT) | Magnitude: 31.84 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Branches & Conditionals (branch: 7), Documentation Blocks (doc: 7)
- `packages/core/test/helpers/router-method-factory.spec.ts` (TYPESCRIPT) | Magnitude: 19.58 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Calls & Signatures With Arguments (args: 19), Test Assertions (test: 19)
- `packages/common/test/pipes/parse-float.pipe.spec.ts` (TYPESCRIPT) | Magnitude: 9.44 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Test Assertions (test: 11), Calls & Signatures With Arguments (args: 10)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `packages/platform-fastify/adapters/fastify-adapter.ts` -> **Kamil Myśliwiec** (100.0% isolated ownership) | Magnitude: 558.82
- `packages/microservices/server/server-grpc.ts` -> **Weixie Cui** (100.0% isolated ownership) | Magnitude: 495.28
- `packages/platform-fastify/adapters/middie/fastify-middie.ts` -> **Kamil Myśliwiec** (100.0% isolated ownership) | Magnitude: 393.48
- `packages/core/injector/instance-wrapper.ts` -> **mag123c** (100.0% isolated ownership) | Magnitude: 378.56
- `packages/common/test/pipes/validation.pipe.spec.ts` -> **som14062005** (100.0% isolated ownership) | Magnitude: 361.56

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `packages/common/services/logger.service.ts` -> **Severity: 0.588** (Bridge: 0.0059 * Flux: 100.0%)
- `packages/core/inspector/serialized-graph.ts` -> **Severity: 0.42** (Bridge: 0.0042 * Flux: 99.1699%)
- `packages/core/injector/container.ts` -> **Severity: 0.273** (Bridge: 0.0047 * Flux: 58.3912%)
- `packages/core/injector/module.ts` -> **Severity: 0.178** (Bridge: 0.0023 * Flux: 79.0364%)
- `packages/core/nest-application-context.ts` -> **Severity: 0.178** (Bridge: 0.0019 * Flux: 94.4912%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/common/services/logger.service.ts` -> **Severity: 10.516** (Embedded: 0.1194 * Error Risk: 88.0448%)
- `packages/common/utils/shared.utils.ts` -> **Severity: 9.328** (Embedded: 0.1166 * Error Risk: 80.0%)
- `packages/common/interfaces/features/pipe-transform.interface.ts` -> **Severity: 7.59** (Embedded: 0.0949 * Error Risk: 80.0%)
- `packages/common/interfaces/features/arguments-host.interface.ts` -> **Severity: 7.577** (Embedded: 0.0947 * Error Risk: 80.0%)
- `packages/common/interfaces/websockets/web-socket-adapter.interface.ts` -> **Severity: 7.443** (Embedded: 0.093 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `packages/common/utils/shared.utils.ts` -> **Severity: 965.3** (Blast Radius: 9.653 * Doc Risk: 100.0%)
- `packages/core/injector/instance-wrapper.ts` -> **Severity: 893.919** (Blast Radius: 9.191 * Doc Risk: 97.2603%)
- `packages/core/injector/module.ts` -> **Severity: 658.963** (Blast Radius: 6.649 * Doc Risk: 99.1071%)
- `packages/testing/testing-module.builder.ts` -> **Severity: 575.25** (Blast Radius: 11.505 * Doc Risk: 50.0%)
- `packages/core/errors/exceptions/runtime.exception.ts` -> **Severity: 472.6** (Blast Radius: 4.726 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 283 literal sites + 2 sites through wrappers = 285

- `eventToError` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `packages/microservices/client/client-rmq.ts`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 14560 call pairs -- scoped 35.0%, unique 0.0%, ambiguous 17.4%, external 47.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 14478 | 35.2% | 0.0% | 17.4% | 47.4% |
| javascript | 65 | 1.5% | 0.0% | 6.2% | 92.3% |
| html | 12 | 0.0% | 0.0% | 0.0% | 100.0% |
| shell | 5 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 979 source files by call graph, 0 headers by include count, 1063 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/common/decorators/core/injectable.decorator.ts` | 170 | 0 | 0 |
| `packages/testing/test.ts` | 164 | 8 | 0 |
| `packages/testing/testing-module.ts` | 110 (+16 possible) | 7 | 0 |
| `packages/common/decorators/core/controller.decorator.ts` | 95 | 0 | 0 |
| `packages/core/nest-application.ts` | 56 (+87 possible) | 35 | 34 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @nestjs/common | 843 | 1071 | 0 |
| chai | 294 | 294 | 0 |
| @nestjs/testing | 163 | 163 | 0 |
| @nestjs/core | 157 | 251 | 0 |
| rxjs | 134 | 183 | 0 |
| sinon | 108 | 108 | 0 |
| supertest | 87 | 89 | 0 |
| @nestjs/microservices | 60 | 64 | 0 |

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
