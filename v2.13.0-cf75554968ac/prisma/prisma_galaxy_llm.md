# ARCHITECTURAL_BRIEF: prisma
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/prisma/prisma.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 3716 analyzed artifact(s), 193763 LOC.
- **Load-bearing artifact:** `packages/client/tests/functional/_utils/providers.ts` -- 346 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `packages/internals/src/index.ts` -- pulls in 74 dependencies, the widest assembly point in the scan.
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
| Total Artifacts | 4622 |
| Analyzed Artifacts (Scanned) | 3716 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 906 |
| Total LOC | 193763 |
| Volatility Index | 0.002 |
| % Scanned of codebase = | 80.4% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.7974 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.254 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 2.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 5.5411 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 339 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 2713 | 185155 | 73.0% |
| JSON | 236 | 1735 | 6.4% |
| PLAINTEXT | 189 | 8 | 5.1% |
| SQLITE | 177 | 536 | 4.8% |
| MARKDOWN | 159 | 0 | 4.3% |
| JAVASCRIPT | 121 | 2013 | 3.3% |
| YAML | 63 | 3751 | 1.7% |
| POSTGRESQL | 41 | 418 | 1.1% |
| SHELL | 6 | 81 | 0.2% |
| BATCH | 6 | 12 | 0.2% |
| DOCKERFILE | 4 | 48 | 0.1% |
| POWERSHELL | 1 | 6 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 3708 |
| unknown | unknown | 8 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 44%, Declarative / Non-Code 26%, Callbacks & Closures Files 7%, Parameter Forwarders Files 5%, Large Core Modules (3) 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 3368 | 90.6% |
| Unknown | 8 | 0.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 340 | 9.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 906*

