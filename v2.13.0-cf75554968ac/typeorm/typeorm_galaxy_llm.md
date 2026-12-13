# ARCHITECTURAL_BRIEF: typeorm
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/typeorm/typeorm.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 3474 analyzed artifact(s), 221876 LOC.
- **Load-bearing artifact:** `src/index.ts` -- 1440 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/index.ts` -- pulls in 174 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/driver/postgres/PostgresQueryRunner.ts` at magnitude 2798.06 (structural weight, not risk).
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
| Total Artifacts | 3629 |
| Analyzed Artifacts (Scanned) | 3474 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 155 |
| Total LOC | 221876 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 95.7% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4439 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2056 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 24.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.9239 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 56 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 3401 | 218415 | 97.9% |
| JSON | 23 | 608 | 0.7% |
| YAML | 20 | 1416 | 0.6% |
| MARKDOWN | 12 | 0 | 0.3% |
| PLAINTEXT | 7 | 0 | 0.2% |
| JAVASCRIPT | 4 | 541 | 0.1% |
| CSS | 3 | 872 | 0.1% |
| XML | 3 | 13 | 0.1% |
| DB2_SQL | 1 | 11 | 0.0% |

## 4.1 SOURCE ENCODINGS
All 3474 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 71%, Data / Markup / Trivial 11%, Callbacks & Closures Files 3%, Parameter Forwarders Files 3%, State Mutators Files 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 3452 | 99.4% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 19 | 0.5% |
| Static: Minified & Vendor Opaque Mass | 3 | 0.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 155*

**Composition by Extension & Reason:**
- `.md`: 69x Excluded (ignored directory: docs)
- `.ts`: 10x Excluded (Machine-Generated Source Code Signature: 15 LOC), 7x Excluded (Machine-Generated Source Code Signature: 25 LOC), 5x Excluded (Machine-Generated Source Code Signature: 22 LOC)
- `.png`: 17x Excluded (Explicitly Denied Extension: '.png')
- `no_extension`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: .vscode)
- `.template`: 5x Unsupported Format (.template)
- `.yaml`: 1x Excluded (Massive Static Asset Blob: 12277 LOC), 1x Excluded (Static Asset Blob without Intent: 2439 LOC), 1x Excluded (Massive Static Asset Blob: 8971 LOC)
- `.js`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.tsx`: 2x Excluded (Saturation: Line 12 exceeds 500 chars)
- `.toml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')
- `.sqlite`: 1x Excluded (Unsupported Extension: '.sqlite')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 7.3 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 95.7 | 24.0 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 0.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 2.6 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 21.8 | 23.3 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 31.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 6.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 98.5 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.1 | 0.3 | 0.1 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 13.8 | 12.1 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 13.2 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 514 | 191 | 0 | `src/entity-manager/EntityManager.ts` |
| cleanup | 60 | 43 | 0 | `test/functional/data-source/data-source.test.ts` |
| guards | 2831 | 397 | 1 | `src/driver/mongodb/typings.ts` |
| danger | 8701 | 797 | 5 | `test/functional/database-schema/column-types/postgres/column-types-postgres.test.ts` |
| concurrency | 21376 | 1165 | 16 | `test/functional/tree-tables/update-remove/update-remove.test.ts` |
| connectivity | 6045 | 2385 | 3 | `src/driver/mongodb/typings.ts` |
| io | 123 | 21 | 0 | `test/unit/util/import-utils.test.ts` |
| crypto | 6 | 5 | 0 | `src/util/StringUtils.ts` |
| ipc | 0 | 0 | 0 | - |
| time | 210 | 82 | 0 | `test/functional/query-builder/insert-on-conflict/query-builder-insert-on-conflict.test.ts` |
| serialization | 76 | 37 | 0 | `src/commands/InitCommand.ts` |
| regex | 431 | 93 | 0 | `src/driver/postgres/PostgresQueryRunner.ts` |
| events | 113 | 26 | 0 | `src/driver/postgres/PostgresDriver.ts` |
| tests | 10509 | 941 | 8 | `test/functional/query-builder/join/query-builder-joins.test.ts` |
| docs | 6567 | 516 | 1 | `src/driver/mongodb/typings.ts` |
| debt | 995 | 239 | 0 | `src/driver/mongodb/typings.ts` |
| mutation | 34980 | 1634 | 22 | `test/functional/tree-tables/update-remove/update-remove.test.ts` |
| dead_code | 423 | 145 | 0 | `src/query-builder/InsertQueryBuilder.ts` |
| credential | 1 | 1 | 0 | `docs/docusaurus.config.ts` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 45 | 16 | 0 | `src/driver/cockroachdb/CockroachDriver.ts` |
| ui | 181 | 8 | 0 | `docs/src/pages/index.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `test/unit/util/import-utils.test.ts` (Hits: 41)
- `packages/codemod/test/dependencies/upgrade.test.ts` (Hits: 10)
- `gulpfile.ts` (Hits: 8)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **index.ts** (`src/index.ts`) — 1440 inbound connections
2. **Entity.ts** (`src/decorator/entity/Entity.ts`) — 1414 inbound connections
3. **Column.ts** (`src/decorator/columns/Column.ts`) — 1379 inbound connections
4. **PrimaryGeneratedColumn.ts** (`src/decorator/columns/PrimaryGeneratedColumn.ts`) — 1009 inbound connections
5. **test-utils.ts** (`test/utils/test-utils.ts`) — 888 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.ts** (`src/index.ts`) — 174 outbound dependencies
2. **index.ts** (`src/error/index.ts`) — 58 outbound dependencies
3. **SelectQueryBuilder.ts** (`src/query-builder/SelectQueryBuilder.ts`) — 48 outbound dependencies
4. **DataSource.ts** (`src/data-source/DataSource.ts`) — 37 outbound dependencies
5. **PostgresDriver.ts** (`src/driver/postgres/PostgresDriver.ts`) — 35 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `changeColumn` **(Many-Argument Workhorses)** (@ `src/driver/postgres/PostgresQueryRunner.ts`) -> Impact: **270.2** | LOC: 1164
  * *Intent:* /** * Changes a column in the table. * * @param tableOrName * @param oldTableColumnOrName * @param newColumn */
- `changeColumn` **(Many-Argument Workhorses)** (@ `src/driver/cockroachdb/CockroachQueryRunner.ts`) -> Impact: **213.7** | LOC: 794
  * *Intent:* /** * Changes a column in the table. * * @param tableOrName * @param oldTableColumnOrName * @param newColumn */
- `loadTables` **(Compute Cores)** (@ `src/driver/postgres/PostgresQueryRunner.ts`) -> Impact: **184.9** | LOC: 728
  * *Intent:* /** * Loads all tables (with given names) from the database and creates a Table from them. * * @param tableNames */
- `buildWhere` **(Many-Argument Workhorses)** (@ `src/query-builder/SelectQueryBuilder.ts`) -> Impact: **182.6** | LOC: 342
- `loadTables` **(Compute Cores)** (@ `src/driver/sqlserver/SqlServerQueryRunner.ts`) -> Impact: **158.9** | LOC: 717
  * *Intent:* /** * Loads all tables (with given names) from the database and creates a Table from them. * * @param tableNames */
- `changeColumn` **(Many-Argument Workhorses)** (@ `src/driver/sqlserver/SqlServerQueryRunner.ts`) -> Impact: **148.5** | LOC: 650
  * *Intent:* /** * Changes a column in the table. * * @param tableOrName * @param oldTableColumnOrName * @param newColumn */
- `loadTables` **(Compute Cores)** (@ `src/driver/cockroachdb/CockroachQueryRunner.ts`) -> Impact: **144.4** | LOC: 654
  * *Intent:* /** * Loads all tables (with given names) from the database and creates a Table from them. * * @param tableNames */
- `loadTables` **(Compute Cores)** (@ `src/driver/mysql/MysqlQueryRunner.ts`) -> Impact: **138.7** | LOC: 596
  * *Intent:* /** * Loads all tables (with given names) from the database and creates a Table from them. * * @param tableNames */
- `loadTables` **(Compute Cores)** (@ `src/driver/oracle/OracleQueryRunner.ts`) -> Impact: **129.3** | LOC: 465
  * *Intent:* /** * Loads all tables (with given names) from the database and creates a Table from them. * * @param tableNames */
- `transformColumnsRecursive` **(Many-Argument Workhorses)** (@ `src/entity-schema/EntitySchemaTransformer.ts`) -> Impact: **125.3** | LOC: 324

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/query-builder` | 28 | 5822.2 | 17.33% | 6.96% |
| `src/driver/postgres` | 4 | 3896.96 | 23.31% | 5.17% |
| `src/driver/mongodb` | 5 | 3407.58 | 18.99% | 41.76% |
| `src/driver/cockroachdb` | 4 | 3311.68 | 27.14% | 5.76% |
| `src/driver/sqlserver` | 5 | 3145.04 | 26.49% | 3.67% |
| `src/driver/mysql` | 4 | 2719.92 | 27.6% | 2.58% |
| `test/functional/query-runner` | 29 | 2719.64 | 27.17% | 0.0% |
| `src/driver/sap` | 4 | 2642.22 | 27.84% | 2.38% |
| `test/functional/tree-tables/update-remove` | 1 | 2526.04 | 48.26% | 0.0% |
| `src/driver/oracle` | 4 | 2478.98 | 25.17% | 4.26% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/driver/mongodb/typings.ts` -> **100.0%** Exposure
- `src/driver/mongodb/bson.typings.ts` -> **99.9999%** Exposure
- `.github/ISSUE_TEMPLATE/bug-report.yml` -> **99.5741%** Exposure
- `src/metadata-builder/EntityMetadataValidator.ts` -> **96.5913%** Exposure
- `sample/sample32-migrations/migrations/1481283582-first-release-changes.ts` -> **81.7574%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `packages/codemod/src/cli/parse-args.ts` -> **100.0%** Exposure
- `src/metadata/ColumnMetadata.ts` -> **100.0%** Exposure
- `src/metadata/ForeignKeyMetadata.ts` -> **100.0%** Exposure
- `src/schema-builder/table/TableColumn.ts` -> **100.0%** Exposure
- `src/schema-builder/view/View.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/driver/mongodb/typings.ts` -> **0** Orphaned Functions | **164** Duplicates
- `src/driver/mongodb/bson.typings.ts` -> **0** Orphaned Functions | **37** Duplicates
- `test/functional/repository/find-options-locking/find-options-locking.test.ts` -> **0** Orphaned Functions | **7** Duplicates
- `test/github-issues/8398/subscriber/PostSubscriber.ts` -> **7** Orphaned Functions | **0** Duplicates
- `src/driver/cockroachdb/CockroachQueryRunner.ts` -> **0** Orphaned Functions | **4** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1870` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/driver/postgres/PostgresQueryRunner.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.342)
- **Top Global Matches:** file_cluster_4: 6.342, file_cluster_12: 9.812, file_cluster_16: 9.955
- **Magnitude:** 2798.06 | **LOC:** 5280 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **31**; blast radius 0.131; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (98.9%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (79.7%)
- **Documentation Coverage:** 8.6331% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `changeColumn` **(Many-Argument Workhorses)** (Impact: 270.2)
    * *Intent:* /** * Changes a column in the table. * * @param tableOrName * @param oldTableColumnOrName * @param n...
  * `loadTables` **(Compute Cores)** (Impact: 184.9)
    * *Intent:* /** * Loads all tables (with given names) from the database and creates a Table from them. * * @para...
  * `buildCreateColumnSql` **(Compute Cores)** (Impact: 59.7)
    * *Intent:* /** * Builds a query for create column. * * @param table * @param column */
  * `dropColumn` **(Many-Argument Workhorses)** (Impact: 54.0)
    * *Intent:* /** * Drops column in the table. * * @param tableOrName * @param columnOrName * @param ifExists */
  * `createTableSql` **(Many-Argument Workhorses)** (Impact: 42.0)
    * *Intent:* /** * Builds create table sql. * * @param table * @param createForeignKeys */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 52 instances
* *Amplified Cascading Flux:* 176 instances
* *Async & Concurrency (weighted view):* 564
* *State Mutation (weighted view):* 694
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 466`, Structural Keywords (return/def/void/export) `structural_boundaries: 593`, Calls & Signatures With Arguments `args: 251`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, State Mutation `state_mutation: 342`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 37`, Async & Concurrency `concurrency: 304`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 97`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.131
  * `Betweenness (structural):` 8.5e-05 | `Closeness (structural):` 0.189186
  * `Imports (Out-Degree: 32):` ObjectLiteral, error, QueryFailedError, QueryRunnerAlreadyReleasedError, TransactionNotStartedError, PlatformTools, BaseQueryRunner, QueryResult...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `test/functional/tree-tables/update-remove/update-remove.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.028)
