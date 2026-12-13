# ARCHITECTURAL_BRIEF: effect
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/Effect-TS/effect.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2126 analyzed artifact(s), 339664 LOC.
- **Load-bearing artifact:** `packages/effect/src/Function.ts` -- 408 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `packages/effect/src/index.ts` -- pulls in 175 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `packages/ai/openai/src/Generated.ts` at magnitude 2233.8 (structural weight, not risk).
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
| Total Artifacts | 2208 |
| Analyzed Artifacts (Scanned) | 2126 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 82 |
| Total LOC | 339664 |
| Volatility Index | 0.006 |
| % Scanned of codebase = | 96.3% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5863 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1581 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 20.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.7339 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 115 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 1768 | 335907 | 83.2% |
| JSON | 208 | 2944 | 9.8% |
| MARKDOWN | 75 | 0 | 3.5% |
| PLAINTEXT | 41 | 0 | 1.9% |
| YAML | 12 | 293 | 0.6% |
| SHELL | 11 | 121 | 0.5% |
| JAVASCRIPT | 9 | 304 | 0.4% |
| NIX | 1 | 29 | 0.0% |
| HTML | 1 | 66 | 0.0% |

## 4.1 SOURCE ENCODINGS
All 2126 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 33%, Data / Markup / Trivial 23%, Generic / Templated Code Files 12%, Callbacks & Closures Files 10%, Large Core Modules (3) 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 2010 | 94.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 116 | 5.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 82*

