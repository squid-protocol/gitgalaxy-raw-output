# ARCHITECTURAL_BRIEF: mikro-orm
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/mikro-orm/mikro-orm.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2035 analyzed artifact(s), 208190 LOC.
- **Load-bearing artifact:** `packages/core/src/MikroORM.ts` -- 1087 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `packages/core/src/EntityManager.ts` -- pulls in 29 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `tests/features/entity-manager/EntityManager.sqlite.test.ts` at magnitude 3641.68 (structural weight, not risk).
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
| Total Artifacts | 2384 |
| Analyzed Artifacts (Scanned) | 2035 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 349 |
| Total LOC | 208190 |
| Volatility Index | 0.018 |
| % Scanned of codebase = | 85.4% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3237 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.083 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 12.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.9986 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 45 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 1557 | 201795 | 76.5% |
| MARKDOWN | 260 | 0 | 12.8% |
| JSON | 71 | 1420 | 3.5% |
| HTML | 36 | 396 | 1.8% |
| JAVASCRIPT | 35 | 2472 | 1.7% |
| XML | 31 | 55 | 1.5% |
| PLAINTEXT | 23 | 0 | 1.1% |
| CSS | 10 | 998 | 0.5% |
| YAML | 8 | 730 | 0.4% |
| SQLITE | 2 | 185 | 0.1% |
| DB2_SQL | 1 | 40 | 0.0% |
| POSTGRESQL | 1 | 99 | 0.0% |

## 4.1 SOURCE ENCODINGS
All 2035 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 34%, Data / Markup / Trivial 24%, State Mutators Files 11%, Large Core Modules (3) 6%, Interface Declarations Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1736 | 85.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 283 | 13.9% |
| Static: Minified & Vendor Opaque Mass | 16 | 0.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 349*

**Composition by Extension & Reason:**
- `.snap`: 175x Excluded (Unsupported Extension: '.snap')
- `.md`: 79x Excluded (ignored directory: docs), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 4853 LOC)
- `no_extension`: 29x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.jpg`: 19x Excluded (Explicitly Denied Extension: '.jpg')
- `.ts`: 15x Unsupported Format (.undeterminable), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 12x Excluded (Explicitly Denied Extension: '.png')
- `.json`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Monolithic Amalgamation: 482724 LOC exceeds the 150000 LOC backstop), 1x Excluded (Monolithic Amalgamation: 935249 LOC exceeds the 150000 LOC backstop)
- `.yml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.lock`: 2x Excluded (Unsupported Extension: '.lock')
- `.patch`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.webp`: 1x Excluded (Explicitly Denied Extension: '.webp')
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 98.6 | 19.9 | 5.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 81.0 | 40.8 | 49.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 1.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.2 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 8.5 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 68.3 | 100.0 | 100.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 8.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 64.6 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.0 | 0.4 | 0.1 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 83.4 | 10.8 | 11.4 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 41.9 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1768 | 241 | 1 | `packages/sql/src/AbstractSqlDriver.ts` |
| cleanup | 1475 | 1092 | 1 | `tests/features/table-per-type-inheritance/table-per-type-inheritance.test.ts` |
| guards | 4372 | 455 | 4 | `packages/sql/src/query/QueryBuilder.ts` |
| danger | 4807 | 528 | 4 | `packages/sql/src/AbstractSqlDriver.ts` |
| concurrency | 24298 | 1230 | 24 | `tests/features/entity-manager/EntityManager.postgre.test.ts` |
| connectivity | 3390 | 685 | 4 | `packages/core/src/typings.ts` |
| io | 283 | 63 | 0 | `tests/Utils.win.test.ts` |
| crypto | 9 | 9 | 0 | `tests/features/custom-types/GH6434.test.ts` |
| ipc | 5 | 2 | 0 | `tests/features/table-per-type-inheritance/table-per-type-inheritance.test.ts` |
| time | 703 | 194 | 0 | `tests/features/mikro-kysely-plugin.test.ts` |
| serialization | 92 | 49 | 0 | `scripts/copy.mjs` |
| regex | 1051 | 198 | 0 | `tests/features/read-replicas.test.ts` |
| events | 113 | 18 | 0 | `tests/features/logging/Logger.test.ts` |
| tests | 29376 | 1106 | 31 | `tests/features/entity-manager/EntityManager.postgre.test.ts` |
| docs | 2499 | 332 | 1 | `packages/core/src/typings.ts` |
| debt | 389 | 119 | 0 | `tests/defineEntity.test.ts` |
| mutation | 39502 | 1503 | 40 | `tests/features/entity-manager/EntityManager.mysql.test.ts` |
| dead_code | 676 | 314 | 1 | `packages/core/src/utils/Utils.ts` |
| credential | 7 | 5 | 0 | `docs/docusaurus.config.js` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 135 | 46 | 0 | `tests/bootstrap.ts` |
| ui | 401 | 70 | 0 | `docs/src/pages/index.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.8**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/Utils.win.test.ts` (Hits: 34)
- `packages/seeder/src/SeedManager.ts` (Hits: 13)
- `tests/features/cli/CLIHelper.test.ts` (Hits: 13)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **MikroORM.ts** (`packages/core/src/MikroORM.ts`) — 1087 inbound connections
2. **index.ts** (`packages/decorators/src/legacy/index.ts`) — 1010 inbound connections
3. **Entity.ts** (`packages/decorators/src/legacy/Entity.ts`) — 923 inbound connections
4. **EntityManager.ts** (`packages/core/src/EntityManager.ts`) — 902 inbound connections
5. **PrimaryKey.ts** (`packages/decorators/src/legacy/PrimaryKey.ts`) — 901 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **EntityManager.ts** (`packages/core/src/EntityManager.ts`) — 29 outbound dependencies
2. **Configuration.ts** (`packages/core/src/utils/Configuration.ts`) — 27 outbound dependencies
3. **typings.ts** (`packages/core/src/typings.ts`) — 26 outbound dependencies
4. **index.ts** (`packages/core/src/types/index.ts`) — 25 outbound dependencies
5. **upgrading-v6-to-v7.md** (`docs/versioned_docs/version-7.0/upgrading-v6-to-v7.md`) — 24 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `getEntityHydrator` **(Many-Argument Workhorses)** (@ `packages/core/src/hydration/ObjectHydrator.ts`) -> Impact: **228.1** | LOC: 482
  * *Intent:* /** * @internal Highly performance-sensitive method. */
- `initCustomType` **(Many-Argument Workhorses)** (@ `packages/core/src/metadata/MetadataDiscovery.ts`) -> Impact: **207.5** | LOC: 169
- `nativeInsertMany` **(Many-Argument Workhorses)** (@ `packages/sql/src/AbstractSqlDriver.ts`) -> Impact: **182.1** | LOC: 199
- `convertException` **(Compute Cores)** (@ `packages/oracledb/src/OracleExceptionConverter.ts`) -> Impact: **175.2** | LOC: 138
  * *Intent:* /** * @see https://docs.oracle.com/cd/B28359_01/server.111/b28278/toc.htm */
