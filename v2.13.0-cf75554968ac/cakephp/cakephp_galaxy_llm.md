# ARCHITECTURAL_BRIEF: cakephp
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/cakephp/cakephp.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1652 analyzed artifact(s), 222673 LOC.
- **Load-bearing artifact:** `src/TestSuite/TestCase.php` -- 365 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `tests/TestCase/ORM/TableTest.php` -- pulls in 59 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `tests/test_app/config/key.pem` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 1840 |
| Analyzed Artifacts (Scanned) | 1652 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 188 |
| Total LOC | 222673 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 89.8% |
| Dominant Lang | PHP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5546 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1518 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 4.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.2509 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 77 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PHP | 1562 | 217300 | 94.6% |
| JSON | 19 | 818 | 1.2% |
| PLAINTEXT | 18 | 2 | 1.1% |
| MARKDOWN | 17 | 0 | 1.0% |
| YAML | 11 | 484 | 0.7% |
| JAVASCRIPT | 8 | 4 | 0.5% |
| CSS | 7 | 636 | 0.4% |
| XML | 6 | 0 | 0.4% |
| MAKEFILE | 1 | 131 | 0.1% |
| PYTHON | 1 | 3254 | 0.1% |
| SHELL | 1 | 33 | 0.1% |
| HTML | 1 | 11 | 0.1% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 1649 |
| unknown | unknown | 2 |
| utf-8 | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 19%, Interface Declarations Files 18%, Declarative / Non-Code 16%, Parameter Forwarders Files 13%, Large Core Modules (3) 11%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1617 | 97.9% |
| Unknown | 2 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 33 | 2.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 188*

**Composition by Extension & Reason:**
- `.po`: 49x Excluded (Unsupported Extension: '.po')
- `.php`: 26x Excluded (ignored directory: Log), 15x Excluded (ignored directory: Debug), 4x Excluded (ignored directory: vendor)
- `.mo`: 31x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 13x Unsupported Format (.undeterminable), 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.dist`: 5x Unsupported Format (.dist), 2x Excluded (Unsupported Extension: '.dist')
- `.ini`: 5x Excluded (Unsupported Extension: '.ini')
- `.gif`: 4x Excluded (Explicitly Denied Extension: '.gif')
- `.jpg`: 3x Excluded (Explicitly Denied Extension: '.jpg'), 1x Excluded (Explicitly Denied Extension: '.JPG')
- `.neon`: 3x Excluded (Unsupported Extension: '.neon')
- `.swf`: 2x Excluded (Unsupported Extension: '.swf')
- `.pdf`: 2x Excluded (Explicitly Denied Extension: '.pdf')
- `.xml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.html`: 1x Excluded (ignored directory: Debug)
- `.txt`: 1x Excluded (ignored directory: Log)
- `.md`: 1x Excluded (ignored directory: Log)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 73.8 | 9.9 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 89.1 | 40.5 | 50.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 22.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 1.4 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 74.4 | 6.9 | 4.3 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 98.8 | 0.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 36.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 6.6 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.9 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 5.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 9.2 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.3 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 9928 | 740 | 14 | `tests/TestCase/Database/Query/SelectQueryTest.php` |
| cleanup | 642 | 203 | 1 | `contrib/git-filter-repo` |
| guards | 7873 | 953 | 12 | `contrib/git-filter-repo` |
| danger | 1346 | 357 | 2 | `contrib/git-filter-repo` |
| concurrency | 54 | 23 | 0 | `tests/TestCase/Cache/Engine/MemcachedEngineTest.php` |
| connectivity | 13046 | 1217 | 19 | `tests/TestCase/ORM/TableTest.php` |
| io | 492 | 89 | 0 | `contrib/git-filter-repo` |
| crypto | 0 | 0 | 0 | - |
| ipc | 218 | 32 | 0 | `contrib/git-filter-repo` |
| time | 989 | 112 | 0 | `tests/TestCase/I18n/DateTimeTest.php` |
| serialization | 325 | 75 | 0 | `tests/TestCase/Controller/ControllerFactoryTest.php` |
| regex | 239 | 80 | 0 | `contrib/git-filter-repo` |
| events | 215 | 42 | 0 | `tests/TestCase/TestSuite/LogTestTraitTest.php` |
| tests | 15208 | 397 | 19 | `tests/TestCase/Validation/ValidationTest.php` |
| docs | 16944 | 1367 | 24 | `tests/TestCase/ORM/TableTest.php` |
| debt | 545 | 153 | 0 | `tests/TestCase/Datasource/ModelAwareTraitTest.php` |
| mutation | 42254 | 1175 | 59 | `contrib/git-filter-repo` |
| dead_code | 9893 | 927 | 15 | `tests/TestCase/ORM/TableTest.php` |
| credential | 77 | 11 | 0 | `tests/TestCase/Utility/TextTest.php` |
| threat | 43 | 18 | 0 | `src/Http/Middleware/CsrfProtectionMiddleware.php` |
| ml_ai | 286 | 36 | 0 | `tests/TestCase/Database/Query/SelectQueryTest.php` |
| ui | 557 | 160 | 0 | `tests/TestCase/Error/Renderer/WebExceptionRendererTest.php` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `contrib/git-filter-repo` (Hits: 201)
- `tests/TestCase/Core/PluginConfigTest.php` (Hits: 22)
- `tests/TestCase/Command/I18nExtractCommandTest.php` (Hits: 15)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **TestCase.php** (`src/TestSuite/TestCase.php`) — 365 inbound connections
2. **InvalidArgumentException.php** (`src/Cache/Exception/InvalidArgumentException.php`) — 191 inbound connections
3. **CakeException.php** (`src/Core/Exception/CakeException.php`) — 185 inbound connections
4. **Configure.php** (`src/Core/Configure.php`) — 107 inbound connections
5. **Table.php** (`src/ORM/Table.php`) — 87 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **TableTest.php** (`tests/TestCase/ORM/TableTest.php`) — 59 outbound dependencies
2. **ExceptionsTest.php** (`tests/TestCase/ExceptionsTest.php`) — 58 outbound dependencies
3. **IntegrationTestTrait.php** (`src/TestSuite/IntegrationTestTrait.php`) — 57 outbound dependencies
4. **Table.php** (`src/ORM/Table.php`) — 47 outbound dependencies
5. **WebExceptionRendererTest.php** (`tests/TestCase/Error/Renderer/WebExceptionRendererTest.php`) — 45 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_compute_metadata` **(Many-Argument Workhorses)** (@ `contrib/git-filter-repo`) -> Impact: **127.6** | LOC: 192
  * *Intent:* # # First, handle commit_renames # old_commit_renames = dict() if not self._already_ran: commit_renames = {old: new for old, new in self._commit_renam...