**Composition by Extension & Reason:**
- `no_extension`: 41x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 16x Unsupported Format (.undeterminable)
- `.json`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: .vscode), 1x Excluded (Static Asset Blob without Intent: 1003 LOC)
- `.patch`: 4x Unsupported Format (.patch), 2x Excluded (Unsupported Extension: '.patch')
- `.toml`: 2x Excluded (Unsupported Extension: '.toml')
- `.png`: 2x Excluded (Explicitly Denied Extension: '.png')
- `.ts`: 2x Excluded (Saturation: Line 4 exceeds 500 chars)
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')
- `.gz`: 1x Excluded (Explicitly Denied Extension: '.gz')
- `.yaml`: 1x Excluded (Massive Static Asset Blob: 14139 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 77.6 | 4.7 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 95.0 | 21.3 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 5.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.7 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 24.8 | 3.3 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 16.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 9.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 9.7 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 18.1 | 0.6 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 1.2 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 26.9 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 2050 | 465 | 2 | `packages/cli/src/internal/options.ts` |
| cleanup | 200 | 84 | 0 | `packages/effect/src/internal/channel/subexecutor.ts` |
| guards | 18452 | 910 | 20 | `packages/ai/openai/src/Generated.ts` |
| danger | 6795 | 542 | 6 | `packages/effect/src/Effect.ts` |
| concurrency | 19596 | 934 | 22 | `packages/effect/test/Schema/JSONSchema.new.test.ts` |
| connectivity | 19604 | 1026 | 22 | `packages/ai/openai/src/Generated.ts` |
| io | 172 | 48 | 0 | `packages/platform-node-shared/test/FileSystem.test.ts` |
| crypto | 3 | 3 | 0 | `packages/platform-node-shared/src/internal/fileSystem.ts` |
| ipc | 163 | 26 | 0 | `packages/platform/src/internal/worker.ts` |
| time | 368 | 56 | 0 | `packages/effect/test/Cron.test.ts` |
| serialization | 169 | 72 | 0 | `packages/effect/src/Schema.ts` |
| regex | 768 | 210 | 0 | `packages/effect/src/internal/stream.ts` |
| events | 2545 | 316 | 2 | `packages/effect/test/STM.test.ts` |
| tests | 11798 | 726 | 7 | `packages/effect/dtslint/Schema/Schema.tst.ts` |
| docs | 24347 | 948 | 24 | `packages/ai/openai/src/Generated.ts` |
| debt | 1428 | 257 | 1 | `packages/ai/openai/src/Generated.ts` |
| mutation | 42914 | 1587 | 51 | `packages/effect/test/Graph.test.ts` |
| dead_code | 613 | 185 | 0 | `packages/effect/src/internal/core.ts` |
| credential | 1 | 1 | 0 | `packages/ai/google/scripts/generate.sh` |
| threat | 3 | 3 | 0 | `packages/ai/ai/src/IdGenerator.ts` |
| ml_ai | 324 | 89 | 0 | `packages/effect/src/internal/defaultServices.ts` |
| ui | 194 | 37 | 0 | `packages/effect/src/internal/mailbox.ts` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `packages/platform-node-shared/test/FileSystem.test.ts` (Hits: 53)
- `packages/platform/src/internal/keyValueStore.ts` (Hits: 13)
- `packages/cli/test/Options.test.ts` (Hits: 8)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Function.ts** (`packages/effect/src/Function.ts`) — 408 inbound connections
2. **Schema.ts** (`packages/effect/src/Schema.ts`) — 322 inbound connections
3. **Effect.ts** (`packages/effect/src/Effect.ts`) — 277 inbound connections
4. **TestUtils.ts** (`packages/effect/test/Schema/TestUtils.ts`) — 249 inbound connections
5. **Option.ts** (`packages/effect/src/Option.ts`) — 238 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.ts** (`packages/effect/src/index.ts`) — 175 outbound dependencies
2. **fiberRuntime.ts** (`packages/effect/src/internal/fiberRuntime.ts`) — 72 outbound dependencies
3. **Effect.ts** (`packages/effect/src/Effect.ts`) — 63 outbound dependencies
4. **index.ts** (`packages/platform/src/index.ts`) — 60 outbound dependencies
5. **stream.ts** (`packages/effect/src/internal/stream.ts`) — 58 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `make` **(Many-Argument Workhorses)** (@ `packages/ai/openai/src/Generated.ts`) -> Impact: **547.6** | LOC: 2014
- `make` **(Defensive Guards)** (@ `packages/ai/anthropic/src/Generated.ts`) -> Impact: **497.8** | LOC: 672
- `go` **(Many-Argument Workhorses)** (@ `packages/effect/src/ParseResult.ts`) -> Impact: **359.3** | LOC: 709
- `go` **(Many-Argument Workhorses)** (@ `packages/effect/src/JSONSchema.ts`) -> Impact: **340.5** | LOC: 362
- `go` **(Many-Argument Workhorses)** (@ `packages/effect/src/Schema.ts`) -> Impact: **130.2** | LOC: 179
- `compile` **(Many-Argument Workhorses)** (@ `packages/sql/src/internal/statement.ts`) -> Impact: **118.8** | LOC: 217
- `make` **(Many-Argument Workhorses)** (@ `packages/ai/google/src/Generated.ts`) -> Impact: **117.1** | LOC: 713
- `intersectUnionMembers` **(Many-Argument Workhorses)** (@ `packages/effect/src/Schema.ts`) -> Impact: **116.7** | LOC: 134
- `parseCommandLine` **(Many-Argument Workhorses)** (@ `packages/cli/src/internal/options.ts`) -> Impact: **108.8** | LOC: 257
  * *Intent:* /** * Processes the command-line arguments for a parseable option, returning the * parsed command line results, which inclue: * - The name of the opti...
- `annotateContext` **(Generic / Templated Code)** (@ `packages/platform/src/HttpApiEndpoint.ts`) -> Impact: **97.6** | LOC: 510
  * *Intent:* /** * Merge the annotations of the endpoint with the provided context. */

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Generic / Templated Code**: generic / type-parameterized (templated) function
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `packages/effect/src` | 177 | 19015.69 | 6.78% | 5.73% |
| `packages/effect/src/internal` | 82 | 17144.44 | 12.68% | 20.49% |
| `packages/effect/test` | 103 | 4579.28 | 2.36% | 0.0% |
| `packages/platform/src` | 61 | 4355.93 | 6.66% | 4.6% |
| `packages/cli/src/internal` | 16 | 3141.06 | 11.6% | 7.41% |
| `packages/platform/src/internal` | 29 | 3101.78 | 10.94% | 11.65% |
| `packages/ai/openai/src` | 9 | 2918.42 | 8.15% | 12.16% |
| `packages/cluster/src` | 39 | 2387.34 | 6.09% | 1.68% |
| `packages/effect/src/internal/stm` | 21 | 2009.92 | 7.83% | 20.14% |
| `packages/experimental/src` | 18 | 1729.37 | 11.15% | 7.36% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `packages/cli/src/internal/files.ts` -> **100.0%** Exposure
- `packages/effect/src/internal/effectable.ts` -> **100.0%** Exposure
- `packages/experimental/src/Persistence/Redis.ts` -> **100.0%** Exposure
- `packages/experimental/test/PersistedCache.test.ts` -> **100.0%** Exposure
- `packages/platform/src/internal/httpApp.ts` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `packages/cli/src/internal/autoCorrect.ts` -> **100.0%** Exposure
- `packages/effect/src/HashRing.ts` -> **100.0%** Exposure
- `packages/effect/src/internal/hashMap/array.ts` -> **100.0%** Exposure
- `packages/effect/src/internal/redBlackTree.ts` -> **100.0%** Exposure
- `packages/effect/src/internal/schedule/intervals.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `packages/ai/openai/src/Generated.ts` -> **0** Orphaned Functions | **108** Duplicates
- `packages/effect/src/internal/core.ts` -> **64** Orphaned Functions | **38** Duplicates
- `packages/effect/src/Schema.ts` -> **35** Orphaned Functions | **47** Duplicates
- `packages/effect/src/internal/stream.ts` -> **0** Orphaned Functions | **76** Duplicates
- `packages/effect/src/internal/pubsub.ts` -> **0** Orphaned Functions | **41** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `7288` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `packages/ai/openai/src/Generated.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.347)
- **Top Global Matches:** file_cluster_12: 9.347, file_cluster_5: 9.648, file_cluster_0: 11.565
- **Magnitude:** 2233.8 | **LOC:** 22476 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **8**; blast radius 0.5; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Debt Markers (formerly Tech Debt) (53.5%), Guard Balance (formerly Safety Score) (48.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (27.0%)
- **Documentation Coverage:** 37.3984% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make` **(Many-Argument Workhorses)** (Impact: 547.6)
  * `unexpectedStatus` **(Callbacks & Closures)** (Impact: 3.5)
  * `ClientError` **(Generic / Templated Code)** (Impact: 2.5)
  * `decodeError` **(Callbacks & Closures)** (Impact: 2.1)
  * `default` **(Compute Cores)** (Impact: 2.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 526`, Structural Keywords (return/def/void/export) `structural_boundaries: 4567`, Calls & Signatures With Arguments `args: 816`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 1239`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 266`, Duplicated Logic `duplicate_logic: 108`
* *Architecture:* Public / Exported Surface `api: 1240`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 254`, Documentation Blocks `doc: 3300`, Immutability (const/readonly/final) `immutability_locks: 578`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.5
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002353
  * `Imports (Out-Degree: 0):` HttpClient, HttpClientError, HttpClientRequest, HttpClientResponse, Data, Effect, ParseResult, Schema
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `packages/effect/src/internal/stream.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 9.321)
- **Top Global Matches:** file_cluster_0: 9.321, file_cluster_5: 11.227, file_cluster_12: 12.209
- **Magnitude:** 2152.74 | **LOC:** 8803 | **CtrlFlow:** 8.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **58**; blast radius 0.278; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Debt Markers (formerly Tech Debt) (73.6%), Guard Balance (formerly Safety Score) (51.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.4%)
- **Documentation Coverage:** 61.5101% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pull` **(Compute Cores)** (Impact: 37.4)
  * `merge` **(Many-Argument Workhorses)** (Impact: 37.3)
  * `pull` **(Generic / Templated Code)** (Impact: 36.8)
  * `consumer` **(Compute Cores)** (Impact: 29.0)
  * `queueFromBufferOptionsPush` **(Defensive Guards)** (Impact: 24.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 77 instances
* *Async & Concurrency (weighted view):* 31
* *State Mutation (weighted view):* 266
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 624`, Structural Keywords (return/def/void/export) `structural_boundaries: 3599`, Calls & Signatures With Arguments `args: 1760`, Function Declarations `func_start: 446`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 53`, State Mutation `state_mutation: 112`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 76`
* *Architecture:* Public / Exported Surface `api: 316`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 61`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 56`, Documentation Blocks `doc: 315`, Immutability (const/readonly/final) `immutability_locks: 534`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.278
  * `Betweenness (structural):` 0.003662 | `Closeness (structural):` 0.131065
  * `Imports (Out-Degree: 58):` Cause.js, Channel.js, Chunk.js, Clock.js, Context.js, Deferred.js, Duration.js, Effect.js...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `packages/effect/src/Graph.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 10.376)
- **Top Global Matches:** file_cluster_5: 10.376, file_cluster_4: 11.095, file_cluster_12: 12.069
- **Magnitude:** 1552.78 | **LOC:** 3736 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 0.239; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.2%), Connectivity (formerly Api Exposure) (62.1%), Complexity Load (formerly Cognitive Load) (34.4%)
- **Documentation Coverage:** 17.6471% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bellmanFord` **(Many-Argument Workhorses)** (Impact: 49.8)
    * *Intent:* * Graph.addEdge(mutable, b, c, 3) * Graph.addEdge(mutable, a, c, 5) * }) * * const result = Graph.be...
  * `astar` **(Many-Argument Workhorses)** (Impact: 49.1)
    * *Intent:* * // Manhattan distance heuristic * const heuristic = (nodeData: {x: number, y: number}, targetData:...
  * `floydWarshall` **(Many-Argument Workhorses)** (Impact: 45.3)
    * *Intent:* * const c = Graph.addNode(mutable, "C") * Graph.addEdge(mutable, a, b, 3) * Graph.addEdge(mutable, b...
  * `dijkstra` **(Many-Argument Workhorses)** (Impact: 42.7)
    * *Intent:* * Graph.addEdge(mutable, a, c, 10) * Graph.addEdge(mutable, b, c, 2) * }) * * const result = Graph.d...
  * `topo` **(Many-Argument Workhorses)** (Impact: 35.3)
    * *Intent:* * Graph.addEdge(mutable, a, b, 1) * Graph.addEdge(mutable, b, a, 2) // Creates cycle * }) * * try { ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 188 instances
* *State Mutation (weighted view):* 607
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 303`, Structural Keywords (return/def/void/export) `structural_boundaries: 458`, Calls & Signatures With Arguments `args: 109`, Function Declarations `func_start: 80`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 72`, State Mutation `state_mutation: 231`
* *Architecture:* Public / Exported Surface `api: 88`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 94`, Immutability (const/readonly/final) `immutability_locks: 41`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.239
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.080205
  * `Imports (Out-Degree: 8):` Data.js, Equal.js, Function.js, Hash.js, Inspectable.js, Option.js, Pipeable.js, Types.js
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/effect/src/internal/fiberRuntime.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.005)
- **Top Global Matches:** file_cluster_5: 8.005, file_cluster_12: 10.87, file_cluster_7: 11.765
- **Magnitude:** 1459.02 | **LOC:** 3861 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **34** in-repo importer(s); it depends on **72**; blast radius 2.103; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (90.4%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (77.7%), Guard Balance (formerly Safety Score) (63.9%)
- **Documentation Coverage:** 72.6619% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `allValidate` **(Defensive Guards)** (Impact: 42.5)
  * `allEither` **(Defensive Guards)** (Impact: 35.9)
  * `runLoop` **(Compute Cores)** (Impact: 30.5)
    * *Intent:* /** * The main run-loop for evaluating effects. * * **NOTE**: This method must be invoked by the fib...
  * `[OpCodes.OP_FAILURE]` **(Compute Cores)** (Impact: 27.3)
  * `evaluateEffect` **(Defensive Guards)** (Impact: 23.6)
    * *Intent:* /** * Evaluates an effect until completion, potentially asynchronously. * * **NOTE**: This method mu...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 121 instances
* *Async & Concurrency (weighted view):* 17
* *State Mutation (weighted view):* 398
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 567`, Structural Keywords (return/def/void/export) `structural_boundaries: 1257`, Calls & Signatures With Arguments `args: 622`, Function Declarations `func_start: 199`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 219`, State Mutation `state_mutation: 156`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 138`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 77`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 52`, Documentation Blocks `doc: 96`, Immutability (const/readonly/final) `immutability_locks: 203`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.103
  * `Betweenness (structural):` 0.00686 | `Closeness (structural):` 0.179818
  * `Imports (Out-Degree: 72):` Array.js, Boolean.js, Cause.js, Chunk.js, Clock.js, ConfigProvider.js, Context.js, DefaultServices.js...
  * `Imported By (In-Degree: 34):` (Excluded from Brief to save tokens)