- **Top Global Matches:** file_cluster_10: 7.028, file_cluster_15: 7.899, file_cluster_12: 8.927
- **Magnitude:** 2526.04 | **LOC:** 2241 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.089; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (62.4%), Complexity Load (formerly Cognitive Load) (48.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.4%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getNestedSetIds` **(Compute Cores)** (Impact: 15.1)
    * *Intent:* /** * HELPER FUNCTIONS */
  * `isResultExpected` **(Callbacks & Closures)** (Impact: 4.2)
  * `getEntity` **(Parameter Forwarders)** (Impact: 3.8)
  * `generateConnections` **(I/O & Config Routines)** (Impact: 3.0)
  * `escape` **(Callbacks & Closures)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 304 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 1965
* *State Mutation (weighted view):* 499
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 497`, Calls & Signatures With Arguments `args: 126`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 489`
* *Architecture:* Async & Concurrency `concurrency: 445`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 6`, Test Assertions `test: 58`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.089
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` src, NestedSetMultipleRootError, test-utils, RelationEntities, RemainingTreeEntities, SqlServerTreeEntities, chai
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/driver/cockroachdb/CockroachQueryRunner.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.182)
- **Top Global Matches:** file_cluster_4: 6.182, file_cluster_12: 9.911, file_cluster_16: 10.388
- **Magnitude:** 2520.88 | **LOC:** 4559 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 58.3%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **30**; blast radius 0.092; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.1%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (79.7%)
- **Documentation Coverage:** 9.1603% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `changeColumn` **(Many-Argument Workhorses)** (Impact: 213.7)
    * *Intent:* /** * Changes a column in the table. * * @param tableOrName * @param oldTableColumnOrName * @param n...
  * `loadTables` **(Compute Cores)** (Impact: 144.4)
    * *Intent:* /** * Loads all tables (with given names) from the database and creates a Table from them. * * @para...
  * `dropColumn` **(Many-Argument Workhorses)** (Impact: 60.7)
    * *Intent:* /** * Drops column in the table. * * @param tableOrName * @param columnOrName * @param ifExists */
  * `query` **(Many-Argument Workhorses)** (Impact: 48.8)
    * *Intent:* /** * Executes a given SQL query. * * @param query * @param parameters * @param useStructuredResult ...
  * `buildCreateColumnSql` **(Stateful Encapsulated Methods)** (Impact: 43.6)
    * *Intent:* /** * Builds a query for create column. * * @param table * @param column */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 59 instances
* *Amplified Cascading Flux:* 153 instances
* *Async & Concurrency (weighted view):* 577
* *State Mutation (weighted view):* 616
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 397`, Structural Keywords (return/def/void/export) `structural_boundaries: 529`, Calls & Signatures With Arguments `args: 239`, Function Declarations `func_start: 94`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 310`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 38`, Async & Concurrency `concurrency: 282`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 90`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.092
  * `Betweenness (structural):` 1e-05 | `Closeness (structural):` 0.16169
  * `Imports (Out-Degree: 31):` ObjectLiteral, error, QueryFailedError, QueryRunnerAlreadyReleasedError, TransactionNotStartedError, PlatformTools, BaseQueryRunner, QueryResult...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/driver/sqlserver/SqlServerQueryRunner.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.077)
- **Top Global Matches:** file_cluster_4: 6.077, file_cluster_6: 11.107, file_cluster_12: 11.307
- **Magnitude:** 2420.3 | **LOC:** 4492 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **31**; blast radius 0.105; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (97.7%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.5%)
- **Documentation Coverage:** 8.2645% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadTables` **(Compute Cores)** (Impact: 158.9)
    * *Intent:* /** * Loads all tables (with given names) from the database and creates a Table from them. * * @para...
  * `changeColumn` **(Many-Argument Workhorses)** (Impact: 148.5)
    * *Intent:* /** * Changes a column in the table. * * @param tableOrName * @param oldTableColumnOrName * @param n...
  * `mssqlParameterToNativeParameter` **(Compute Cores)** (Impact: 60.9)
    * *Intent:* /** * Converts MssqlParameter into real mssql parameter type. * * @param parameter */
  * `dropColumn` **(Many-Argument Workhorses)** (Impact: 60.5)
    * *Intent:* /** * Drops column in the table. * * @param tableOrName * @param columnOrName * @param ifExists */
  * `buildCreateColumnSql` **(Many-Argument Workhorses)** (Impact: 60.0)
    * *Intent:* /** * Builds a query for create column. * * @param table * @param column * @param skipIdentity * @pa...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 62 instances
* *Amplified Cascading Flux:* 127 instances
* *Async & Concurrency (weighted view):* 585
* *State Mutation (weighted view):* 530
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 390`, Structural Keywords (return/def/void/export) `structural_boundaries: 546`, Calls & Signatures With Arguments `args: 245`, Function Declarations `func_start: 86`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, State Mutation `state_mutation: 276`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 37`, Async & Concurrency `concurrency: 275`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 79`, Locks & Synchronization `sync_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.105
  * `Betweenness (structural):` 0.000383 | `Closeness (structural):` 0.199372
  * `Imports (Out-Degree: 32):` ObjectLiteral, error, QueryFailedError, QueryRunnerAlreadyReleasedError, TransactionNotStartedError, PlatformTools, BaseQueryRunner, QueryLock...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/driver/sap/SapQueryRunner.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.153)
- **Top Global Matches:** file_cluster_4: 7.153, file_cluster_12: 10.398, file_cluster_16: 11.961
- **Magnitude:** 2118.44 | **LOC:** 3714 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 54.5%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **31**; blast radius 0.094; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.1%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (77.2%)
- **Documentation Coverage:** 8.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadTables` **(Compute Cores)** (Impact: 118.7)
    * *Intent:* /** * Loads all tables (with given names) from the database and creates a Table from them. * * @para...
  * `changeColumn` **(Many-Argument Workhorses)** (Impact: 80.8)
    * *Intent:* /** * Changes a column in the table. * * @param tableOrName * @param oldTableColumnOrName * @param n...
  * `dropColumn` **(Many-Argument Workhorses)** (Impact: 54.2)
    * *Intent:* /** * Drops column in the table. * * @param tableOrName * @param columnOrName * @param ifExists */
  * `createTableSql` **(Many-Argument Workhorses)** (Impact: 43.5)
    * *Intent:* /** * Builds and returns SQL for create table. * * @param table * @param createForeignKeys */
  * `query` **(Many-Argument Workhorses)** (Impact: 38.8)
    * *Intent:* /** * Executes a given SQL query. * * @param query * @param parameters * @param useStructuredResult ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 72 instances
* *Amplified Cascading Flux:* 116 instances
* *Async & Concurrency (weighted view):* 627
* *State Mutation (weighted view):* 495
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 278`, Structural Keywords (return/def/void/export) `structural_boundaries: 479`, Calls & Signatures With Arguments `args: 245`, Function Declarations `func_start: 83`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 48`, State Mutation `state_mutation: 263`
* *Architecture:* Public / Exported Surface `api: 37`, Async & Concurrency `concurrency: 267`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 79`, Locks & Synchronization `sync_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.094
  * `Betweenness (structural):` 3.3e-05 | `Closeness (structural):` 0.161741
  * `Imports (Out-Degree: 32):` ObjectLiteral, error, QueryRunnerAlreadyReleasedError, TransactionAlreadyStartedError, TransactionNotStartedError, PlatformTools, BaseQueryRunner, QueryLock...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/query-builder/SelectQueryBuilder.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.335)
- **Top Global Matches:** file_cluster_6: 9.335, file_cluster_4: 10.283, file_cluster_12: 15.477
- **Magnitude:** 2027.66 | **LOC:** 4677 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 54.2%
- **Blast Radius:** changing it is visible to **102** in-repo importer(s); it depends on **48**; blast radius 6.071; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Mutation Surface (formerly State Flux) (93.0%), Concurrency Surface (formerly Concurrency) (83.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 15.9292% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `buildWhere` **(Many-Argument Workhorses)** (Impact: 182.6)
  * `join` **(Many-Argument Workhorses)** (Impact: 76.5)
    * *Intent:* // ------------------------------------------------------------------------- // Protected Methods //...
  * `executeEntitiesAndRawResults` **(Compute Cores)** (Impact: 70.1)
    * *Intent:* /** * Executes sql generated by query builder and returns object with raw results and entities creat...
  * `applyFindOptions` **(I/O & Config Routines)** (Impact: 61.5)
  * `buildOrder` **(Many-Argument Workhorses)** (Impact: 61.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 20 instances
* *Amplified Cascading Flux:* 122 instances
* *Async & Concurrency (weighted view):* 174
* *State Mutation (weighted view):* 422
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 580`, Structural Keywords (return/def/void/export) `structural_boundaries: 460`, Calls & Signatures With Arguments `args: 217`, Function Declarations `func_start: 95`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 154`, State Mutation `state_mutation: 178`, Commented-Out Code `dead_code: 20`, TODO / Stub Markers `planned_debt: 9`
* *Architecture:* Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 74`, Imports & Includes `import: 46`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 52`, Documentation Blocks `doc: 127`, Locks & Synchronization `sync_locks: 14`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.071
  * `Betweenness (structural):` 0.021772 | `Closeness (structural):` 0.369621
  * `Imports (Out-Degree: 47):` &&
                    (alias.tablePath || alias.subQuery), )
            .map((alias) => 
                if (alias.subQuery)
                    return alias.subQuery +, QueryResultCacheOptions, EntityTarget, ObjectLiteral, DriverUtils, AuroraMysqlDriver, MysqlDriver...
  * `Imported By (In-Degree: 102):` (Excluded from Brief to save tokens)

### `src/driver/mysql/MysqlQueryRunner.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.143)
- **Top Global Matches:** file_cluster_4: 6.143, file_cluster_12: 10.139, file_cluster_15: 10.543
- **Magnitude:** 1991.42 | **LOC:** 3635 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 58.3%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **30**; blast radius 0.097; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (79.7%)
- **Documentation Coverage:** 5.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadTables` **(Compute Cores)** (Impact: 138.7)
    * *Intent:* /** * Loads all tables (with given names) from the database and creates a Table from them. * * @para...
  * `changeColumn` **(Many-Argument Workhorses)** (Impact: 124.3)
    * *Intent:* /** * Changes a column in the table. * * @param tableOrName * @param oldColumnOrName * @param newCol...
  * `buildCreateColumnSql` **(Many-Argument Workhorses)** (Impact: 58.7)
    * *Intent:* /** * Builds a part of query to create/change a column. * * @param column * @param skipPrimary * @pa...
  * `dropColumn` **(Many-Argument Workhorses)** (Impact: 51.3)
    * *Intent:* /** * Drops column in the table. * * @param tableOrName * @param columnOrName * @param ifExists */
  * `createTableSql` **(Many-Argument Workhorses)** (Impact: 48.1)
    * *Intent:* /** * Builds create table sql * * @param table * @param createForeignKeys */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 37 instances
* *Amplified Cascading Flux:* 144 instances
* *Async & Concurrency (weighted view):* 428
* *State Mutation (weighted view):* 548
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 282`, Structural Keywords (return/def/void/export) `structural_boundaries: 418`, Calls & Signatures With Arguments `args: 189`, Function Declarations `func_start: 76`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 260`
* *Architecture:* Public / Exported Surface `api: 45`, Async & Concurrency `concurrency: 243`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 74`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.097
  * `Betweenness (structural):` 0.00015 | `Closeness (structural):` 0.199341
  * `Imports (Out-Degree: 31):` ObjectLiteral, error, QueryFailedError, QueryRunnerAlreadyReleasedError, TransactionNotStartedError, PlatformTools, BaseQueryRunner, QueryResult...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/driver/mongodb/typings.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.168)
- **Top Global Matches:** file_cluster_5: 9.168, file_cluster_0: 10.346, file_cluster_12: 10.785
- **Magnitude:** 1893.26 | **LOC:** 9024 | **CtrlFlow:** 32.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **5**; blast radius 2.503; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Connectivity (formerly Api Exposure) (100.0%), Concurrency Surface (formerly Concurrency) (87.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 18.3644% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Compute Cores)** (Impact: 19.8)
    * *Intent:* /** * Create a TopologyDescription */
  * `resolveExplainTimeoutOptions` **(Stateful Encapsulated Methods)** (Impact: 14.4)
  * `constructor` **(Compute Cores)** (Impact: 11.2)
    * *Intent:* /** * Constructs a WriteConcern from the write concern properties. * @param w - request acknowledgme...
  * `explain` **(Generic / Templated Code)** (Impact: 8.9)
  * `updateOne` **(Generic / Templated Code)** (Impact: 6.2)
    * *Intent:* /** * Update a single document in a collection * * The value of `update` can be either: * - UpdateFi...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 912`, Structural Keywords (return/def/void/export) `structural_boundaries: 1676`, Calls & Signatures With Arguments `args: 572`, Function Declarations `func_start: 564`, Class / Struct Declarations `class_start: 264`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 66`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 164`
* *Architecture:* Public / Exported Surface `api: 565`, Async & Concurrency `concurrency: 140`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 1359`, Immutability (const/readonly/final) `immutability_locks: 154`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.503
  * `Betweenness (structural):` 0.000252 | `Closeness (structural):` 0.245748
  * `Imports (Out-Degree: 2):` PlatformTools, bson.typings, dns, net, tls
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `src/driver/oracle/OracleQueryRunner.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.843)
- **Top Global Matches:** file_cluster_4: 6.843, file_cluster_12: 9.568, file_cluster_15: 9.783
- **Magnitude:** 1805.74 | **LOC:** 3441 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **28**; blast radius 0.093; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (98.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.5%)
- **Documentation Coverage:** 5.2174% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadTables` **(Compute Cores)** (Impact: 129.3)
    * *Intent:* /** * Loads all tables (with given names) from the database and creates a Table from them. * * @para...
  * `changeColumn` **(Many-Argument Workhorses)** (Impact: 124.4)
    * *Intent:* /** * Changes a column in the table. * * @param tableOrName * @param oldTableColumnOrName * @param n...
  * `query` **(Many-Argument Workhorses)** (Impact: 49.5)
    * *Intent:* /** * Executes a given SQL query. * * @param query * @param parameters * @param useStructuredResult ...
  * `dropColumn` **(Many-Argument Workhorses)** (Impact: 46.5)
    * *Intent:* /** * Drops column in the table. * * @param tableOrName * @param columnOrName * @param ifExists */
  * `createTableSql` **(Many-Argument Workhorses)** (Impact: 31.7)
    * *Intent:* /** * Builds and returns SQL for create table. * * @param table * @param createForeignKeys */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 39 instances
* *Amplified Cascading Flux:* 95 instances
* *Async & Concurrency (weighted view):* 435
* *State Mutation (weighted view):* 397
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 270`, Structural Keywords (return/def/void/export) `structural_boundaries: 418`, Calls & Signatures With Arguments `args: 202`, Function Declarations `func_start: 78`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 207`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 38`, Async & Concurrency `concurrency: 240`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 77`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.093
  * `Betweenness (structural):` 3.2e-05 | `Closeness (structural):` 0.185942
  * `Imports (Out-Degree: 29):` ObjectLiteral, error, QueryFailedError, QueryRunnerAlreadyReleasedError, TransactionNotStartedError, PlatformTools, BaseQueryRunner, QueryResult...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/driver/aurora-mysql/AuroraMysqlQueryRunner.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.414)
- **Top Global Matches:** file_cluster_4: 6.414, file_cluster_12: 9.996, file_cluster_15: 10.669
- **Magnitude:** 1694.54 | **LOC:** 3016 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 63.6%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **25**; blast radius 0.097; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (77.2%)
- **Documentation Coverage:** 4.2373% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadTables` **(Compute Cores)** (Impact: 107.4)
    * *Intent:* /** * Loads all tables (with given names) from the database and creates a Table from them. * * @para...
  * `changeColumn` **(Many-Argument Workhorses)** (Impact: 84.7)
    * *Intent:* /** * Changes a column in the table. * * @param tableOrName * @param oldColumnOrName * @param newCol...
  * `dropColumn` **(Many-Argument Workhorses)** (Impact: 46.3)
    * *Intent:* /** * Drops column in the table. * * @param tableOrName * @param columnOrName * @param ifExists */
  * `buildCreateColumnSql` **(Many-Argument Workhorses)** (Impact: 46.1)
    * *Intent:* /** * Builds a part of query to create/change a column. * * @param column * @param skipPrimary * @pa...
  * `createTableSql` **(Many-Argument Workhorses)** (Impact: 42.4)
    * *Intent:* /** * Builds create table sql * * @param table * @param createForeignKeys */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 29 instances