- `nativeUpdateMany` **(Many-Argument Workhorses)** (@ `packages/sql/src/AbstractSqlDriver.ts`) -> Impact: **162.3** | LOC: 209
- `mapJoinedProps` **(Many-Argument Workhorses)** (@ `packages/sql/src/AbstractSqlDriver.ts`) -> Impact: **154.5** | LOC: 205
- `getFieldsForJoinedLoad` **(Many-Argument Workhorses)** (@ `packages/sql/src/AbstractSqlDriver.ts`) -> Impact: **150.6** | LOC: 211
- `findChildren` **(Many-Argument Workhorses)** (@ `packages/core/src/entity/EntityLoader.ts`) -> Impact: **141.8** | LOC: 190
- `assignProperty` **(Many-Argument Workhorses)** (@ `packages/core/src/entity/EntityAssigner.ts`) -> Impact: **140.9** | LOC: 124
- `mapper` **(Many-Argument Workhorses)** (@ `packages/sql/src/query/QueryBuilderHelper.ts`) -> Impact: **138.8** | LOC: 131

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `tests/issues` | 400 | 42701.28 | 23.84% | 0.0% |
| `tests/features/entity-manager` | 7 | 15065.65 | 49.91% | 0.0% |
| `tests/features/schema-generator` | 89 | 11807.57 | 16.04% | 0.0% |
| `tests/features/embeddables` | 89 | 9895.91 | 24.92% | 0.0% |
| `tests` | 33 | 6002.85 | 13.11% | 0.0% |
| `packages/sql/src/query` | 11 | 4894.32 | 28.93% | 0.0% |
| `tests/features/polymorphic-relations` | 11 | 4825.15 | 31.49% | 0.0% |
| `tests/features/custom-types` | 46 | 4695.1 | 29.76% | 0.0% |
| `packages/core/src/entity` | 16 | 4291.58 | 23.95% | 12.24% |
| `packages/core/src/utils` | 20 | 4286.28 | 35.6% | 17.1% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `packages/core/src/types/Type.ts` -> **99.9999%** Exposure
- `.github/ISSUE_TEMPLATE/bug_report.yml` -> **99.9993%** Exposure
- `.github/workflows/tests.yml` -> **99.9972%** Exposure
- `packages/core/src/entity/BaseEntity.ts` -> **99.9653%** Exposure
- `packages/core/src/cache/FileCacheAdapter.ts` -> **99.391%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `packages/core/src/hydration/ObjectHydrator.ts` -> **100.0%** Exposure
- `packages/core/src/logging/DefaultLogger.ts` -> **100.0%** Exposure
- `packages/core/src/metadata/MetadataDiscovery.ts` -> **100.0%** Exposure
- `packages/core/src/utils/AbstractMigrator.ts` -> **100.0%** Exposure
- `packages/core/src/utils/AbstractSchemaGenerator.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `packages/core/src/utils/Utils.ts` -> **39** Orphaned Functions | **0** Duplicates
- `tests/defineEntity.test.ts` -> **6** Orphaned Functions | **33** Duplicates
- `tests/features/decorators/legacy/decorators.test.ts` -> **4** Orphaned Functions | **16** Duplicates
- `tests/features/decorators/es/decorators.sqlite.test.ts` -> **3** Orphaned Functions | **16** Duplicates
- `.github/workflows/tests.yml` -> **0** Orphaned Functions | **16** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `tests/database/seeder/user.seeder.ts` -> **99.9995%** Exposure
- `tests/issues/GH1150.test.ts` -> **99.6651%** Exposure
- `docs/docusaurus.config.js` -> **93.5945%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3428` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `tests/features/entity-manager/EntityManager.sqlite.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.219)
- **Top Global Matches:** file_cluster_12: 7.219, file_cluster_7: 8.035, file_cluster_10: 8.292
- **Magnitude:** 3641.68 | **LOC:** 1813 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.102; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Guard Balance (formerly Safety Score) (42.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 178 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 1277
* *State Mutation (weighted view):* 172
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 420`, Calls & Signatures With Arguments `args: 98`, Function Declarations `func_start: 67`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, State Mutation `state_mutation: 148`, Commented-Out Code `dead_code: 1`
* *Architecture:* Async & Concurrency `concurrency: 387`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Test Assertions `test: 497`, Locks & Synchronization `sync_locks: 11`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.102
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 20):` bootstrap.js, Author4.js, index.js, core, libsql, sql, sqlite, promises
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/sql/src/AbstractSqlDriver.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 13.931)
- **Top Global Matches:** file_cluster_6: 13.931, file_cluster_8: 16.81, file_cluster_4: 18.769
- **Magnitude:** 2902.48 | **LOC:** 3023 | **CtrlFlow:** 31.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **9**; blast radius 1.238; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Concurrency Surface (formerly Concurrency) (98.4%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (78.1%)
- **Documentation Coverage:** 70.3704% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `nativeInsertMany` **(Many-Argument Workhorses)** (Impact: 182.1)
  * `nativeUpdateMany` **(Many-Argument Workhorses)** (Impact: 162.3)
  * `mapJoinedProps` **(Many-Argument Workhorses)** (Impact: 154.5)
  * `getFieldsForJoinedLoad` **(Many-Argument Workhorses)** (Impact: 150.6)
  * `buildFields` **(Many-Argument Workhorses)** (Impact: 101.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 21 instances
* *Amplified Cascading Flux:* 185 instances
* *Async & Concurrency (weighted view):* 186
* *State Mutation (weighted view):* 574
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 568`, Structural Keywords (return/def/void/export) `structural_boundaries: 497`, Calls & Signatures With Arguments `args: 195`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 222`, State Mutation `state_mutation: 204`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 81`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 109`, Documentation Blocks `doc: 22`, Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.238
  * `Betweenness (structural):` 0.000836 | `Closeness (structural):` 0.22029
  * `Imports (Out-Degree: 21):` AbstractSqlConnection.js, AbstractSqlPlatform.js, PivotCollectionPersister.js, SqlEntityManager.js, NativeQueryBuilder.js, QueryBuilder.js, enums.js, typings.js...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `tests/features/entity-manager/EntityManager.mssql.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.058)