### `packages/effect/src/SchemaAST.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.322)
- **Top Global Matches:** file_cluster_4: 9.322, file_cluster_12: 9.804, file_cluster_0: 10.29
- **Magnitude:** 1280.42 | **LOC:** 3048 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **55** in-repo importer(s); it depends on **15**; blast radius 6.243; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (92.6%), Debt Markers (formerly Tech Debt) (88.7%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (61.6%)
- **Documentation Coverage:** 15.9574% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unify` **(Compute Cores)** (Impact: 57.9)
    * *Intent:* /** @internal */
  * `equals` **(Compute Cores)** (Impact: 53.6)
    * *Intent:* /** @internal */
  * `encodedAST_` **(Compute Cores)** (Impact: 46.5)
  * `pick` **(Compute Cores)** (Impact: 37.8)
    * *Intent:* /** * Equivalent at runtime to the built-in TypeScript utility type `Pick`. * * @since 3.10.0 */
  * `typeAST` **(Compute Cores)** (Impact: 31.0)
    * *Intent:* /** * @since 3.10.0 */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 59 instances
* *State Mutation (weighted view):* 181
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 383`, Structural Keywords (return/def/void/export) `structural_boundaries: 842`, Calls & Signatures With Arguments `args: 269`, Function Declarations `func_start: 151`, Class / Struct Declarations `class_start: 34`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 63`, Duplicated Logic `duplicate_logic: 33`
* *Architecture:* Public / Exported Surface `api: 178`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 267`, Immutability (const/readonly/final) `immutability_locks: 102`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.243
  * `Betweenness (structural):` 0.001642 | `Closeness (structural):` 0.156791
  * `Imports (Out-Degree: 15):` Array.js, Effect.js, Equivalence.js, Function.js, GlobalValue.js, Inspectable.js, Number.js, Option.js...
  * `Imported By (In-Degree: 55):` (Excluded from Brief to save tokens)

### `packages/effect/src/ParseResult.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 10.136)
- **Top Global Matches:** file_cluster_5: 10.136, file_cluster_12: 10.613, file_cluster_4: 11.007
- **Magnitude:** 1141.12 | **LOC:** 2031 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **63** in-repo importer(s); it depends on **16**; blast radius 3.893; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Connectivity (formerly Api Exposure) (77.0%), Guard Balance (formerly Safety Score) (60.3%), Complexity Load (formerly Cognitive Load) (39.7%)
- **Documentation Coverage:** 60.3774% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `go` **(Many-Argument Workhorses)** (Impact: 359.3)
  * `getArrayFormatterIssues` **(Compute Cores)** (Impact: 36.1)
  * `getLiterals` **(Compute Cores)** (Impact: 33.3)
    * *Intent:* /** @internal */
  * `formatTree` **(Callbacks & Closures)** (Impact: 22.0)
  * `handleForbidden` **(Many-Argument Workhorses)** (Impact: 17.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 102 instances
* *State Mutation (weighted view):* 313
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 358`, Structural Keywords (return/def/void/export) `structural_boundaries: 621`, Calls & Signatures With Arguments `args: 233`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 109`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 67`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 86`, Immutability (const/readonly/final) `immutability_locks: 57`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.893
  * `Betweenness (structural):` 0.000927 | `Closeness (structural):` 0.156195
  * `Imports (Out-Degree: 16):` Array.js, Cause.js, Data.js, Effect.js, Either.js, Exit.js, Function.js, GlobalValue.js...
  * `Imported By (In-Degree: 63):` (Excluded from Brief to save tokens)

### `packages/effect/src/internal/redBlackTree.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.312)
- **Top Global Matches:** file_cluster_5: 8.312, file_cluster_12: 10.47, file_cluster_0: 11.58
- **Magnitude:** 1128.78 | **LOC:** 1246 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **14**; blast radius 0.219; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (79.9%), Connectivity (formerly Api Exposure) (73.3%), Complexity Load (formerly Cognitive Load) (46.0%)
- **Documentation Coverage:** 56.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fixDoubleBlack` **(Compute Cores)** (Impact: 83.9)
    * *Intent:* /** * Fix up a double black node in a Red-Black Tree. */
  * `visitBetween` **(Many-Argument Workhorses)** (Impact: 28.6)
  * `visitGreaterThanEqual` **(Many-Argument Workhorses)** (Impact: 24.0)
  * `at` **(Many-Argument Workhorses)** (Impact: 19.9)
  * `visitLessThan` **(Generic / Templated Code)** (Impact: 19.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 223 instances
* *State Mutation (weighted view):* 695
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 209`, Structural Keywords (return/def/void/export) `structural_boundaries: 324`, Calls & Signatures With Arguments `args: 137`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 42`, State Mutation `state_mutation: 249`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 38`, Immutability (const/readonly/final) `immutability_locks: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.219
  * `Betweenness (structural):` 0.000242 | `Closeness (structural):` 0.110253
  * `Imports (Out-Degree: 14):` Chunk.js, Equal.js, Function.js, Hash.js, Inspectable.js, Option.js, Order.js, Ordering.js...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/effect/src/Micro.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.54)
- **Top Global Matches:** file_cluster_5: 8.54, file_cluster_12: 12.199, file_cluster_7: 12.977
- **Magnitude:** 1094.68 | **LOC:** 4406 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **23**; blast radius 0.852; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (77.7%), Mutation Surface (formerly State Flux) (74.6%), Guard Balance (formerly Safety Score) (66.9%), Concurrency Surface (formerly Concurrency) (27.1%)
- **Documentation Coverage:** 35.2423% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runFork` **(Defensive Guards)** (Impact: 18.4)
    * *Intent:* * const handle = Micro.succeed(42).pipe( * Micro.delay(1000), * Micro.runFork * ) * * handle.addObse...
  * `eval` **(Defensive Guards)** (Impact: 17.0)
  * `pump` **(Defensive Guards)** (Impact: 15.9)
  * `filter` **(Generic / Templated Code)** (Impact: 14.4)
    * *Intent:* /** * Effectfully filter the elements of the provided iterable. * * Use the `concurrency` option to ...
  * `evaluate` **(Compute Cores)** (Impact: 12.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 85 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 12
* *Async & Concurrency (weighted view):* 32
* *State Mutation (weighted view):* 292
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 341`, Structural Keywords (return/def/void/export) `structural_boundaries: 1456`, Calls & Signatures With Arguments `args: 542`, Function Declarations `func_start: 157`, Class / Struct Declarations `class_start: 34`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 173`, Process Exit, Eval & Shell Execution `high_risk_execution: 16`, State Mutation `state_mutation: 122`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 219`, Async & Concurrency `concurrency: 17`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 56`, Documentation Blocks `doc: 219`, Immutability (const/readonly/final) `immutability_locks: 148`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.852
  * `Betweenness (structural):` 0.000375 | `Closeness (structural):` 0.156036
  * `Imports (Out-Degree: 23):` Array.js, Channel.js, Context.js, Effect.js, Effectable.js, Either.js, Equal.js, Function.js...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `packages/effect/src/internal/pubsub.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.382)
- **Top Global Matches:** file_cluster_5: 7.382, file_cluster_0: 8.965, file_cluster_12: 9.012
- **Magnitude:** 1069.76 | **LOC:** 1763 | **CtrlFlow:** 13.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **17**; blast radius 0.223; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Debt Markers (formerly Tech Debt) (98.8%), Guard Balance (formerly Safety Score) (64.9%), Concurrency Surface (formerly Concurrency) (55.7%)
- **Documentation Coverage:** 70.7182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unsafeCompleteSubscribers` **(Generic / Templated Code)** (Impact: 30.5)
    * *Intent:* /** * Describes how publishers should signal to subscribers waiting for * additional values from the...
  * `unsafeStrategyCompletePollers` **(Many-Argument Workhorses)** (Impact: 23.4)
    * *Intent:* /** @internal */
  * `unsafeOnPubSubEmptySpace` **(Compute Cores)** (Impact: 16.7)
  * `unsafeSlidingPublish` **(Compute Cores)** (Impact: 16.4)
  * `makeBoundedPubSub` **(Generic / Templated Code)** (Impact: 13.6)
    * *Intent:* /** @internal */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 111 instances
* *Async & Concurrency (weighted view):* 42
* *State Mutation (weighted view):* 377
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 179`, Structural Keywords (return/def/void/export) `structural_boundaries: 407`, Calls & Signatures With Arguments `args: 233`, Function Declarations `func_start: 164`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, State Mutation `state_mutation: 155`, Duplicated Logic `duplicate_logic: 41`
* *Architecture:* Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 22`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 53`, Immutability (const/readonly/final) `immutability_locks: 42`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.223
  * `Betweenness (structural):` 1.3e-05 | `Closeness (structural):` 0.113903
  * `Imports (Out-Degree: 17):` Chunk.js, Deferred.js, Effect.js, Effectable.js, Function.js, MutableQueue.js, MutableRef.js, Number.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/cli/src/internal/options.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.157)
- **Top Global Matches:** file_cluster_4: 10.157, file_cluster_5: 10.732, file_cluster_0: 10.852
- **Magnitude:** 983.6 | **LOC:** 2220 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **40**; blast radius 0.301; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (84.4%), Guard Balance (formerly Safety Score) (53.1%), Mutation Surface (formerly State Flux) (30.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (11.5%)
- **Documentation Coverage:** 45.098% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseCommandLine` **(Many-Argument Workhorses)** (Impact: 108.8)
    * *Intent:* /** * Processes the command-line arguments for a parseable option, returning the * parsed command li...
  * `parseInternal` **(Callbacks & Closures)** (Impact: 50.4)
  * `onNonEmpty` **(Compute Cores)** (Impact: 46.5)
  * `wizardInternal` **(Type Conversions)** (Impact: 33.5)
  * `getHelpInternal` **(Type Conversions)** (Impact: 31.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 94
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 257`, Structural Keywords (return/def/void/export) `structural_boundaries: 673`, Calls & Signatures With Arguments `args: 274`, Function Declarations `func_start: 111`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 52`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 76`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 78`, Immutability (const/readonly/final) `immutability_locks: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.301
  * `Betweenness (structural):` 2.3e-05 | `Closeness (structural):` 0.005882
  * `Imports (Out-Degree: 19):` CliConfig.js, HelpDoc.js, Options.js, Primitive.js, Prompt.js, Usage.js, ValidationError.js, autoCorrect.js...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/effect/src/internal/core.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.283)
- **Top Global Matches:** file_cluster_5: 9.283, file_cluster_0: 10.832, file_cluster_12: 11.739
- **Magnitude:** 965.44 | **LOC:** 3167 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **66** in-repo importer(s); it depends on **51**; blast radius 4.314; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (97.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.8%), Mutation Surface (formerly State Flux) (23.7%)
- **Documentation Coverage:** 66.4516% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `async_` **(Generic / Templated Code)** (Impact: 21.2)
  * `fiberRefUnsafeMake` **(Defensive Guards)** (Impact: 12.7)
    * *Intent:* /** @internal */
  * `capture` **(Generic / Templated Code)** (Impact: 11.4)
    * *Intent:* /* @internal */
  * `exitCollectAll` **(Generic / Templated Code)** (Impact: 9.0)
    * *Intent:* /** @internal */
  * `yieldNow` **(Defensive Guards)** (Impact: 7.5)
    * *Intent:* /* @internal */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 133
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 222`, Structural Keywords (return/def/void/export) `structural_boundaries: 1567`, Calls & Signatures With Arguments `args: 686`, Function Declarations `func_start: 213`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 64`, State Mutation `state_mutation: 67`, Duplicated Logic `duplicate_logic: 38`, Unreferenced Definitions `unreferenced_by_name: 64`
* *Architecture:* Public / Exported Surface `api: 276`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 52`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 145`, Immutability (const/readonly/final) `immutability_locks: 109`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.314
  * `Betweenness (structural):` 0.004312 | `Closeness (structural):` 0.185505
  * `Imports (Out-Degree: 51):` Array.js, Cause.js, Chunk.js, Context.js, Deferred.js, Differ.js, Duration.js, Effect.js...
  * `Imported By (In-Degree: 66):` (Excluded from Brief to save tokens)

### `packages/ai/anthropic/src/Generated.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.51)
- **Top Global Matches:** file_cluster_4: 9.51, file_cluster_6: 12.818, file_cluster_12: 13.026
- **Magnitude:** 932.3 | **LOC:** 7226 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 0.432; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (42.2%), Debt Markers (formerly Tech Debt) (11.2%), Complexity Load (formerly Cognitive Load) (4.2%)
- **Documentation Coverage:** 38.4615% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make` **(Defensive Guards)** (Impact: 497.8)
  * `unexpectedStatus` **(Callbacks & Closures)** (Impact: 3.5)
  * `ClientError` **(Generic / Templated Code)** (Impact: 2.5)
  * `decodeError` **(Callbacks & Closures)** (Impact: 2.1)
  * `default` **(Interface Declarations)** (Impact: 2.0)
    * *Intent:* /** * Whether the file can be downloaded. */
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 367`, Structural Keywords (return/def/void/export) `structural_boundaries: 1340`, Calls & Signatures With Arguments `args: 294`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 342`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 343`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 264`, Documentation Blocks `doc: 689`, Immutability (const/readonly/final) `immutability_locks: 224`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.432
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001882
  * `Imports (Out-Degree: 0):` HttpClient, HttpClientError, HttpClientRequest, HttpClientResponse, Data, Effect, ParseResult, Schema
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/effect/test/TPubSub.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.785)
- **Top Global Matches:** file_cluster_10: 4.785, file_cluster_2: 7.381, file_cluster_13: 8.001
- **Magnitude:** 791.42 | **LOC:** 903 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.152; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (98.5%), Guard Balance (formerly Safety Score) (49.1%), Complexity Load (formerly Cognitive Load) (5.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 349`, Calls & Signatures With Arguments `args: 171`, Function Declarations `func_start: 17`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Async & Concurrency `concurrency: 70`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.152
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` vitest, utils, effect
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/sql/src/internal/statement.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.061)
- **Top Global Matches:** file_cluster_5: 8.061, file_cluster_12: 9.359, file_cluster_7: 11.178
- **Magnitude:** 709.6 | **LOC:** 994 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 0.285; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.7%), Connectivity (formerly Api Exposure) (64.9%)
- **Documentation Coverage:** 63.8095% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compile` **(Many-Argument Workhorses)** (Impact: 118.8)
  * `defaultTransforms` **(Generic / Templated Code)** (Impact: 32.9)
    * *Intent:* /** @internal */
  * `make` **(Many-Argument Workhorses)** (Impact: 28.2)
    * *Intent:* /** @internal */
  * `statement` **(Many-Argument Workhorses)** (Impact: 25.3)
    * *Intent:* /** @internal */
  * `primitiveKind` **(Compute Cores)** (Impact: 21.1)
    * *Intent:* /** @internal */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 69 instances
* *State Mutation (weighted view):* 208
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 138`, Structural Keywords (return/def/void/export) `structural_boundaries: 306`, Calls & Signatures With Arguments `args: 97`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 42`, State Mutation `state_mutation: 70`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 23`, Immutability (const/readonly/final) `immutability_locks: 67`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.285
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002406
  * `Imports (Out-Degree: 3):` SqlConnection.js, SqlError.js, Statement.js, Effect, Effectable, FiberRef, Function, GlobalValue...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/effect/src/Effect.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.442)
- **Top Global Matches:** file_cluster_5: 9.442, file_cluster_7: 13.665, file_cluster_12: 13.79
- **Magnitude:** 675.54 | **LOC:** 14816 | **CtrlFlow:** 15.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **277** in-repo importer(s); it depends on **63**; blast radius 12.026; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (18.1%), Debt Markers (formerly Tech Debt) (13.7%)
- **Documentation Coverage:** 69.4915% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fnApply` **(Defensive Guards)** (Impact: 20.1)
  * `get` **(Callbacks & Closures)** (Impact: 9.5)
  * `TagClass` **(I/O & Config Routines)** (Impact: 8.9)
  * `fn` **(Many-Argument Workhorses)** (Impact: 8.0)
    * *Intent:* * (effect, n) => Effect.delay(effect, `${n / 100} seconds`) * ) * * Effect.runFork(myfunc(100).pipe(...
  * `makeTagProxy` **(Callbacks & Closures)** (Impact: 7.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 581`, Structural Keywords (return/def/void/export) `structural_boundaries: 2679`, Calls & Signatures With Arguments `args: 816`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 405`, State Mutation `state_mutation: 32`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 389`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 64`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 409`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 368`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.026
  * `Betweenness (structural):` 0.02173 | `Closeness (structural):` 0.241994
  * `Imports (Out-Degree: 63):` Array.js, Cause.js, Chunk.js, Clock.js, ConfigProvider.js, Console.js, Context.js, Deferred.js...
  * `Imported By (In-Degree: 277):` (Excluded from Brief to save tokens)

### `packages/effect/src/internal/sink.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.997)
- **Top Global Matches:** file_cluster_0: 7.997, file_cluster_10: 11.456, file_cluster_15: 11.964
- **Magnitude:** 665.42 | **LOC:** 2121 | **CtrlFlow:** 5.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **26**; blast radius 0.247; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (94.7%), Debt Markers (formerly Tech Debt) (81.5%), Guard Balance (formerly Safety Score) (50.1%), Mutation Surface (formerly State Flux) (8.4%)
- **Documentation Coverage:** 31.1284% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `foldWeightedDecomposeEffectFold` **(Many-Argument Workhorses)** (Impact: 24.8)
    * *Intent:* /** @internal */
  * `foldWeightedDecomposeFold` **(Many-Argument Workhorses)** (Impact: 22.9)
    * *Intent:* /** @internal */
  * `indexWhere` **(Generic / Templated Code)** (Impact: 12.7)
    * *Intent:* /** @internal */
  * `collectAllWhileWithLoop` **(Generic / Templated Code)** (Impact: 9.7)
  * `fromQueue` **(Generic / Templated Code)** (Impact: 9.4)
    * *Intent:* /** @internal */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 1040`, Calls & Signatures With Arguments `args: 437`, Function Declarations `func_start: 180`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 21`, Duplicated Logic `duplicate_logic: 29`
* *Architecture:* Public / Exported Surface `api: 120`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 135`, Immutability (const/readonly/final) `immutability_locks: 85`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.247
  * `Betweenness (structural):` 0.000166 | `Closeness (structural):` 0.130069
  * `Imports (Out-Degree: 26):` Array.js, Cause.js, Channel.js, Chunk.js, Clock.js, Context.js, Duration.js, Effect.js...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/effect/src/Unify.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 12.001)
- **Top Global Matches:** file_cluster_14: 12.001, file_cluster_5: 12.055, file_cluster_7: 13.619
- **Magnitude:** 663.39 | **LOC:** 114 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **31** in-repo importer(s); it depends on **1**; blast radius 3.627; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Connectivity (formerly Api Exposure) (77.2%), Complexity Load (formerly Cognitive Load) (4.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.627
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.193524
  * `Imports (Out-Degree: 1):` Function.js
  * `Imported By (In-Degree: 31):` (Excluded from Brief to save tokens)

### `packages/platform/src/internal/path.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.239)
- **Top Global Matches:** file_cluster_8: 11.239, file_cluster_3: 13.276, file_cluster_6: 23.728
- **Magnitude:** 660.76 | **LOC:** 608 | **CtrlFlow:** 39.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 0.607; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (77.6%), Guard Balance (formerly Safety Score) (77.1%), Connectivity (formerly Api Exposure) (55.4%)
- **Documentation Coverage:** 95.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `normalizeStringPosix` **(Compute Cores)** (Impact: 60.7)
    * *Intent:* /** * The following functions are adapted from the Node.js source code: * https://github.com/nodejs/...
  * `relative` **(Many-Argument Workhorses)** (Impact: 56.5)
  * `parse` **(Compute Cores)** (Impact: 47.7)
  * `basename` **(Compute Cores)** (Impact: 46.7)
  * `extname` **(Compute Cores)** (Impact: 26.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 101 instances
* *State Mutation (weighted view):* 303
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 153`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 101`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.607
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00827
  * `Imports (Out-Degree: 2):` Error.js, Path.js, Context, Effect, Function, Layer
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/effect/src/internal/cause.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.825)
- **Top Global Matches:** file_cluster_0: 8.825, file_cluster_5: 8.845, file_cluster_12: 10.196
- **Magnitude:** 650.8 | **LOC:** 1050 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **18**; blast radius 1.141; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.7%), Complexity Load (formerly Cognitive Load) (41.2%)
- **Documentation Coverage:** 29.5455% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prettyErrorStack` **(Many-Argument Workhorses)** (Impact: 38.6)
  * `evaluateCause` **(Compute Cores)** (Impact: 29.2)
    * *Intent:* // ----------------------------------------------------------------------------- // Evaluation // --...
  * `makePrettyError` **(Compute Cores)** (Impact: 18.8)
    * *Intent:* /** @internal */
  * `prettyErrorMessage` **(Defensive Guards)** (Impact: 14.0)
    * *Intent:* /** * A utility function for generating human-readable error messages from a generic error of type `...
  * `pretty` **(Defensive Guards)** (Impact: 12.8)
    * *Intent:* // ----------------------------------------------------------------------------- // Pretty Printing ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 80 instances
* *State Mutation (weighted view):* 254
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 413`, Calls & Signatures With Arguments `args: 163`, Function Declarations `func_start: 90`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 94`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* Public / Exported Surface `api: 55`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 63`, Immutability (const/readonly/final) `immutability_locks: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.141
  * `Betweenness (structural):` 0.00039 | `Closeness (structural):` 0.190969
  * `Imports (Out-Degree: 18):` Array.js, Cause.js, Chunk.js, Either.js, Equal.js, FiberId.js, Function.js, GlobalValue.js...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `packages/effect/src/internal/channel/channelExecutor.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.663)
- **Top Global Matches:** file_cluster_0: 8.663, file_cluster_15: 9.364, file_cluster_10: 9.469
- **Magnitude:** 576.68 | **LOC:** 1201 | **CtrlFlow:** 11.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **25**; blast radius 0.218; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (67.8%), Guard Balance (formerly Safety Score) (59.7%)
- **Documentation Coverage:** 94.8276% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Callbacks & Closures)** (Impact: 52.0)
  * `readUpstream` **(Type Conversions)** (Impact: 33.8)
    * *Intent:* /** * @internal */
  * `read` **(Callbacks & Closures)** (Impact: 18.4)
  * `performPullFromUpstream` **(Compute Cores)** (Impact: 17.9)
  * `applyUpstreamPullStrategy` **(Generic / Templated Code)** (Impact: 16.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 59 instances
* *State Mutation (weighted view):* 214
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 113`, Structural Keywords (return/def/void/export) `structural_boundaries: 453`, Calls & Signatures With Arguments `args: 144`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 96`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 9`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.218
  * `Betweenness (structural):` 0.000765 | `Closeness (structural):` 0.105857
  * `Imports (Out-Degree: 25):` Cause.js, Channel.js, ChildExecutorDecision.js, Context.js, Deferred.js, Effect.js, ExecutionStrategy.js, Exit.js...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `packages/effect/src/internal/channel.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.93)
- **Top Global Matches:** file_cluster_0: 8.93, file_cluster_10: 11.582, file_cluster_5: 11.942
- **Magnitude:** 560.28 | **LOC:** 2604 | **CtrlFlow:** 3.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **37**; blast radius 0.209; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (92.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.4%), Debt Markers (formerly Tech Debt) (18.8%)
- **Documentation Coverage:** 43.956% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `splitLinesChunk` **(Compute Cores)** (Impact: 32.6)
  * `merge` **(Generic / Templated Code)** (Impact: 21.1)
  * `interpretToPull` **(Generic / Templated Code)** (Impact: 11.9)
    * *Intent:* /** @internal */
  * `go` **(Callbacks & Closures)** (Impact: 11.3)
  * `handleSide` **(Generic / Templated Code)** (Impact: 8.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 81`, Structural Keywords (return/def/void/export) `structural_boundaries: 883`, Calls & Signatures With Arguments `args: 411`, Function Declarations `func_start: 132`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 30`, Duplicated Logic `duplicate_logic: 10`
* *Architecture:* Public / Exported Surface `api: 91`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 93`, Immutability (const/readonly/final) `immutability_locks: 48`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.209
  * `Betweenness (structural):` 0.001621 | `Closeness (structural):` 0.128656
  * `Imports (Out-Degree: 37):` Cause.js, Channel.js, Chunk.js, Context.js, Deferred.js, Effect.js, Either.js, Equal.js...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `packages/effect/src/internal/core-effect.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.74)
- **Top Global Matches:** file_cluster_5: 8.74, file_cluster_12: 12.118, file_cluster_0: 12.51
- **Magnitude:** 542.86 | **LOC:** 2305 | **CtrlFlow:** 9.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **40**; blast radius 0.506; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (97.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.5%), Mutation Surface (formerly State Flux) (36.6%)
- **Documentation Coverage:** 88.9908% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unsafeMakeSpan` **(Many-Argument Workhorses)** (Impact: 39.3)
    * *Intent:* /** @internal */
  * `endSpan` **(Generic / Templated Code)** (Impact: 11.7)
    * *Intent:* /** @internal */
  * `logWithLevel` **(Compute Cores)** (Impact: 11.2)
    * *Intent:* /** @internal */
  * `reduceWhileLoop` **(Generic / Templated Code)** (Impact: 8.1)
  * `predicate` **(Compute Cores)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 129
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 177`, Structural Keywords (return/def/void/export) `structural_boundaries: 1079`, Calls & Signatures With Arguments `args: 491`, Function Declarations `func_start: 72`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 95`, State Mutation `state_mutation: 47`
* *Architecture:* Public / Exported Surface `api: 137`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 26`, Immutability (const/readonly/final) `immutability_locks: 72`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.506
  * `Betweenness (structural):` 0.000295 | `Closeness (structural):` 0.168641
  * `Imports (Out-Degree: 40):` Array.js, Cause.js, Chunk.js, Clock.js, Context.js, Duration.js, Effect.js, Exit.js...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `packages/ai/openrouter/src/Generated.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.94)
- **Top Global Matches:** file_cluster_4: 7.94, file_cluster_6: 11.051, file_cluster_0: 12.438
- **Magnitude:** 511.08 | **LOC:** 6082 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 0.476; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (49.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (18.3%), Debt Markers (formerly Tech Debt) (9.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make` **(Many-Argument Workhorses)** (Impact: 58.2)
  * `unexpectedStatus` **(Callbacks & Closures)** (Impact: 3.5)
  * `ClientError` **(Generic / Templated Code)** (Impact: 2.5)
  * `decodeError` **(Callbacks & Closures)** (Impact: 2.1)
  * `default` **(Interface Declarations)** (Impact: 2.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 1171`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 351`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 352`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 550`, Immutability (const/readonly/final) `immutability_locks: 50`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.476
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001882
  * `Imports (Out-Degree: 0):` HttpClient, HttpClientError, HttpClientRequest, HttpClientResponse, Data, Effect, ParseResult, Schema
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/cli/src/internal/commandDescriptor.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.192)
- **Top Global Matches:** file_cluster_4: 9.192, file_cluster_12: 9.288, file_cluster_0: 9.461
- **Magnitude:** 493.2 | **LOC:** 1409 | **CtrlFlow:** 9.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **37**; blast radius 0.422; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (70.2%), Guard Balance (formerly Safety Score) (52.9%), Mutation Surface (formerly State Flux) (25.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (11.5%)
- **Documentation Coverage:** 55.0725% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseInternal` **(Many-Argument Workhorses)** (Impact: 73.2)
  * `getHelpInternal` **(Compute Cores)** (Impact: 41.7)
    * *Intent:* // ============================================================================= // Internals // ===...
  * `getZshSubcommandCases` **(Many-Argument Workhorses)** (Impact: 26.9)
  * `getUsage` **(Compute Cores)** (Impact: 19.5)
  * `wizardInternal` **(Callbacks & Closures)** (Impact: 17.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 109`, Structural Keywords (return/def/void/export) `structural_boundaries: 376`, Calls & Signatures With Arguments `args: 151`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 31`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 29`, Immutability (const/readonly/final) `immutability_locks: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.422
  * `Betweenness (structural):` 3.3e-05 | `Closeness (structural):` 0.006417
  * `Imports (Out-Degree: 21):` Args.js, CliConfig.js, CommandDescriptor.js, CommandDirective.js, HelpDoc.js, Span.js, Options.js, Prompt.js...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/effect/src/internal/dateTime.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.632)
- **Top Global Matches:** file_cluster_0: 8.632, file_cluster_15: 9.343, file_cluster_10: 9.956
- **Magnitude:** 481.02 | **LOC:** 1278 | **CtrlFlow:** 22.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **19**; blast radius 0.24; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (48.5%), Debt Markers (formerly Tech Debt) (27.8%), Mutation Surface (formerly State Flux) (12.4%), Connectivity (formerly Api Exposure) (12.3%)
- **Documentation Coverage:** 27.5229% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unsafeMakeZoned` **(Defensive Guards)** (Impact: 44.9)
    * *Intent:* /** @internal */
  * `makeZonedFromAdjusted` **(Many-Argument Workhorses)** (Impact: 36.2)
  * `startOfDate` **(Many-Argument Workhorses)** (Impact: 28.0)
  * `endOfDate` **(Many-Argument Workhorses)** (Impact: 28.0)
  * `setPartsDate` **(Compute Cores)** (Impact: 16.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 218`, Structural Keywords (return/def/void/export) `structural_boundaries: 412`, Calls & Signatures With Arguments `args: 161`, Function Declarations `func_start: 69`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 17`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 81`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 81`, Immutability (const/readonly/final) `immutability_locks: 63`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.24
  * `Betweenness (structural):` 2.8e-05 | `Closeness (structural):` 0.131373
  * `Imports (Out-Degree: 19):` Cause.js, Clock.js, DateTime.js, Duration.js, Effect.js, Either.js, Equal.js, Equivalence.js...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `packages/effect/src/ConfigError.ts` (TYPESCRIPT) | Magnitude: 39.04 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 73), Space Indentation (indent_spaces: 55), Public / Exported Surface (api: 32), Documentation Blocks (doc: 31)
- `packages/effect/test/util.ts` (TYPESCRIPT) | Magnitude: 109.62 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 62), Branches & Conditionals (branch: 22), Generics & Type Parameters (generics: 22)
- `packages/ai/anthropic/src/AnthropicLanguageModel.ts` (TYPESCRIPT) | Magnitude: 425.54 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1274), Structural Keywords (return/def/void/export) (structural_boundaries: 357), Branches & Conditionals (branch: 219), Variable Declarations (core_var_decl: 122)
- `packages/effect/src/internal/cause.ts` (TYPESCRIPT) | Magnitude: 650.8 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 694), Structural Keywords (return/def/void/export) (structural_boundaries: 413), Generics & Type Parameters (generics: 237), Calls & Signatures With Arguments (args: 163)
- `packages/effect/test/Cause.test.ts` (TYPESCRIPT) | Magnitude: 75.08 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 975), Structural Keywords (return/def/void/export) (structural_boundaries: 172), Calls & Signatures With Arguments (args: 143), Closures & Lambdas (closures: 135)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `packages/platform-node/examples/api.ts` (TYPESCRIPT) | Magnitude: 17.9 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 167), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Calls & Signatures With Arguments (args: 13), Variable Declarations (core_var_decl: 13)
- `packages/experimental/test/utils/redis.ts` (TYPESCRIPT) | Magnitude: 5.02 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Space Indentation (indent_spaces: 13), Calls & Signatures With Arguments (args: 4), Imports & Includes (import: 3)
- `packages/cli/src/internal/files.ts` (TYPESCRIPT) | Magnitude: 40.98 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Calls & Signatures With Arguments (args: 18), Function Declarations (func_start: 14)
- `packages/platform/src/HttpApiSwagger.ts` (TYPESCRIPT) | Magnitude: 8.88 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 11)
- `packages/effect/src/Scheduler.ts` (TYPESCRIPT) | Magnitude: 245.66 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 181), Structural Keywords (return/def/void/export) (structural_boundaries: 108), Branches & Conditionals (branch: 45), Calls & Signatures With Arguments (args: 42)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `packages/effect/test/Channel/environment.test.ts` (TYPESCRIPT) | Magnitude: 17.16 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Closures & Lambdas (closures: 13), Calls & Signatures With Arguments (args: 12)
- `packages/effect/src/internal/metric/label.ts` (TYPESCRIPT) | Magnitude: 20.62 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 19), Space Indentation (indent_spaces: 18), Public / Exported Surface (api: 7), Calls & Signatures With Arguments (args: 6)
- `packages/platform-bun/examples/http-router.ts` (TYPESCRIPT) | Magnitude: 2.46 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Closures & Lambdas (closures: 7), Calls & Signatures With Arguments (args: 6)
- `packages/ai/ai/test/LanguageModel.test.ts` (TYPESCRIPT) | Magnitude: 4.68 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Imports & Includes (import: 10), Variable Declarations (core_var_decl: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `packages/experimental/src/Persistence/Lmdb.ts` (TYPESCRIPT) | Magnitude: 44.2 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Calls & Signatures With Arguments (args: 30), Function Declarations (func_start: 22)
- `packages/effect/test/Schema/Arbitrary/Arbitrary.test.ts` (TYPESCRIPT) | Magnitude: 2.41 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 961), Structural Keywords (return/def/void/export) (structural_boundaries: 262), Calls & Signatures With Arguments (args: 233), Closures & Lambdas (closures: 216)
- `packages/sql-sqlite-react-native/src/SqliteClient.ts` (TYPESCRIPT) | Magnitude: 61.74 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 124), Structural Keywords (return/def/void/export) (structural_boundaries: 71), Calls & Signatures With Arguments (args: 28), Closures & Lambdas (closures: 18)
- `packages/sql-pg/src/PgClient.ts` (TYPESCRIPT) | Magnitude: 246.02 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 482), Structural Keywords (return/def/void/export) (structural_boundaries: 187), Branches & Conditionals (branch: 114), Calls & Signatures With Arguments (args: 78)
- `packages/effect/test/Schema/Schema/decodeUnknownSync.test.ts` (TYPESCRIPT) | Magnitude: 0.24 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Calls & Signatures With Arguments (args: 14), Closures & Lambdas (closures: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `packages/effect/src/Unify.ts` (TYPESCRIPT) | Magnitude: 663.39 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 90), Space Indentation (indent_spaces: 52), Generics & Type Parameters (generics: 50), Closures & Lambdas (closures: 21)
- `packages/typeclass/src/SemiProduct.ts` (TYPESCRIPT) | Magnitude: 29.14 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 114), Structural Keywords (return/def/void/export) (structural_boundaries: 96), Generics & Type Parameters (generics: 96), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 49)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `packages/ai/anthropic/src/internal/utilities.ts` (TYPESCRIPT) | Magnitude: 9.06 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 3), Branches & Conditionals (branch: 2)
- `packages/effect/src/internal/metric/boundaries.ts` (TYPESCRIPT) | Magnitude: 21.22 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Calls & Signatures With Arguments (args: 10), Immutability (const/readonly/final) (immutability_locks: 9)
- `packages/effect/src/Pipeable.ts` (TYPESCRIPT) | Magnitude: 70.04 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 524), Structural Keywords (return/def/void/export) (structural_boundaries: 489), Variable Declarations (core_var_decl: 191), Short Names (design_short_vars: 186)
- `packages/effect/test/Schema/Schema/ParseOptionsAnnotation.test.ts` (TYPESCRIPT) | Magnitude: 0.35 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 3)
- `packages/effect/test/MutableHashMap.test.ts` (TYPESCRIPT) | Magnitude: 48.38 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 245), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Calls & Signatures With Arguments (args: 31), State Mutation (state_mutation: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `packages/printer/src/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Documentation Blocks (doc: 7), Imports & Includes (import: 7)
- `packages/effect/src/index.ts` (TYPESCRIPT) | Magnitude: 194.66 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Documentation Blocks (doc: 182), Structural Keywords (return/def/void/export) (structural_boundaries: 176), Public / Exported Surface (api: 176), Imports & Includes (import: 176)
- `packages/platform/src/index.ts` (TYPESCRIPT) | Magnitude: 77.2 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 60), Public / Exported Surface (api: 60), Documentation Blocks (doc: 60), Imports & Includes (import: 60)
- `packages/printer-ansi/src/Ansi.ts` (TYPESCRIPT) | Magnitude: 84.52 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 92), Documentation Blocks (doc: 69), Public / Exported Surface (api: 68), Variable Declarations (core_var_decl: 50)
- `packages/cluster/src/index.ts` (TYPESCRIPT) | Magnitude: 53.76 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 38), Public / Exported Surface (api: 38), Documentation Blocks (doc: 38), Imports & Includes (import: 38)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `packages/effect/src/Symbol.ts` (TYPESCRIPT) | Magnitude: 14.08 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Documentation Blocks (doc: 3), Public / Exported Surface (api: 2), Imports & Includes (import: 2)
- `packages/opentelemetry/examples/index.ts` (TYPESCRIPT) | Magnitude: 15.44 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Imports & Includes (import: 4), Variable Declarations (core_var_decl: 2)
- `packages/effect/src/ModuleVersion.ts` (TYPESCRIPT) | Magnitude: 13.56 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Documentation Blocks (doc: 3), Calls & Signatures With Arguments (args: 2), Public / Exported Surface (api: 2)
- `scripts/codemods/ts-fence.test.ts` (TYPESCRIPT) | Magnitude: 5.96 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Variable Declarations (core_var_decl: 18), snake_case Names (design_snake_case: 16), Short Names (design_short_vars: 16)
- `packages/ai/amazon-bedrock/src/index.ts` (TYPESCRIPT) | Magnitude: 19.12 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Public / Exported Surface (api: 6), Documentation Blocks (doc: 6), Imports & Includes (import: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `packages/effect/src/JSONSchema.ts` (TYPESCRIPT) | Magnitude: 37.43 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 682), Structural Keywords (return/def/void/export) (structural_boundaries: 272), Branches & Conditionals (branch: 215), Variable Declarations (core_var_decl: 85)
- `packages/cli/src/internal/commandDescriptor.ts` (TYPESCRIPT) | Magnitude: 493.2 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1158), Structural Keywords (return/def/void/export) (structural_boundaries: 376), Variable Declarations (core_var_decl: 193), Calls & Signatures With Arguments (args: 151)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `packages/sql-sqlite-do/src/SqliteClient.ts` (TYPESCRIPT) | Magnitude: 67.04 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 138), Structural Keywords (return/def/void/export) (structural_boundaries: 65), Variable Declarations (core_var_decl: 25), Calls & Signatures With Arguments (args: 23)
- `packages/cluster/src/EntityProxyServer.ts` (TYPESCRIPT) | Magnitude: 23.4 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 23), Generics & Type Parameters (generics: 16)
- `packages/platform-browser/src/Permissions.ts` (TYPESCRIPT) | Magnitude: 19.66 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Public / Exported Surface (api: 11), Documentation Blocks (doc: 11)
- `packages/effect/benchmark/SchemaToString.ts` (TYPESCRIPT) | Magnitude: 24.48 | Delta: **0.103** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 4), State Mutation (state_mutation: 3), Closures & Lambdas (closures: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `packages/effect/test/Schema/Schema/optional.test.ts` (TYPESCRIPT) | Magnitude: 3.67 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Async & Concurrency (concurrency: 14), Calls & Signatures With Arguments (args: 7)
- `packages/effect/src/internal/fiberMessage.ts` (TYPESCRIPT) | Magnitude: 26.26 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 43), Space Indentation (indent_spaces: 18), Public / Exported Surface (api: 17), Documentation Blocks (doc: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `packages/effect/src/PubSub.ts` (TYPESCRIPT) | Magnitude: 31.94 | Delta: **0.172** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 44), Generics & Type Parameters (generics: 38), Documentation Blocks (doc: 19), Calls & Signatures With Arguments (args: 16)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `packages/ai/openai/src/Generated.ts` -> **Alex Dixon** (100.0% isolated ownership) | Magnitude: 2233.8
- `packages/effect/src/Graph.ts` -> **Dex Devlon** (100.0% isolated ownership) | Magnitude: 1552.78
- `packages/effect/src/ParseResult.ts` -> **Giulio Canti** (100.0% isolated ownership) | Magnitude: 1141.12
- `packages/cli/src/internal/options.ts` -> **Cristian Velasquez Ramos** (100.0% isolated ownership) | Magnitude: 983.6
- `packages/effect/src/Effect.ts` -> **Michael Arnaldi** (100.0% isolated ownership) | Magnitude: 675.54

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `packages/effect/src/internal/fiberRuntime.ts` -> **Severity: 0.533** (Bridge: 0.0069 * Flux: 77.6972%)
- `packages/effect/src/internal/stm/core.ts` -> **Severity: 0.201** (Bridge: 0.0021 * Flux: 95.2327%)
- `packages/platform/src/Cookies.ts` -> **Severity: 0.188** (Bridge: 0.0019 * Flux: 99.8768%)
- `packages/effect/src/internal/context.ts` -> **Severity: 0.133** (Bridge: 0.0016 * Flux: 81.4044%)
- `packages/effect/src/Inspectable.ts` -> **Severity: 0.128** (Bridge: 0.0023 * Flux: 55.7637%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/effect/src/Effect.ts` -> **Severity: 19.36** (Embedded: 0.242 * Error Risk: 80.0%)
- `packages/effect/src/Types.ts` -> **Severity: 17.713** (Embedded: 0.2348 * Error Risk: 75.4545%)
- `packages/effect/src/Request.ts` -> **Severity: 16.919** (Embedded: 0.2007 * Error Risk: 84.3121%)
- `packages/effect/src/Context.ts` -> **Severity: 15.681** (Embedded: 0.196 * Error Risk: 80.0%)
- `packages/effect/src/Unify.ts` -> **Severity: 15.482** (Embedded: 0.1935 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `packages/effect/src/Function.ts` -> **Severity: 2281.874** (Blast Radius: 34.047 * Doc Risk: 67.0213%)
- `packages/effect/test/Schema/TestUtils.ts` -> **Severity: 1280.5** (Blast Radius: 12.805 * Doc Risk: 100.0%)
- `packages/effect/src/Schema.ts` -> **Severity: 1157.596** (Blast Radius: 22.848 * Doc Risk: 50.6651%)
- `packages/effect/src/Effect.ts` -> **Severity: 835.705** (Blast Radius: 12.026 * Doc Risk: 69.4915%)
- `packages/effect/src/Pipeable.ts` -> **Severity: 509.55** (Blast Radius: 10.191 * Doc Risk: 50.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 73 literal sites + 8 sites through wrappers = 81
- **`panics_and_aborts`:** 274 literal sites + 1 sites through wrappers = 275

- `absurd` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `packages/effect/src/internal/fiberRuntime.ts`
- `dir` (function, debug_prints, primitive): 1 call sites in 1 files -- `packages/effect/src/internal/defaultServices/console.ts`
- `error` (function, debug_prints, primitive): 1 call sites in 1 files -- `packages/effect/src/internal/defaultServices/console.ts`
- `info` (function, debug_prints, primitive): 1 call sites in 1 files -- `packages/effect/src/internal/defaultServices/console.ts`
- `log` (function, debug_prints, primitive): 1 call sites in 1 files -- `packages/effect/src/internal/defaultServices/console.ts`
- `table` (function, debug_prints, primitive): 1 call sites in 1 files -- `packages/effect/src/internal/defaultServices/console.ts`
- `time` (function, debug_prints, primitive): 1 call sites in 1 files -- `packages/effect/src/internal/defaultServices/console.ts`
- `trace` (function, debug_prints, primitive): 1 call sites in 1 files -- `packages/effect/src/internal/defaultServices/console.ts`
- `warn` (function, debug_prints, primitive): 1 call sites in 1 files -- `packages/effect/src/internal/defaultServices/console.ts`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 53705 call pairs -- scoped 27.9%, unique 0.0%, ambiguous 24.7%, external 47.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 53581 | 27.9% | 0.0% | 24.7% | 47.4% |
| javascript | 72 | 8.3% | 0.0% | 22.2% | 69.4% |
| shell | 44 | 11.4% | 0.0% | 0.0% | 88.6% |
| html | 8 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 954 source files by call graph, 0 headers by include count, 1172 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/effect/src/Schema.ts` | 156 (+233 possible) | 21 | 99 |
| `packages/effect/src/Pipeable.ts` | 97 | 136 | 0 |
| `packages/effect/src/Duration.ts` | 59 (+13 possible) | 25 | 5 |
| `packages/effect/src/internal/fiberRuntime.ts` | 57 (+59 possible) | 67 | 108 |
| `packages/effect/src/TestClock.ts` | 56 (+44 possible) | 8 | 10 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @effect/vitest | 667 | 1050 | 0 |
| @effect/platform | 240 | 490 | 0 |
| tstyche | 62 | 62 | 0 |
| @effect/sql | 54 | 126 | 0 |
| @effect/platform-node | 46 | 49 | 0 |
| @effect/experimental | 45 | 54 | 0 |
| @effect/typeclass | 43 | 115 | 0 |
| @effect/rpc | 40 | 83 | 0 |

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