- `calculate` **(Compute Cores)** (@ `src/I18n/PluralRules.php`) -> Impact: **120.4** | LOC: 53
  * *Intent:* /** * Returns the plural form number for the passed locale corresponding * to the countable provided in $n. * * @param string $locale The locale to ge...
- `_tweak_commit` **(Many-Argument Workhorses)** (@ `contrib/git-filter-repo`) -> Impact: **104.3** | LOC: 207
- `match` **(Defensive Guards)** (@ `src/Routing/Route/Route.php`) -> Impact: **98.9** | LOC: 142
  * *Intent:* /** * Check if a URL array matches this route instance. * * If the URL matches the route parameters and settings, then * return a generated string URL...
- `columnDefinitionSql` **(Defensive Guards)** (@ `src/Database/Schema/MysqlSchemaDialect.php`) -> Impact: **92.9** | LOC: 217
  * *Intent:* /** * Create a SQL snippet for a column based on the array shape * that `describeColumns()` creates. * * @param array $column The column metadata * @r...
- `_convertColumn` **(Many-Argument Workhorses)** (@ `src/Database/Schema/SqlserverSchemaDialect.php`) -> Impact: **90.3** | LOC: 107
  * *Intent:* /** * Convert a column definition to the abstract types. * * The returned type will be a type that * Cake\Database\TypeFactory can handle. * * @param ...
- `sanity_check` **(Many-Argument Workhorses)** (@ `contrib/git-filter-repo`) -> Impact: **90.1** | LOC: 122
- `assertHtml` **(Many-Argument Workhorses)** (@ `src/TestSuite/TestCase.php`) -> Impact: **87.6** | LOC: 152
  * *Intent:* * [ * ['input' => ['name', 'id' => 'preg:/FieldName\d+/']], * 'preg:/My\s+field/' * ] * ``` * * Important: This function is very forgiving about white...
- `write_report` **(Many-Argument Workhorses)** (@ `contrib/git-filter-repo`) -> Impact: **71.3** | LOC: 248
- `_filter_files` **(Many-Argument Workhorses)** (@ `contrib/git-filter-repo`) -> Impact: **71.1** | LOC: 105

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `tests/test_app/config` | 16 | 10169.2 | 0.0% | 0.0% |
| `tests/TestCase/ORM` | 23 | 5145.26 | 2.91% | 0.0% |
| `src/Database/Schema` | 17 | 4955.43 | 24.28% | 73.11% |
| `src/ORM` | 23 | 4739.66 | 20.81% | 36.85% |
| `src/View/Helper` | 10 | 4441.48 | 35.8% | 57.92% |
| `tests/TestCase/View/Helper` | 9 | 4279.48 | 11.55% | 0.0% |
| `src/Validation` | 10 | 4109.52 | 19.66% | 45.15% |
| `src/Utility` | 12 | 3560.14 | 24.69% | 24.97% |
| `src/Http` | 26 | 3522.2 | 22.33% | 53.92% |
| `src/Database` | 24 | 2860.89 | 17.56% | 43.55% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/Cache/Engine/NullEngine.php` -> **100.0%** Exposure
- `src/Database/Schema/UniqueKey.php` -> **100.0%** Exposure
- `src/I18n/Package.php` -> **100.0%** Exposure
- `src/View/Form/NullContext.php` -> **100.0%** Exposure
- `src/Database/Schema/Constraint.php` -> **99.9998%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `contrib/validate-deprecation-aliases.php` -> **100.0%** Exposure
- `contrib/validate-split-packages-phpstan.php` -> **100.0%** Exposure
- `contrib/validate-split-packages.php` -> **100.0%** Exposure
- `src/Collection/CollectionInterface.php` -> **100.0%** Exposure
- `src/Collection/CollectionTrait.php` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/TestCase/ORM/TableTest.php` -> **263** Orphaned Functions | **0** Duplicates
- `tests/TestCase/View/Helper/FormHelperTest.php` -> **234** Orphaned Functions | **0** Duplicates
- `tests/TestCase/Database/Query/SelectQueryTest.php` -> **145** Orphaned Functions | **0** Duplicates
- `tests/TestCase/Validation/ValidatorTest.php` -> **142** Orphaned Functions | **0** Duplicates
- `tests/TestCase/Collection/CollectionTest.php` -> **137** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `tests/Fixture/AuthUsersFixture.php` -> **100.0%** Exposure
- `tests/Fixture/UsersFixture.php` -> **100.0%** Exposure
- `tests/TestCase/Http/Client/Auth/OauthTest.php` -> **99.9991%** Exposure
- `tests/TestCase/ORM/TableTest.php` -> **72.7757%** Exposure
- `tests/TestCase/Utility/HashTest.php` -> **60.2917%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `6760` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `tests/test_app/config/key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.245
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_app/config/key_with_passphrase.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.245
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/Validation/Validator.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.018)
- **Top Global Matches:** file_cluster_15: 6.018, file_cluster_16: 7.568, file_cluster_4: 8.026
- **Magnitude:** 2491.34 | **LOC:** 3252 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **10**; blast radius 0.883; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (90.8%), Guard Balance (formerly Safety Score) (82.4%), Complexity Load (formerly Cognitive Load) (36.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validate` **(Many-Argument Workhorses)** (Impact: 36.5)
    * *Intent:* /** * Validates and returns an array of failed fields and their error messages. * * @param array<str...
  * `isEmpty` **(Stateful Encapsulated Methods)** (Impact: 35.2)
    * *Intent:* /** * Returns true if the field is empty in the passed data array * * @param mixed $data Value to ch...
  * `_processRules` **(Many-Argument Workhorses)** (Impact: 28.8)
    * *Intent:* /** * Iterates over each rule in the validation set and collects the errors resulting * from executi...
  * `creditCard` **(Many-Argument Workhorses)** (Impact: 24.5)
    * *Intent:* /** * Add a credit card rule to a field. * * @param string $field The field you want to apply the ru...
  * `addNestedMany` **(Many-Argument Workhorses)** (Impact: 22.1)
    * *Intent:* * * This method assumes that the sub-document has a 1:N relationship with the parent. * * The provid...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 422 instances
* *State Mutation (weighted view):* 1297
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 350`, Structural Keywords (return/def/void/export) `structural_boundaries: 273`, Calls & Signatures With Arguments `args: 112`, Function Declarations `func_start: 105`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 453`, Unreferenced Definitions `unreferenced_by_name: 75`
* *Architecture:* Public / Exported Surface `api: 109`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 128`, Immutability (const/readonly/final) `immutability_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.883
  * `Betweenness (structural):` 0.000235 | `Closeness (structural):` 0.007219
  * `Imports (Out-Degree: 3):` ArrayAccess, ArrayIterator, BackedEnum, Cake\I18n\__d, Closure, Countable, InvalidArgumentException, IteratorAggregate...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `tests/TestCase/View/Helper/FormHelperTest.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 8.911)
- **Top Global Matches:** file_cluster_11: 8.911, file_cluster_2: 9.434, file_cluster_15: 9.445
- **Magnitude:** 2040.4 | **LOC:** 9567 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **41**; blast radius 0.245; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (56.6%), Complexity Load (formerly Cognitive Load) (17.2%), Connectivity (formerly Api Exposure) (11.6%)
- **Documentation Coverage:** 2.1142% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testControlMaxLengthEntityContext` **(I/O & Config Routines)** (Impact: 6.5)
    * *Intent:* /** * testControlMaxLengthEntityContext method * * Test control() with maxlength attribute in Entity...
  * `testCreateTypeOptions` **(Many-Argument Workhorses)** (Impact: 5.2)
    * *Intent:* /** * test the create() method */
  * `testFormSecuredControlPostLink` **(I/O & Config Routines)** (Impact: 5.2)
    * *Intent:* /** * Test that postLink() with additional data generates a valid secure token. */
  * `testHabtmSelectBox` **(I/O & Config Routines)** (Impact: 5.0)
    * *Intent:* /** * testHabtmSelectBox method * * Test generation of habtm select boxes. */
  * `setUp` **(I/O & Config Routines)** (Impact: 3.2)
    * *Intent:* /** * setUp method */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 1177
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 387`, Calls & Signatures With Arguments `args: 244`, Function Declarations `func_start: 237`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1161`, TODO / Stub Markers `planned_debt: 16`, Unreferenced Definitions `unreferenced_by_name: 234`
* *Architecture:* Public / Exported Surface `api: 235`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 239`, Test Assertions `test: 92`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.245
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 34):` ArrayObject, Cake\Chronos\ChronosTime, Cake\Collection\Collection, Cake\Core\Configure, Cake\Core\Exception\CakeException, Cake\Database\Type\EnumType, Cake\Form\Form, Cake\Form\FormProtector...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/TestCase/ORM/TableTest.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.411)
- **Top Global Matches:** file_cluster_11: 6.411, file_cluster_15: 7.577, file_cluster_2: 7.958
- **Magnitude:** 1974.52 | **LOC:** 6661 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 40.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **59**; blast radius 0.245; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (72.8%), Guard Balance (formerly Safety Score) (53.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.4%), Connectivity (formerly Api Exposure) (12.4%)
- **Documentation Coverage:** 7.037% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setUp` **(I/O & Config Routines)** (Impact: 7.0)
  * `testCallbackArgumentTypes` **(I/O & Config Routines)** (Impact: 6.1)
    * *Intent:* /** * Tests that the callbacks receive the expected types of arguments. */
  * `testSaveManyResultSet` **(I/O & Config Routines)** (Impact: 5.1)
    * *Intent:* /** * Test saveMany() with ResultSet instance */
  * `testSetSchemaLongIdentifiers` **(I/O & Config Routines)** (Impact: 4.2)
    * *Intent:* /** * Tests schema method with long identifiers */
  * `testSaveManyFailedWithException` **(Defensive Guards)** (Impact: 4.2)
    * *Intent:* /** * Test saveMany() with failed save due to an exception */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 28 instances
* *Api Near Db Sink:* 1 instances
* *Manual Memory Allocation (weighted view):* 261
* *State Mutation (weighted view):* 1045
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 780`, Calls & Signatures With Arguments `args: 359`, Function Declarations `func_start: 271`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 989`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 263`
* *Architecture:* Public / Exported Surface `api: 269`, Imports & Includes `import: 59`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 276`, Test Assertions `test: 620`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.245
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 43):` ArrayObject, AssertionError, BadMethodCallException, Cake\Collection\Collection, Cake\Core\Exception\CakeException, Cake\Database\Connection, Cake\Database\Driver\Sqlserver, Cake\Database\Exception\DatabaseException...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/View/Helper/FormHelper.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.605)
- **Top Global Matches:** file_cluster_4: 5.605, file_cluster_16: 9.371, file_cluster_15: 9.418
- **Magnitude:** 1898.32 | **LOC:** 2750 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **24**; blast radius 0.303; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (78.1%), Complexity Load (formerly Cognitive Load) (36.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (33.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `control` **(Many-Argument Workhorses)** (Impact: 59.6)
    * *Intent:* * option you will also need to modify the default `checkboxWrapper` template to include the * `{{inp...
  * `create` **(Many-Argument Workhorses)** (Impact: 52.5)
    * *Intent:* * the templates you want to load, or an array of templates to use. * - `context` Additional options ...
  * `postLink` **(Many-Argument Workhorses)** (Impact: 39.4)
    * *Intent:* * HTTP/1.1 DELETE request. Defaults to 'post'. * - `confirm` - Confirm message to show. Form executi...
  * `_initInputField` **(Defensive Guards)** (Impact: 36.0)
    * *Intent:* * - `disabled` - mixed - Either a boolean indicating disabled state, or the string in * a numericall...
  * `error` **(Many-Argument Workhorses)** (Impact: 30.8)
    * *Intent:* * Uses the `error`, `errorList` and `errorItem` templates. The `errorList` and * `errorItem` templat...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 340 instances
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 1120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 247`, Structural Keywords (return/def/void/export) `structural_boundaries: 199`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 440`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 45`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 83`, Documentation Blocks `doc: 82`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 47`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.303
  * `Betweenness (structural):` 5.2e-05 | `Closeness (structural):` 0.002423
  * `Imports (Out-Degree: 19):` BackedEnum, Cake\Core\Configure, Cake\Core\Exception\CakeException, Cake\Core\deprecationWarning, Cake\Core\h, Cake\Database\TypeFactory, Cake\Database\Type\EnumLabelInterface, Cake\Database\Type\EnumType...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/ORM/Table.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.949)
- **Top Global Matches:** file_cluster_4: 6.949, file_cluster_15: 7.093, file_cluster_16: 7.751
- **Magnitude:** 1424.92 | **LOC:** 3325 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **87** in-repo importer(s); it depends on **47**; blast radius 13.153; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (68.4%), Debt Markers (formerly Tech Debt) (62.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `invokeFinder` **(Many-Argument Workhorses)** (Impact: 60.5)
    * *Intent:* /** * @internal * @template TSubject of \Cake\Datasource\EntityInterface|array * @param \Closure $ca...
  * `_processSave` **(Many-Argument Workhorses)** (Impact: 38.2)
    * *Intent:* /** * Performs the actual saving of an entity based on the passed options. * * @param \Cake\Datasour...
  * `get` **(Many-Argument Workhorses)** (Impact: 33.0)
    * *Intent:* * @param mixed $primaryKey primary key value to find * @param array|string $finder The finder to use...
  * `_saveMany` **(Many-Argument Workhorses)** (Impact: 31.8)
    * *Intent:* /** * @template TSavedEntity of \Cake\Datasource\EntityInterface * @param iterable<TSavedEntity> $en...
  * `_insert` **(Many-Argument Workhorses)** (Impact: 26.1)
    * *Intent:* /** * Auxiliary function to handle the insert of an entity's data in the table * * @param \Cake\Data...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 208 instances
* *Api Near Db Sink:* 1 instances
* *Manual Memory Allocation (weighted view):* 35
* *State Mutation (weighted view):* 691
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 203`, Structural Keywords (return/def/void/export) `structural_boundaries: 356`, Calls & Signatures With Arguments `args: 105`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 275`, Unreferenced Definitions `unreferenced_by_name: 41`
* *Architecture:* Public / Exported Surface `api: 80`, Imports & Includes `import: 47`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 56`, Documentation Blocks `doc: 128`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.153
  * `Betweenness (structural):` 0.013834 | `Closeness (structural):` 0.167013
  * `Imports (Out-Degree: 33):` ArrayObject, BadMethodCallException, Cake\Collection\CollectionInterface, Cake\Core\App, Cake\Core\Configure, Cake\Core\Exception\CakeException, Cake\Core\deprecationWarning, Cake\Core\namespaceSplit...
  * `Imported By (In-Degree: 87):` (Excluded from Brief to save tokens)

### `tests/TestCase/Database/Query/SelectQueryTest.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.675)
- **Top Global Matches:** file_cluster_11: 7.675, file_cluster_10: 7.995, file_cluster_15: 8.636
- **Magnitude:** 1410.66 | **LOC:** 4456 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **31**; blast radius 0.245; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (84.9%), Guard Balance (formerly Safety Score) (57.4%), Complexity Load (formerly Cognitive Load) (14.6%), Connectivity (formerly Api Exposure) (11.5%)
- **Documentation Coverage:** 13.4948% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testIdentifierCollation` **(Defensive Guards)** (Impact: 10.8)
    * *Intent:* /** * Tests setting identifier collation. */
  * `testStringExpression` **(Defensive Guards)** (Impact: 10.7)
    * *Intent:* /** * Tests creating StringExpression. */
  * `testSelectWhereOperatorMethods` **(Callbacks & Closures)** (Impact: 9.8)
    * *Intent:* /** * Tests using where conditions with operator methods */
  * `testSQLFunctions` **(I/O & Config Routines)** (Impact: 9.8)
    * *Intent:* /** * Tests that functions are correctly transformed and their parameters are bound */
  * `testDecorateResults` **(Callbacks & Closures)** (Impact: 7.5)
    * *Intent:* /** * Tests stacking decorators for results and resetting the list of decorators */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 57 instances
* *Api Near Db Sink:* 5 instances
* *State Mutation (weighted view):* 827
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 698`, Calls & Signatures With Arguments `args: 216`, Function Declarations `func_start: 145`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 713`, Unreferenced Definitions `unreferenced_by_name: 145`
* *Architecture:* Public / Exported Surface `api: 146`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 131`, Test Assertions `test: 255`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.245
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 24):` ArrayIterator, Cake\Collection\collection, Cake\Database\Connection, Cake\Database\DriverFeatureEnum, Cake\Database\Driver\Mysql, Cake\Database\Driver\Postgres, Cake\Database\Driver\Sqlite, Cake\Database\Driver\Sqlserver...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/Validation/Validation.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.34)
- **Top Global Matches:** file_cluster_15: 6.34, file_cluster_16: 7.347, file_cluster_12: 8.14
- **Magnitude:** 1258.0 | **LOC:** 1977 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **15**; blast radius 0.796; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (81.8%), Guard Balance (formerly Safety Score) (71.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (49.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `creditCard` **(Many-Argument Workhorses)** (Impact: 39.0)
    * *Intent:* /** * Validation of credit card numbers. * Returns true if $check is in the proper credit card forma...
  * `datetime` **(Many-Argument Workhorses)** (Impact: 31.9)
    * *Intent:* * Time is validated as 24hr (HH:MM[:SS][.FFFFFF]) or am/pm ([H]H:MM[a|p]m) * * Seconds and fractiona...
  * `checkEnum` **(Many-Argument Workhorses)** (Impact: 28.9)
    * *Intent:* /** * @param mixed $check * @param class-string $enumClassName * @param array<string, mixed> $option...
  * `decimal` **(Many-Argument Workhorses)** (Impact: 28.1)
    * *Intent:* * Be aware that the currently set locale is being used to determine * the decimal and thousands sepa...
  * `multiple` **(Many-Argument Workhorses)** (Impact: 27.7)
    * *Intent:* /** * Validates a multiple select. Comparison is case sensitive by default. * * Valid Options * * - ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 168 instances
* *State Mutation (weighted view):* 561
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 179`, Structural Keywords (return/def/void/export) `structural_boundaries: 262`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 225`, Unreferenced Definitions `unreferenced_by_name: 41`
* *Architecture:* Public / Exported Surface `api: 70`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Documentation Blocks `doc: 83`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.796
  * `Betweenness (structural):` 0.000211 | `Closeness (structural):` 0.008644
  * `Imports (Out-Degree: 4):` BackedEnum, Cake\Chronos\ChronosDate, Cake\Chronos\ChronosTime, Cake\Core\Exception\CakeException, Cake\I18n\DateTime, Cake\Utility\Text, Countable, DateTimeInterface...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/Utility/Hash.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.1)
- **Top Global Matches:** file_cluster_6: 7.1, file_cluster_8: 12.362, file_cluster_4: 13.938
- **Magnitude:** 1226.0 | **LOC:** 1286 | **CtrlFlow:** 34.6% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **43** in-repo importer(s); it depends on **10**; blast radius 11.147; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.4%), Debt Markers (formerly Tech Debt) (41.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (40.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_matches` **(Many-Argument Workhorses)** (Impact: 60.2)
    * *Intent:* /** * Checks whether $data matches the attribute patterns * * @param \ArrayAccess<array-key, mixed>|...
  * `combine` **(Many-Argument Workhorses)** (Impact: 59.3)
    * *Intent:* /** * Creates an associative array using `$keyPath` as the path to build its keys, and optionally * ...
  * `sort` **(Many-Argument Workhorses)** (Impact: 53.4)
    * *Intent:* * ``` * Hash::sort($data, 'some.attribute', 'asc', ['type' => 'regular', 'ignoreCase' => true]); * `...
  * `get` **(Defensive Guards)** (Impact: 39.5)
    * *Intent:* * Get a single value specified by $path out of $data. * Does not support the full dot notation featu...
  * `extract` **(Many-Argument Workhorses)** (Impact: 37.8)
    * *Intent:* * - `1.User.name` Get the name of the user at index 1. * - `{n}.User.name` Get the name of every use...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 200 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 612
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 197`, Structural Keywords (return/def/void/export) `structural_boundaries: 133`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 212`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 39`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.147
  * `Betweenness (structural):` 0.001793 | `Closeness (structural):` 0.193917
  * `Imports (Out-Degree: 3):` ArrayAccess, Cake\Core\Exception\CakeException, InvalidArgumentException, SORT_ASC, SORT_DESC, SORT_LOCALE_STRING, SORT_NATURAL, SORT_NUMERIC...
  * `Imported By (In-Degree: 43):` (Excluded from Brief to save tokens)

### `src/Mailer/Message.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.35)
- **Top Global Matches:** file_cluster_4: 6.35, file_cluster_15: 7.844, file_cluster_16: 8.734
- **Magnitude:** 1213.72 | **LOC:** 1947 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 0.508; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (93.6%), Guard Balance (formerly Safety Score) (77.4%), Complexity Load (formerly Cognitive Load) (45.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wrap` **(Many-Argument Workhorses)** (Impact: 64.0)
    * *Intent:* /** * Wrap the message to follow the RFC 2822 - 2.1.1 * * @param string|null $message Message to wra...
  * `getHeaders` **(Compute Cores)** (Impact: 29.3)
    * *Intent:* * ### Includes: * * - `from` * - `replyTo` * - `readReceipt` * - `returnPath` * - `to` * - `cc` * - ...
  * `setAttachments` **(Defensive Guards)** (Impact: 28.1)
    * *Intent:* * ] * ]); * ``` * * The `contentId` key allows you to specify an inline attachment. In your email te...
  * `generateMessage` **(I/O & Config Routines)** (Impact: 21.4)
    * *Intent:* /** * Generate full message. * * @return array<string> */
  * `addAttachment` **(Many-Argument Workhorses)** (Impact: 15.6)
    * *Intent:* /** * Add attachment. * * @param \Psr\Http\Message\UploadedFileInterface|string $path Path to the fi...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 199 instances
* *State Mutation (weighted view):* 680
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 176`, Structural Keywords (return/def/void/export) `structural_boundaries: 216`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 78`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 282`, Unreferenced Definitions `unreferenced_by_name: 50`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 71`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 116`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.508
  * `Betweenness (structural):` 2.1e-05 | `Closeness (structural):` 0.001363
  * `Imports (Out-Degree: 6):` Cake\Core\Configure, Cake\Core\env, Cake\Http\Client\FormDataPart, Cake\Utility\Hash, Cake\Utility\Security, Cake\Utility\Text, Closure, InvalidArgumentException...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tests/TestCase/Validation/ValidatorTest.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.155)
- **Top Global Matches:** file_cluster_11: 7.155, file_cluster_15: 8.312, file_cluster_10: 8.773
- **Magnitude:** 1155.66 | **LOC:** 3215 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.245; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (58.6%), Complexity Load (formerly Cognitive Load) (15.5%), Connectivity (formerly Api Exposure) (12.2%)
- **Documentation Coverage:** 4.1096% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assertProxyMethod` **(Stateful Encapsulated Methods)** (Impact: 16.1)
    * *Intent:* /** * Tests that a rule in the Validator class exists and was configured as expected. * * @param Val...
  * `assertValidationMessage` **(Stateful Encapsulated Methods)** (Impact: 12.7)
    * *Intent:* /** * Assert for the data validation message for a given field's rule for a I18n-enabled & a I18n-di...
  * `testNestedManyValidationWithParentContextAndIndex` **(I/O & Config Routines)** (Impact: 6.5)
    * *Intent:* /** * Test that nested many validators receive parent context and index information */
  * `testNestedValidationWithParentContext` **(I/O & Config Routines)** (Impact: 4.3)
    * *Intent:* /** * Test that nested validators receive parent context information */
  * `testMethodsWithExtraArguments` **(I/O & Config Routines)** (Impact: 3.4)
    * *Intent:* /** * Tests that it is possible to pass extra arguments to the validation function * and it still ge...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 12 instances
* *Manual Memory Allocation (weighted view):* 177
* *State Mutation (weighted view):* 660
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 376`, Calls & Signatures With Arguments `args: 156`, Function Declarations `func_start: 147`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 636`, Unreferenced Definitions `unreferenced_by_name: 142`
* *Architecture:* Public / Exported Surface `api: 147`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 143`, Test Assertions `test: 224`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.245
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` Cake\TestSuite\TestCase, Cake\Validation\Validation, Cake\Validation\ValidationRule, Cake\Validation\ValidationSet, Cake\Validation\Validator, InvalidArgumentException, Laminas\Diactoros\UploadedFile, TestApp\Model\Enum\ArticleStatus...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/Utility/Text.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.025)
- **Top Global Matches:** file_cluster_4: 6.025, file_cluster_6: 7.932, file_cluster_9: 13.165
- **Magnitude:** 1133.68 | **LOC:** 1194 | **CtrlFlow:** 22.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **6**; blast radius 6.457; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.1%), Debt Markers (formerly Tech Debt) (45.6%), Complexity Load (formerly Cognitive Load) (35.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_substr` **(Many-Argument Workhorses)** (Impact: 57.6)
    * *Intent:* /** * Return part of a string. * * ### Options: * * - `html` If true, HTML entities will be handled ...
  * `tokenize` **(Many-Argument Workhorses)** (Impact: 50.5)
    * *Intent:* /** * Tokenizes a string using $separator, ignoring any instance of $separator that appears between ...
  * `truncate` **(Many-Argument Workhorses)** (Impact: 48.6)
    * *Intent:* * * ### Options: * * - `ellipsis` Will be used as ending and appended to the trimmed string * - `exa...
  * `_wordWrap` **(Many-Argument Workhorses)** (Impact: 24.4)
    * *Intent:* /** * Unicode aware version of wordwrap as helper method. * * @param string $text The text to format...
  * `insert` **(Many-Argument Workhorses)** (Impact: 22.1)
    * *Intent:* * - before: The character or string in front of the name of the variable placeholder (Defaults to `:...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 225 instances
* *State Mutation (weighted view):* 705
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 146`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 255`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 35`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.457
  * `Betweenness (structural):` 0.001942 | `Closeness (structural):` 0.153542
  * `Imports (Out-Degree: 3):` Cake\Core\Configure, Cake\Core\Exception\CakeException, Cake\I18n\__d, Closure, InvalidArgumentException, Transliterator
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `tests/TestCase/ORM/Query/SelectQueryTest.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.868)
- **Top Global Matches:** file_cluster_10: 6.868, file_cluster_11: 7.115, file_cluster_2: 8.058
- **Magnitude:** 1080.9 | **LOC:** 4176 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 33.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **34**; blast radius 0.245; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (36.6%), Connectivity (formerly Api Exposure) (11.4%), Complexity Load (formerly Cognitive Load) (8.5%)
- **Documentation Coverage:** 5.1471% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testWith` **(I/O & Config Routines)** (Impact: 6.3)
    * *Intent:* /** * Tests ORM query using with CTE. */
  * `testFormatResultsBelongsToMany` **(I/O & Config Routines)** (Impact: 6.1)
    * *Intent:* /** * Tests that belongsToMany associations are also correctly hydrated */
  * `testBelongsToManyEagerLoadingNoHydration` **(I/O & Config Routines)** (Impact: 5.9)
    * *Intent:* /** * Tests that BelongsToMany associations are correctly eager loaded. * Also that the query object...
  * `testFormatDeepDistantAssociationRecords` **(Callbacks & Closures)** (Impact: 4.5)
    * *Intent:* /** * Tests that formatters cna be applied to deep associations that are fetched using * additional ...
  * `testFilteringByBelongsToManyNoHydration` **(I/O & Config Routines)** (Impact: 4.2)
    * *Intent:* /** * Tests that BelongsToMany associations are correctly eager loaded. * Also that the query object...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 569
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 489`, Calls & Signatures With Arguments `args: 246`, Function Declarations `func_start: 136`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 533`, Unreferenced Definitions `unreferenced_by_name: 133`
* *Architecture:* Public / Exported Surface `api: 135`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 134`, Test Assertions `test: 216`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.245
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 29):` AssertionError, Cake\Cache\CacheEngine, Cake\Cache\Engine\FileEngine, Cake\Database\Connection, Cake\Database\DriverFeatureEnum, Cake\Database\Driver\Mysql, Cake\Database\Driver\Sqlite, Cake\Database\Exception\DatabaseException...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/View/Helper/PaginatorHelper.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.672)
- **Top Global Matches:** file_cluster_4: 5.672, file_cluster_16: 9.047, file_cluster_15: 9.133
- **Magnitude:** 951.08 | **LOC:** 1322 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 0.264; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (77.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (40.4%), Complexity Load (formerly Cognitive Load) (36.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sort` **(Many-Argument Workhorses)** (Impact: 60.1)
    * *Intent:* * * - `escape` Whether you want the contents html entity encoded, defaults to true. * - `direction` ...
  * `generateUrlParams` **(Defensive Guards)** (Impact: 37.9)
    * *Intent:* /** * Merges passed URL options with current pagination state to generate a pagination URL. * * @par...
  * `limitControl` **(Many-Argument Workhorses)** (Impact: 28.9)
    * *Intent:* /** * Dropdown select for pagination limit. * This will generate a wrapping form. * * Options: * - `...
  * `_toggledLink` **(Many-Argument Workhorses)** (Impact: 27.0)
    * *Intent:* /** * Generate an active/inactive link for next/prev methods. * * @param string|false $text The enab...
  * `prepareLimitOptions` **(Stateful Encapsulated Methods)** (Impact: 17.6)
    * *Intent:* /** * Prepare and filter limit options for limitControl. * * Handles generating limits from steps, a...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 165 instances
* *State Mutation (weighted view):* 546
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 126`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 216`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 39`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.264
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.000606
  * `Imports (Out-Degree: 12):` Cake\Core\Exception\CakeException, Cake\Core\h, Cake\Datasource\Paging\PaginatedInterface, Cake\Datasource\Paging\SortField, Cake\I18n\__, Cake\Utility\Hash, Cake\Utility\Inflector, Cake\View\Helper...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/TestCase/Routing/RouterTest.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.16)
- **Top Global Matches:** file_cluster_11: 7.16, file_cluster_15: 8.099, file_cluster_2: 8.212
- **Magnitude:** 947.0 | **LOC:** 3571 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.245; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.2%), Complexity Load (formerly Cognitive Load) (11.3%), Connectivity (formerly Api Exposure) (11.0%)
- **Documentation Coverage:** 11.0092% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testUrlGenerationWithPrefix` **(I/O & Config Routines)** (Impact: 6.5)
    * *Intent:* /** * Test URL generation with an admin prefix */
  * `testUrlNormalization` **(I/O & Config Routines)** (Impact: 4.0)
    * *Intent:* /** * testUrlNormalization method */
  * `match` **(Parameter Forwarders)** (Impact: 3.7)
  * `testReverseRouteKeyAndPassDuplicateValues` **(I/O & Config Routines)** (Impact: 3.5)
  * `testUrlGenerationBasic` **(I/O & Config Routines)** (Impact: 3.0)
    * *Intent:* /** * test generation of basic urls. */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 2 instances
* *Manual Memory Allocation (weighted view):* 51
* *State Mutation (weighted view):* 562
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 228`, Calls & Signatures With Arguments `args: 138`, Function Declarations `func_start: 111`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 558`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 105`
* *Architecture:* Public / Exported Surface `api: 107`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 102`, Test Assertions `test: 288`, Resource Cleanup (close/free/dispose) `cleanup: 46`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.245
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` Cake\Core\Configure, Cake\Core\Exception\CakeException, Cake\Http\ServerRequest, Cake\Http\ServerRequestFactory, Cake\Routing\Exception\DuplicateNamedRouteException, Cake\Routing\Exception\MissingRouteException, Cake\Routing\RouteBuilder, Cake\Routing\RouteCollection...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/ORM/Association/BelongsToMany.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.672)
- **Top Global Matches:** file_cluster_12: 6.672, file_cluster_4: 8.021, file_cluster_16: 8.41
- **Magnitude:** 937.74 | **LOC:** 1551 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **14**; blast radius 0.721; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (93.4%), Guard Balance (formerly Safety Score) (76.9%), Complexity Load (formerly Cognitive Load) (33.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_diffLinks` **(Many-Argument Workhorses)** (Impact: 55.4)
    * *Intent:* /** * Helper method used to delete the difference between the links passed in * `$existing` and `$jo...
  * `_saveTarget` **(Many-Argument Workhorses)** (Impact: 28.8)
    * *Intent:* /** * Persists each of the entities into the target table and creates links between * the parent ent...
  * `unlink` **(Many-Argument Workhorses)** (Impact: 22.1)
    * *Intent:* * ``` * * `$article->get('tags')` will contain only `[$tag4]` after deleting in the database * * @pa...
  * `_saveLinks` **(Many-Argument Workhorses)** (Impact: 20.6)
    * *Intent:* /** * Creates links between the source entity and each of the passed target entities * * @param \Cak...
  * `replaceLinks` **(Many-Argument Workhorses)** (Impact: 19.8)
    * *Intent:* * $articles->getAssociation('tags')->replaceLinks($article, $tags); * ``` * * `$article->get('tags')...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 155 instances
* *Manual Memory Allocation (weighted view):* 9
* *State Mutation (weighted view):* 540
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 125`, Structural Keywords (return/def/void/export) `structural_boundaries: 166`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 230`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 27`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Documentation Blocks `doc: 77`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.721
  * `Betweenness (structural):` 0.000552 | `Closeness (structural):` 0.113957
  * `Imports (Out-Degree: 13):` Cake\Core\App, Cake\Database\ExpressionInterface, Cake\Database\Expression\IdentifierExpression, Cake\Database\Expression\QueryExpression, Cake\Datasource\EntityInterface, Cake\ORM\Association, Cake\ORM\Association\Loader\SelectWithPivotLoader, Cake\ORM\Query\SelectQuery...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `src/TestSuite/IntegrationTestTrait.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.057)
- **Top Global Matches:** file_cluster_15: 6.057, file_cluster_16: 6.642, file_cluster_11: 7.819
- **Magnitude:** 914.54 | **LOC:** 1685 | **CtrlFlow:** 12.1% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **57**; blast radius 0.338; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (73.5%), Connectivity (formerly Api Exposure) (45.8%), Complexity Load (formerly Cognitive Load) (42.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_buildRequest` **(Many-Argument Workhorses)** (Impact: 31.2)
    * *Intent:* /** * Creates a request object with the configured options and parameters. * * @param string $url Th...
  * `_addTokens` **(Many-Argument Workhorses)** (Impact: 26.4)
    * *Intent:* /** * Add the CSRF and FormProtectionComponent tokens if necessary. * * @param string $url The URL t...
  * `assertRedirectBack` **(Compute Cores)** (Impact: 13.4)
    * *Intent:* /** * Assert whether the response is redirecting back to the previous location. * * @param int|null ...
  * `assertRedirectBackToReferer` **(Compute Cores)** (Impact: 13.4)
    * *Intent:* /** * Assert whether the response is redirecting back to the referer. * * @param int|null $code Spec...
  * `_castToString` **(Stateful Encapsulated Methods)** (Impact: 12.4)
    * *Intent:* /** * Recursively casts all data to string as that is how data would be POSTed in * the real world *...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 140 instances
* *Manual Memory Allocation (weighted view):* 59
* *State Mutation (weighted view):* 514
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 89`, Structural Keywords (return/def/void/export) `structural_boundaries: 228`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 77`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 234`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 63`, Imports & Includes `import: 57`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Documentation Blocks `doc: 97`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.338
  * `Betweenness (structural):` 6.3e-05 | `Closeness (structural):` 0.001211
  * `Imports (Out-Degree: 51):` Cake\Controller\Controller, Cake\Core\Configure, Cake\Core\HttpApplicationInterface, Cake\Core\PluginApplicationInterface, Cake\Core\TestSuite\ContainerStubTrait, Cake\Database\Exception\DatabaseException, Cake\Error\Renderer\WebExceptionRenderer, Cake\Event\EventInterface...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tests/TestCase/Collection/CollectionTest.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.646)
- **Top Global Matches:** file_cluster_11: 7.646, file_cluster_10: 7.942, file_cluster_13: 8.284
- **Magnitude:** 913.36 | **LOC:** 2826 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **25**; blast radius 0.245; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.9%), Connectivity (formerly Api Exposure) (12.5%), Concurrency Surface (formerly Concurrency) (12.3%), Complexity Load (formerly Cognitive Load) (10.1%)
- **Documentation Coverage:** 7.5658% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testCartesianProduct` **(I/O & Config Routines)** (Impact: 7.2)
    * *Intent:* /** * Tests cartesianProduct */
  * `testNestObjects` **(I/O & Config Routines)** (Impact: 3.7)
    * *Intent:* /** * Tests the nest method with more than one level */
  * `testNestObjectsAlternateNestingKey` **(I/O & Config Routines)** (Impact: 3.7)
    * *Intent:* /** * Tests the nest method with more than one level */
  * `testSample` **(Annotated & Test Methods)** (Impact: 3.3)
    * *Intent:* /** * Tests sample */
  * `testCombine` **(Callbacks & Closures)** (Impact: 3.3)
    * *Intent:* /** * Tests the combine method */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 443
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 556`, Calls & Signatures With Arguments `args: 201`, Function Declarations `func_start: 152`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 431`, Unreferenced Definitions `unreferenced_by_name: 137`
* *Architecture:* Public / Exported Surface `api: 150`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 143`, Test Assertions `test: 192`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.245
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` ArrayIterator, ArrayObject, Cake\Collection\Collection, Cake\Collection\Iterator\BufferedIterator, Cake\Collection\Iterator\ExtractIterator, Cake\Collection\Iterator\InsertIterator, Cake\Collection\Iterator\ReplaceIterator, Cake\Collection\collection...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/TestCase/ORM/MarshallerTest.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 8.236)
- **Top Global Matches:** file_cluster_11: 8.236, file_cluster_2: 8.834, file_cluster_15: 8.903
- **Magnitude:** 890.7 | **LOC:** 3666 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 0.245; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.1%), Connectivity (formerly Api Exposure) (10.4%), Complexity Load (formerly Cognitive Load) (8.3%)
- **Documentation Coverage:** 3.3493% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testBeforeMarshalEventOnAssociations` **(I/O & Config Routines)** (Impact: 4.8)
    * *Intent:* /** * Test Model.beforeMarshal event on associated tables. */
  * `testMergeMultipleAssociations` **(I/O & Config Routines)** (Impact: 4.5)
    * *Intent:* /** * Tests merging one to many associations */
  * `testAfterMarshalEventOnPatchEntity` **(I/O & Config Routines)** (Impact: 4.5)
    * *Intent:* /** * Test Model.afterMarshal event on patchEntity. * when $options['fields'] is set and is empty */
  * `testBelongsToManyAddingNewExisting` **(I/O & Config Routines)** (Impact: 4.0)
    * *Intent:* /** * Test belongsToMany association with mixed data and _joinData */
  * `testMergeWithFieldsStrict` **(I/O & Config Routines)** (Impact: 3.5)
    * *Intent:* /** * Tests that it is possible to pass a strict fields option to the merge method */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 3 instances
* *Manual Memory Allocation (weighted view):* 182
* *State Mutation (weighted view):* 481
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 331`, Calls & Signatures With Arguments `args: 118`, Function Declarations `func_start: 106`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 475`, Unreferenced Definitions `unreferenced_by_name: 105`
* *Architecture:* Public / Exported Surface `api: 103`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 110`, Test Assertions `test: 336`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.245
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` Cake\Database\Expression\IdentifierExpression, Cake\Event\EventInterface, Cake\I18n\DateTime, Cake\ORM\Association, Cake\ORM\Entity, Cake\ORM\Marshaller, Cake\TestSuite\TestCase, Cake\Validation\Validator...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/View/View.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.012)
- **Top Global Matches:** file_cluster_15: 6.012, file_cluster_16: 6.593, file_cluster_11: 7.014
- **Magnitude:** 846.36 | **LOC:** 1715 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **30** in-repo importer(s); it depends on **26**; blast radius 2.434; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (89.2%), Guard Balance (formerly Safety Score) (73.3%), Complexity Load (formerly Cognitive Load) (44.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__construct` **(Many-Argument Workhorses)** (Impact: 31.0)
    * *Intent:* /** * Constructor * * @param \Cake\Http\ServerRequest|null $request Request instance. * @param \Cake...
  * `_getTemplateFileName` **(Stateful Encapsulated Methods)** (Impact: 29.2)
    * *Intent:* /** * Returns filename of given action's template file as a string. * CamelCased action names will b...
  * `_paths` **(Stateful Encapsulated Methods)** (Impact: 23.3)
    * *Intent:* /** * Return all possible paths to find view files in order * * @param string|null $plugin Optional ...
  * `extend` **(Compute Cores)** (Impact: 18.6)
    * *Intent:* /** * Provides template or element extension/inheritance. Templates can extends a * parent template ...
  * `render` **(Compute Cores)** (Impact: 15.7)
    * *Intent:* * * If View::$autoLayout is set to `false`, the template will be returned bare. * * Template and lay...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 134 instances
* *State Mutation (weighted view):* 445
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 198`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 177`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* Public / Exported Surface `api: 56`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 104`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.434
  * `Betweenness (structural):` 0.000669 | `Closeness (structural):` 0.027865
  * `Imports (Out-Degree: 15):` Cake\Cache\Cache, Cake\Core\App, Cake\Core\Exception\CakeException, Cake\Core\InstanceConfigTrait, Cake\Core\Plugin, Cake\Core\pluginSplit, Cake\Event\EventDispatcherInterface, Cake\Event\EventDispatcherTrait...
  * `Imported By (In-Degree: 30):` (Excluded from Brief to save tokens)

### `src/View/Helper/HtmlHelper.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.809)
- **Top Global Matches:** file_cluster_4: 5.809, file_cluster_9: 10.687, file_cluster_6: 10.77
- **Magnitude:** 838.56 | **LOC:** 1204 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **6**; blast radius 0.341; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (46.4%), Complexity Load (formerly Cognitive Load) (36.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `meta` **(Many-Argument Workhorses)** (Impact: 43.6)
    * *Intent:* * * ### Options * * - `block` - Set to true to append output to view block "meta" or provide * custo...
  * `media` **(Many-Argument Workhorses)** (Impact: 31.3)
    * *Intent:* * ### Options * * - `tag` Type of media element to generate, either "audio" or "video". * If tag is ...
  * `tableCells` **(Many-Argument Workhorses)** (Impact: 26.5)
    * *Intent:* /** * Returns a formatted string of table rows (TR's with TD's in them). * * @param array|string $da...
  * `css` **(Many-Argument Workhorses)** (Impact: 21.8)
    * *Intent:* * - `rel` Defaults to 'stylesheet'. If equal to 'import' the stylesheet will be imported. * - `fullB...
  * `link` **(Many-Argument Workhorses)** (Impact: 20.4)
    * *Intent:* * * - `escape` Set to false to disable escaping of title and attributes. * - `escapeTitle` Set to fa...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 158 instances
* *State Mutation (weighted view):* 498
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 113`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 182`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 32`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.341
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.003028
  * `Imports (Out-Degree: 5):` Cake\Core\Configure, Cake\Core\h, Cake\Http\MimeType, Cake\View\Helper, Cake\View\StringTemplateTrait, StringTemplateTrait
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/Http/ServerRequest.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.735)
- **Top Global Matches:** file_cluster_15: 5.735, file_cluster_11: 6.816, file_cluster_16: 7.077
- **Magnitude:** 818.2 | **LOC:** 1840 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **64** in-repo importer(s); it depends on **16**; blast radius 3.255; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.7%), Guard Balance (formerly Safety Score) (68.7%), Complexity Load (formerly Cognitive Load) (33.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_setConfig` **(Defensive Guards)** (Impact: 19.8)
    * *Intent:* /** * Process the config/settings data into properties. * * @param array<string, mixed> $config The ...
  * `_is` **(Stateful Encapsulated Methods)** (Impact: 18.5)
    * *Intent:* /** * Worker for the public is() function * * @param string $type The type of request you want to ch...
  * `referer` **(Compute Cores)** (Impact: 15.5)
    * *Intent:* /** * Returns the referer that referred this request. * * @param bool $local Attempt to return a loc...
  * `is` **(Defensive Guards)** (Impact: 13.2)
    * *Intent:* /** * Check whether a Request is a certain type. * * Uses the built-in detection rules as well as ad...
  * `clientIp` **(I/O & Config Routines)** (Impact: 11.4)
    * *Intent:* /** * Get the IP the client is using, or says they are using. * * @return string The client IP. */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 114 instances
* *Manual Memory Allocation (weighted view):* 16
* *State Mutation (weighted view):* 400
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 258`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 172`, Unreferenced Definitions `unreferenced_by_name: 54`
* *Architecture:* Public / Exported Surface `api: 66`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 97`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.255
  * `Betweenness (structural):` 0.003589 | `Closeness (structural):` 0.112951
  * `Imports (Out-Degree: 10):` BadMethodCallException, Cake\Core\Configure, Cake\Core\Exception\CakeException, Cake\Core\deprecationWarning, Cake\Core\env, Cake\Http\Cookie\CookieCollection, Cake\Http\Exception\MethodNotAllowedException, Cake\Utility\Hash...
  * `Imported By (In-Degree: 64):` (Excluded from Brief to save tokens)

### `src/Database/Schema/MysqlSchemaDialect.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.497)
- **Top Global Matches:** file_cluster_4: 5.497, file_cluster_15: 9.047, file_cluster_16: 9.295
- **Magnitude:** 817.84 | **LOC:** 1077 | **CtrlFlow:** 21.0% | **Authorship Centralization:** 44.4%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 0.473; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (85.2%), Mutation Surface (formerly State Flux) (85.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (75.7%), Guard Balance (formerly Safety Score) (69.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `columnDefinitionSql` **(Defensive Guards)** (Impact: 92.9)
    * *Intent:* /** * Create a SQL snippet for a column based on the array shape * that `describeColumns()` creates....
  * `_convertColumn` **(Compute Cores)** (Impact: 57.1)
    * *Intent:* /** * Convert a MySQL column type into an abstract type. * * The returned type will be a type that C...
  * `convertIndexDescription` **(Many-Argument Workhorses)** (Impact: 27.0)
    * *Intent:* /** * @inheritDoc */
  * `describeIndexes` **(Defensive Guards)** (Impact: 16.1)
    * *Intent:* /** * @inheritDoc */
  * `describeColumns` **(Defensive Guards)** (Impact: 15.2)
    * *Intent:* * - type : the abstract type of the column. * - length : the length of the column. * - default : the...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 136 instances
* *Api Near Db Sink:* 3 instances
* *State Mutation (weighted view):* 444
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 124`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 172`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 53`, Documentation Blocks `doc: 33`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.473
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.087666
  * `Imports (Out-Degree: 4):` Cake\Database\DriverFeatureEnum, Cake\Database\Driver\Mysql, Cake\Database\Exception\DatabaseException, PDOException
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tests/TestCase/Utility/HashTest.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.266)
- **Top Global Matches:** file_cluster_12: 7.266, file_cluster_11: 9.079, file_cluster_15: 9.387
- **Magnitude:** 816.02 | **LOC:** 3442 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.245; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (60.3%), Guard Balance (formerly Safety Score) (56.5%), Complexity Load (formerly Cognitive Load) (10.9%), Connectivity (formerly Api Exposure) (10.6%)
- **Documentation Coverage:** 2.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `articleDataObject` **(I/O & Config Routines)** (Impact: 6.7)
    * *Intent:* /** * Data provider */
  * `testMissingParent` **(I/O & Config Routines)** (Impact: 5.2)
    * *Intent:* /** * test Hash nest with no specified parent data. * * The result should be the same as the input. ...
  * `testExtractAttributeBoolean` **(I/O & Config Routines)** (Impact: 4.9)
    * *Intent:* /** * Test extracting based on attributes with boolean values. */
  * `testExtractUnevenKeys` **(I/O & Config Routines)** (Impact: 4.0)
    * *Intent:* /** * Test that uneven keys are handled correctly. */
  * `testExtractNumericMixedKeys` **(I/O & Config Routines)** (Impact: 3.6)
    * *Intent:* /** * Test the {n} selector with inconsistent arrays */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 514
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 178`, Calls & Signatures With Arguments `args: 75`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 52`, State Mutation `state_mutation: 508`, Unreferenced Definitions `unreferenced_by_name: 69`
* *Architecture:* Public / Exported Surface `api: 75`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 75`, Test Assertions `test: 265`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.245
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` ArrayObject, Cake\I18n\DateTime, Cake\ORM\Entity, Cake\TestSuite\TestCase, Cake\Utility\Hash, InvalidArgumentException, PHPUnit\Framework\Attributes\DataProvider, stdClass
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `tests/TestCase/Validation/ValidationRuleTest.php` (PHP) | Magnitude: 61.44 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 116), Structural Keywords (return/def/void/export) (structural_boundaries: 44), State Mutation (state_mutation: 30), Test Assertions (test: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tests/TestCase/Cache/Engine/CacheEngineTest.php` (PHP) | Magnitude: 8.14 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Test Assertions (test: 5), Imports & Includes (import: 4)
- `tests/TestCase/Http/ServerRequestFactoryTest.php` (PHP) | Magnitude: 219.28 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1162), Test Assertions (test: 127), State Mutation (state_mutation: 93), Structural Keywords (return/def/void/export) (structural_boundaries: 56)
- `tests/TestCase/Command/PluginListCommandTest.php` (PHP) | Magnitude: 46.04 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 21), State Mutation (state_mutation: 13), Calls & Signatures With Arguments (args: 10)
- `tests/TestCase/Datasource/Paging/PaginatorTestTrait.php` (PHP) | Magnitude: 354.2 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 957), State Mutation (state_mutation: 193), Structural Keywords (return/def/void/export) (structural_boundaries: 80), Test Assertions (test: 70)
- `src/TestSuite/Constraint/EventFired.php` (PHP) | Magnitude: 17.16 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Documentation Blocks (doc: 6), Calls & Signatures With Arguments (args: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/Core/StaticConfigTrait.php` (PHP) | Magnitude: 130.7 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 116), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Branches & Conditionals (branch: 25), State Mutation (state_mutation: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `src/Http/TestSuite/HttpClientTrait.php` (PHP) | Magnitude: 31.36 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 15), State Mutation (state_mutation: 9), Documentation Blocks (doc: 9)
- `tests/TestCase/Http/SessionTest.php` (PHP) | Magnitude: 191.28 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 458), Structural Keywords (return/def/void/export) (structural_boundaries: 96), Test Assertions (test: 85), State Mutation (state_mutation: 73)
- `src/ORM/Attribute/CollectionOf.php` (PHP) | Magnitude: 3.84 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Space Indentation (indent_spaces: 4), Documentation Blocks (doc: 3), Public / Exported Surface (api: 2)
- `tests/TestCase/I18n/PluralRulesTest.php` (PHP) | Magnitude: 8.9 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 101), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Test Assertions (test: 5), Documentation Blocks (doc: 4)
- `tests/TestCase/Utility/InflectorTest.php` (PHP) | Magnitude: 69.18 | Delta: **0.087** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 415), Test Assertions (test: 99), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Documentation Blocks (doc: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/Core/BasePlugin.php` (PHP) | Magnitude: 132.5 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 132), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Documentation Blocks (doc: 30), State Mutation (state_mutation: 26)
- `src/Database/Expression/CommonTableExpression.php` (PHP) | Magnitude: 108.8 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 100), Structural Keywords (return/def/void/export) (structural_boundaries: 38), State Mutation (state_mutation: 24), Documentation Blocks (doc: 20)
- `src/Console/ConsoleOptionParser.php` (PHP) | Magnitude: 505.78 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 439), State Mutation (state_mutation: 103), Structural Keywords (return/def/void/export) (structural_boundaries: 90), Branches & Conditionals (branch: 74)
- `src/TestSuite/Constraint/Email/MailSentWith.php` (PHP) | Magnitude: 37.88 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Branches & Conditionals (branch: 7), Documentation Blocks (doc: 6)
- `src/Http/Exception/RedirectException.php` (PHP) | Magnitude: 11.66 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Documentation Blocks (doc: 3), State Mutation (state_mutation: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `src/ORM/BehaviorRegistry.php` (PHP) | Magnitude: 138.12 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 141), Structural Keywords (return/def/void/export) (structural_boundaries: 50), State Mutation (state_mutation: 30), Documentation Blocks (doc: 21)
- `src/Database/Expression/TupleComparison.php` (PHP) | Magnitude: 146.28 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 119), Structural Keywords (return/def/void/export) (structural_boundaries: 33), State Mutation (state_mutation: 28), Branches & Conditionals (branch: 24)
- `src/Event/EventManager.php` (PHP) | Magnitude: 321.96 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 277), Structural Keywords (return/def/void/export) (structural_boundaries: 74), State Mutation (state_mutation: 59), Branches & Conditionals (branch: 56)
- `src/Database/Driver.php` (PHP) | Magnitude: 409.5 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 482), Structural Keywords (return/def/void/export) (structural_boundaries: 180), Documentation Blocks (doc: 76), State Mutation (state_mutation: 69)
- `tests/TestCase/ORM/Behavior/CounterCacheBehaviorTest.php` (PHP) | Magnitude: 161.9 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 475), State Mutation (state_mutation: 84), Test Assertions (test: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 59)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/TestCase/Database/QueryTests/TupleComparisonQueryTest.php` (PHP) | Magnitude: 63.64 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 234), Structural Keywords (return/def/void/export) (structural_boundaries: 38), State Mutation (state_mutation: 20), Manual Memory Allocation (memory_alloc: 13)
- `tests/test_app/TestApp/Model/Entity/NonExtending.php` (PHP) | Magnitude: 14.78 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Branches & Conditionals (branch: 4), State Mutation (state_mutation: 3)
- `tests/TestCase/Database/Driver/SqlserverTest.php` (PHP) | Magnitude: 127.92 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 417), State Mutation (state_mutation: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Test Assertions (test: 44)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `tests/TestCase/Utility/FilesystemTest.php` (PHP) | Magnitude: 27.96 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 14), State Mutation (state_mutation: 12), Test Assertions (test: 10)
- `src/ORM/Rule/IsUnique.php` (PHP) | Magnitude: 51.52 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 13), State Mutation (state_mutation: 13), Documentation Blocks (doc: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `tests/test_app/TestApp/Controller/UnionDependenciesController.php` (PHP) | Magnitude: 44.24 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 13), State Mutation (state_mutation: 7), Branches & Conditionals (branch: 6)
- `src/View/XmlView.php` (PHP) | Magnitude: 63.24 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 14), State Mutation (state_mutation: 14), Branches & Conditionals (branch: 12)
- `src/Database/Query/UpdateQuery.php` (PHP) | Magnitude: 63.26 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 18), State Mutation (state_mutation: 14), Documentation Blocks (doc: 10)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `src/Database/Schema/MysqlSchemaDialect.php` -> Churn: **75.73%** | Cog Load: 52.2895% | Debt: 85.1587%
- `src/ORM/Table.php` -> Churn: **68.42%** | Cog Load: 44.521% | Debt: 62.2803%
- `Makefile` -> Churn: **63.54%** | Cog Load: 12.3907% | Debt: 88.8959%
- `src/ORM/Query/SelectQuery.php` -> Churn: **59.67%** | Cog Load: 44.3791% | Debt: 93.5211%
- `src/ORM/Behavior/TranslateBehavior.php` -> Churn: **58.93%** | Cog Load: 29.511% | Debt: 95.5022%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/Mailer/Message.php` -> **Mark Scherer** (100.0% isolated ownership) | Magnitude: 1213.72
- `tests/TestCase/Collection/CollectionTest.php` -> **mscherer** (100.0% isolated ownership) | Magnitude: 913.36
- `src/Database/Schema/SqliteSchemaDialect.php` -> **Mark Scherer** (100.0% isolated ownership) | Magnitude: 766.9
- `tests/TestCase/View/Helper/HtmlHelperTest.php` -> **scribblemaniac** (100.0% isolated ownership) | Magnitude: 733.56
- `src/Collection/CollectionInterface.php` -> **Mark Scherer** (100.0% isolated ownership) | Magnitude: 733.27

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/TestSuite/TestCase.php` -> **Severity: 2.267** (Bridge: 0.0227 * Flux: 100.0%)
- `src/ORM/Table.php` -> **Severity: 1.383** (Bridge: 0.0138 * Flux: 100.0%)
- `src/Datasource/ConnectionManager.php` -> **Severity: 0.936** (Bridge: 0.0094 * Flux: 100.0%)
- `src/Core/Configure.php` -> **Severity: 0.634** (Bridge: 0.0063 * Flux: 100.0%)
- `src/I18n/DateTime.php` -> **Severity: 0.604** (Bridge: 0.006 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/Core/Exception/CakeException.php` -> **Severity: 18.455** (Embedded: 0.3133 * Error Risk: 58.904%)
- `src/Utility/Hash.php` -> **Severity: 15.976** (Embedded: 0.1939 * Error Risk: 82.3847%)
- `src/TestSuite/TestCase.php` -> **Severity: 15.966** (Embedded: 0.2211 * Error Risk: 72.2198%)
- `src/Core/Configure.php` -> **Severity: 14.187** (Embedded: 0.2132 * Error Risk: 66.5397%)
- `src/Utility/Text.php` -> **Severity: 13.368** (Embedded: 0.1535 * Error Risk: 87.0672%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `tests/test_app/TestApp/Http/TestRequestHandler.php` -> **Severity: 61.3** (Blast Radius: 0.613 * Doc Risk: 100.0%)
- `tests/TestCase/Cache/Engine/EngineEventsTrait.php` -> **Severity: 51.9** (Blast Radius: 0.519 * Doc Risk: 100.0%)
- `tests/test_app/TestApp/Database/ColumnSchemaAwareTypeValueObject.php` -> **Severity: 37.7** (Blast Radius: 0.377 * Doc Risk: 100.0%)
- `tests/test_app/TestApp/Command/DemoCommand.php` -> **Severity: 36.8** (Blast Radius: 0.368 * Doc Risk: 100.0%)
- `tests/test_app/TestApp/Datasource/FakeConnection.php` -> **Severity: 35.491** (Blast Radius: 0.488 * Doc Risk: 72.7273%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 59851 call pairs -- scoped 41.9%, unique 0.3%, ambiguous 24.7%, external 33.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| php | 58879 | 42.2% | 0.3% | 25.0% | 32.6% |
| python | 967 | 24.8% | 0.0% | 7.4% | 67.7% |
| javascript | 4 | 0.0% | 0.0% | 0.0% | 100.0% |
| shell | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1103 source files by call graph, 0 headers by include count, 549 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/TestSuite/TestCase.php` | 173 (+95 possible) | 916 | 393 |
| `src/Http/ServerRequest.php` | 119 (+9 possible) | 914 | 894 |
| `src/Core/Exception/CakeException.php` | 79 (+25 possible) | 116 | 281 |
| `src/Database/Query.php` | 76 (+17 possible) | 577 | 552 |
| `src/ORM/Table.php` | 75 (+23 possible) | 907 | 623 |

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