- **Top Global Matches:** file_cluster_7: 7.058, file_cluster_12: 7.536, file_cluster_5: 9.261
- **Magnitude:** 2870.77 | **LOC:** 1608 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.102; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Guard Balance (formerly Safety Score) (45.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 162 instances
* *Amplified Cascading Flux:* 9 instances
* *Async & Concurrency (weighted view):* 1119
* *State Mutation (weighted view):* 161
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 333`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 56`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 57`, State Mutation `state_mutation: 143`
* *Architecture:* Async & Concurrency `concurrency: 309`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Test Assertions `test: 435`, Locks & Synchronization `sync_locks: 11`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.102
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 19):` bootstrap.js, index.js, mssql, node:perf_hooks, uuid
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/features/entity-manager/EntityManager.mysql.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.792)
- **Top Global Matches:** file_cluster_7: 8.792, file_cluster_12: 8.803, file_cluster_10: 10.527
- **Magnitude:** 2406.0 | **LOC:** 3205 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.102; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (49.9%), Guard Balance (formerly Safety Score) (45.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `saveBook` **(Callbacks & Closures)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 298 instances
* *Amplified Cascading Flux:* 9 instances
* *Async & Concurrency (weighted view):* 2029
* *State Mutation (weighted view):* 319
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 609`, Calls & Signatures With Arguments `args: 169`, Function Declarations `func_start: 104`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 117`, State Mutation `state_mutation: 301`
* *Architecture:* Async & Concurrency `concurrency: 539`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Test Assertions `test: 879`, Locks & Synchronization `sync_locks: 13`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.102
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 30):` bootstrap.js, index.js, Author2Subscriber.js, EverythingSubscriber.js, FlushSubscriber.js, Test2Subscriber.js, mysql, node:util...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/core/src/metadata/MetadataDiscovery.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.597)
- **Top Global Matches:** file_cluster_6: 8.597, file_cluster_4: 11.527, file_cluster_8: 17.231
- **Magnitude:** 2352.84 | **LOC:** 2429 | **CtrlFlow:** 33.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **18**; blast radius 1.47; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.0%)
- **Documentation Coverage:** 78.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `initCustomType` **(Many-Argument Workhorses)** (Impact: 207.5)
  * `initEmbeddables` **(Many-Argument Workhorses)** (Impact: 78.3)
  * `initSingleTableInheritance` **(Many-Argument Workhorses)** (Impact: 57.5)
  * `initPolymorphicRelation` **(Many-Argument Workhorses)** (Impact: 49.1)
  * `definePivotTableEntity` **(Many-Argument Workhorses)** (Impact: 46.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 296 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 946
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 453`, Structural Keywords (return/def/void/export) `structural_boundaries: 501`, Calls & Signatures With Arguments `args: 205`, Function Declarations `func_start: 78`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 55`, State Mutation `state_mutation: 354`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 115`, Documentation Blocks `doc: 16`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.47
  * `Betweenness (structural):` 0.001447 | `Closeness (structural):` 0.318968
  * `Imports (Out-Degree: 19):` BaseEntity.js, enums.js, errors.js, Logger.js, colors.js, NamingStrategy.js, Platform.js, index.js...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `tests/features/entity-manager/EntityManager.postgre.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.453)
- **Top Global Matches:** file_cluster_12: 8.453, file_cluster_7: 9.846, file_cluster_5: 10.241
- **Magnitude:** 2285.4 | **LOC:** 3100 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.102; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (49.9%), Guard Balance (formerly Safety Score) (43.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (26.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `saveUser` **(Generic / Templated Code)** (Impact: 3.4)
  * `createBooksWithTags` **(I/O & Config Routines)** (Impact: 2.0)
  * `afterFlush` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 273 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 1931
* *State Mutation (weighted view):* 294
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 641`, Calls & Signatures With Arguments `args: 192`, Function Declarations `func_start: 110`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 74`, State Mutation `state_mutation: 248`, Commented-Out Code `dead_code: 2`
* *Architecture:* Async & Concurrency `concurrency: 566`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Test Assertions `test: 819`, Locks & Synchronization `sync_locks: 13`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.102
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 31):` bootstrap.js, index.js, Test2Subscriber.js, knex-compat, postgresql, knex, node:perf_hooks, uuid
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/features/entity-manager/EntityManager.mongo.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.257)
- **Top Global Matches:** file_cluster_7: 8.257, file_cluster_12: 8.516, file_cluster_5: 10.2
- **Magnitude:** 2247.94 | **LOC:** 2598 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.102; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Guard Balance (formerly Safety Score) (48.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (27.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `failHandler` **(Parameter Forwarders)** (Impact: 1.5)
  * `failHandler` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 287 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 1893
* *State Mutation (weighted view):* 308
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 502`, Calls & Signatures With Arguments `args: 127`, Function Declarations `func_start: 99`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 120`, State Mutation `state_mutation: 294`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Async & Concurrency `concurrency: 458`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 742`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.102
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 24):` bootstrap.js, FooBar.js, FooBaz.js, index.js, AuthorRepository.js, legacy, mongodb
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/sql/src/query/QueryBuilder.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 10.983)
- **Top Global Matches:** file_cluster_5: 10.983, file_cluster_4: 12.6, file_cluster_12: 13.382
- **Magnitude:** 2182.2 | **LOC:** 4266 | **CtrlFlow:** 29.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **91** in-repo importer(s); it depends on **10**; blast radius 1.563; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (90.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (59.5%)
- **Documentation Coverage:** 44.2786% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prepareFields` **(Many-Argument Workhorses)** (Impact: 97.7)
  * `joinReference` **(Many-Argument Workhorses)** (Impact: 87.7)
  * `execute` **(Defensive Guards)** (Impact: 55.1)
    * *Intent:* /** * Executes this QB and returns the raw results, mapped to the property names (unless disabled vi...
  * `resolveNestedPath` **(Defensive Guards)** (Impact: 48.5)
    * *Intent:* /** * Resolves nested paths like `a.books.title` to their actual field references. * Auto-joins rela...
  * `processReturningStatement` **(Many-Argument Workhorses)** (Impact: 47.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 115 instances
* *Async & Concurrency (weighted view):* 83
* *State Mutation (weighted view):* 370
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 731`, Structural Keywords (return/def/void/export) `structural_boundaries: 962`, Calls & Signatures With Arguments `args: 265`, Function Declarations `func_start: 179`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 208`, State Mutation `state_mutation: 140`
* *Architecture:* Public / Exported Surface `api: 42`, Async & Concurrency `concurrency: 43`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 124`, Documentation Blocks `doc: 99`, Immutability (const/readonly/final) `immutability_locks: 44`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.563
  * `Betweenness (structural):` 0.000998 | `Closeness (structural):` 0.180207
  * `Imports (Out-Degree: 22):` AbstractSqlConnection.js, AbstractSqlDriver.js, AbstractSqlPlatform.js, SqlEntityManager.js, typings.js, CriteriaNodeFactory.js, NativeQueryBuilder.js, QueryBuilderHelper.js...
  * `Imported By (In-Degree: 91):` (Excluded from Brief to save tokens)

### `packages/core/src/EntityManager.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.778)
- **Top Global Matches:** file_cluster_5: 9.778, file_cluster_12: 12.099, file_cluster_4: 12.339
- **Magnitude:** 2044.94 | **LOC:** 2902 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **902** in-repo importer(s); it depends on **29**; blast radius 26.159; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (70.4%)
- **Documentation Coverage:** 9.2437% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `upsertMany` **(Many-Argument Workhorses)** (Impact: 130.8)
    * *Intent:* * * ```ts * // insert into "author" ("age", "email") values (33, 'foo@bar.com'), (666, 'lol@lol.lol'...
  * `autoJoinRefsForFilters` **(Many-Argument Workhorses)** (Impact: 80.2)
    * *Intent:* /** * When filters are active on M:1 or 1:1 relations, we need to ref join them eagerly as they migh...
  * `upsert` **(Many-Argument Workhorses)** (Impact: 78.9)
    * *Intent:* * ``` * * The entity data needs to contain either the primary key, or any other unique property. Let...
  * `preparePopulate` **(Many-Argument Workhorses)** (Impact: 62.6)
    * *Intent:* /** @internal */
  * `applyFilters` **(Many-Argument Workhorses)** (Impact: 37.4)
    * *Intent:* /** * @internal */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 57 instances
* *Amplified Cascading Flux:* 136 instances
* *Async & Concurrency (weighted view):* 455
* *State Mutation (weighted view):* 442
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 366`, Structural Keywords (return/def/void/export) `structural_boundaries: 576`, Calls & Signatures With Arguments `args: 145`, Function Declarations `func_start: 94`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 114`, State Mutation `state_mutation: 170`
* *Architecture:* Public / Exported Surface `api: 28`, Async & Concurrency `concurrency: 170`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 78`, Documentation Blocks `doc: 105`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 26.159
  * `Betweenness (structural):` 0.010239 | `Closeness (structural):` 0.505196
  * `Imports (Out-Degree: 29):` CacheAdapter.js, Connection.js, IDatabaseDriver.js, EntityAssigner.js, EntityFactory.js, EntityLoader.js, EntityRepository.js, Reference.js...
  * `Imported By (In-Degree: 902):` (Excluded from Brief to save tokens)

### `tests/features/polymorphic-relations/polymorphic-loading-strategies.sqlite.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.653)
- **Top Global Matches:** file_cluster_10: 6.653, file_cluster_13: 7.829, file_cluster_12: 8.06
- **Magnitude:** 1554.95 | **LOC:** 748 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.102; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (46.8%), Guard Balance (formerly Safety Score) (41.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (11.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 33 instances
* *Async & Concurrency (weighted view):* 247
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 137`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 21`
* *Architecture:* Async & Concurrency `concurrency: 82`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 143`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.102
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` legacy, sqlite
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/features/table-per-type-inheritance/table-per-type-inheritance.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.871)
- **Top Global Matches:** file_cluster_10: 7.871, file_cluster_12: 9.027, file_cluster_11: 9.182
- **Magnitude:** 1492.56 | **LOC:** 3455 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.102; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (60.0%), Complexity Load (formerly Cognitive Load) (48.4%), Guard Balance (formerly Safety Score) (43.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onFlush` **(Callbacks & Closures)** (Impact: 6.6)
  * `onFlush` **(Callbacks & Closures)** (Impact: 5.0)
  * `onFlush` **(Type Conversions)** (Impact: 4.8)
  * `onFlush` **(Type Conversions)** (Impact: 4.8)
  * `onFlush` **(Callbacks & Closures)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 168 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 1287
* *State Mutation (weighted view):* 114
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 815`, Calls & Signatures With Arguments `args: 222`, Function Declarations `func_start: 88`, Class / Struct Declarations `class_start: 130`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 98`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Async & Concurrency `concurrency: 447`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Test Assertions `test: 426`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 58`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.102
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 27):` bootstrap.js, core, legacy, mongodb, sqlite
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/core/src/unit-of-work/UnitOfWork.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.291)
- **Top Global Matches:** file_cluster_4: 10.291, file_cluster_5: 11.292, file_cluster_12: 12.285
- **Magnitude:** 1320.76 | **LOC:** 1677 | **CtrlFlow:** 30.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **51** in-repo importer(s); it depends on **23**; blast radius 2.379; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Concurrency Surface (formerly Concurrency) (98.5%), Guard Balance (formerly Safety Score) (64.2%), Complexity Load (formerly Cognitive Load) (60.4%)
- **Documentation Coverage:** 49.4253% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `remove` **(Many-Argument Workhorses)** (Impact: 35.8)
    * *Intent:* /** Marks an entity for removal, cascading to related entities. */
  * `register` **(Defensive Guards)** (Impact: 33.7)
    * *Intent:* /** * @internal */
  * `normalizeEntityData` **(Many-Argument Workhorses)** (Impact: 33.4)
    * *Intent:* /** * Entity data can wary in its shape, e.g. we might get a deep relation graph with joined strateg...
  * `getById` **(Many-Argument Workhorses)** (Impact: 33.2)
    * *Intent:* /** * Returns entity from the identity map. For composite keys, you need to pass an array of PKs in ...
  * `createTPTChangeSets` **(Many-Argument Workhorses)** (Impact: 32.7)
    * *Intent:* /** * For TPT inheritance, creates separate changesets for each table in the hierarchy. * Uses the s...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 100 instances
* *Async & Concurrency (weighted view):* 102
* *State Mutation (weighted view):* 323
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 306`, Structural Keywords (return/def/void/export) `structural_boundaries: 334`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 48`, State Mutation `state_mutation: 123`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 62`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 29`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.379
  * `Betweenness (structural):` 0.001301 | `Closeness (structural):` 0.311349
  * `Imports (Out-Degree: 23):` EntityManager.js, Connection.js, IDatabaseDriver.js, Collection.js, EntityHelper.js, EntityIdentifier.js, Reference.js, wrap.js...
  * `Imported By (In-Degree: 51):` (Excluded from Brief to save tokens)

### `packages/sql/src/query/QueryBuilderHelper.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.169)
- **Top Global Matches:** file_cluster_4: 9.169, file_cluster_6: 9.393, file_cluster_12: 14.481
- **Magnitude:** 1276.22 | **LOC:** 1525 | **CtrlFlow:** 31.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 0.235; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (71.7%), Guard Balance (formerly Safety Score) (62.6%)
- **Documentation Coverage:** 92.0635% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mapper` **(Many-Argument Workhorses)** (Impact: 138.8)
  * `createJoinExpression` **(Many-Argument Workhorses)** (Impact: 84.0)
  * `processObjectSubCondition` **(Many-Argument Workhorses)** (Impact: 82.2)
  * `getQueryOrderFromObject` **(Many-Argument Workhorses)** (Impact: 42.9)
  * `joinOneToReference` **(Many-Argument Workhorses)** (Impact: 41.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 104 instances
* *State Mutation (weighted view):* 321
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 326`, Structural Keywords (return/def/void/export) `structural_boundaries: 321`, Calls & Signatures With Arguments `args: 107`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, State Mutation `state_mutation: 113`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 59`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.235
  * `Betweenness (structural):` 1.8e-05 | `Closeness (structural):` 0.152465
  * `Imports (Out-Degree: 15):` AbstractSqlDriver.js, AbstractSqlPlatform.js, typings.js, NativeQueryBuilder.js, enums.js, core
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `tests/features/entity-manager/EntityManager.mongo2.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.502)
- **Top Global Matches:** file_cluster_12: 7.502, file_cluster_7: 7.567, file_cluster_5: 9.322
- **Magnitude:** 1213.84 | **LOC:** 409 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.102; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Guard Balance (formerly Safety Score) (46.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (11.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 71 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 473
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 132`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 45`
* *Architecture:* Async & Concurrency `concurrency: 118`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 103`, Locks & Synchronization `sync_locks: 7`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.102
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 16):` bootstrap.js, FooBar.js, index.js, legacy, mongodb
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/EntityManager.oracledb.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.3)
- **Top Global Matches:** file_cluster_12: 8.3, file_cluster_7: 9.029, file_cluster_10: 9.746
- **Magnitude:** 1082.18 | **LOC:** 1410 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.102; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Guard Balance (formerly Safety Score) (43.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (11.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createBooksWithTags` **(I/O & Config Routines)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 132 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 942
* *State Mutation (weighted view):* 114
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 319`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 50`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 104`
* *Architecture:* Async & Concurrency `concurrency: 282`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Test Assertions `test: 361`, Locks & Synchronization `sync_locks: 12`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.102
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 27):` bootstrap.js, index.js, Test2Subscriber.js, legacy, oracledb, node:perf_hooks, uuid
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/features/entity-generator/advanced-index-options.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.914)
- **Top Global Matches:** file_cluster_10: 4.914, file_cluster_2: 6.608, file_cluster_13: 7.142
- **Magnitude:** 1056.39 | **LOC:** 401 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.102; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (41.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (11.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 16`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 126`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Test Assertions `test: 40`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.102
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` legacy, entity-generator, mariadb, mssql, mysql, postgresql, sql
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/EntityManager.oracledb2.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.363)
- **Top Global Matches:** file_cluster_12: 8.363, file_cluster_7: 9.698, file_cluster_5: 9.931
- **Magnitude:** 1054.6 | **LOC:** 1541 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.102; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Guard Balance (formerly Safety Score) (44.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (11.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `saveUser` **(Generic / Templated Code)** (Impact: 3.4)
  * `createBooksWithTags` **(I/O & Config Routines)** (Impact: 2.0)
  * `constructor` **(State Mutators)** (Impact: 1.6)
  * `afterFlush` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 125 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 874
* *State Mutation (weighted view):* 145
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 292`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 137`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Async & Concurrency `concurrency: 249`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 420`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.102
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 27):` bootstrap.js, index.js, Test2Subscriber.js, legacy, oracledb, uuid
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/features/reflection/TsMorphMetadataProvider.sqlite.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.845)
- **Top Global Matches:** file_cluster_12: 7.845, file_cluster_5: 8.11, file_cluster_10: 8.452
- **Magnitude:** 1033.71 | **LOC:** 189 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 0.134; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Connectivity (formerly Api Exposure) (33.7%), Guard Balance (formerly Safety Score) (33.7%), Complexity Load (formerly Cognitive Load) (31.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 31
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Test Assertions `test: 42`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.134
  * `Betweenness (structural):` 0.000127 | `Closeness (structural):` 0.002008
  * `Imports (Out-Degree: 12):` FooBar.js, index.js, core, reflection, sqlite, node:url
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `packages/core/src/entity/EntityLoader.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 13.238)
- **Top Global Matches:** file_cluster_6: 13.238, file_cluster_8: 14.903, file_cluster_4: 18.949
- **Magnitude:** 1029.84 | **LOC:** 1207 | **CtrlFlow:** 29.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **15**; blast radius 6.092; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.7%), Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.6%)
- **Documentation Coverage:** 81.4815% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `findChildren` **(Many-Argument Workhorses)** (Impact: 141.8)
  * `populate` **(Many-Argument Workhorses)** (Impact: 64.8)
    * *Intent:* /** * Loads specified relations in batch. * This will execute one query for each relation, that will...
  * `populateField` **(Many-Argument Workhorses)** (Impact: 63.1)
  * `populateMany` **(Many-Argument Workhorses)** (Impact: 61.8)
    * *Intent:* /** * preload everything in one call (this will update already existing references in IM) */
  * `lookupEagerLoadedRelationships` **(Many-Argument Workhorses)** (Impact: 58.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 65 instances
* *Async & Concurrency (weighted view):* 96
* *State Mutation (weighted view):* 198
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 206`, Structural Keywords (return/def/void/export) `structural_boundaries: 238`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 56`, State Mutation `state_mutation: 68`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 41`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 23`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.092
  * `Betweenness (structural):` 6.1e-05 | `Closeness (structural):` 0.322962
  * `Imports (Out-Degree: 15):` EntityManager.js, IDatabaseDriver.js, enums.js, errors.js, Logger.js, MetadataStorage.js, Platform.js, typings.js...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `tests/features/transactions/transaction-propagation.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.428)
- **Top Global Matches:** file_cluster_12: 8.428, file_cluster_7: 9.321, file_cluster_10: 9.766
- **Magnitude:** 1004.36 | **LOC:** 1691 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.102; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (49.9%), Guard Balance (formerly Safety Score) (48.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (12.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onCreate` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 98 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 925
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 518`, Calls & Signatures With Arguments `args: 203`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, State Mutation `state_mutation: 40`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 435`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Test Assertions `test: 172`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.102
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` bootstrap.js, helpers.js, core, legacy
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/features/transactions/transaction-propagation.mongo.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.465)
- **Top Global Matches:** file_cluster_12: 8.465, file_cluster_7: 9.309, file_cluster_10: 9.783
- **Magnitude:** 996.44 | **LOC:** 1646 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.102; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (49.9%), Guard Balance (formerly Safety Score) (48.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (12.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onCreate` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 95 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 917
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 489`, Calls & Signatures With Arguments `args: 198`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 39`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 442`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Test Assertions `test: 174`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.102
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` helpers.js, legacy, mongodb
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/sql/src/dialects/postgresql/PostgreSqlSchemaHelper.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.678)
- **Top Global Matches:** file_cluster_4: 5.678, file_cluster_6: 10.972, file_cluster_12: 11.085
- **Magnitude:** 983.8 | **LOC:** 1073 | **CtrlFlow:** 29.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 0.182; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (90.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.7%)
- **Documentation Coverage:** 92.4051% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getAllColumns` **(Many-Argument Workhorses)** (Impact: 98.0)
  * `getAllIndexes` **(Many-Argument Workhorses)** (Impact: 45.9)
  * `createTableColumn` **(Compute Cores)** (Impact: 44.0)
  * `getAlterNativeEnumSQL` **(Many-Argument Workhorses)** (Impact: 35.5)
  * `getPreAlterTable` **(Compute Cores)** (Impact: 33.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 82 instances
* *Async & Concurrency (weighted view):* 48
* *State Mutation (weighted view):* 253
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 199`, Structural Keywords (return/def/void/export) `structural_boundaries: 172`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 89`
* *Architecture:* Public / Exported Surface `api: 30`, Async & Concurrency `concurrency: 33`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.182
  * `Betweenness (structural):` 2.3e-05 | `Closeness (structural):` 0.117495
  * `Imports (Out-Degree: 9):` AbstractSqlConnection.js, DatabaseSchema.js, DatabaseTable.js, SchemaHelper.js, typings.js, core
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tests/features/query-builder/query-builder-fields-type.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.775)
- **Top Global Matches:** file_cluster_0: 7.775, file_cluster_10: 8.651, file_cluster_5: 9.585
- **Magnitude:** 958.41 | **LOC:** 394 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.102; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (43.3%), Complexity Load (formerly Cognitive Load) (15.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (11.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 146`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* Async & Concurrency `concurrency: 52`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 53`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.102
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` bootstrap.js, index.js, mysql, sql, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/core/src/utils/EntityComparator.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 10.373)
- **Top Global Matches:** file_cluster_6: 10.373, file_cluster_4: 12.453, file_cluster_5: 16.767
- **Magnitude:** 947.9 | **LOC:** 1067 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **10**; blast radius 5.077; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (63.4%)
- **Documentation Coverage:** 41.4634% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getPropertySnapshot` **(Many-Argument Workhorses)** (Impact: 83.7)
  * `getResultMapper` **(Compute Cores)** (Impact: 59.0)
    * *Intent:* /** * @internal Highly performance-sensitive method. */
  * `getEmbeddedPropertySnapshot` **(Many-Argument Workhorses)** (Impact: 56.3)
  * `mapEntityProperties` **(Compute Cores)** (Impact: 48.0)
  * `getPropertyComparator` **(Many-Argument Workhorses)** (Impact: 37.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 125 instances
* *State Mutation (weighted view):* 427
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 141`, Structural Keywords (return/def/void/export) `structural_boundaries: 181`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, State Mutation `state_mutation: 177`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 17`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.077
  * `Betweenness (structural):` 0.000422 | `Closeness (structural):` 0.323976
  * `Imports (Out-Degree: 10):` EntityIdentifier.js, PolymorphicRef.js, enums.js, Platform.js, JsonType.js, typings.js, Configuration.js, RawQueryFragment.js...
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `tests/features/lazy-scalar-properties/lazy-scalar-properties.mysql.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.766)
- **Top Global Matches:** file_cluster_12: 7.766, file_cluster_7: 8.175, file_cluster_5: 9.218
- **Magnitude:** 886.24 | **LOC:** 214 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.102; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Guard Balance (formerly Safety Score) (46.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (11.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 32 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 198
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 29`
* *Architecture:* Async & Concurrency `concurrency: 38`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Test Assertions `test: 51`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.102
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` bootstrap.js, index.js, core, mysql
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `tests/features/createForeignKeyConstraint/entities/BookTag.ts` (TYPESCRIPT) | Magnitude: 4.9 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 8), Imports & Includes (import: 4), Decorators, Annotations & Attributes (decorators: 3)
- `tests/features/filters/nested-filter-on-relation.test.ts` (TYPESCRIPT) | Magnitude: 40.56 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Decorators, Annotations & Attributes (decorators: 25), Calls & Signatures With Arguments (args: 14)
- `tests/entities-sql/Label2.ts` (TYPESCRIPT) | Magnitude: 6.92 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 9), Decorators, Annotations & Attributes (decorators: 4), Imports & Includes (import: 4)
- `tests/issues/GH3941.test.ts` (TYPESCRIPT) | Magnitude: 171.83 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Decorators, Annotations & Attributes (decorators: 13), Calls & Signatures With Arguments (args: 9)
- `tests/issues/GH7062.test.ts` (TYPESCRIPT) | Magnitude: 90.04 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Test Assertions (test: 8), Decorators, Annotations & Attributes (decorators: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `tests/issues/GHx26.test.ts` (TYPESCRIPT) | Magnitude: 28.64 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Calls & Signatures With Arguments (args: 10), Async & Concurrency (concurrency: 7)
- `tests/issues/GH2703.test.ts` (TYPESCRIPT) | Magnitude: 98.81 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Async & Concurrency (concurrency: 9), Mocks, Stubs & Skipped Tests (test_skip: 8)
- `tests/features/schema-generator/enum-foreign-key.postgres.test.ts` (TYPESCRIPT) | Magnitude: 48.56 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Async & Concurrency (concurrency: 8), Decorators, Annotations & Attributes (decorators: 5)
- `tests/issues/GH6078.test.ts` (TYPESCRIPT) | Magnitude: 80.94 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Async & Concurrency (concurrency: 8), Decorators, Annotations & Attributes (decorators: 5)
- `tests/features/custom-types/GH6477.test.ts` (TYPESCRIPT) | Magnitude: 103.52 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 141), Structural Keywords (return/def/void/export) (structural_boundaries: 62), Test Assertions (test: 36), Async & Concurrency (concurrency: 34)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tests/features/unit-of-work/GH4216.test.ts` (TYPESCRIPT) | Magnitude: 27.82 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 105), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Decorators, Annotations & Attributes (decorators: 21), Calls & Signatures With Arguments (args: 14)
- `tests/features/custom-types/GH1754.test.ts` (TYPESCRIPT) | Magnitude: 48.94 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Async & Concurrency (concurrency: 11), Calls & Signatures With Arguments (args: 10)
- `tests/features/custom-types/GH4219.test.ts` (TYPESCRIPT) | Magnitude: 30.58 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Variable Declarations (core_var_decl: 10), Calls & Signatures With Arguments (args: 9)
- `tests/issues/GH435.test.ts` (TYPESCRIPT) | Magnitude: 34.26 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Test Assertions (test: 9), Calls & Signatures With Arguments (args: 7)
- `tests/features/reflection/entities/BaseEntity.ts` (TYPESCRIPT) | Magnitude: 11.42 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Decorators, Annotations & Attributes (decorators: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), State Mutation (state_mutation: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `tests/issues/GH5247.test.ts` (TYPESCRIPT) | Magnitude: 54.98 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Async & Concurrency (concurrency: 14), Variable Declarations (core_var_decl: 11)
- `tests/entities-sql/FooBar2.ts` (TYPESCRIPT) | Magnitude: 8.48 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Decorators, Annotations & Attributes (decorators: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Branches & Conditionals (branch: 10)
- `tests/features/schema-generator/json-diffing.mysql.test.ts` (TYPESCRIPT) | Magnitude: 56.08 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Async & Concurrency (concurrency: 5), Decorators, Annotations & Attributes (decorators: 4)
- `tests/features/migrations/Migrator.mssql.test.ts` (TYPESCRIPT) | Magnitude: 16.57 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 388), Structural Keywords (return/def/void/export) (structural_boundaries: 156), Async & Concurrency (concurrency: 126), Variable Declarations (core_var_decl: 87)
- `tests/features/schema-generator/GH4919.test.ts` (TYPESCRIPT) | Magnitude: 56.46 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Async & Concurrency (concurrency: 11), Decorators, Annotations & Attributes (decorators: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/issues/GH5499.test.ts` (TYPESCRIPT) | Magnitude: 52.02 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Async & Concurrency (concurrency: 10), Mocks, Stubs & Skipped Tests (test_skip: 7)
- `tests/sqlite-constraints.test.ts` (TYPESCRIPT) | Magnitude: 38.14 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Async & Concurrency (concurrency: 9), Decorators, Annotations & Attributes (decorators: 7)
- `tests/issues/GH1927.test.ts` (TYPESCRIPT) | Magnitude: 31.4 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Async & Concurrency (concurrency: 13), Calls & Signatures With Arguments (args: 10)
- `tests/features/custom-types/GH1930.test.ts` (TYPESCRIPT) | Magnitude: 85.6 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Test Assertions (test: 13), Calls & Signatures With Arguments (args: 12)
- `tests/features/unit-of-work/map-to-pk.test.ts` (TYPESCRIPT) | Magnitude: 372.43 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 145), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Mocks, Stubs & Skipped Tests (test_skip: 32), Test Assertions (test: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `packages/decorators/src/es/CreateRequestContext.ts` (TYPESCRIPT) | Magnitude: 28.66 | Delta: **0.213** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 13), Calls & Signatures With Arguments (args: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `tests/issues/GH6715.test.ts` (TYPESCRIPT) | Magnitude: 61.92 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Async & Concurrency (concurrency: 11), Calls & Signatures With Arguments (args: 8)
- `tests/features/multiple-schemas/discovery-hooks.test.ts` (TYPESCRIPT) | Magnitude: 69.34 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Async & Concurrency (concurrency: 10), Decorators, Annotations & Attributes (decorators: 10)
- `packages/sql/src/dialects/sqlite/BaseSqliteConnection.ts` (TYPESCRIPT) | Magnitude: 23.56 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Async & Concurrency (concurrency: 9), Branches & Conditionals (branch: 5)
- `tests/features/query-builder/query-builder-pivot.test.ts` (TYPESCRIPT) | Magnitude: 33.3 | Delta: **0.103** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 414), Test Assertions (test: 45), Variable Declarations (core_var_decl: 28), snake_case Names (design_snake_case: 28)
- `tests/features/entity-generator/multple-schemas.postgres.test.ts` (TYPESCRIPT) | Magnitude: 18.96 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Async & Concurrency (concurrency: 12), Variable Declarations (core_var_decl: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `packages/mariadb/src/MariaDbSchemaHelper.ts` (TYPESCRIPT) | Magnitude: 191.62 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 191), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Branches & Conditionals (branch: 34), Variable Declarations (core_var_decl: 31)
- `packages/sql/src/dialects/mysql/MySqlNativeQueryBuilder.ts` (TYPESCRIPT) | Magnitude: 78.66 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), State Mutation (state_mutation: 17), Branches & Conditionals (branch: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `packages/mongodb/src/index.ts` (TYPESCRIPT) | Magnitude: 26.3 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 11), Imports & Includes (import: 11), Space Indentation (indent_spaces: 3)
- `packages/migrations-mongodb/src/index.ts` (TYPESCRIPT) | Magnitude: 22.16 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 8), Imports & Includes (import: 8), Documentation Blocks (doc: 1)
- `packages/migrations/src/index.ts` (TYPESCRIPT) | Magnitude: 1.11 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 8), Imports & Includes (import: 8), Documentation Blocks (doc: 1)
- `tests/features/reflection/entities-compiled/index.js` (JAVASCRIPT) | Magnitude: 23.68 | Delta: **0.157** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 9), Imports & Includes (import: 9)
- `tests/entities-schema/index.ts` (TYPESCRIPT) | Magnitude: 23.68 | Delta: **0.157** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 9), Imports & Includes (import: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `packages/mssql/src/index.ts` (TYPESCRIPT) | Magnitude: 22.22 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 7), Imports & Includes (import: 7), Space Indentation (indent_spaces: 3)
- `packages/postgresql/src/index.ts` (TYPESCRIPT) | Magnitude: 22.22 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 7), Imports & Includes (import: 7), Space Indentation (indent_spaces: 3)
- `tests/features/sharing-column-in-composite-fk/GH6359-2.test.ts` (TYPESCRIPT) | Magnitude: 211.17 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 107), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Calls & Signatures With Arguments (args: 9), Variable Declarations (core_var_decl: 7)
- `packages/core/src/metadata/index.ts` (TYPESCRIPT) | Magnitude: 19.12 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 6), Imports & Includes (import: 6)
- `tests/features/filters/filters.mysql.test.ts` (TYPESCRIPT) | Magnitude: 168.4 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 290), Mocks, Stubs & Skipped Tests (test_skip: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Async & Concurrency (concurrency: 32)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `packages/postgresql/src/raw.ts` (TYPESCRIPT) | Magnitude: 11.56 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 7), Generics & Type Parameters (generics: 4)
- `tests/issues/GH4227.test.ts` (TYPESCRIPT) | Magnitude: 24.34 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Calls & Signatures With Arguments (args: 6), Closures & Lambdas (closures: 6)
- `tests/features/batch-insert.test.ts` (TYPESCRIPT) | Magnitude: 251.41 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Calls & Signatures With Arguments (args: 11), Closures & Lambdas (closures: 11)
- `packages/core/src/utils/fs-utils.ts` (TYPESCRIPT) | Magnitude: 213.22 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 176), Structural Keywords (return/def/void/export) (structural_boundaries: 63), Branches & Conditionals (branch: 46), Calls & Signatures With Arguments (args: 40)
- `tests/features/multiple-schemas/different-schema-from-config.postgres.test.ts` (TYPESCRIPT) | Magnitude: 97.72 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 65), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Async & Concurrency (concurrency: 17), State Mutation (state_mutation: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `tests/features/entity-manager/EntityManager.mysql.test.ts` (TYPESCRIPT) | Magnitude: 2406.0 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2787), Test Assertions (test: 879), Structural Keywords (return/def/void/export) (structural_boundaries: 609), Async & Concurrency (concurrency: 539)
- `tests/features/cli/CheckMigrationsCommand.test.ts` (TYPESCRIPT) | Magnitude: 83.09 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Test Assertions (test: 13), Calls & Signatures With Arguments (args: 10)
- `tests/features/schema-generator/GH4919.sqlite.test.ts` (TYPESCRIPT) | Magnitude: 49.42 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Async & Concurrency (concurrency: 9), Decorators, Annotations & Attributes (decorators: 8)
- `tests/issues/GH1175.test.ts` (TYPESCRIPT) | Magnitude: 711.0 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 820), Test Assertions (test: 259), Structural Keywords (return/def/void/export) (structural_boundaries: 184), Async & Concurrency (concurrency: 156)
- `tests/features/reflection/entities-compiled/Book.js` (JAVASCRIPT) | Magnitude: 20.78 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 12), Branches & Conditionals (branch: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `packages/postgresql/src/PostgreSqlEntityManager.ts` (TYPESCRIPT) | Magnitude: 18.3 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Branches & Conditionals (branch: 5), Variable Declarations (core_var_decl: 5)
- `docs/src/pages/versions.js` (JAVASCRIPT) | Magnitude: 20.96 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 88), Variable Declarations (core_var_decl: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 14), snake_case Names (design_snake_case: 14)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `packages/sql/src/AbstractSqlDriver.ts` -> Churn: **78.14%** | Cog Load: 68.6074% | Debt: 7.7329%
- `packages/core/src/metadata/MetadataDiscovery.ts` -> Churn: **74.01%** | Cog Load: 74.6774% | Debt: 0.0%
- `packages/sql/src/query/QueryBuilderHelper.ts` -> Churn: **71.7%** | Cog Load: 57.3026% | Debt: 0.0%
- `packages/sql/src/dialects/postgresql/PostgreSqlSchemaHelper.ts` -> Churn: **66.44%** | Cog Load: 78.6902% | Debt: 0.0%
- `packages/core/src/entity/EntityLoader.ts` -> Churn: **63.4%** | Cog Load: 55.8466% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `tests/features/entity-manager/EntityManager.sqlite.test.ts` -> **Martin Adámek** (100.0% isolated ownership) | Magnitude: 3641.68
- `packages/sql/src/AbstractSqlDriver.ts` -> **Martin Adámek** (100.0% isolated ownership) | Magnitude: 2902.48
- `tests/features/entity-manager/EntityManager.mssql.test.ts` -> **Martin Adámek** (100.0% isolated ownership) | Magnitude: 2870.77
- `tests/features/entity-manager/EntityManager.mysql.test.ts` -> **Martin Adámek** (100.0% isolated ownership) | Magnitude: 2406.0
- `packages/core/src/metadata/MetadataDiscovery.ts` -> **Martin Adámek** (100.0% isolated ownership) | Magnitude: 2352.84

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `packages/core/src/EntityManager.ts` -> **Severity: 1.022** (Bridge: 0.0102 * Flux: 99.8139%)
- `packages/core/src/MikroORM.ts` -> **Severity: 0.727** (Bridge: 0.0073 * Flux: 99.7332%)
- `packages/sql/src/schema/SqlSchemaGenerator.ts` -> **Severity: 0.379** (Bridge: 0.0038 * Flux: 98.5465%)
- `packages/core/src/typings.ts` -> **Severity: 0.265** (Bridge: 0.0047 * Flux: 56.1888%)
- `packages/sql/src/schema/DatabaseSchema.ts` -> **Severity: 0.166** (Bridge: 0.0019 * Flux: 88.9907%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/core/src/EntityManager.ts` -> **Severity: 32.657** (Embedded: 0.5052 * Error Risk: 64.6429%)
- `packages/decorators/src/legacy/Property.ts` -> **Severity: 29.227** (Embedded: 0.417 * Error Risk: 70.0867%)
- `packages/core/src/MikroORM.ts` -> **Severity: 29.044** (Embedded: 0.5365 * Error Risk: 54.1356%)
- `packages/core/src/metadata/EntitySchema.ts` -> **Severity: 25.628** (Embedded: 0.3564 * Error Risk: 71.9022%)
- `packages/decorators/src/legacy/Entity.ts` -> **Severity: 25.372** (Embedded: 0.451 * Error Risk: 56.2528%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `packages/core/src/typings.ts` -> **Severity: 3898.503** (Blast Radius: 91.321 * Doc Risk: 42.6901%)
- `packages/core/src/utils/Utils.ts` -> **Severity: 2219.427** (Blast Radius: 48.477 * Doc Risk: 45.7831%)
- `packages/core/src/errors.ts` -> **Severity: 1273.406** (Blast Radius: 14.287 * Doc Risk: 89.1304%)
- `packages/core/src/entity/EntityHelper.ts` -> **Severity: 803.511** (Blast Radius: 10.79 * Doc Risk: 74.4681%)
- `packages/core/src/utils/clone.ts` -> **Severity: 569.97** (Blast Radius: 6.333 * Doc Risk: 90.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 39795 call pairs -- scoped 46.1%, unique 0.0%, ambiguous 26.3%, external 27.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 39440 | 46.3% | 0.0% | 26.4% | 27.3% |
| javascript | 355 | 22.0% | 0.0% | 16.1% | 62.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 884 source files by call graph, 0 headers by include count, 1151 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/core/src/EntityManager.ts` | 429 (+682 possible) | 438 | 409 |
| `packages/core/src/entity/Collection.ts` | 306 (+248 possible) | 339 | 822 |
| `packages/sql/src/AbstractSqlDriver.ts` | 124 (+119 possible) | 235 | 405 |
| `packages/core/src/utils/Utils.ts` | 112 (+40 possible) | 350 | 456 |
| `packages/sql/src/query/QueryBuilder.ts` | 97 (+2 possible) | 39 | 69 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @mikro-orm/decorators | 1024 | 1024 | 0 |
| @mikro-orm/sqlite | 599 | 599 | 0 |
| @mikro-orm/core | 564 | 589 | 0 |
| @mikro-orm/postgresql | 251 | 251 | 0 |
| @mikro-orm/mysql | 116 | 116 | 0 |
| @mikro-orm/mongodb | 85 | 85 | 0 |
| uuid | 81 | 81 | 0 |
| @mikro-orm/sql | 62 | 62 | 0 |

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