* *Amplified Cascading Flux:* 124 instances
* *Async & Concurrency (weighted view):* 365
* *State Mutation (weighted view):* 473
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 240`, Structural Keywords (return/def/void/export) `structural_boundaries: 358`, Calls & Signatures With Arguments `args: 180`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 225`
* *Architecture:* Public / Exported Surface `api: 44`, Async & Concurrency `concurrency: 220`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 74`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.097
  * `Betweenness (structural):` 0.000141 | `Closeness (structural):` 0.199233
  * `Imports (Out-Degree: 26):` ObjectLiteral, error, QueryRunnerAlreadyReleasedError, TransactionNotStartedError, PlatformTools, BaseQueryRunner, QueryResult, QueryRunner...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/driver/sqlite-abstract/AbstractSqliteQueryRunner.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.058)
- **Top Global Matches:** file_cluster_4: 7.058, file_cluster_15: 9.88, file_cluster_16: 10.074
- **Magnitude:** 1520.9 | **LOC:** 2495 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 55.6%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **22**; blast radius 0.171; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (98.7%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (71.5%)
- **Documentation Coverage:** 8.7719% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadTables` **(Compute Cores)** (Impact: 88.8)
    * *Intent:* /** * Loads all tables (with given names) from the database and creates a Table from them. * * @para...
  * `recreateTable` **(Many-Argument Workhorses)** (Impact: 55.4)
  * `createTableSql` **(Many-Argument Workhorses)** (Impact: 53.4)
    * *Intent:* /** * Builds create table sql. * * @param table * @param createForeignKeys * @param temporaryTable *...
  * `buildCreateColumnSql` **(Stateful Encapsulated Methods)** (Impact: 36.5)
    * *Intent:* /** * Builds a query for create column. * * @param column * @param skipPrimary */
  * `dropTable` **(Many-Argument Workhorses)** (Impact: 20.6)
    * *Intent:* /** * Drops the table. * * @param tableOrName * @param ifExists * @param dropForeignKeys * @param dr...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 38 instances
* *Amplified Cascading Flux:* 87 instances
* *Async & Concurrency (weighted view):* 431
* *State Mutation (weighted view):* 313
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 232`, Structural Keywords (return/def/void/export) `structural_boundaries: 390`, Calls & Signatures With Arguments `args: 193`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 139`
* *Architecture:* Public / Exported Surface `api: 41`, Async & Concurrency `concurrency: 241`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 68`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.171
  * `Betweenness (structural):` 0.000111 | `Closeness (structural):` 0.162413
  * `Imports (Out-Degree: 24):` ObjectLiteral, error, TransactionNotStartedError, PlatformTools, BaseQueryRunner, QueryRunner, TableIndexOptions, Table...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `src/driver/spanner/SpannerQueryRunner.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.291)
- **Top Global Matches:** file_cluster_4: 7.291, file_cluster_12: 7.864, file_cluster_15: 8.587
- **Magnitude:** 1438.74 | **LOC:** 2501 | **CtrlFlow:** 13.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **28**; blast radius 0.094; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (96.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (68.3%)
- **Documentation Coverage:** 4.1667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadTables` **(Compute Cores)** (Impact: 50.7)
    * *Intent:* /** * Loads all tables (with given names) from the database and creates a Table from them. * * @para...
  * `changeColumn` **(Many-Argument Workhorses)** (Impact: 49.2)
    * *Intent:* /** * Changes a column in the table. * * @param tableOrName * @param oldTableColumnOrName * @param n...
  * `query` **(Many-Argument Workhorses)** (Impact: 44.1)
    * *Intent:* /** * Executes a given SQL query. * * @param query * @param parameters * @param useStructuredResult ...
  * `createTableSql` **(Many-Argument Workhorses)** (Impact: 31.6)
    * *Intent:* /** * Builds create table sql. * * @param table * @param createForeignKeys */
  * `dropColumn` **(Many-Argument Workhorses)** (Impact: 30.6)
    * *Intent:* /** * Drops column in the table. * * @param tableOrName * @param columnOrName * @param ifExists */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 49 instances