**Composition by Extension & Reason:**
- `.prisma`: 381x Unsupported Format (.prisma), 127x Excluded (Unsupported Extension: '.prisma')
- `no_extension`: 142x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 19x Unsupported Format (.undeterminable), 1x Excluded (ignored directory: debug)
- `.db`: 70x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Binary Format Detected), 1x Excluded (Unsupported Extension: '.db')
- `.yaml`: 4x Zero-Density Threshold (LOC: 527, Signals: 0), 3x Zero-Density Threshold (LOC: 435, Signals: 0), 2x Excluded (Static Asset Blob without Intent: 1072 LOC)
- `.snap`: 24x Unsupported Format (.snap), 8x Excluded (Unsupported Extension: '.snap'), 1x Excluded (Machine-Generated Source Code Signature: 1081 LOC)
- `.toml`: 18x Unsupported Format (.toml), 4x Excluded (Unsupported Extension: '.toml')
- `.md`: 10x Excluded (ignored directory: docs), 1x Excluded (ignored directory: debug)
- `.ts`: 8x Excluded (ignored directory: debug), 2x Excluded (Saturation: Line 22 exceeds 500 chars), 1x Excluded (Machine-Generated Source Code Signature: 23 LOC)
- `.yml`: 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 3x Excluded (ignored directory: debug), 2x Excluded (ignored directory: node_modules), 1x Excluded (ignored directory: .vscode)
- `.png`: 3x Excluded (Explicitly Denied Extension: '.png')
- `.sql`: 1x Excluded (Static Asset Blob without Intent: 1032 LOC), 1x Excluded (Static Asset Blob without Intent: 1028 LOC), 1x Excluded (Static Asset Blob without Intent: 1026 LOC)
- `.lock`: 2x Unsupported Format (.lock)
- `.1c`: 2x Unsupported Format (.1c)
- `.so`: 2x Excluded (Explicitly Denied Extension: '.so')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 9.2 | 5.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 13.7 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 1.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 1.8 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 15.4 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 24.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 8.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 94.2 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 11.5 | 0.6 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 61.8 | 1.7 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 29.9 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 789 | 244 | 0 | `packages/client/src/__tests__/buffer-small.test.ts` |
| cleanup | 96 | 49 | 0 | `packages/adapter-pg/src/__tests__/pg.test.ts` |
| guards | 3963 | 689 | 2 | `packages/adapter-mariadb/src/mariadb.ts` |
| danger | 2162 | 544 | 1 | `packages/client/src/__tests__/buffer-small.test.ts` |
| concurrency | 13302 | 955 | 9 | `packages/client/tests/functional/interactive-transactions/tests.ts` |
| connectivity | 4803 | 1948 | 3 | `packages/internals/src/index.ts` |
| io | 1186 | 181 | 0 | `packages/cli/src/__tests__/Init.vitest.ts` |
| crypto | 20 | 20 | 0 | `helpers/compile/plugins/fill-plugin/fillPlugin.ts` |
| ipc | 18 | 8 | 0 | `packages/client/tests/functional/_utils/setupTestSuiteMatrix.ts` |
| time | 335 | 121 | 0 | `packages/cli/src/bootstrap/Bootstrap.ts` |
| serialization | 333 | 139 | 0 | `packages/sqlcommenter-query-insights/src/parameterize/tests/security.test.ts` |
| regex | 848 | 238 | 0 | `packages/internals/src/highlight/prism.ts` |
| events | 188 | 51 | 0 | `packages/migrate/src/SchemaEngineCLI.ts` |
| tests | 12524 | 645 | 6 | `packages/client/src/__tests__/buffer-small.test.ts` |
| docs | 1775 | 532 | 1 | `.github/workflows/test-template.yml` |
| debt | 1216 | 379 | 1 | `scripts/ci/publish.ts` |
| mutation | 20276 | 1932 | 13 | `packages/client/src/__tests__/buffer-small.test.ts` |
| dead_code | 442 | 221 | 0 | `packages/migrate/src/__tests__/__helpers__/captureStdout.ts` |
| credential | 29 | 17 | 0 | `.github/workflows/scripts/setup-mysql.sh` |
| threat | 17 | 7 | 0 | `packages/client/src/__tests__/buffer-small.test.ts` |
| ml_ai | 217 | 45 | 0 | `packages/client/src/__tests__/benchmarks/query-performance/seed-data.ts` |
| ui | 9 | 3 | 0 | `packages/client/tests/functional/fluent-api/tests.ts` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `packages/cli/src/__tests__/Init.vitest.ts` (Hits: 114)
- `packages/migrate/src/__tests__/DbExecute.test.ts` (Hits: 100)
- `packages/config/src/__tests__/loadConfigFromFile.test.ts` (Hits: 76)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **providers.ts** (`packages/client/tests/functional/_utils/providers.ts`) — 346 inbound connections
2. **index.ts** (`packages/config/src/index.ts`) — 266 inbound connections
3. **defineConfig.ts** (`packages/config/src/defineConfig.ts`) — 239 inbound connections
4. **defineMatrix.ts** (`packages/client/tests/functional/_utils/defineMatrix.ts`) — 219 inbound connections
5. **idForProvider.ts** (`packages/client/tests/functional/_utils/idForProvider.ts`) — 184 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.ts** (`packages/internals/src/index.ts`) — 74 outbound dependencies
2. **getPrismaClient.ts** (`packages/client/src/runtime/getPrismaClient.ts`) — 43 outbound dependencies
3. **index.ts** (`packages/ts-builders/src/index.ts`) — 37 outbound dependencies
4. **bin.ts** (`packages/cli/src/bin.ts`) — 32 outbound dependencies
5. **Studio.ts** (`packages/cli/src/Studio.ts`) — 27 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `writeUIntLE` **(Many-Argument Workhorses)** (@ `helpers/compile/plugins/fill-plugin/fillers/buffer-small.ts`) -> Impact: **232.2** | LOC: 443
- `run` **(Many-Argument Workhorses)** (@ `packages/cli/src/bootstrap/Bootstrap.ts`) -> Impact: **220.7** | LOC: 392
- `getPrismaClient` **(Many-Argument Workhorses)** (@ `packages/client/src/runtime/getPrismaClient.ts`) -> Impact: **178.4** | LOC: 767
- `parse` **(Many-Argument Workhorses)** (@ `packages/cli/src/Init.ts`) -> Impact: **149.1** | LOC: 418
- `mapValue` **(Many-Argument Workhorses)** (@ `packages/client-engine-runtime/src/interpreter/data-mapper.ts`) -> Impact: **146.5** | LOC: 157
- `mapDriverError` **(Compute Cores)** (@ `packages/adapter-mssql/src/errors.ts`) -> Impact: **135.8** | LOC: 170
- `parse` **(Many-Argument Workhorses)** (@ `packages/cli/src/Generate.ts`) -> Impact: **111.5** | LOC: 229
- `interpretNode` **(Many-Argument Workhorses)** (@ `packages/client-engine-runtime/src/interpreter/query-interpreter.ts`) -> Impact: **107.0** | LOC: 235
- `shouldSkipSuiteConfig` **(Many-Argument Workhorses)** (@ `packages/client/tests/functional/_utils/getTestSuitePlan.ts`) -> Impact: **106.0** | LOC: 111
- `matchGrammar` **(Many-Argument Workhorses)** (@ `packages/client/src/runtime/highlight/prism.ts`) -> Impact: **102.3** | LOC: 122

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `__monolith__` | 18 | 5165.08 | 0.28% | 0.0% |
| `packages/config/src/__tests__/fixtures/loadConfigFromFile/env-load-esm` | 2 | 5000.03 | 9.41% | 0.0% |
| `packages/config/src/__tests__/fixtures/loadConfigFromFile/env-load-cjs` | 2 | 5000.01 | 1.79% | 0.0% |
| `packages/client/fixtures/mongo/prisma` | 1 | 5000.0 | 0.0% | 0.0% |
| `packages/client/src/__tests__/integration/happy/browser/prisma` | 1 | 5000.0 | 0.0% | 0.0% |
| `packages/internals/src/__tests__/__fixtures__/dotenv` | 1 | 5000.0 | 0.0% | 0.0% |
| `packages/migrate/src/__tests__/fixtures/schema-only-cockroachdb/prisma` | 1 | 5000.0 | 0.0% | 0.0% |
| `packages/migrate/src/__tests__/fixtures/schema-only-postgresql/prisma` | 1 | 5000.0 | 0.0% | 0.0% |
| `packages/migrate/src/__tests__` | 20 | 3834.26 | 7.97% | 0.0% |
| `packages/client/tests/functional/composites/object` | 14 | 3052.81 | 8.7% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `packages/driver-adapter-utils/src/mock.ts` -> **100.0%** Exposure
- `packages/type-benchmark-tests/basic/client-options.bench.ts` -> **100.0%** Exposure
- `packages/type-benchmark-tests/lots-of-relations/client-options.bench.ts` -> **100.0%** Exposure
- `packages/ts-builders/src/Import.ts` -> **99.9636%** Exposure
- `packages/migrate/src/__tests__/__helpers__/captureStdout.ts` -> **99.9447%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `.github/workflows/scripts/detect-jobs-to-run.js` -> **100.0%** Exposure
- `packages/client/src/utils/compilerWorker.js` -> **100.0%** Exposure
- `helpers/blaze/concat.ts` -> **100.0%** Exposure
- `helpers/blaze/map.ts` -> **100.0%** Exposure
- `helpers/blaze/range.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `packages/type-benchmark-tests/lots-of-relations/client-options.bench.ts` -> **0** Orphaned Functions | **25** Duplicates
- `packages/client/src/runtime/core/compositeProxy/createCompositeProxy.test.ts` -> **1** Orphaned Functions | **19** Duplicates
- `packages/client/tests/functional/extensions/query.ts` -> **1** Orphaned Functions | **17** Duplicates
- `packages/client/tests/functional/extensions/model.ts` -> **1** Orphaned Functions | **16** Duplicates
- `packages/client/tests/functional/extensions/defineExtension.ts` -> **0** Orphaned Functions | **16** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `packages/adapter-mariadb/src/credentials.test.ts` -> **99.9995%** Exposure
- `packages/migrate/src/__tests__/fixtures/sqlite-d1/prisma.config.ts` -> **99.9954%** Exposure
- `packages/sqlcommenter-query-insights/src/parameterize/tests/security.test.ts` -> **23.958%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `24` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3235` packages imported that bypass the dependency whitelist.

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/client/fixtures/mongo/prisma/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/client/src/__tests__/integration/happy/browser/prisma/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/config/src/__tests__/fixtures/loadConfigFromFile/env-load-cjs/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/config/src/__tests__/fixtures/loadConfigFromFile/env-load-esm/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/internals/src/__tests__/__fixtures__/dotenv/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/migrate/src/__tests__/fixtures/schema-only-cockroachdb/prisma/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/migrate/src/__tests__/fixtures/schema-only-postgresql/prisma/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/client/tests/functional/fluent-api/tests.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.661)
- **Top Global Matches:** file_cluster_10: 5.661, file_cluster_0: 6.257, file_cluster_2: 7.106
- **Magnitude:** 2584.51 | **LOC:** 764 | **CtrlFlow:** 5.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.117; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (40.1%), Complexity Load (formerly Cognitive Load) (26.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Async & Concurrency (weighted view):* 90
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 112`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 26`
* *Risk/State:* State Mutation `state_mutation: 2`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 70`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 1`, Test Assertions `test: 74`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` _matrix, client, faker, expect-type
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/client/tests/functional/logging/tests.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.284)
- **Top Global Matches:** file_cluster_10: 5.284, file_cluster_2: 7.065, file_cluster_0: 7.398
- **Magnitude:** 2466.8 | **LOC:** 272 | **CtrlFlow:** 25.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.117; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (48.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 24 instances
* *Async & Concurrency (weighted view):* 41
* *State Mutation (weighted view):* 74
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 26`
* *Architecture:* Async & Concurrency `concurrency: 21`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Test Assertions `test: 42`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` providers, types, _matrix, client, faker
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/client/tests/functional/0-legacy-ports/query-raw/tests.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.052)
- **Top Global Matches:** file_cluster_7: 6.052, file_cluster_12: 6.26, file_cluster_10: 8.362
- **Magnitude:** 1279.91 | **LOC:** 307 | **CtrlFlow:** 8.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.117; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (58.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 13 instances
* *Async & Concurrency (weighted view):* 109
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 16`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Async & Concurrency `concurrency: 29`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` providers, _matrix, client, copycat
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/migrate/src/__tests__/MigrateDiff.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.17)
- **Top Global Matches:** file_cluster_10: 5.17, file_cluster_2: 7.217, file_cluster_12: 7.619
- **Magnitude:** 1145.02 | **LOC:** 927 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.117; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (41.5%), Complexity Load (formerly Cognitive Load) (16.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 177`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 39`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`
* *Architecture:* File & Network I/O `io: 9`, Async & Concurrency `concurrency: 141`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Test Assertions `test: 125`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` MigrateDiff, setupCockroach, setupMSSQL, setupMysql, setupPostgres, conditionalTests, context, promises...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/client/src/__tests__/buffer-small.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.147)
- **Top Global Matches:** file_cluster_12: 8.147, file_cluster_10: 9.367, file_cluster_15: 10.458
- **Magnitude:** 946.94 | **LOC:** 6236 | **CtrlFlow:** 2.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.117; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.8%), Guard Balance (formerly Safety Score) (53.2%), Complexity Load (formerly Cognitive Load) (13.9%), Dead Code Surface (formerly Dead Code) (7.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `writeToFill` **(Many-Argument Workhorses)** (Impact: 35.4)
    * *Intent:* // This is mostly accurate. Except write() won't write partial bytes to the // string while fill() b...
  * `testBufs` **(Many-Argument Workhorses)** (Impact: 9.4)
  * `receiver` **(Compute Cores)** (Impact: 5.3)
    * *Intent:* // eslint-disable-next-line no-inner-declarations
  * `deepStrictEqualValues` **(State Mutators)** (Impact: 3.7)
    * *Intent:* // Buffer
  * `countBits` **(Compute Cores)** (Impact: 3.2)
    * *Intent:* // Finally, give it a really long input to trigger fallback from BMH to // regular BOYER-MOORE (whic...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 194 instances
* *State Mutation (weighted view):* 781
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 120`, Structural Keywords (return/def/void/export) `structural_boundaries: 662`, Calls & Signatures With Arguments `args: 662`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 105`, State Mutation `state_mutation: 393`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 3`, Test Assertions `test: 803`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` buffer-small, assert, buffer, crypto
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `helpers/compile/plugins/fill-plugin/fillers/buffer-small.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.711)
- **Top Global Matches:** file_cluster_4: 7.711, file_cluster_12: 9.572, file_cluster_15: 11.456
- **Magnitude:** 830.32 | **LOC:** 707 | **CtrlFlow:** 23.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.217; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.2%), Guard Balance (formerly Safety Score) (65.5%), Connectivity (formerly Api Exposure) (52.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `writeUIntLE` **(Many-Argument Workhorses)** (Impact: 232.2)
  * `indexOf` **(Many-Argument Workhorses)** (Impact: 46.1)
  * `toString` **(Compute Cores)** (Impact: 39.7)
  * `write` **(Defensive Guards)** (Impact: 29.9)
  * `stringToBuffer` **(Compute Cores)** (Impact: 29.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 59 instances
* *State Mutation (weighted view):* 183
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 97`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 141`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 65`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.217
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000267
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/client/tests/functional/0-legacy-ports/batch-find-unique/tests.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.429)
- **Top Global Matches:** file_cluster_10: 4.429, file_cluster_2: 5.303, file_cluster_13: 6.222
- **Magnitude:** 750.02 | **LOC:** 175 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.117; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (64.3%), Guard Balance (formerly Safety Score) (48.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 32
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 12`, Imports & Includes `import: 7`
* *Defense:* Test Assertions `test: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` providers, waitFor, types, _matrix, client, internals, copycat
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/client/tests/functional/0-legacy-ports/execute-raw/tests.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 3.931)
- **Top Global Matches:** file_cluster_10: 3.931, file_cluster_2: 5.269, file_cluster_13: 6.416
- **Magnitude:** 748.96 | **LOC:** 240 | **CtrlFlow:** 5.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.117; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (54.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 21 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 132
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 16`
* *Architecture:* Async & Concurrency `concurrency: 27`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` providers, _matrix, client, copycat
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/client/tests/functional/issues/11233/tests.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.398)
- **Top Global Matches:** file_cluster_12: 6.398, file_cluster_7: 7.488, file_cluster_10: 7.928
- **Magnitude:** 742.8 | **LOC:** 109 | **CtrlFlow:** 35.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.117; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (47.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 4`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Async & Concurrency `concurrency: 4`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` providers, _matrix, client
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/client/tests/functional/composites/object/upsert-update.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.772)
- **Top Global Matches:** file_cluster_12: 5.772, file_cluster_7: 6.597, file_cluster_10: 7.352
- **Magnitude:** 682.34 | **LOC:** 644 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.117; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (97.9%), Guard Balance (formerly Safety Score) (50.7%), Complexity Load (formerly Cognitive Load) (12.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Async & Concurrency (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 35`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 2`, Test Assertions `test: 34`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` _matrix, client, faker
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/client/tests/functional/composites/object/update.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.853)
- **Top Global Matches:** file_cluster_12: 5.853, file_cluster_7: 6.317, file_cluster_10: 7.697
- **Magnitude:** 680.94 | **LOC:** 569 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.117; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.0%), Guard Balance (formerly Safety Score) (50.8%), Complexity Load (formerly Cognitive Load) (14.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Async & Concurrency (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 35`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 34`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` _matrix, client, faker
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/client/tests/functional/composites/object/updateMany.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 3.922)
- **Top Global Matches:** file_cluster_10: 3.922, file_cluster_2: 5.349, file_cluster_13: 6.504
- **Magnitude:** 676.34 | **LOC:** 339 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.117; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (44.7%), Complexity Load (formerly Cognitive Load) (29.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Async & Concurrency (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 14`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 35`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 34`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` _matrix, client, faker
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/client/tests/functional/extensions/query.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.861)
- **Top Global Matches:** file_cluster_0: 8.861, file_cluster_5: 9.456, file_cluster_12: 9.572
- **Magnitude:** 647.86 | **LOC:** 2098 | **CtrlFlow:** 7.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.117; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (66.8%), Guard Balance (formerly Safety Score) (48.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `$allOperations` **(Generic / Templated Code)** (Impact: 64.1)
  * `$allOperations` **(Generic / Templated Code)** (Impact: 40.1)
  * `findFirst` **(Defensive Guards)** (Impact: 8.0)
  * `$allOperations` **(Defensive Guards)** (Impact: 8.0)
  * `findMany` **(Defensive Guards)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 16 instances
* *Async & Concurrency (weighted view):* 245
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 94`, Structural Keywords (return/def/void/export) `structural_boundaries: 407`, Calls & Signatures With Arguments `args: 143`, Function Declarations `func_start: 113`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 22`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 17`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 235`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 1`, Test Assertions `test: 120`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` providers, wait, waitFor, types, _matrix, client, internals, crypto...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scripts/ci/publish.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.005)
- **Top Global Matches:** file_cluster_4: 8.005, file_cluster_12: 9.139, file_cluster_15: 9.83
- **Magnitude:** 638.62 | **LOC:** 982 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.117; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (97.6%), Complexity Load (formerly Cognitive Load) (76.9%), Debt Markers (formerly Tech Debt) (74.4%)
- **Documentation Coverage:** 82.6087% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `publishPackages` **(Many-Argument Workhorses)** (Impact: 50.9)
  * `publish` **(I/O & Config Routines)** (Impact: 50.8)
    * *Intent:* // TODO: name this to main
  * `run` **(Many-Argument Workhorses)** (Impact: 14.7)
    * *Intent:* /** * Runs a command and pipes the stdout & stderr to the current process. * @param cwd cwd for runn...
  * `getCurrentPatchForPatchVersions` **(Callbacks & Closures)** (Impact: 14.2)
    * *Intent:* // This function gets the current "patchMajorMinor" (major and minor of the patch branch), // then r...
  * `getAllVersionsPublishedFor` **(Compute Cores)** (Impact: 14.0)
    * *Intent:* /** * @param pkgs * @param channel * @param prefix * @returns All versions published on npm for a gi...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 36 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 192
* *State Mutation (weighted view):* 112
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 179`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 40`, TODO / Stub Markers `planned_debt: 15`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 97`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` package.json, slugify, webhook, arg, batching-toposort, execa, globby, colors...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/client/src/runtime/getPrismaClient.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.211)
- **Top Global Matches:** file_cluster_4: 8.211, file_cluster_12: 10.332, file_cluster_5: 11.573
- **Magnitude:** 633.1 | **LOC:** 1070 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **43**; blast radius 1.676; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (97.7%), Mutation Surface (formerly State Flux) (95.1%), Connectivity (formerly Api Exposure) (72.7%), Guard Balance (formerly Safety Score) (53.4%)
- **Documentation Coverage:** 52.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getPrismaClient` **(Many-Argument Workhorses)** (Impact: 178.4)
  * `constructor` **(Defensive Guards)** (Impact: 60.4)
  * `_transactionWithCallback` **(Defensive Guards)** (Impact: 32.6)
    * *Intent:* /** * Perform a long-running transaction * @param callback * @param options * @returns */
  * `$transaction` **(Defensive Guards)** (Impact: 19.0)
    * *Intent:* /** * Execute queries within a transaction * @param input a callback or a query list * @param option...
  * `_request` **(Compute Cores)** (Impact: 15.2)
    * *Intent:* /** * Runs the middlewares over params before executing a request * @param internalParams * @returns...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 30 instances
* *Async & Concurrency (weighted view):* 60
* *State Mutation (weighted view):* 101
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 122`, Structural Keywords (return/def/void/export) `structural_boundaries: 196`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 41`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 20`, Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 47`, Documentation Blocks `doc: 32`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.676
  * `Betweenness (structural):` 0.014219 | `Closeness (structural):` 0.066192
  * `Imports (Out-Degree: 47):` , QueryMiddlewareParams, RequestHandler, compositeProxy, engines, Engine, Events, Transaction...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `packages/cli/src/bootstrap/Bootstrap.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.018)
- **Top Global Matches:** file_cluster_4: 6.018, file_cluster_6: 10.333, file_cluster_16: 11.66
- **Magnitude:** 629.82 | **LOC:** 630 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **19**; blast radius 0.172; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.8%), Complexity Load (formerly Cognitive Load) (95.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Many-Argument Workhorses)** (Impact: 220.7)
  * `parse` **(Many-Argument Workhorses)** (Impact: 26.6)
  * `runInit` **(Many-Argument Workhorses)** (Impact: 19.0)
  * `scaffoldTemplate` **(Stateful Encapsulated Methods)** (Impact: 11.5)
  * `manualInstallAndReturn` **(Defensive Guards)** (Impact: 5.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 30 instances
* *Amplified Cascading Flux:* 32 instances
* *Async & Concurrency (weighted view):* 207
* *State Mutation (weighted view):* 106
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 89`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 42`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 57`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.172
  * `Betweenness (structural):` 1.3e-05 | `Closeness (structural):` 0.000611
  * `Imports (Out-Degree: 9):` Generate, Init, Link, local-setup, management-api, completion-output, project-state, telemetry...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/client/tests/functional/extended-where/validation.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.448)
- **Top Global Matches:** file_cluster_0: 5.448, file_cluster_10: 6.779, file_cluster_2: 8.126
- **Magnitude:** 607.6 | **LOC:** 99 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.117; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (92.3%), Guard Balance (formerly Safety Score) (48.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Async & Concurrency (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Async & Concurrency `concurrency: 4`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` _matrix, client, expect-type
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `packages/schema-files-loader/src/resolver/CompositeFilesResolver.ts` (TYPESCRIPT) | Magnitude: 37.46 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Async & Concurrency (concurrency: 12), Calls & Signatures With Arguments (args: 5)
- `packages/client/src/runtime/utils/fromEntries.ts` (TYPESCRIPT) | Magnitude: 3.96 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `sandbox/driver-adapters/src/test.ts` (TYPESCRIPT) | Magnitude: 110.08 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 211), Async & Concurrency (concurrency: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 66), Print / Console Output (debug_prints: 20)
- `packages/client/tests/functional/issues/11322/prisma/_schema.ts` (TYPESCRIPT) | Magnitude: 0.82 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Variable Declarations (core_var_decl: 2), snake_case Names (design_snake_case: 2)
- `packages/client/tests/functional/issues/11974/prisma/_schema.ts` (TYPESCRIPT) | Magnitude: 0.82 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Variable Declarations (core_var_decl: 2), snake_case Names (design_snake_case: 2)
- `packages/client/src/runtime/core/compositeProxy/cacheProperties.test.ts` (TYPESCRIPT) | Magnitude: 8.34 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Test Assertions (test: 12), Calls & Signatures With Arguments (args: 9)
- `packages/sqlcommenter-query-insights/src/format/format.test.ts` (TYPESCRIPT) | Magnitude: 18.44 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 295), Test Assertions (test: 60), Variable Declarations (core_var_decl: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 51)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `packages/client/src/runtime/utils/createErrorMessageWithContext.test.ts` (TYPESCRIPT) | Magnitude: 13.36 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 314), Test Assertions (test: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Calls & Signatures With Arguments (args: 27)
- `packages/client/tests/functional/issues/12862-errors-are-obfuscated-by-interactive-transactions/tests.ts` (TYPESCRIPT) | Magnitude: 13.68 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Async & Concurrency (concurrency: 11), Calls & Signatures With Arguments (args: 6)
- `packages/client/src/runtime/utils/CallSite.ts` (TYPESCRIPT) | Magnitude: 36.26 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Short-Circuit Boolean Operators (short_circuit: 11), Branches & Conditionals (branch: 7)
- `.github/workflows/test-template.yml` (YAML) | Magnitude: 197.6 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1010), Calls & Signatures With Arguments (args: 156), Structural Keywords (return/def/void/export) (structural_boundaries: 107), Function Declarations (func_start: 86)
- `sandbox/driver-adapters/src/planetscale.ts` (TYPESCRIPT) | Magnitude: 3.62 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 2), Async & Concurrency (concurrency: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `packages/adapter-neon/src/__tests__/neon.test.ts` (TYPESCRIPT) | Magnitude: 108.75 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Async & Concurrency (concurrency: 16), Variable Declarations (core_var_decl: 16)
- `packages/client/src/__tests__/integration/errors/connection-limit-mysql/test.ts` (TYPESCRIPT) | Magnitude: 30.4 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Async & Concurrency (concurrency: 6), Calls & Signatures With Arguments (args: 5)
- `packages/client/src/__tests__/integration/errors/referentialActions-onDelete-default-foreign-key-error-postgresql/test.ts` (TYPESCRIPT) | Magnitude: 109.52 | Delta: **0.134** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Async & Concurrency (concurrency: 13), Imports & Includes (import: 5)
- `packages/client/tests/functional/too-many-instances-of-prisma-client/tests.ts` (TYPESCRIPT) | Magnitude: 20.18 | Delta: **0.136** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 5), Closures & Lambdas (closures: 5)
- `packages/cli/src/utils/nps/status.ts` (TYPESCRIPT) | Magnitude: 18.96 | Delta: **0.158** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Async & Concurrency (concurrency: 5), Variable Declarations (core_var_decl: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `packages/query-plan-executor/src/log/facade.ts` (TYPESCRIPT) | Magnitude: 23.34 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Branches & Conditionals (branch: 5), Calls & Signatures With Arguments (args: 5), Function Declarations (func_start: 5)
- `packages/client/src/runtime/core/engines/accelerate/errors/invalid-datasource-error.ts` (TYPESCRIPT) | Magnitude: 7.16 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Public / Exported Surface (api: 5), Space Indentation (indent_spaces: 5), Imports & Includes (import: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `packages/migrate/src/__tests__/fixtures/introspection/mysql/setup.sql` (SQLITE) | Magnitude: 0.01 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 6), Class / Struct Declarations (class_start: 3), Defensive Checks (assert/try/guards) (safety: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `packages/migrate/src/bin.ts` (TYPESCRIPT) | Magnitude: 19.8 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Imports & Includes (import: 21), Branches & Conditionals (branch: 10)
- `packages/cli/src/Version.ts` (TYPESCRIPT) | Magnitude: 51.86 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Variable Declarations (core_var_decl: 11), Async & Concurrency (concurrency: 9)
- `packages/client-generator-js/src/TSClient/Output.ts` (TYPESCRIPT) | Magnitude: 80.76 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Branches & Conditionals (branch: 21), Variable Declarations (core_var_decl: 18)
- `packages/client/tests/functional/_utils/tests/waitFor.ts` (TYPESCRIPT) | Magnitude: 21.94 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Async & Concurrency (concurrency: 4), Variable Declarations (core_var_decl: 4)
- `packages/client-generator-ts/src/runtime-targets.ts` (TYPESCRIPT) | Magnitude: 23.12 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Branches & Conditionals (branch: 10), Public / Exported Surface (api: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `packages/client/src/runtime/core/errorRendering/ArrayValue.ts` (TYPESCRIPT) | Magnitude: 22.62 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Calls & Signatures With Arguments (args: 10), Function Declarations (func_start: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `packages/client/src/runtime/core/types/index.ts` (TYPESCRIPT) | Magnitude: 22.24 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Public / Exported Surface (api: 7), Imports & Includes (import: 7), Documentation Blocks (doc: 2)
- `packages/client-runtime-utils/src/errors/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `packages/internals/src/built-in-provider.ts` (TYPESCRIPT) | Magnitude: 13.08 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Public / Exported Surface (api: 1), Documentation Blocks (doc: 1)
- `packages/ts-builders/src/index.ts` (TYPESCRIPT) | Magnitude: 52.74 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 37), Public / Exported Surface (api: 37), Imports & Includes (import: 37)
- `packages/internals/src/index.ts` (TYPESCRIPT) | Magnitude: 96.28 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 94), Public / Exported Surface (api: 79), Imports & Includes (import: 79), Space Indentation (indent_spaces: 29)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `packages/client-engine-runtime/src/events.ts` (TYPESCRIPT) | Magnitude: 14.12 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 1), Immutability (const/readonly/final) (immutability_locks: 1)
- `scripts/check-engines-override.ts` (TYPESCRIPT) | Magnitude: 11.98 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Branches & Conditionals (branch: 4), Variable Declarations (core_var_decl: 3), camelCase Names (design_camel_case: 3)
- `packages/client/tests/functional/optimistic-concurrency-control/prisma/_schema.ts` (TYPESCRIPT) | Magnitude: 0.82 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Variable Declarations (core_var_decl: 3), snake_case Names (design_snake_case: 3)
- `packages/client/tests/functional/0-legacy-ports/optional-relation-filters/prisma/_schema.ts` (TYPESCRIPT) | Magnitude: 0.82 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Imports & Includes (import: 2), Variable Declarations (core_var_decl: 2)
- `packages/client/tests/functional/issues/17030-args-type-conflict/prisma/_schema.ts` (TYPESCRIPT) | Magnitude: 0.82 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Imports & Includes (import: 2), Variable Declarations (core_var_decl: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `packages/client/tests/functional/composites/object/create.ts` (TYPESCRIPT) | Magnitude: 202.55 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 158), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Test Assertions (test: 12), Async & Concurrency (concurrency: 12)
- `packages/cli/src/utils/simpleDebounce.ts` (TYPESCRIPT) | Magnitude: 36.44 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 6), Calls & Signatures With Arguments (args: 4)
- `packages/client/tests/e2e/connection-limit-reached/tests/main.ts` (TYPESCRIPT) | Magnitude: 56.8 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Async & Concurrency (concurrency: 5), Variable Declarations (core_var_decl: 4)
- `packages/internals/src/panic.ts` (TYPESCRIPT) | Magnitude: 39.3 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Public / Exported Surface (api: 12), Variable Declarations (core_var_decl: 10)
- `packages/adapter-mariadb/src/mariadb.test.ts` (TYPESCRIPT) | Magnitude: 92.05 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Calls & Signatures With Arguments (args: 14), Closures & Lambdas (closures: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `packages/internals/src/__tests__/getSchema.test.ts` (TYPESCRIPT) | Magnitude: 53.2 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Async & Concurrency (concurrency: 18), Test Assertions (test: 16)
- `packages/client-generator-ts/tests/utils/buildGetWasmModule.test.ts` (TYPESCRIPT) | Magnitude: 13.28 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 14), Calls & Signatures With Arguments (args: 6)
- `packages/schema-files-loader/src/loadSchemaFiles.ts` (TYPESCRIPT) | Magnitude: 32.92 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Async & Concurrency (concurrency: 12), Variable Declarations (core_var_decl: 10)
- `packages/client/tests/functional/invalid-env-value/tests.ts` (TYPESCRIPT) | Magnitude: 18.24 | Delta: **0.131** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Branches & Conditionals (branch: 8), Calls & Signatures With Arguments (args: 7)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `packages/client-engine-runtime/src/interpreter/render-query.ts` -> Churn: **50.4%** | Cog Load: 56.4111% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `packages/cli/src/bootstrap/Bootstrap.ts` -> **Kristof Siket** (100.0% isolated ownership) | Magnitude: 629.82
- `packages/client/src/__tests__/benchmarks/query-performance/query-performance.bench.ts` -> **Oleksii Orlenko** (100.0% isolated ownership) | Magnitude: 545.4
- `packages/migrate/src/__tests__/DbPush.test.ts` -> **Alberto Schiabel** (100.0% isolated ownership) | Magnitude: 543.38
- `packages/client/tests/functional/interactive-transactions/tests.ts` -> **Lucian Buzzo** (100.0% isolated ownership) | Magnitude: 483.64
- `packages/client-engine-runtime/src/interpreter/query-interpreter.ts` -> **jacek-prisma** (100.0% isolated ownership) | Magnitude: 427.04

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `packages/client/src/runtime/getPrismaClient.ts` -> **Severity: 1.352** (Bridge: 0.0142 * Flux: 95.116%)
- `packages/client-generator-js/src/generateClient.ts` -> **Severity: 0.278** (Bridge: 0.0028 * Flux: 98.504%)
- `packages/client/src/runtime/core/engines/client/ClientEngine.ts` -> **Severity: 0.207** (Bridge: 0.0023 * Flux: 91.2721%)
- `packages/client/src/utils/getTestClient.ts` -> **Severity: 0.118** (Bridge: 0.0025 * Flux: 47.0906%)
- `packages/client-generator-js/src/TSClient/TSClient.ts` -> **Severity: 0.116** (Bridge: 0.0021 * Flux: 55.1985%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/internals/src/logger.ts` -> **Severity: 5.868** (Embedded: 0.0734 * Error Risk: 80.0%)
- `packages/config/src/defineConfig.ts` -> **Severity: 5.212** (Embedded: 0.0915 * Error Risk: 56.9623%)
- `packages/internals/src/highlight/highlight.ts` -> **Severity: 5.103** (Embedded: 0.0729 * Error Risk: 70.0%)
- `packages/internals/src/convertCredentials.ts` -> **Severity: 4.972** (Embedded: 0.0735 * Error Risk: 67.6484%)
- `packages/internals/src/utils/drawBox.ts` -> **Severity: 4.704** (Embedded: 0.0726 * Error Risk: 64.8194%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `packages/client/tests/functional/_utils/providers.ts` -> **Severity: 4368.0** (Blast Radius: 43.68 * Doc Risk: 100.0%)
- `packages/config/src/PrismaConfig.ts` -> **Severity: 1123.599** (Blast Radius: 25.281 * Doc Risk: 44.4444%)
- `packages/client/tests/functional/_utils/idForProvider.ts` -> **Severity: 925.1** (Blast Radius: 9.251 * Doc Risk: 100.0%)
- `packages/client/tests/e2e/_utils/executeSteps.ts` -> **Severity: 792.2** (Blast Radius: 7.922 * Doc Risk: 100.0%)
- `packages/client/tests/functional/_utils/defineMatrix.ts` -> **Severity: 717.075** (Blast Radius: 28.683 * Doc Risk: 25.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 612 literal sites + 9 sites through wrappers = 621
- **`panics_and_aborts`:** 779 literal sites + 11 sites through wrappers = 790

- `onGenericD1HttpError` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `packages/adapter-d1/src/d1-http.ts`
- `bufferPolyfillDoesNotImplement` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `helpers/compile/plugins/fill-plugin/fillers/buffer-small.ts`
- `onError` (function, debug_prints, primitive): 2 call sites in 1 files -- `packages/adapter-d1/src/d1-http.ts`
- `onError` (function, debug_prints, primitive): 2 call sites in 1 files -- `packages/adapter-d1/src/d1-worker.ts`
- `onError` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `packages/adapter-d1/src/d1-http.ts`
- `onError` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `packages/adapter-d1/src/d1-worker.ts`
- `$connect` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `packages/client/src/runtime/getPrismaClient.ts`
- `error` (function, debug_prints, primitive): 1 call sites in 1 files -- `packages/internals/src/logger.ts`
- `info` (function, debug_prints, primitive): 1 call sites in 1 files -- `packages/internals/src/logger.ts`
- `log` (function, debug_prints, primitive): 1 call sites in 1 files -- `packages/get-platform/src/logger.ts`
- `log` (function, debug_prints, primitive): 1 call sites in 1 files -- `packages/internals/src/logger.ts`
- `one` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `sandbox/driver-adapters/src/test.ts`
*(+1 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 24490 call pairs -- scoped 29.6%, unique 0.0%, ambiguous 17.3%, external 53.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 24068 | 29.9% | 0.0% | 17.3% | 52.9% |
| javascript | 397 | 12.3% | 0.0% | 23.4% | 64.2% |
| shell | 24 | 0.0% | 0.0% | 0.0% | 100.0% |
| postgresql | 1 | 100.0% | 0.0% | 0.0% | 0.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1212 source files by call graph, 0 headers by include count, 2504 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/config/src/defineConfig.ts` | 314 | 2 | 3 |
| `helpers/compile/plugins/fill-plugin/fillers/buffer-small.ts` | 202 (+14 possible) | 180 | 290 |
| `packages/client/src/runtime/getPrismaClient.ts` | 133 (+54 possible) | 25 | 27 |
| `packages/config/src/env.ts` | 89 | 0 | 0 |
| `packages/client/src/utils/getTestClient.ts` | 69 | 5 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @prisma/config | 335 | 335 | 0 |
| vitest | 173 | 173 | 0 |
| @prisma/internals | 135 | 136 | 0 |
| @prisma/client | 107 | 123 | 0 |
| zx | 96 | 96 | 0 |
| kleur | 92 | 92 | 0 |
| @prisma/driver-adapter-utils | 67 | 67 | 0 |
| @prisma/dmmf | 66 | 66 | 0 |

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