* *Amplified Cascading Flux:* 59 instances
* *Async & Concurrency (weighted view):* 486
* *State Mutation (weighted view):* 239
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 188`, Structural Keywords (return/def/void/export) `structural_boundaries: 329`, Calls & Signatures With Arguments `args: 144`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 121`, Commented-Out Code `dead_code: 4`
* *Architecture:* Public / Exported Surface `api: 42`, Async & Concurrency `concurrency: 241`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 83`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.094
  * `Betweenness (structural):` 1.4e-05 | `Closeness (structural):` 0.161731
  * `Imports (Out-Degree: 29):` ObjectLiteral, error, QueryFailedError, QueryRunnerAlreadyReleasedError, TransactionNotStartedError, PlatformTools, BaseQueryRunner, QueryResult...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/functional/query-builder/join/query-builder-joins.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 5.649)
- **Top Global Matches:** file_cluster_7: 5.649, file_cluster_12: 8.108, file_cluster_5: 9.054
- **Magnitude:** 1418.62 | **LOC:** 1727 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 75.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.089; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (65.9%), Complexity Load (formerly Cognitive Load) (50.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (34.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 191 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 1163
* *State Mutation (weighted view):* 210
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 251`, Calls & Signatures With Arguments `args: 83`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 110`, State Mutation `state_mutation: 200`
* *Architecture:* Async & Concurrency `concurrency: 208`, Imports & Includes `import: 11`
* *Defense:* Test Assertions `test: 230`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.089
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` DataSource, test-utils, Category, CategoryWithCompositePK, Image, Photo, Post, Tag...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/functional/relations/lazy-relations/basic-lazy-relation/basic-lazy-relations.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.611)
- **Top Global Matches:** file_cluster_7: 6.611, file_cluster_12: 6.876, file_cluster_5: 8.92
- **Magnitude:** 1288.61 | **LOC:** 432 | **CtrlFlow:** 2.8% | **Authorship Centralization:** 75.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.089; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (69.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (34.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 56 instances
* *Amplified Cascading Flux:* 25 instances
* *Async & Concurrency (weighted view):* 375
* *State Mutation (weighted view):* 133
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 83`
* *Architecture:* Async & Concurrency `concurrency: 95`, Imports & Includes `import: 9`
* *Defense:* Test Assertions `test: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.089
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` src, DataSource, test-utils, Category, Post, profile.json, user.json, reflect-metadata
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/functional/repository/find-options-operators/repository-find-operators.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.481)
- **Top Global Matches:** file_cluster_10: 5.481, file_cluster_2: 8.061, file_cluster_15: 8.801
- **Magnitude:** 1192.66 | **LOC:** 1328 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 60.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.089; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (56.1%), Complexity Load (formerly Cognitive Load) (50.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createPost` **(Callbacks & Closures)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 158 instances
* *Amplified Cascading Flux:* 9 instances
* *Async & Concurrency (weighted view):* 991
* *State Mutation (weighted view):* 177
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 261`, Calls & Signatures With Arguments `args: 108`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 159`
* *Architecture:* Async & Concurrency `concurrency: 201`, Imports & Includes `import: 10`
* *Defense:* Test Assertions `test: 41`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.089
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 20):` src, DriverUtils, Raw, test-utils, Comment, PersonAR, Post, chai...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/functional/data-source/data-source.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.824)
- **Top Global Matches:** file_cluster_10: 5.824, file_cluster_12: 8.381, file_cluster_2: 8.452
- **Magnitude:** 1156.24 | **LOC:** 458 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 75.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **23**; blast radius 0.089; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (50.0%), Complexity Load (formerly Cognitive Load) (46.6%), Guard Balance (formerly Safety Score) (46.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 18 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 169
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 148`, Calls & Signatures With Arguments `args: 72`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 14`, Commented-Out Code `dead_code: 6`
* *Architecture:* Async & Concurrency `concurrency: 79`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 56`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.089
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 22):` src, DataSource, PostgresDataSourceOptions, EntityManager, CannotGetEntityManagerNotConnectedError, NoConnectionForRepositoryError, Repository, TreeRepository...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/driver/postgres/PostgresDriver.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.78)
- **Top Global Matches:** file_cluster_6: 7.78, file_cluster_4: 10.92, file_cluster_8: 16.723
- **Magnitude:** 1065.22 | **LOC:** 1901 | **CtrlFlow:** 29.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **35**; blast radius 0.273; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.6%), Mutation Surface (formerly State Flux) (95.1%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (68.3%)
- **Documentation Coverage:** 13.4328% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prepareHydratedValue` **(Compute Cores)** (Impact: 101.9)
    * *Intent:* /** * Prepares given value to a value to be persisted, based on its column type or metadata. * * @pa...
  * `preparePersistentValue` **(Compute Cores)** (Impact: 99.0)
    * *Intent:* /** * Prepares given value to a value to be persisted, based on its column type and metadata. * * @p...
  * `normalizeType` **(Compute Cores)** (Impact: 68.9)
    * *Intent:* /** * Creates a database type from a given column metadata. * * @param column * @param column.type *...
  * `findChangedColumns` **(Many-Argument Workhorses)** (Impact: 55.7)
    * *Intent:* /** * Differentiate columns of this table and columns from the given column metadatas columns * and ...
  * `createFullType` **(Compute Cores)** (Impact: 55.4)
    * *Intent:* /** * Creates column type definition including length, precision and scale * * @param column */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 56 instances
* *Async & Concurrency (weighted view):* 126
* *State Mutation (weighted view):* 177
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 261`, Structural Keywords (return/def/void/export) `structural_boundaries: 378`, Calls & Signatures With Arguments `args: 90`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, State Mutation `state_mutation: 65`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 7`
* *Architecture:* Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 51`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 61`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.273
  * `Betweenness (structural):` 0.000175 | `Closeness (structural):` 0.20002
  * `Imports (Out-Degree: 36):` ObjectLiteral, DataSource, error, ConnectionIsNotSetError, DriverPackageNotInstalledError, ColumnMetadata, EntityMetadata, IndexMetadata...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `src/query-builder/InsertQueryBuilder.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.217)
- **Top Global Matches:** file_cluster_8: 8.217, file_cluster_6: 13.516, file_cluster_4: 21.699
- **Magnitude:** 1014.94 | **LOC:** 1682 | **CtrlFlow:** 28.4% | **Authorship Centralization:** 37.5%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **23**; blast radius 0.552; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (68.3%)
- **Documentation Coverage:** 3.125% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createColumnValueExpression` **(Many-Argument Workhorses)** (Impact: 117.9)
  * `createInsertExpression` **(I/O & Config Routines)** (Impact: 110.8)
    * *Intent:* // ------------------------------------------------------------------------- // Protected Methods //...
  * `createMergeIntoSourceExpression` **(Compute Cores)** (Impact: 63.2)
    * *Intent:* /** * Creates list of values needs to be inserted in the VALUES expression. * * @param mergeSourceAl...
  * `createMergeExpression` **(I/O & Config Routines)** (Impact: 48.0)
    * *Intent:* /** * Creates MERGE express used to perform insert query. */
  * `createValuesExpression` **(I/O & Config Routines)** (Impact: 46.2)
    * *Intent:* /** * Creates list of values needs to be inserted in the VALUES expression. */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 127 instances
* *Async & Concurrency (weighted view):* 15
* *State Mutation (weighted view):* 401
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 250`, Structural Keywords (return/def/void/export) `structural_boundaries: 202`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, State Mutation `state_mutation: 147`, Commented-Out Code `dead_code: 29`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 29`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.552
  * `Betweenness (structural):` 0.001707 | `Closeness (structural):` 0.280124
  * `Imports (Out-Degree: 24):` EntityTarget, ObjectLiteral, DriverUtils, AuroraMysqlDriver, MysqlDriver, ReactNativeDriver, AbstractSqliteDriver, SqlServerDriver...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `src/subscriber/Broadcaster.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.268)
- **Top Global Matches:** file_cluster_9: 8.268, file_cluster_12: 8.551, file_cluster_16: 9.407
- **Magnitude:** 842.98 | **LOC:** 1014 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **8**; blast radius 0.632; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (68.0%)
- **Documentation Coverage:** 11.3636% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `broadcastBeforeUpdateEvent` **(Many-Argument Workhorses)** (Impact: 41.9)
    * *Intent:* * Broadcasts "BEFORE_UPDATE" event. * Before update event is executed before entity is being updated...
  * `broadcastAfterUpdateEvent` **(Many-Argument Workhorses)** (Impact: 41.8)
    * *Intent:* * Broadcasts "AFTER_UPDATE" event. * After update event is executed after entity is being updated in...
  * `broadcastBeforeRemoveEvent` **(Many-Argument Workhorses)** (Impact: 34.0)
    * *Intent:* /** * Broadcasts "BEFORE_REMOVE" event. * Before remove event is executed before entity is being rem...
  * `broadcastBeforeSoftRemoveEvent` **(Many-Argument Workhorses)** (Impact: 34.0)
    * *Intent:* /** * Broadcasts "BEFORE_SOFT_REMOVE" event. * Before soft remove event is executed before entity is...
  * `broadcastBeforeRecoverEvent` **(Many-Argument Workhorses)** (Impact: 34.0)
    * *Intent:* /** * Broadcasts "BEFORE_RECOVER" event. * Before recover event is executed before entity is being r...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 30 instances
* *Amplified Cascading Flux:* 60 instances
* *Async & Concurrency (weighted view):* 184
* *State Mutation (weighted view):* 180
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 148`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 60`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 34`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 21`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.632
  * `Betweenness (structural):` 0.000169 | `Closeness (structural):` 0.24224
  * `Imports (Out-Degree: 8):` ObjectLiteral, ColumnMetadata, EntityMetadata, RelationMetadata, QueryRunner, ObjectUtils, BroadcasterResult, EntitySubscriberInterface
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `test/functional/relations/multiple-primary-keys/multiple-primary-keys-many-to-many/implicit-join-entity.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 5.832)
- **Top Global Matches:** file_cluster_7: 5.832, file_cluster_12: 6.646, file_cluster_5: 8.751
- **Magnitude:** 798.62 | **LOC:** 1041 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.089; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (59.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (12.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 88 instances
* *Async & Concurrency (weighted view):* 550
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 169`, Calls & Signatures With Arguments `args: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, State Mutation `state_mutation: 215`
* *Architecture:* Async & Concurrency `concurrency: 110`, Imports & Includes `import: 7`
* *Defense:* Test Assertions `test: 147`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.089
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` DataSource, test-utils, Category, Post, Tag, chai, reflect-metadata
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/driver/cockroachdb/CockroachDriver.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.782)
- **Top Global Matches:** file_cluster_6: 8.782, file_cluster_8: 13.809, file_cluster_4: 14.414
- **Magnitude:** 758.22 | **LOC:** 1262 | **CtrlFlow:** 32.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **32**; blast radius 0.123; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (98.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (68.3%)
- **Documentation Coverage:** 5.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `normalizeType` **(Compute Cores)** (Impact: 76.7)
    * *Intent:* /** * Creates a database type from a given column metadata. * * @param column * @param column.type *...
  * `prepareHydratedValue` **(Compute Cores)** (Impact: 71.7)
    * *Intent:* /** * Prepares given value to a value to be persisted, based on its column type or metadata. * * @pa...
  * `findChangedColumns` **(Compute Cores)** (Impact: 48.9)
    * *Intent:* /** * Differentiate columns of this table and columns from the given column metadatas columns * and ...
  * `preparePersistentValue` **(Compute Cores)** (Impact: 41.8)
    * *Intent:* /** * Prepares given value to a value to be persisted, based on its column type and metadata. * * @p...
  * `normalizeDefault` **(Compute Cores)** (Impact: 37.0)
    * *Intent:* /** * Normalizes "default" value of the column. * * @param columnMetadata */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 41 instances
* *Async & Concurrency (weighted view):* 103
* *State Mutation (weighted view):* 131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 175`, Structural Keywords (return/def/void/export) `structural_boundaries: 273`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 49`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 7`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 33`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 57`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.123
  * `Betweenness (structural):` 0.000306 | `Closeness (structural):` 0.199003
  * `Imports (Out-Degree: 33):` ObjectLiteral, DataSource, error, ConnectionIsNotSetError, DriverPackageNotInstalledError, ColumnMetadata, EntityMetadata, PlatformTools...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `test/functional/query-builder/relation-id/many-to-many/multiple-pk/multiple-pk.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 5.779)
- **Top Global Matches:** file_cluster_7: 5.779, file_cluster_12: 6.64, file_cluster_5: 8.745
- **Magnitude:** 752.34 | **LOC:** 1074 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 75.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.089; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (58.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (34.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 85 instances
* *Async & Concurrency (weighted view):* 528
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 32`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 190`
* *Architecture:* Async & Concurrency `concurrency: 103`, Imports & Includes `import: 7`
* *Defense:* Test Assertions `test: 150`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.089
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` DataSource, test-utils, Category, Image, Post, chai, reflect-metadata
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/query-builder/QueryBuilder.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.309)
- **Top Global Matches:** file_cluster_4: 9.309, file_cluster_6: 11.194, file_cluster_12: 12.715
- **Magnitude:** 745.06 | **LOC:** 1722 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 46.2%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **33**; blast radius 0.807; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (82.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.8%)
- **Documentation Coverage:** 26.3158% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createWhereConditionExpression` **(Compute Cores)** (Impact: 58.2)
    * *Intent:* /** * Computes given where argument - transforms to a where string all forms it can take. * * @param...
  * `getWherePredicateCondition` **(Many-Argument Workhorses)** (Impact: 38.8)
  * `createPropertyPath` **(Many-Argument Workhorses)** (Impact: 32.8)
    * *Intent:* /** * Creates a property paths for a given ObjectLiteral. * * @param metadata * @param entity * @par...
  * `replacePropertyNamesForTheWholeQuery` **(Compute Cores)** (Impact: 32.3)
    * *Intent:* /** * Replaces all entity's propertyName to name in the given SQL string. * * @param statement */
  * `createReturningExpression` **(Compute Cores)** (Impact: 29.2)
    * *Intent:* /** * Creates "RETURNING" / "OUTPUT" expression. * * @param returningType */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 60 instances
* *State Mutation (weighted view):* 201
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 213`, Structural Keywords (return/def/void/export) `structural_boundaries: 236`, Calls & Signatures With Arguments `args: 90`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 52`, State Mutation `state_mutation: 81`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 20`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 58`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.807
  * `Betweenness (structural):` 0.002236 | `Closeness (structural):` 0.302197
  * `Imports (Out-Degree: 30):` )
         else 
            if (typeof entityTarget ===, EntityTarget, ObjectLiteral, DataSource, OracleDriver, ReturningType, error, EntityPropertyNotFoundError...
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `test/functional/relations/multiple-primary-keys/multiple-primary-keys-one-to-one/multiple-primary-keys-one-to-one.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 5.692)
- **Top Global Matches:** file_cluster_7: 5.692, file_cluster_12: 6.88, file_cluster_5: 8.734
- **Magnitude:** 703.7 | **LOC:** 883 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 75.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.089; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (60.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (34.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 78 instances
* *Async & Concurrency (weighted view):* 488
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 150`, Calls & Signatures With Arguments `args: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 36`, State Mutation `state_mutation: 185`
* *Architecture:* Async & Concurrency `concurrency: 98`, Imports & Includes `import: 7`
* *Defense:* Test Assertions `test: 123`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.089
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` DataSource, test-utils, Category, Post, Tag, chai, reflect-metadata
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/driver/mysql/MysqlDriver.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.494)
- **Top Global Matches:** file_cluster_6: 8.494, file_cluster_4: 10.215, file_cluster_12: 15.913
- **Magnitude:** 695.66 | **LOC:** 1347 | **CtrlFlow:** 28.1% | **Authorship Centralization:** 55.6%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **31**; blast radius 0.288; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (98.4%), Mutation Surface (formerly State Flux) (95.4%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (71.5%)
- **Documentation Coverage:** 5.3571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `normalizeType` **(Compute Cores)** (Impact: 66.9)
    * *Intent:* /** * Creates a database type from a given column metadata. * * @param column * @param column.type *...
  * `prepareHydratedValue` **(Compute Cores)** (Impact: 62.3)
    * *Intent:* /** * Prepares given value to a value to be persisted, based on its column type or metadata. * * @pa...
  * `preparePersistentValue` **(Compute Cores)** (Impact: 50.6)
    * *Intent:* /** * Prepares given value to a value to be persisted, based on its column type and metadata. * * @p...
  * `findChangedColumns` **(Compute Cores)** (Impact: 42.1)
    * *Intent:* /** * Differentiate columns of this table and columns from the given column metadatas columns * and ...
  * `parseTableName` **(Compute Cores)** (Impact: 30.7)
    * *Intent:* /** * Parse a target table name or other types and return a normalized table definition. * * @param ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 38 instances
* *Async & Concurrency (weighted view):* 70
* *State Mutation (weighted view):* 123
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 174`, Structural Keywords (return/def/void/export) `structural_boundaries: 256`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, State Mutation `state_mutation: 47`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 20`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 57`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.288
  * `Betweenness (structural):` 0.001045 | `Closeness (structural):` 0.259273
  * `Imports (Out-Degree: 32):` ObjectLiteral, DataSource, error, ConnectionIsNotSetError, DriverPackageNotInstalledError, ColumnMetadata, EntityMetadata, PlatformTools...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `test/functional/entity-schema/embedded/plain-object/entity/Name.ts` (TYPESCRIPT) | Magnitude: 17.42 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Public / Exported Surface (api: 2), Class / Struct Declarations (class_start: 1)
- `test/github-issues/8681/issue-8681.test.ts` (TYPESCRIPT) | Magnitude: 28.6 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Async & Concurrency (concurrency: 12), Calls & Signatures With Arguments (args: 10)
- `packages/codemod/src/dependencies/index.ts` (TYPESCRIPT) | Magnitude: 5.7 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 5), Public / Exported Surface (api: 4), Space Indentation (indent_spaces: 2)
- `test/github-issues/5704/entity/Category.ts` (TYPESCRIPT) | Magnitude: 17.34 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Decorators, Annotations & Attributes (decorators: 4), Calls & Signatures With Arguments (args: 2)
- `test/functional/relations/lazy-relations/loading-via-base-entitiy-finders/entity/Post.ts` (TYPESCRIPT) | Magnitude: 17.34 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 8), Imports & Includes (import: 6), Decorators, Annotations & Attributes (decorators: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `test/github-issues/815/entity/Post.ts` (TYPESCRIPT) | Magnitude: 16.48 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Space Indentation (indent_spaces: 13), Decorators, Annotations & Attributes (decorators: 8), Imports & Includes (import: 8)
- `test/github-issues/3443/entity/category.ts` (TYPESCRIPT) | Magnitude: 15.68 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Space Indentation (indent_spaces: 4), Decorators, Annotations & Attributes (decorators: 3), Calls & Signatures With Arguments (args: 2)
- `test/github-issues/5898/entity/Album.ts` (TYPESCRIPT) | Magnitude: 15.68 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Space Indentation (indent_spaces: 4), Decorators, Annotations & Attributes (decorators: 3), Calls & Signatures With Arguments (args: 2)
- `test/github-issues/5898/entity/User.ts` (TYPESCRIPT) | Magnitude: 15.68 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Space Indentation (indent_spaces: 4), Decorators, Annotations & Attributes (decorators: 3), Calls & Signatures With Arguments (args: 2)
- `test/github-issues/8681/entity/item.entity.ts` (TYPESCRIPT) | Magnitude: 15.68 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Space Indentation (indent_spaces: 4), Decorators, Annotations & Attributes (decorators: 3), Calls & Signatures With Arguments (args: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `test/github-issues/7662/issue-7662.test.ts` (TYPESCRIPT) | Magnitude: 47.1 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Variable Declarations (core_var_decl: 14), Calls & Signatures With Arguments (args: 10)
- `test/github-issues/4415/results-templates.ts` (TYPESCRIPT) | Magnitude: 8.28 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 152), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 3), Variable Declarations (core_var_decl: 2)
- `test/functional/find-options/basic-usage/entity/Post.ts` (TYPESCRIPT) | Magnitude: 5.86 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Decorators, Annotations & Attributes (decorators: 8), Calls & Signatures With Arguments (args: 6)
- `test/github-issues/9977/entity/Post.ts` (TYPESCRIPT) | Magnitude: 5.86 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Decorators, Annotations & Attributes (decorators: 8), Calls & Signatures With Arguments (args: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/query-builder/ReturningResultsEntityUpdator.ts` (TYPESCRIPT) | Magnitude: 98.82 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 237), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Calls & Signatures With Arguments (args: 19), Branches & Conditionals (branch: 17)
- `src/platform/PlatformTools.ts` (TYPESCRIPT) | Magnitude: 103.26 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 136), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Imports & Includes (import: 28), Documentation Blocks (doc: 23)
- `src/persistence/subject-builder/OneToOneInverseSideSubjectBuilder.ts` (TYPESCRIPT) | Magnitude: 61.88 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Branches & Conditionals (branch: 10), Variable Declarations (core_var_decl: 9)
- `sample/sample25-insert-from-inverse-side/app.ts` (TYPESCRIPT) | Magnitude: 38.14 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Calls & Signatures With Arguments (args: 9), Closures & Lambdas (closures: 9)
- `test/github-issues/996/issue-996.test.ts` (TYPESCRIPT) | Magnitude: 71.04 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Async & Concurrency (concurrency: 10), Calls & Signatures With Arguments (args: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `test/github-issues/2464/entity/Foo.ts` (TYPESCRIPT) | Magnitude: 16.46 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Decorators, Annotations & Attributes (decorators: 6), Calls & Signatures With Arguments (args: 4)
- `test/functional/cascades/cascade-insert-complex/entity/Answer.ts` (TYPESCRIPT) | Magnitude: 16.52 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 6), Decorators, Annotations & Attributes (decorators: 5)
- `sample/sample10-mixed/entity/Image.ts` (TYPESCRIPT) | Magnitude: 16.56 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Decorators, Annotations & Attributes (decorators: 7), Calls & Signatures With Arguments (args: 6)
- `test/github-issues/1703/entity/UserToOrganizationEntity.ts` (TYPESCRIPT) | Magnitude: 16.44 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Decorators, Annotations & Attributes (decorators: 5), Calls & Signatures With Arguments (args: 4)
- `test/functional/query-builder/relation-id/many-to-one/embedded/entity/Counters.ts` (TYPESCRIPT) | Magnitude: 16.34 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Decorators, Annotations & Attributes (decorators: 5), Imports & Includes (import: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `test/functional/query-runner/add-column.test.ts` (TYPESCRIPT) | Magnitude: 122.22 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 151), Structural Keywords (return/def/void/export) (structural_boundaries: 52), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 31), Variable Declarations (core_var_decl: 24)
- `src/error/RepositoryNotTreeError.ts` (TYPESCRIPT) | Magnitude: 29.66 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Branches & Conditionals (branch: 6), State Mutation (state_mutation: 5)
- `src/driver/aurora-mysql/AuroraMysqlDataSourceOptions.ts` (TYPESCRIPT) | Magnitude: 16.3 | Delta: **0.146** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Immutability (const/readonly/final) (immutability_locks: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Branches & Conditionals (branch: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/driver/better-sqlite3/BetterSqlite3Driver.ts` (TYPESCRIPT) | Magnitude: 92.3 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 121), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Branches & Conditionals (branch: 18), Async & Concurrency (concurrency: 13)
- `packages/codemod/src/transforms/v1/relation-count.ts` (TYPESCRIPT) | Magnitude: 24.36 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 12), Public / Exported Surface (api: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `src/schema-builder/RdbmsSchemaBuilder.ts` (TYPESCRIPT) | Magnitude: 547.64 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1089), Structural Keywords (return/def/void/export) (structural_boundaries: 354), Calls & Signatures With Arguments (args: 144), Async & Concurrency (concurrency: 126)
- `src/commands/MigrationCreateCommand.ts` (TYPESCRIPT) | Magnitude: 33.06 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Branches & Conditionals (branch: 8), Calls & Signatures With Arguments (args: 8)
- `test/functional/cache/provider/MockQueryResultCache.ts` (TYPESCRIPT) | Magnitude: 150.84 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 221), Structural Keywords (return/def/void/export) (structural_boundaries: 59), Branches & Conditionals (branch: 22), Async & Concurrency (concurrency: 21)
- `src/metadata/EntityListenerMetadata.ts` (TYPESCRIPT) | Magnitude: 46.76 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Branches & Conditionals (branch: 11), Documentation Blocks (doc: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/index.ts` (TYPESCRIPT) | Magnitude: 191.54 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 236), Imports & Includes (import: 174), Public / Exported Surface (api: 173), Space Indentation (indent_spaces: 2)
- `src/error/index.ts` (TYPESCRIPT) | Magnitude: 74.16 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 58), Public / Exported Surface (api: 58), Imports & Includes (import: 58)
- `packages/codemod/src/transforms/v1/index.ts` (TYPESCRIPT) | Magnitude: 20.38 | Delta: **0.163** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 36), Imports & Includes (import: 34), Space Indentation (indent_spaces: 32), Public / Exported Surface (api: 4)
- `src/data-source/DataSourceOptions.ts` (TYPESCRIPT) | Magnitude: 16.7 | Delta: **0.184** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 36), Imports & Includes (import: 17), Space Indentation (indent_spaces: 17), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/error/InitializedRelationError.ts` (TYPESCRIPT) | Magnitude: 4.02 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 3), Public / Exported Surface (api: 2)
- `.github/workflows/tests.yml` (YAML) | Magnitude: 14.44 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 138), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Imports & Includes (import: 16), Branches & Conditionals (branch: 8)
- `test/functional/find-options/basic-usage/find-options-order.test.ts` (TYPESCRIPT) | Magnitude: 84.06 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 642), Structural Keywords (return/def/void/export) (structural_boundaries: 57), Async & Concurrency (concurrency: 45), Test Assertions (test: 23)
- `test/github-issues/4147/entity/Post.ts` (TYPESCRIPT) | Magnitude: 18.46 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 3), Class / Struct Declarations (class_start: 2)
- `test/functional/metadata-builder/metadata-args-storage/metadata-args-storage.test.ts` (TYPESCRIPT) | Magnitude: 16.56 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 5), Calls & Signatures With Arguments (args: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/decorator/Index.ts` (TYPESCRIPT) | Magnitude: 123.28 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Branches & Conditionals (branch: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Short-Circuit Boolean Operators (short_circuit: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `test/github-issues/1623/issue-1623.test.ts` (TYPESCRIPT) | Magnitude: 39.94 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Async & Concurrency (concurrency: 7), Imports & Includes (import: 6)
- `test/github-issues/4156/issue-4156.test.ts` (TYPESCRIPT) | Magnitude: 49.56 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Async & Concurrency (concurrency: 15), Calls & Signatures With Arguments (args: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `src/driver/sqlserver/SqlServerDriver.ts` (TYPESCRIPT) | Magnitude: 679.72 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 771), Structural Keywords (return/def/void/export) (structural_boundaries: 254), Branches & Conditionals (branch: 160), Short-Circuit Boolean Operators (short_circuit: 61)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `src/driver/mysql/MysqlDataSourceOptions.ts` (TYPESCRIPT) | Magnitude: 16.62 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Documentation Blocks (doc: 25), Immutability (const/readonly/final) (immutability_locks: 24), Branches & Conditionals (branch: 21)
- `sample/sample5-subscribers/subscriber/EverythingSubscriber.ts` (TYPESCRIPT) | Magnitude: 31.42 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Public / Exported Surface (api: 12), Calls & Signatures With Arguments (args: 11), Function Declarations (func_start: 11)
- `test/functional/schema-builder/add-column.test.ts` (TYPESCRIPT) | Magnitude: 52.78 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Variable Declarations (core_var_decl: 14), camelCase Names (design_camel_case: 11)
- `test/functional/indices/fulltext-index/fulltext-index.test.ts` (TYPESCRIPT) | Magnitude: 75.66 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Async & Concurrency (concurrency: 16), Variable Declarations (core_var_decl: 13)
- `test/functional/query-runner/drop-unique-constraint.test.ts` (TYPESCRIPT) | Magnitude: 80.36 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 159), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Async & Concurrency (concurrency: 24), Calls & Signatures With Arguments (args: 15)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `src/driver/cockroachdb/CockroachQueryRunner.ts` -> Churn: **79.68%** | Cog Load: 53.8588% | Debt: 11.8991%
- `src/driver/mysql/MysqlQueryRunner.ts` -> Churn: **79.68%** | Cog Load: 67.2982% | Debt: 0.0%
- `src/driver/aurora-mysql/AuroraMysqlQueryRunner.ts` -> Churn: **77.2%** | Cog Load: 62.5313% | Debt: 0.0%
- `src/driver/sap/SapQueryRunner.ts` -> Churn: **77.2%** | Cog Load: 60.486% | Debt: 0.0%
- `src/driver/sqlserver/SqlServerQueryRunner.ts` -> Churn: **74.49%** | Cog Load: 69.2522% | Debt: 7.6877%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `test/functional/tree-tables/update-remove/update-remove.test.ts` -> **Piotr Kuczynski** (100.0% isolated ownership) | Magnitude: 2526.04
- `src/driver/mongodb/typings.ts` -> **Naor Peled** (100.0% isolated ownership) | Magnitude: 1893.26
- `test/functional/relations/multiple-primary-keys/multiple-primary-keys-many-to-many/implicit-join-entity.test.ts` -> **Piotr Kuczynski** (100.0% isolated ownership) | Magnitude: 798.62
- `test/functional/tree-tables/closure-table/custom-join-column/custom-join-column.test.ts` -> **Piotr Kuczynski** (100.0% isolated ownership) | Magnitude: 313.2
- `test/functional/tree-tables/materialized-path/basic/materialized-path.test.ts` -> **Piotr Kuczynski** (100.0% isolated ownership) | Magnitude: 310.96

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/data-source/DataSource.ts` -> **Severity: 2.518** (Bridge: 0.0309 * Flux: 81.5165%)
- `src/query-builder/SelectQueryBuilder.ts` -> **Severity: 2.025** (Bridge: 0.0218 * Flux: 93.0288%)
- `test/utils/test-utils.ts` -> **Severity: 1.198** (Bridge: 0.012 * Flux: 100.0%)
- `src/decorator/entity/Entity.ts` -> **Severity: 0.992** (Bridge: 0.0198 * Flux: 50.0%)
- `src/persistence/SubjectExecutor.ts` -> **Severity: 0.727** (Bridge: 0.008 * Flux: 91.1632%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/util/ObjectUtils.ts` -> **Severity: 27.242** (Embedded: 0.3892 * Error Risk: 70.0%)
- `src/driver/sqlserver/MssqlParameter.ts` -> **Severity: 26.812** (Embedded: 0.2801 * Error Risk: 95.7245%)
- `src/subscriber/EntitySubscriberInterface.ts` -> **Severity: 24.728** (Embedded: 0.2975 * Error Risk: 83.1218%)
- `src/query-builder/WhereExpressionBuilder.ts` -> **Severity: 24.146** (Embedded: 0.3018 * Error Risk: 80.0%)
- `src/logger/Logger.ts` -> **Severity: 23.863** (Embedded: 0.2983 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/error/TypeORMError.ts` -> **Severity: 1424.1** (Blast Radius: 14.241 * Doc Risk: 100.0%)
- `src/metadata-args/MetadataArgsStorage.ts` -> **Severity: 914.913** (Blast Radius: 9.896 * Doc Risk: 92.4528%)
- `test/utils/test-utils.ts` -> **Severity: 635.222** (Blast Radius: 17.151 * Doc Risk: 37.037%)
- `src/platform/PlatformTools.ts` -> **Severity: 442.281** (Blast Radius: 12.588 * Doc Risk: 35.1351%)
- `src/util/InstanceChecker.ts` -> **Severity: 348.4** (Blast Radius: 3.484 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 370 literal sites + 1 sites through wrappers = 371

- `log` (function, debug_prints, primitive): 1 call sites in 1 files -- `src/platform/PlatformTools.ts`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 35673 call pairs -- scoped 49.4%, unique 0.0%, ambiguous 15.1%, external 35.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 35655 | 49.4% | 0.0% | 15.1% | 35.5% |
| javascript | 18 | 61.1% | 0.0% | 0.0% | 38.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 705 source files by call graph, 0 headers by include count, 2769 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/query-builder/SelectQueryBuilder.ts` | 223 (+92 possible) | 267 | 414 |
| `src/data-source/DataSource.ts` | 188 (+636 possible) | 94 | 121 |
| `src/schema-builder/table/Table.ts` | 139 (+3 possible) | 86 | 5 |
| `src/driver/DriverUtils.ts` | 85 (+6 possible) | 47 | 48 |
| `src/error/TypeORMError.ts` | 67 | 352 | 253 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| reflect-metadata | 793 | 793 | 0 |
| chai | 666 | 667 | 0 |
| jscodeshift | 39 | 40 | 0 |
| typeorm | 27 | 27 | 0 |
| sinon | 24 | 24 | 0 |
| yargs | 14 | 14 | 0 |
| ansis | 11 | 11 | 0 |
| app-root-path | 6 | 6 | 0 |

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
