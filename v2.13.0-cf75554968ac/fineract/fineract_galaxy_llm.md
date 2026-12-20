# ARCHITECTURAL_BRIEF: fineract
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/apache/fineract.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 6402 analyzed artifact(s), 585881 LOC.
- **Load-bearing artifact:** `fineract-core/src/main/java/org/apache/fineract/infrastructure/core/api/JsonCommand.java` -- 865 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/service/LoanWritePlatformServiceJpaRepositoryImpl.java` -- pulls in 207 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `fineract-provider/src/main/resources/keystore.jks` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 6858 |
| Analyzed Artifacts (Scanned) | 6402 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 456 |
| Total LOC | 585881 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 93.4% |
| Dominant Lang | JAVA |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6541 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1691 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 1.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.8229 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 336 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVA | 5819 | 519802 | 90.9% |
| XML | 332 | 0 | 5.2% |
| GROOVY | 88 | 6034 | 1.4% |
| YAML | 45 | 2205 | 0.7% |
| PLAINTEXT | 38 | 1 | 0.6% |
| MARKDOWN | 33 | 0 | 0.5% |
| JSON | 19 | 607 | 0.3% |
| SQLITE | 15 | 2424 | 0.2% |
| SHELL | 8 | 396 | 0.1% |
| HTML | 3 | 53713 | 0.0% |
| CSS | 1 | 630 | 0.0% |
| BATCH | 1 | 69 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 6401 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 19%, State Mutators Files 18%, Data / Markup / Trivial 16%, Encapsulated Accessors Files 10%, Large Core Modules (3) 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 6330 | 98.9% |
| Unknown | 1 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 70 | 1.1% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 456*

**Composition by Extension & Reason:**
- `.adoc`: 156x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 4 exceeds 500 chars), 1x Excluded (Saturation: Line 15 exceeds 500 chars)
- `.avsc`: 83x Unsupported Format (.avsc)
- `.feature`: 69x Unsupported Format (.feature)
- `.xml`: 7x Excluded (Saturation: Line 28 exceeds 500 chars), 2x Excluded (Saturation: Line 32 exceeds 500 chars), 2x Excluded (Massive Static Asset Blob: 3121 LOC)
- `no_extension`: 15x Unsupported Format (.undeterminable), 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.env`: 19x Excluded (Unsupported Extension: '.env')
- `.png`: 17x Excluded (Explicitly Denied Extension: '.png')
- `.ftl`: 15x Unsupported Format (.ftl)
- `.sql`: 2x Excluded (Static Asset Blob without Intent: 1921 LOC), 2x Excluded (Static Asset Blob without Intent: 1895 LOC), 1x Excluded (Static Asset Blob without Intent: 1919 LOC)
- `.mustache`: 5x Unsupported Format (.mustache), 1x Excluded (Saturation: Line 47 exceeds 500 chars)
- `.json`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Static Asset Blob without Intent: 2432 LOC), 1x Excluded (Static Asset Blob without Intent: 1073 LOC)
- `.imports`: 4x Unsupported Format (.imports)
- `.vm`: 4x Unsupported Format (.vm)
- `.properties`: 2x Excluded (Saturation: Line 68 exceeds 500 chars), 1x Excluded (Saturation: Line 67 exceeds 500 chars), 1x Excluded (Saturation: Line 19 exceeds 500 chars)
- `.puml`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 7.5 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 94.7 | 29.7 | 43.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 11.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.5 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 21.0 | 9.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 14.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 99.8 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.6 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 3.2 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 72.8 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 13713 | 1005 | 1 | `fineract-progressive-loan/src/test/java/org/apache/fineract/portfolio/loanproduct/calc/ProgressiveEMICalculatorTest.java` |
| cleanup | 859 | 303 | 0 | `integration-tests/src/test/java/org/apache/fineract/integrationtests/ClientLoanIntegrationTest.java` |
| guards | 109734 | 4677 | 39 | `fineract-e2e-tests-core/src/test/java/org/apache/fineract/test/stepdef/loan/LoanStepDef.java` |
| danger | 27378 | 2270 | 8 | `integration-tests/src/test/java/org/apache/fineract/integrationtests/AdvancedPaymentAllocationLoanRepaymentScheduleTest.java` |
| concurrency | 359 | 178 | 0 | `fineract-provider/src/test/java/org/apache/fineract/infrastructure/core/config/SpringConfigTest.java` |
| connectivity | 47983 | 5766 | 13 | `fineract-provider/src/main/resources/static/legacy-docs/apiLive.htm` |
| io | 3476 | 117 | 0 | `fineract-provider/src/main/resources/static/legacy-docs/apiLive.htm` |
| crypto | 0 | 0 | 0 | - |
| ipc | 19 | 7 | 0 | `fineract-provider/src/main/java/org/apache/fineract/infrastructure/springbatch/messagehandler/kafka/KafkaManagerConfig.java` |
| time | 7585 | 505 | 0 | `fineract-progressive-loan/src/test/java/org/apache/fineract/portfolio/loanproduct/calc/ProgressiveEMICalculatorTest.java` |
| serialization | 407 | 168 | 0 | `fineract-provider/src/main/java/org/apache/fineract/infrastructure/campaigns/sms/service/SmsCampaignWritePlatformServiceJpaImpl.java` |
| regex | 279 | 110 | 0 | `fineract-provider/src/test/java/org/apache/fineract/infrastructure/jobs/filter/LoanCOBApiFilterTest.java` |
| events | 2248 | 564 | 0 | `integration-tests/src/test/java/org/apache/fineract/integrationtests/LoanDisbursementDetailsIntegrationTest.java` |
| tests | 25904 | 641 | 1 | `integration-tests/src/test/java/org/apache/fineract/integrationtests/ClientLoanIntegrationTest.java` |
| docs | 16513 | 5933 | 2 | `fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/api/LoansApiResourceSwagger.java` |
| debt | 1959 | 382 | 0 | `integration-tests/src/test/java/org/apache/fineract/integrationtests/common/loans/LoanTransactionHelper.java` |
| mutation | 142544 | 3817 | 44 | `fineract-provider/src/main/resources/static/legacy-docs/apiLive.htm` |
| dead_code | 7073 | 2081 | 3 | `fineract-e2e-tests-core/src/test/java/org/apache/fineract/test/stepdef/loan/LoanStepDef.java` |
| credential | 23 | 11 | 0 | `fineract-provider/src/main/resources/static/legacy-docs/apiLive.htm` |
| threat | 207 | 14 | 0 | `fineract-e2e-tests-core/src/test/java/org/apache/fineract/test/support/TestContextKey.java` |
| ml_ai | 12726 | 875 | 3 | `integration-tests/src/test/java/org/apache/fineract/integrationtests/investor/externalassetowner/InitiateExternalAssetOwnerTransferTest.java` |
| ui | 731 | 4 | 0 | `fineract-provider/src/main/resources/static/legacy-docs/apiLive.htm` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **2.3333**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `fineract-provider/src/main/resources/static/legacy-docs/apiLive.htm` (Hits: 3198)
- `fineract-provider/src/test/java/org/apache/fineract/infrastructure/jobs/filter/LoanCOBApiFilterTest.java` (Hits: 14)
- `scripts/split-features.sh` (Hits: 13)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **JsonCommand.java** (`fineract-core/src/main/java/org/apache/fineract/infrastructure/core/api/JsonCommand.java`) — 865 inbound connections
2. **CommandProcessingResult.java** (`fineract-core/src/main/java/org/apache/fineract/infrastructure/core/data/CommandProcessingResult.java`) — 810 inbound connections
3. **NewCommandSourceHandler.java** (`fineract-core/src/main/java/org/apache/fineract/commands/handler/NewCommandSourceHandler.java`) — 459 inbound connections
4. **CommandType.java** (`fineract-core/src/main/java/org/apache/fineract/commands/annotation/CommandType.java`) — 436 inbound connections
5. **DateUtils.java** (`fineract-core/src/main/java/org/apache/fineract/infrastructure/core/service/DateUtils.java`) — 339 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **LoanWritePlatformServiceJpaRepositoryImpl.java** (`fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/service/LoanWritePlatformServiceJpaRepositoryImpl.java`) — 207 outbound dependencies
2. **LoanAccountConfiguration.java** (`fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/starter/LoanAccountConfiguration.java`) — 170 outbound dependencies
3. **LoansApiResource.java** (`fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/api/LoansApiResource.java`) — 168 outbound dependencies
4. **FineractFeignClient.java** (`fineract-client-feign/src/main/java/org/apache/fineract/client/feign/FineractFeignClient.java`) — 156 outbound dependencies
5. **LoanStepDef.java** (`fineract-e2e-tests-core/src/test/java/org/apache/fineract/test/stepdef/loan/LoanStepDef.java`) — 154 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `validateForUpdate` **(Many-Argument Workhorses)** (@ `fineract-provider/src/main/java/org/apache/fineract/portfolio/loanproduct/serialization/LoanProductDataValidator.java`) -> Impact: **232.7** | LOC: 704
- `validateForModify` **(Many-Argument Workhorses)** (@ `fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/serialization/LoanApplicationValidator.java`) -> Impact: **223.3** | LOC: 621
- `update` **(Many-Argument Workhorses)** (@ `fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/service/LoanProductUpdateUtil.java`) -> Impact: **193.2** | LOC: 465
- `validateForCreate` **(Many-Argument Workhorses)** (@ `fineract-provider/src/main/java/org/apache/fineract/portfolio/loanproduct/serialization/LoanProductDataValidator.java`) -> Impact: **192.5** | LOC: 682
- `updateFrom` **(Many-Argument Workhorses)** (@ `fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/service/LoanAssemblerImpl.java`) -> Impact: **186.2** | LOC: 433
- `retrieveTransactionTemplate` **(Many-Argument Workhorses)** (@ `fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/api/LoanTransactionsApiResource.java`) -> Impact: **181.9** | LOC: 98
- `fetchAccountMappingDetailsForLoanProduct` **(Compute Cores)** (@ `fineract-accounting/src/main/java/org/apache/fineract/accounting/producttoaccountmapping/service/ProductToGLAccountMappingReadPlatformServiceImpl.java`) -> Impact: **163.9** | LOC: 126
- `parseDatatableColumnForUpdate` **(Many-Argument Workhorses)** (@ `fineract-provider/src/main/java/org/apache/fineract/infrastructure/dataqueries/service/DatatableWriteServiceImpl.java`) -> Impact: **160.1** | LOC: 102
- `LoanProduct` **(Many-Argument Workhorses)** (@ `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanproduct/domain/LoanProduct.java`) -> Impact: **157.4** | LOC: 149
- `rescheduleNextInstallments` **(Many-Argument Workhorses)** (@ `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/loanschedule/domain/AbstractCumulativeLoanScheduleGenerator.java`) -> Impact: **150.4** | LOC: 350

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `integration-tests/src/test/java/org/apache/fineract/integrationtests` | 227 | 20100.9 | 7.1% | 0.0% |
| `fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/service` | 46 | 9758.8 | 30.95% | 13.24% |
| `fineract-savings/src/main/java/org/apache/fineract/portfolio/savings/domain` | 40 | 7307.36 | 29.02% | 31.19% |
| `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/domain` | 73 | 6467.96 | 13.72% | 8.28% |
| `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/loanschedule/domain` | 26 | 5241.2 | 18.41% | 25.44% |
| `fineract-provider/src/main/resources` | 9 | 5038.24 | 0.0% | 0.0% |
| `fineract-provider/src/main/java/org/apache/fineract/accounting/journalentry/service` | 18 | 4462.3 | 20.88% | 11.67% |
| `integration-tests/src/test/java/org/apache/fineract/integrationtests/common` | 44 | 4435.08 | 15.74% | 0.0% |
| `fineract-provider/src/main/java/org/apache/fineract/portfolio/savings/service` | 27 | 4050.62 | 15.6% | 5.91% |
| `fineract-core/src/main/java/org/apache/fineract/commands/service` | 8 | 3829.54 | 27.12% | 15.71% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `fineract-core/src/main/java/org/apache/fineract/infrastructure/core/service/database/SqlOperator.java` -> **100.0%** Exposure
- `fineract-core/src/main/java/org/apache/fineract/portfolio/search/SearchConstants.java` -> **100.0%** Exposure
- `fineract-document/src/main/java/org/apache/fineract/infrastructure/documentmanagement/command/DocumentCommand.java` -> **100.0%** Exposure
- `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/loanschedule/domain/ScheduleCurrentPeriodParams.java` -> **100.0%** Exposure
- `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/rescheduleloan/domain/LoanRescheduleModalPeriod.java` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `gradlew` -> **100.0%** Exposure
- `scripts/split-features.sh` -> **100.0%** Exposure
- `fineract-accounting/src/main/java/org/apache/fineract/accounting/producttoaccountmapping/service/ProductToGLAccountMappingReadPlatformServiceImpl.java` -> **100.0%** Exposure
- `fineract-branch/src/main/java/org/apache/fineract/organisation/teller/util/DateRange.java` -> **100.0%** Exposure
- `fineract-charge/src/main/java/org/apache/fineract/portfolio/charge/service/ChargeEnumerations.java` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `fineract-e2e-tests-core/src/test/java/org/apache/fineract/test/stepdef/loan/LoanStepDef.java` -> **207** Orphaned Functions | **0** Duplicates
- `fineract-progressive-loan/src/test/java/org/apache/fineract/portfolio/loanproduct/calc/ProgressiveEMICalculatorTest.java` -> **108** Orphaned Functions | **0** Duplicates
- `integration-tests/src/test/java/org/apache/fineract/integrationtests/AdvancedPaymentAllocationLoanRepaymentScheduleTest.java` -> **85** Orphaned Functions | **0** Duplicates
- `integration-tests/src/test/java/org/apache/fineract/integrationtests/ClientLoanIntegrationTest.java` -> **66** Orphaned Functions | **0** Duplicates
- `integration-tests/src/test/java/org/apache/fineract/integrationtests/ClientSavingsIntegrationTest.java` -> **47** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `fineract-war/setenv.sh` -> **99.9882%** Exposure
- `integration-tests/src/test/java/org/apache/fineract/integrationtests/PasswordResetIntegrationTest.java` -> **98.3572%** Exposure
- `fineract-provider/src/main/resources/static/legacy-docs/apiLive.htm` -> **5.4652%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `7` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `64574` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `fineract-provider/src/main/resources/keystore.jks` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.067
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fineract-core/src/main/java/org/apache/fineract/commands/service/CommandWrapperBuilder.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.907)
- **Top Global Matches:** file_cluster_12: 9.907, file_cluster_7: 11.542, file_cluster_15: 12.063
- **Magnitude:** 3365.86 | **LOC:** 3905 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **129** in-repo importer(s); it depends on **13**; blast radius 0.648; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 99.78% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `commonDatatableSettings` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `payLoanCharge` **(Compute Cores)** (Impact: 5.8)
  * `deleteGuarantor` **(Parameter Forwarders)** (Impact: 2.5)
  * `createCalendar` **(Parameter Forwarders)** (Impact: 2.5)
  * `createMeeting` **(Parameter Forwarders)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 2016
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 478`, Calls & Signatures With Arguments `args: 455`, Function Declarations `func_start: 455`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 108`, State Mutation `state_mutation: 1994`
* *Architecture:* Public / Exported Surface `api: 455`, Imports & Includes `import: 13`
* *Defense:* Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 462`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.648
  * `Betweenness (structural):` 6.6e-05 | `Closeness (structural):` 0.020191
  * `Imports (Out-Degree: 8):` edu.umd.cs.findbugs.annotations.SuppressFBWarnings, java.util.Arrays, java.util.HashSet, java.util.Set, org.apache.fineract.commands.domain.CommandWrapper, org.apache.fineract.infrastructure.accountnumberformat.service.AccountNumberFormatConstants, org.apache.fineract.infrastructure.core.domain.ExternalId, org.apache.fineract.portfolio.client.api.ClientApiConstants...
  * `Imported By (In-Degree: 129):` (Excluded from Brief to save tokens)

### `fineract-savings/src/main/java/org/apache/fineract/portfolio/savings/domain/SavingsAccount.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.751)
- **Top Global Matches:** file_cluster_5: 8.751, file_cluster_12: 9.799, file_cluster_7: 11.23
- **Magnitude:** 2889.38 | **LOC:** 3904 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **71** in-repo importer(s); it depends on **108**; blast radius 0.908; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Connectivity (formerly Api Exposure) (84.5%), Complexity Load (formerly Cognitive Load) (84.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 98.8662% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `postInterest` **(Many-Argument Workhorses)** (Impact: 108.8)
  * `modifyApplication` **(Many-Argument Workhorses)** (Impact: 89.7)
  * `recalculateDailyBalances` **(Many-Argument Workhorses)** (Impact: 85.0)
  * `validateAccountBalanceDoesNotBecomeNegative` **(Many-Argument Workhorses)** (Impact: 73.4)
  * `calculateInterestUsing` **(Many-Argument Workhorses)** (Impact: 65.5)
    * *Intent:* * All interest calculation based on END-OF-DAY-BALANCE. * * Interest calculation is performed on-the...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 241 instances
* *State Mutation (weighted view):* 902
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 528`, Structural Keywords (return/def/void/export) `structural_boundaries: 559`, Calls & Signatures With Arguments `args: 237`, Function Declarations `func_start: 234`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 177`, State Mutation `state_mutation: 420`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 253`, Imports & Includes `import: 108`
* *Defense:* Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 517`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.908
  * `Betweenness (structural):` 0.000948 | `Closeness (structural):` 0.017748
  * `Imports (Out-Degree: 65):` com.google.gson.JsonArray, jakarta.persistence.CascadeType, jakarta.persistence.Column, jakarta.persistence.DiscriminatorColumn, jakarta.persistence.DiscriminatorType, jakarta.persistence.DiscriminatorValue, jakarta.persistence.Embedded, jakarta.persistence.Entity...
  * `Imported By (In-Degree: 71):` (Excluded from Brief to save tokens)

### `fineract-progressive-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/domain/transactionprocessor/impl/AdvancedPaymentScheduleTransactionProcessor.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 11.05)
- **Top Global Matches:** file_cluster_4: 11.05, file_cluster_5: 11.877, file_cluster_12: 12.953
- **Magnitude:** 2778.88 | **LOC:** 4170 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **38** in-repo importer(s); it depends on **107**; blast radius 0.242; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (90.4%), Guard Balance (formerly Safety Score) (66.6%), Complexity Load (formerly Cognitive Load) (43.3%)
- **Documentation Coverage:** 98.1595% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processAllocationsHorizontally` **(Many-Argument Workhorses)** (Impact: 119.7)
  * `processPeriodsVertically` **(Many-Argument Workhorses)** (Impact: 102.4)
  * `reprocessProgressiveLoanTransactions` **(Many-Argument Workhorses)** (Impact: 67.9)
    * *Intent:* // only for progressive loans
  * `recalculateRepaymentPeriodsWithEMICalculation` **(Many-Argument Workhorses)** (Impact: 67.0)
  * `refundTransactionHorizontally` **(Many-Argument Workhorses)** (Impact: 49.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 184 instances
* *State Mutation (weighted view):* 797
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 489`, Structural Keywords (return/def/void/export) `structural_boundaries: 411`, Calls & Signatures With Arguments `args: 404`, Function Declarations `func_start: 139`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 182`, State Mutation `state_mutation: 429`, TODO / Stub Markers `planned_debt: 8`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 107`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 59`, Documentation Blocks `doc: 4`, Locks & Synchronization `sync_locks: 5`, Immutability (const/readonly/final) `immutability_locks: 335`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.242
  * `Betweenness (structural):` 0.000775 | `Closeness (structural):` 0.013481
  * `Imports (Out-Degree: 65):` jakarta.annotation.Nullable, jakarta.validation.constraints.NotNull, java.math.BigDecimal, java.math.BigDecimal.ZERO, java.math.MathContext, java.math.RoundingMode, java.time.LocalDate, java.time.temporal.ChronoUnit...
  * `Imported By (In-Degree: 38):` (Excluded from Brief to save tokens)

### `fineract-provider/src/main/resources/static/legacy-docs/apiLive.htm` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.65)
- **Top Global Matches:** file_cluster_9: 8.65, file_cluster_15: 8.849, file_cluster_13: 10.011
- **Magnitude:** 2617.78 | **LOC:** 55066 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 40.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.067; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (49.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (35.2%), Connectivity (formerly Api Exposure) (13.4%), Mutation Surface (formerly State Flux) (8.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `clickAPILink` **(Compute Cores)** (Impact: 12.1)
  * `clickAPILinkNotPretty` **(Compute Cores)** (Impact: 12.1)
  * `getBaseURL` **(Compute Cores)** (Impact: 8.2)
  * `getLocation` **(Parameter Forwarders)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 5971`, Calls & Signatures With Arguments `args: 5869`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 389`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 16`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 3198`, Public / Exported Surface `api: 1472`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 99`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.067
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` apidocs.css, jquery-1.7.min.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/loanschedule/domain/AbstractCumulativeLoanScheduleGenerator.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.648)
- **Top Global Matches:** file_cluster_4: 9.648, file_cluster_6: 11.808, file_cluster_5: 12.999
- **Magnitude:** 2468.54 | **LOC:** 2861 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **46**; blast radius 0.087; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.8%), Complexity Load (formerly Cognitive Load) (70.4%)
- **Documentation Coverage:** 75.9494% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rescheduleNextInstallments` **(Many-Argument Workhorses)** (Impact: 150.4)
  * `generate` **(Many-Argument Workhorses)** (Impact: 145.5)
  * `handleRecalculationForNonDueDateTransactions` **(Many-Argument Workhorses)** (Impact: 131.9)
  * `applyLoanTermVariations` **(Many-Argument Workhorses)** (Impact: 93.8)
    * *Intent:* /** */
  * `addInterestOnlyRepaymentScheduleForCurrentDate` **(Many-Argument Workhorses)** (Impact: 89.4)
    * *Intent:* /** * Method calculates interest on not paid outstanding principal and interest (if compounding is e...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 237 instances
* *State Mutation (weighted view):* 850
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 393`, Structural Keywords (return/def/void/export) `structural_boundaries: 219`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 71`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 77`, State Mutation `state_mutation: 376`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 46`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 18`, Immutability (const/readonly/final) `immutability_locks: 317`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.087
  * `Betweenness (structural):` 1e-05 | `Closeness (structural):` 0.000312
  * `Imports (Out-Degree: 50):` jakarta.validation.constraints.NotNull, java.math.BigDecimal, java.math.MathContext, java.time.LocalDate, java.util.ArrayList, java.util.Collection, java.util.HashMap, java.util.HashSet...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `fineract-e2e-tests-core/src/test/java/org/apache/fineract/test/stepdef/loan/LoanStepDef.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.874)
- **Top Global Matches:** file_cluster_5: 8.874, file_cluster_12: 10.566, file_cluster_7: 11.822
- **Magnitude:** 2183.34 | **LOC:** 5999 | **CtrlFlow:** 6.3% | **Authorship Centralization:** 23.5%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **154**; blast radius 0.067; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (92.2%), Guard Balance (formerly Safety Score) (59.1%), Complexity Load (formerly Cognitive Load) (22.0%), Connectivity (formerly Api Exposure) (11.0%)
- **Documentation Coverage:** 99.6296% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fetchValuesOfRepaymentSchedule` **(Stateful Encapsulated Methods)** (Impact: 60.8)
  * `fetchValuesOfTransaction` **(Stateful Encapsulated Methods)** (Impact: 46.5)
  * `fetchValuesOfFilteredTransaction` **(Stateful Encapsulated Methods)** (Impact: 39.2)
  * `validateRepaymentScheduleTotal` **(Type Conversions)** (Impact: 33.1)
  * `fetchValuesOfLoanTermVariations` **(Stateful Encapsulated Methods)** (Impact: 32.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 139 instances
* *State Mutation (weighted view):* 545
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 265`, Structural Keywords (return/def/void/export) `structural_boundaries: 772`, Calls & Signatures With Arguments `args: 668`, Function Declarations `func_start: 284`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 258`, State Mutation `state_mutation: 267`, Commented-Out Code `dead_code: 12`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 207`
* *Architecture:* Public / Exported Surface `api: 265`, Imports & Includes `import: 154`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 61`, Documentation Blocks `doc: 2`, Test Assertions `test: 281`, Immutability (const/readonly/final) `immutability_locks: 868`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.067
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 56):` edu.umd.cs.findbugs.annotations.SuppressFBWarnings, io.cucumber.datatable.DataTable, io.cucumber.java.ParameterType, io.cucumber.java.en.And, io.cucumber.java.en.Then, io.cucumber.java.en.When, java.io.IOException, java.math.BigDecimal...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration-tests/src/test/java/org/apache/fineract/integrationtests/ClientLoanIntegrationTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 10.135)
- **Top Global Matches:** file_cluster_5: 10.135, file_cluster_12: 10.263, file_cluster_7: 11.627
- **Magnitude:** 1933.02 | **LOC:** 8361 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 25.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **100**; blast radius 0.067; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (57.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (36.4%), Complexity Load (formerly Cognitive Load) (27.8%), Connectivity (formerly Api Exposure) (3.8%)
- **Documentation Coverage:** 86.802% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testLoanCharges_INSTALMENT_FEE` **(I/O & Config Routines)** (Impact: 45.5)
  * `chargeOff` **(Type Conversions)** (Impact: 14.4)
  * `createLoanProductWithInterestRecalculation` **(Many-Argument Workhorses)** (Impact: 14.4)
  * `chargeAdjustmentAccountingValidation` **(I/O & Config Routines)** (Impact: 13.5)
  * `testCreditBalanceRefundAfterMaturityWithReverseReplayOfRepayments` **(I/O & Config Routines)** (Impact: 12.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 72 instances
* *State Mutation (weighted view):* 1100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 854`, Calls & Signatures With Arguments `args: 165`, Function Declarations `func_start: 130`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 295`, State Mutation `state_mutation: 956`, Unreferenced Definitions `unreferenced_by_name: 66`
* *Architecture:* Public / Exported Surface `api: 68`, Imports & Includes `import: 100`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 31`, Test Assertions `test: 992`, Immutability (const/readonly/final) `immutability_locks: 694`, Resource Cleanup (close/free/dispose) `cleanup: 141`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.067
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 31):` com.google.gson.Gson, com.google.gson.JsonObject, com.google.gson.JsonParser, edu.umd.cs.findbugs.annotations.SuppressFBWarnings, io.restassured.builder.RequestSpecBuilder, io.restassured.builder.ResponseSpecBuilder, io.restassured.http.ContentType, io.restassured.path.json.JsonPath...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/service/LoanWritePlatformServiceJpaRepositoryImpl.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 11.179)
- **Top Global Matches:** file_cluster_4: 11.179, file_cluster_6: 12.603, file_cluster_5: 13.372
- **Magnitude:** 1874.66 | **LOC:** 3659 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 44.4%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **207**; blast radius 0.07; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (66.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (63.7%), Mutation Surface (formerly State Flux) (57.5%), Complexity Load (formerly Cognitive Load) (28.2%)
- **Documentation Coverage:** 98.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `disburseLoan` **(Many-Argument Workhorses)** (Impact: 86.9)
  * `regenerateScheduleOnDisbursement` **(Many-Argument Workhorses)** (Impact: 55.4)
  * `makeManualInterestRefund` **(Many-Argument Workhorses)** (Impact: 50.1)
  * `disburseLoan` **(Many-Argument Workhorses)** (Impact: 48.2)
  * `close` **(Many-Argument Workhorses)** (Impact: 44.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 127 instances
* *State Mutation (weighted view):* 504
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 361`, Structural Keywords (return/def/void/export) `structural_boundaries: 536`, Calls & Signatures With Arguments `args: 114`, Function Declarations `func_start: 94`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 187`, State Mutation `state_mutation: 250`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 48`, Imports & Includes `import: 207`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 596`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.07
  * `Betweenness (structural):` 2.8e-05 | `Closeness (structural):` 0.0005
  * `Imports (Out-Degree: 191):` com.google.common.collect.Lists, com.google.gson.JsonArray, com.google.gson.JsonElement, com.google.gson.JsonObject, edu.umd.cs.findbugs.annotations.SuppressFBWarnings, io.github.resilience4j.retry.annotation.Retry, java.math.BigDecimal, java.time.LocalDate...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `fineract-provider/src/main/java/org/apache/fineract/portfolio/loanproduct/serialization/LoanProductDataValidator.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.07)
- **Top Global Matches:** file_cluster_8: 11.07, file_cluster_6: 15.622, file_cluster_4: 23.359
- **Magnitude:** 1776.02 | **LOC:** 3019 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **60**; blast radius 0.071; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (77.7%), Guard Balance (formerly Safety Score) (67.5%), Connectivity (formerly Api Exposure) (36.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validateForUpdate` **(Many-Argument Workhorses)** (Impact: 232.7)
  * `validateForCreate` **(Many-Argument Workhorses)** (Impact: 192.5)
  * `validateInterestRecalculationParams` **(Many-Argument Workhorses)** (Impact: 130.5)
  * `validateBorrowerCycleVariations` **(Many-Argument Workhorses)** (Impact: 88.2)
  * `validatePartialPeriodSupport` **(Many-Argument Workhorses)** (Impact: 75.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 131 instances
* *State Mutation (weighted view):* 411
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 424`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 178`, State Mutation `state_mutation: 149`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 51`, Imports & Includes `import: 60`
* *Defense:* Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 353`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.071
  * `Betweenness (structural):` 1.6e-05 | `Closeness (structural):` 0.001124
  * `Imports (Out-Degree: 43):` com.google.gson.JsonArray, com.google.gson.JsonElement, com.google.gson.JsonObject, com.google.gson.reflect.TypeToken, java.lang.reflect.Type, java.math.BigDecimal, java.util.ArrayList, java.util.Arrays...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/loanschedule/domain/LoanApplicationTerms.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.386)
- **Top Global Matches:** file_cluster_12: 7.386, file_cluster_5: 9.4, file_cluster_16: 10.056
- **Magnitude:** 1631.98 | **LOC:** 2272 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 20.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **48**; blast radius 0.24; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Complexity Load (formerly Cognitive Load) (85.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.1%)
- **Documentation Coverage:** 98.8406% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LoanApplicationTerms` **(Many-Argument Workhorses)** (Impact: 61.0)
  * `calculateTotalInterestForPeriod` **(Many-Argument Workhorses)** (Impact: 60.2)
  * `periodicInterestRate` **(Many-Argument Workhorses)** (Impact: 60.1)
  * `calculateDecliningInterestDueForInstallmentAfterApplyingGrace` **(Many-Argument Workhorses)** (Impact: 27.1)
  * `calculatePeriodsBetweenDates` **(Type Conversions)** (Impact: 26.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 131 instances
* *State Mutation (weighted view):* 602
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 207`, Structural Keywords (return/def/void/export) `structural_boundaries: 314`, Calls & Signatures With Arguments `args: 189`, Function Declarations `func_start: 189`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 48`, State Mutation `state_mutation: 340`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 158`, Imports & Includes `import: 48`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 351`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.24
  * `Betweenness (structural):` 0.000758 | `Closeness (structural):` 0.050646
  * `Imports (Out-Degree: 41):` jakarta.validation.constraints.NotNull, java.math.BigDecimal, java.math.MathContext, java.time.LocalDate, java.time.temporal.ChronoUnit, java.util.ArrayList, java.util.HashSet, java.util.List...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `integration-tests/src/test/java/org/apache/fineract/integrationtests/common/loans/LoanTransactionHelper.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.797)
- **Top Global Matches:** file_cluster_5: 8.797, file_cluster_12: 10.103, file_cluster_7: 11.084
- **Magnitude:** 1513.46 | **LOC:** 3220 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **121** in-repo importer(s); it depends on **91**; blast radius 0.783; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (62.9%), Complexity Load (formerly Cognitive Load) (21.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (8.2%)
- **Documentation Coverage:** 99.4161% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getApproveLoanAsJSON` **(Stateful Encapsulated Methods)** (Impact: 12.1)
    * *Intent:* // TODO: Rewrite to use fineract-client instead! // Example: org.apache.fineract.integrationtests.co...
  * `checkAccrualTransactionForRepayment` **(Type Conversions)** (Impact: 11.2)
    * *Intent:* // TODO: Rewrite to use fineract-client instead! // Example: org.apache.fineract.integrationtests.co...
  * `getDisburseLoanAsJSON` **(Stateful Encapsulated Methods)** (Impact: 9.9)
    * *Intent:* // TODO: Rewrite to use fineract-client instead! // Example: org.apache.fineract.integrationtests.co...
  * `applyLoanCommand` **(Compute Cores)** (Impact: 7.6)
    * *Intent:* // TODO: Rewrite to use fineract-client instead! // Example: org.apache.fineract.integrationtests.co...
  * `getLoanChargeRefundBodyAsJSON` **(Stateful Encapsulated Methods)** (Impact: 7.6)
    * *Intent:* // TODO: Rewrite to use fineract-client instead! // Example: org.apache.fineract.integrationtests.co...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 50 instances
* *State Mutation (weighted view):* 287
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 561`, Calls & Signatures With Arguments `args: 366`, Function Declarations `func_start: 365`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 113`, State Mutation `state_mutation: 187`, TODO / Stub Markers `planned_debt: 180`
* *Architecture:* Public / Exported Surface `api: 323`, Imports & Includes `import: 91`
* *Defense:* Documentation Blocks `doc: 3`, Test Assertions `test: 25`, Immutability (const/readonly/final) `immutability_locks: 890`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.783
  * `Betweenness (structural):` 5.2e-05 | `Closeness (structural):` 0.02109
  * `Imports (Out-Degree: 15):` com.google.common.reflect.TypeToken, com.google.gson.Gson, io.restassured.specification.RequestSpecification, io.restassured.specification.ResponseSpecification, jakarta.ws.rs.core.HttpHeaders, jakarta.ws.rs.core.MediaType, java.io.ByteArrayInputStream, java.io.File...
  * `Imported By (In-Degree: 121):` (Excluded from Brief to save tokens)

### `fineract-provider/src/main/java/org/apache/fineract/accounting/journalentry/service/AccrualBasedAccountingProcessorForLoan.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.795)
- **Top Global Matches:** file_cluster_6: 9.795, file_cluster_8: 9.941, file_cluster_4: 17.493
- **Magnitude:** 1489.06 | **LOC:** 2198 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **24**; blast radius 0.072; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.1%), Complexity Load (formerly Cognitive Load) (51.0%)
- **Documentation Coverage:** 88.3721% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createJournalEntriesForRepaymentWhenLoanIsChargedOff` **(Many-Argument Workhorses)** (Impact: 150.0)
  * `createJournalEntriesForLoanRepayments` **(Many-Argument Workhorses)** (Impact: 90.8)
  * `createJournalEntriesForLoan` **(Compute Cores)** (Impact: 62.0)
  * `createJournalEntriesForLoanCapitalizedIncomeAmortization` **(Many-Argument Workhorses)** (Impact: 57.6)
  * `createJournalEntriesForLoanBuyDownFeeAmortization` **(Many-Argument Workhorses)** (Impact: 57.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 145 instances
* *State Mutation (weighted view):* 436
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 403`, Structural Keywords (return/def/void/export) `structural_boundaries: 109`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 146`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 10`, Immutability (const/readonly/final) `immutability_locks: 378`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.072
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.000156
  * `Imports (Out-Degree: 15):` java.math.BigDecimal, java.time.LocalDate, java.util.ArrayList, java.util.LinkedHashMap, java.util.List, java.util.Map, java.util.Objects, lombok.RequiredArgsConstructor...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/loanschedule/service/LoanScheduleAssembler.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 11.126)
- **Top Global Matches:** file_cluster_6: 11.126, file_cluster_4: 11.856, file_cluster_5: 15.744
- **Magnitude:** 1184.54 | **LOC:** 1607 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 20.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **121**; blast radius 0.075; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assembleLoanApplicationTermsFrom` **(Many-Argument Workhorses)** (Impact: 123.3)
  * `assempleVariableScheduleFrom` **(Many-Argument Workhorses)** (Impact: 95.5)
  * `updateLoanApplicationAttributes` **(Many-Argument Workhorses)** (Impact: 75.8)
  * `adjustExistingVariations` **(Many-Argument Workhorses)** (Impact: 64.0)
  * `extractLoanTermVariations` **(Many-Argument Workhorses)** (Impact: 39.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 144 instances
* *State Mutation (weighted view):* 509
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 230`, Structural Keywords (return/def/void/export) `structural_boundaries: 206`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 79`, State Mutation `state_mutation: 221`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 121`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 285`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 1.6e-05 | `Closeness (structural):` 0.001171
  * `Imports (Out-Degree: 96):` com.google.gson.JsonArray, com.google.gson.JsonElement, com.google.gson.JsonObject, java.math.BigDecimal, java.math.MathContext, java.time.LocalDate, java.time.temporal.ChronoField, java.util.ArrayList...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `fineract-progressive-loan/src/main/java/org/apache/fineract/portfolio/loanproduct/calc/ProgressiveEMICalculator.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.767)
- **Top Global Matches:** file_cluster_5: 8.767, file_cluster_12: 9.007, file_cluster_16: 10.93
- **Magnitude:** 1178.22 | **LOC:** 2137 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 38.5%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **48**; blast radius 0.081; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (84.2%), Mutation Surface (formerly State Flux) (62.2%), Guard Balance (formerly Safety Score) (60.2%), Complexity Load (formerly Cognitive Load) (25.9%)
- **Documentation Coverage:** 77.6119% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `calculateRateFactorPerPeriodForInterest` **(Many-Argument Workhorses)** (Impact: 43.4)
  * `attachTemporaryScheduleModelReAgedPeriodsToExistingModel` **(Many-Argument Workhorses)** (Impact: 34.6)
    * *Intent:* /** * * Attaching re-aged repayment periods of the new temporary model to existing model repayment p...
  * `calculateRateFactorPerPeriod` **(Many-Argument Workhorses)** (Impact: 34.1)
    * *Intent:* /** * Calculate Rate Factor for an exact Period */
  * `recalculateScheduleModelTillDate` **(Many-Argument Workhorses)** (Impact: 28.8)
  * `calculatePeriodRatio` **(Many-Argument Workhorses)** (Impact: 26.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 65 instances
* *State Mutation (weighted view):* 285
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 198`, Structural Keywords (return/def/void/export) `structural_boundaries: 218`, Calls & Signatures With Arguments `args: 233`, Function Declarations `func_start: 101`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 155`, TODO / Stub Markers `planned_debt: 7`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 48`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 26`, Immutability (const/readonly/final) `immutability_locks: 335`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.081
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.000562
  * `Imports (Out-Degree: 28):` jakarta.annotation.Nonnull, jakarta.validation.constraints.NotNull, java.math.BigDecimal, java.math.BigDecimal.ZERO, java.math.MathContext, java.time.LocalDate, java.time.Year, java.time.temporal.ChronoUnit...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/domain/Loan.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.578)
- **Top Global Matches:** file_cluster_5: 7.578, file_cluster_12: 9.48, file_cluster_7: 10.265
- **Magnitude:** 1139.54 | **LOC:** 1848 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **330** in-repo importer(s); it depends on **64**; blast radius 6.237; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (99.8%), Mutation Surface (formerly State Flux) (95.2%), Guard Balance (formerly Safety Score) (68.0%), Complexity Load (formerly Cognitive Load) (52.7%)
- **Documentation Coverage:** 96.4824% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Loan` **(Many-Argument Workhorses)** (Impact: 78.8)
  * `findLastAssignmentHistoryRecord` **(Compute Cores)** (Impact: 12.2)
  * `hasChargesAffectedByBackdatedRepaymentLikeTransaction` **(Callbacks & Closures)** (Impact: 12.1)
  * `hasMonetaryActivityAfter` **(Compute Cores)** (Impact: 12.0)
  * `isAllTranchesNotDisbursed` **(Callbacks & Closures)** (Impact: 9.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 73 instances
* *State Mutation (weighted view):* 293
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 123`, Structural Keywords (return/def/void/export) `structural_boundaries: 314`, Calls & Signatures With Arguments `args: 243`, Function Declarations `func_start: 204`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 98`, State Mutation `state_mutation: 147`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 215`, Imports & Includes `import: 64`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 193`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.237
  * `Betweenness (structural):` 0.003439 | `Closeness (structural):` 0.071666
  * `Imports (Out-Degree: 42):` jakarta.persistence.CascadeType, jakarta.persistence.Column, jakarta.persistence.Convert, jakarta.persistence.Embedded, jakarta.persistence.Entity, jakarta.persistence.Enumerated, jakarta.persistence.FetchType, jakarta.persistence.JoinColumn...
  * `Imported By (In-Degree: 330):` (Excluded from Brief to save tokens)

### `fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/serialization/LoanApplicationValidator.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.988)
- **Top Global Matches:** file_cluster_4: 10.988, file_cluster_6: 11.058, file_cluster_12: 15.204
- **Magnitude:** 1105.92 | **LOC:** 2267 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **113**; blast radius 0.087; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.6%), Complexity Load (formerly Cognitive Load) (37.9%), Mutation Surface (formerly State Flux) (30.9%)
- **Documentation Coverage:** 96.5517% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validateForModify` **(Many-Argument Workhorses)** (Impact: 223.3)
  * `validateForCreate` **(Many-Argument Workhorses)** (Impact: 149.6)
  * `validateApproval` **(Many-Argument Workhorses)** (Impact: 59.0)
  * `validateLoanMultiDisbursementDate` **(Many-Argument Workhorses)** (Impact: 57.5)
  * `validateSubmittedOnDate` **(Many-Argument Workhorses)** (Impact: 41.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 68 instances
* *State Mutation (weighted view):* 224
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 299`, Structural Keywords (return/def/void/export) `structural_boundaries: 248`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 105`, State Mutation `state_mutation: 88`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 113`
* *Defense:* Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 295`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.087
  * `Betweenness (structural):` 7.6e-05 | `Closeness (structural):` 0.00123
  * `Imports (Out-Degree: 97):` com.google.gson.JsonArray, com.google.gson.JsonElement, com.google.gson.JsonObject, com.google.gson.reflect.TypeToken, java.lang.reflect.Type, java.math.BigDecimal, java.time.LocalDate, java.util.ArrayList...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/service/LoanAccrualsProcessingServiceImpl.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.957)
- **Top Global Matches:** file_cluster_5: 9.957, file_cluster_12: 11.401, file_cluster_4: 11.943
- **Magnitude:** 1057.64 | **LOC:** 1304 | **CtrlFlow:** 22.0% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **74**; blast radius 0.085; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.7%), Guard Balance (formerly Safety Score) (65.4%), Complexity Load (formerly Cognitive Load) (52.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (39.6%)
- **Documentation Coverage:** 73.7705% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addAccruals` **(Many-Argument Workhorses)** (Impact: 119.2)
    * *Intent:* // PeriodicAccruals
  * `addInterestAccrual` **(Many-Argument Workhorses)** (Impact: 59.1)
  * `reprocessPeriodicAccruals` **(Many-Argument Workhorses)** (Impact: 35.4)
    * *Intent:* // ReprocessAccruals
  * `determineFeeDetails` **(Many-Argument Workhorses)** (Impact: 33.3)
  * `reprocessNonPeriodicAccruals` **(Many-Argument Workhorses)** (Impact: 31.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 84 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 299
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 181`, Structural Keywords (return/def/void/export) `structural_boundaries: 192`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 66`, State Mutation `state_mutation: 131`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 74`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 65`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 219`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.085
  * `Betweenness (structural):` 1.3e-05 | `Closeness (structural):` 0.001212
  * `Imports (Out-Degree: 50):` java.math.BigDecimal, java.time.LocalDate, java.util.ArrayList, java.util.Collection, java.util.Comparator, java.util.HashMap, java.util.List, java.util.Map...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/service/LoanChargeService.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 11.976)
- **Top Global Matches:** file_cluster_4: 11.976, file_cluster_5: 13.054, file_cluster_12: 13.856
- **Magnitude:** 1039.76 | **LOC:** 965 | **CtrlFlow:** 27.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **38**; blast radius 0.099; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.4%)
- **Documentation Coverage:** 92.7273% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(Many-Argument Workhorses)** (Impact: 47.2)
  * `update` **(Many-Argument Workhorses)** (Impact: 44.3)
  * `populateDerivedFields` **(Many-Argument Workhorses)** (Impact: 36.7)
  * `create` **(Many-Argument Workhorses)** (Impact: 33.3)
  * `update` **(Many-Argument Workhorses)** (Impact: 33.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 128 instances
* *State Mutation (weighted view):* 426
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 195`, Structural Keywords (return/def/void/export) `structural_boundaries: 127`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 58`, State Mutation `state_mutation: 170`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 38`
* *Defense:* Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 166`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.099
  * `Betweenness (structural):` 5.8e-05 | `Closeness (structural):` 0.011647
  * `Imports (Out-Degree: 28):` java.math.BigDecimal, java.time.LocalDate, java.util.ArrayList, java.util.Collection, java.util.HashMap, java.util.HashSet, java.util.LinkedHashMap, java.util.List...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `fineract-provider/src/main/java/org/apache/fineract/infrastructure/dataqueries/service/DatatableWriteServiceImpl.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 10.54)
- **Top Global Matches:** file_cluster_5: 10.54, file_cluster_12: 11.824, file_cluster_4: 11.939
- **Magnitude:** 944.22 | **LOC:** 1430 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **95**; blast radius 0.08; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (68.1%), Complexity Load (formerly Cognitive Load) (46.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (26.8%), Concurrency Surface (formerly Concurrency) (18.0%)
- **Documentation Coverage:** 98.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseDatatableColumnForUpdate` **(Many-Argument Workhorses)** (Impact: 160.1)
  * `updateDatatable` **(Many-Argument Workhorses)** (Impact: 95.1)
  * `updateDatatableEntry` **(Many-Argument Workhorses)** (Impact: 44.8)
  * `parseDatatableColumnForAdd` **(Many-Argument Workhorses)** (Impact: 41.7)
  * `createDatatable` **(Compute Cores)** (Impact: 39.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 148
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 211`, Structural Keywords (return/def/void/export) `structural_boundaries: 251`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 93`, State Mutation `state_mutation: 60`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 95`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 2`, Test Assertions `test: 2`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 265`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.08
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.000625
  * `Imports (Out-Degree: 40):` com.google.gson.JsonArray, com.google.gson.JsonElement, com.google.gson.JsonObject, com.google.gson.reflect.TypeToken, jakarta.persistence.PersistenceException, java.lang.reflect.Type, java.math.BigDecimal, java.sql.PreparedStatement...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/domain/LoanRepaymentScheduleInstallment.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.892)
- **Top Global Matches:** file_cluster_5: 8.892, file_cluster_7: 9.383, file_cluster_12: 9.509
- **Magnitude:** 925.92 | **LOC:** 1303 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **92** in-repo importer(s); it depends on **27**; blast radius 1.238; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.6%), Connectivity (formerly Api Exposure) (93.2%), Complexity Load (formerly Cognitive Load) (75.7%), Guard Balance (formerly Safety Score) (75.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getPaymentFunction` **(Compute Cores)** (Impact: 24.8)
  * `reduceAdvanceAndLateTotalsForRepaymentPeriod` **(Stateful Encapsulated Methods)** (Impact: 21.1)
  * `updateLoaInstallmentCharges` **(Stateful Encapsulated Methods)** (Impact: 15.1)
  * `updateObligationsMet` **(Compute Cores)** (Impact: 10.8)
  * `isOutstandingBalanceNotZero` **(Compute Cores)** (Impact: 10.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 68 instances
* *State Mutation (weighted view):* 293
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 105`, Structural Keywords (return/def/void/export) `structural_boundaries: 186`, Calls & Signatures With Arguments `args: 165`, Function Declarations `func_start: 139`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 96`, State Mutation `state_mutation: 157`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 131`, Imports & Includes `import: 27`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 235`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.238
  * `Betweenness (structural):` 0.000219 | `Closeness (structural):` 0.053777
  * `Imports (Out-Degree: 12):` jakarta.persistence.CascadeType, jakarta.persistence.Column, jakarta.persistence.Entity, jakarta.persistence.FetchType, jakarta.persistence.JoinColumn, jakarta.persistence.ManyToOne, jakarta.persistence.OneToMany, jakarta.persistence.Table...
  * `Imported By (In-Degree: 92):` (Excluded from Brief to save tokens)

### `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanproduct/api/LoanProductsApiResourceSwagger.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.684)
- **Top Global Matches:** file_cluster_13: 7.684, file_cluster_0: 7.816, file_cluster_16: 8.726
- **Magnitude:** 924.38 | **LOC:** 1945 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 0.124; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (27.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (23.7%), Connectivity (formerly Api Exposure) (16.2%)
- **Documentation Coverage:** 78.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LoanProductsApiResourceSwagger` **(Encapsulated Accessors)** (Impact: 1.1)
  * `LoanProductChargeData` **(Encapsulated Accessors)** (Impact: 1.1)
  * `LoanProductChargeToGLAccountMapper` **(Encapsulated Accessors)** (Impact: 1.1)
  * `PostLoanProductsRequest` **(Encapsulated Accessors)** (Impact: 1.1)
  * `AllowAttributeOverrides` **(Encapsulated Accessors)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 75`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 79`
* *Risk/State:* Duplicated Logic `duplicate_logic: 10`
* *Architecture:* Public / Exported Surface `api: 809`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 614`, Immutability (const/readonly/final) `immutability_locks: 77`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.124
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000156
  * `Imports (Out-Degree: 5):` io.swagger.v3.oas.annotations.media.Schema, java.math.BigDecimal, java.time.LocalDate, java.util.List, java.util.Set, org.apache.fineract.accounting.glaccount.data.GLAccountData, org.apache.fineract.infrastructure.codes.api.CodeValuesApiResourceSwagger.GetCodeValuesDataResponse, org.apache.fineract.infrastructure.core.data.EnumOptionData...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/service/LoanChargeWritePlatformServiceImpl.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 11.497)
- **Top Global Matches:** file_cluster_6: 11.497, file_cluster_4: 15.514, file_cluster_8: 16.992
- **Magnitude:** 900.04 | **LOC:** 1450 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **118**; blast radius 0.069; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.3%), Guard Balance (formerly Safety Score) (71.1%), Complexity Load (formerly Cognitive Load) (44.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (12.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `waiveLoanCharge` **(Many-Argument Workhorses)** (Impact: 66.2)
  * `addLoanCharge` **(Many-Argument Workhorses)** (Impact: 54.5)
  * `waiveLoanCharge` **(Many-Argument Workhorses)** (Impact: 40.9)
  * `payLoanCharge` **(Many-Argument Workhorses)** (Impact: 40.5)
  * `applyOverdueChargesForLoan` **(Many-Argument Workhorses)** (Impact: 38.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 81 instances
* *State Mutation (weighted view):* 290
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 179`, Structural Keywords (return/def/void/export) `structural_boundaries: 259`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 91`, State Mutation `state_mutation: 128`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 118`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 185`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.069
  * `Betweenness (structural):` 1.3e-05 | `Closeness (structural):` 0.000312
  * `Imports (Out-Degree: 112):` com.google.gson.JsonElement, com.google.gson.JsonObject, java.math.BigDecimal, java.time.LocalDate, java.time.format.DateTimeFormatter, java.util.ArrayList, java.util.Collection, java.util.HashMap...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `fineract-savings/src/main/java/org/apache/fineract/portfolio/savings/domain/SavingsAccountCharge.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.004)
- **Top Global Matches:** file_cluster_7: 9.004, file_cluster_12: 9.556, file_cluster_5: 9.693
- **Magnitude:** 879.92 | **LOC:** 920 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **34**; blast radius 0.156; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.6%), Guard Balance (formerly Safety Score) (86.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 97.2973% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SavingsAccountCharge` **(Many-Argument Workhorses)** (Impact: 63.7)
  * `equals` **(Defensive Guards)** (Impact: 32.1)
  * `update` **(Many-Argument Workhorses)** (Impact: 31.5)
  * `update` **(Compute Cores)** (Impact: 23.6)
  * `populateDerivedFields` **(Many-Argument Workhorses)** (Impact: 16.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 132 instances
* *State Mutation (weighted view):* 451
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 145`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 80`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 76`, State Mutation `state_mutation: 187`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 69`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 80`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.156
  * `Betweenness (structural):` 1.7e-05 | `Closeness (structural):` 0.014531
  * `Imports (Out-Degree: 12):` edu.umd.cs.findbugs.annotations.SuppressFBWarnings, jakarta.persistence.Column, jakarta.persistence.Entity, jakarta.persistence.JoinColumn, jakarta.persistence.ManyToOne, jakarta.persistence.Table, jakarta.validation.constraints.NotNull, java.math.BigDecimal...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/api/LoansApiResourceSwagger.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.114)
- **Top Global Matches:** file_cluster_13: 7.114, file_cluster_16: 8.198, file_cluster_2: 8.634
- **Magnitude:** 868.7 | **LOC:** 1946 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 33.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.067; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (56.7%), Connectivity (formerly Api Exposure) (16.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.3%)
- **Documentation Coverage:** 71.0145% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LoansApiResourceSwagger` **(Encapsulated Accessors)** (Impact: 1.1)
  * `GetLoansApprovalTemplateResponse` **(Encapsulated Accessors)** (Impact: 1.1)
  * `GetLoanCurrency` **(Encapsulated Accessors)** (Impact: 1.1)
  * `GetLoansTemplateResponse` **(Encapsulated Accessors)** (Impact: 1.1)
  * `GetLoansTemplateTimeline` **(Encapsulated Accessors)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 70`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 759`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 724`, Immutability (const/readonly/final) `immutability_locks: 70`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.067
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` io.swagger.v3.oas.annotations.media.Schema, java.math.BigDecimal, java.time.LocalDate, java.util.List, java.util.Map, java.util.Set, org.apache.fineract.infrastructure.core.data.EnumOptionData, org.apache.fineract.infrastructure.core.data.StringEnumOptionData...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/service/LoanAccrualsProcessingService.java` (JAVA) | Magnitude: 24.18 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 21), Defensive Checks (assert/try/guards) (safety: 11), Decorators, Annotations & Attributes (decorators: 11), Space Indentation (indent_spaces: 10)
- `fineract-provider/src/main/java/org/apache/fineract/infrastructure/dataqueries/service/export/ResponseHolder.java` (JAVA) | Magnitude: 5.32 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 9), Imports & Includes (import: 6), Private Scope (private/static/_name) (encapsulation: 5)
- `fineract-core/src/main/java/org/apache/fineract/infrastructure/configuration/service/GlobalConfigurationValidationService.java` (JAVA) | Magnitude: 16.54 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Imports & Includes (import: 12), Private Scope (private/static/_name) (encapsulation: 6)
- `fineract-core/src/main/java/org/apache/fineract/infrastructure/core/domain/AbstractAuditableWithUTCDateTimeCustom.java` (JAVA) | Magnitude: 10.94 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Decorators, Annotations & Attributes (decorators: 20), Imports & Includes (import: 16)
- `fineract-core/src/main/java/org/apache/fineract/infrastructure/core/domain/AbstractAuditableCustom.java` (JAVA) | Magnitude: 25.26 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Decorators, Annotations & Attributes (decorators: 14), Public / Exported Surface (api: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `fineract-core/src/main/java/org/apache/fineract/infrastructure/core/filters/IdempotencyStoreHelper.java` (JAVA) | Magnitude: 21.66 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Imports & Includes (import: 9), Calls & Signatures With Arguments (args: 8)
- `fineract-document/src/main/java/org/apache/fineract/infrastructure/contentstore/processor/Base64DecoderContentProcessor.java` (JAVA) | Magnitude: 6.52 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 13), Imports & Includes (import: 7), Immutability (const/readonly/final) (immutability_locks: 7)
- `fineract-document/src/main/java/org/apache/fineract/infrastructure/contentstore/processor/Base64EncoderContentProcessor.java` (JAVA) | Magnitude: 6.52 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 13), Imports & Includes (import: 7), Immutability (const/readonly/final) (immutability_locks: 7)
- `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanproduct/domain/FutureInstallmentAllocationRule.java` (JAVA) | Magnitude: 3.46 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 8), Imports & Includes (import: 5), Calls & Signatures With Arguments (args: 2)
- `fineract-provider/src/main/java/org/apache/fineract/portfolio/shareproducts/domain/ShareProductDividentPayOutDetailsRepositoryWrapper.java` (JAVA) | Magnitude: 13.96 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 6), Calls & Signatures With Arguments (args: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `fineract-provider/src/main/java/org/apache/fineract/infrastructure/core/config/SecurityConfig.java` (JAVA) | Magnitude: 89.82 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 324), Structural Keywords (return/def/void/export) (structural_boundaries: 102), Imports & Includes (import: 56), Decorators, Annotations & Attributes (decorators: 25)
- `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/domain/reaging/LoanReAgeInterestHandlingType.java` (JAVA) | Magnitude: 5.7 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 5), Calls & Signatures With Arguments (args: 3)
- `integration-tests/src/test/java/org/apache/fineract/integrationtests/common/error/ErrorResponse.java` (JAVA) | Magnitude: 11.12 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Decorators, Annotations & Attributes (decorators: 9), Imports & Includes (import: 8)
- `fineract-e2e-tests-core/src/test/java/org/apache/fineract/test/helper/Utils.java` (JAVA) | Magnitude: 36.7 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Immutability (const/readonly/final) (immutability_locks: 11), Variable Declarations (core_var_decl: 9)
- `fineract-provider/src/main/java/org/apache/fineract/infrastructure/core/service/migration/TenantDatabaseStateVerifier.java` (JAVA) | Magnitude: 19.72 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Variable Declarations (core_var_decl: 12), Private Scope (private/static/_name) (encapsulation: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `integration-tests/src/test/java/org/apache/fineract/integrationtests/LoanProductWithRepaymentDueEventConfigurationTest.java` (JAVA) | Magnitude: 22.86 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 65), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Variable Declarations (core_var_decl: 21), camelCase Names (design_camel_case: 21)
- `fineract-provider/src/main/java/org/apache/fineract/infrastructure/jobs/service/StuckJobListener.java` (JAVA) | Magnitude: 14.98 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Imports & Includes (import: 22), Immutability (const/readonly/final) (immutability_locks: 13)
- `integration-tests/src/test/java/org/apache/fineract/integrationtests/client/feign/modules/LoanTestData.java` (JAVA) | Magnitude: 122.82 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 149), Public / Exported Surface (api: 93), Immutability (const/readonly/final) (immutability_locks: 54), Variable Declarations (core_var_decl: 41)
- `fineract-provider/src/main/java/org/apache/fineract/adhocquery/service/AdHocReadPlatformServiceImpl.java` (JAVA) | Magnitude: 36.24 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Immutability (const/readonly/final) (immutability_locks: 27), Variable Declarations (core_var_decl: 18)
- `integration-tests/src/test/java/org/apache/fineract/integrationtests/common/xbrl/XBRLIntegrationTestHelper.java` (JAVA) | Magnitude: 11.06 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Immutability (const/readonly/final) (immutability_locks: 8), Imports & Includes (import: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `fineract-core/src/main/java/org/apache/fineract/organisation/monetary/serialization/MoneyDeserializer.java` (JAVA) | Magnitude: 4.62 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Imports & Includes (import: 9), Space Indentation (indent_spaces: 7), Decorators, Annotations & Attributes (decorators: 3)
- `fineract-investor/src/main/java/org/apache/fineract/investor/exception/ExternalAssetOwnerNotFoundException.java` (JAVA) | Magnitude: 6.44 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Public / Exported Surface (api: 3), Calls & Signatures With Arguments (args: 2)
- `fineract-core/src/main/java/org/apache/fineract/infrastructure/bulkimport/service/BulkImportWorkbookPopulatorService.java` (JAVA) | Magnitude: 4.4 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `fineract-savings/src/main/java/org/apache/fineract/portfolio/savings/service/SavingsAccountInterestPostingService.java` (JAVA) | Magnitude: 5.28 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Imports & Includes (import: 3), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2)
- `fineract-core/src/main/java/org/apache/fineract/infrastructure/cache/service/RuntimeDelegatingCacheManager.java` (JAVA) | Magnitude: 51.22 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Imports & Includes (import: 19), Immutability (const/readonly/final) (immutability_locks: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `fineract-core/src/main/java/org/apache/fineract/infrastructure/core/data/CommandProcessingResult.java` (JAVA) | Magnitude: 93.4 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 115), Immutability (const/readonly/final) (immutability_locks: 75), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 31)
- `fineract-provider/src/main/java/org/apache/fineract/portfolio/self/registration/data/SelfServiceRegistrationData.java` (JAVA) | Magnitude: 21.6 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Immutability (const/readonly/final) (immutability_locks: 21), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 10), State Mutation (state_mutation: 10)
- `fineract-core/src/main/java/org/apache/fineract/portfolio/group/data/GroupRoleData.java` (JAVA) | Magnitude: 3.46 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Space Indentation (indent_spaces: 7), Imports & Includes (import: 5), Immutability (const/readonly/final) (immutability_locks: 5)
- `fineract-provider/src/main/java/org/apache/fineract/useradministration/data/PasswordValidationPolicyData.java` (JAVA) | Magnitude: 8.86 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Immutability (const/readonly/final) (immutability_locks: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 4)
- `fineract-provider/src/main/java/org/apache/fineract/portfolio/shareproducts/data/ShareProductDividendPayOutData.java` (JAVA) | Magnitude: 13.06 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Immutability (const/readonly/final) (immutability_locks: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `fineract-provider/src/main/java/org/apache/fineract/infrastructure/configuration/async/CustomAsyncExceptionHandler.java` (JAVA) | Magnitude: 6.8 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Structured Logging (telemetry: 4), Imports & Includes (import: 3)
- `fineract-provider/src/main/java/org/apache/fineract/infrastructure/reportmailingjob/data/ReportMailingJobRunHistoryData.java` (JAVA) | Magnitude: 12.54 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8), State Mutation (state_mutation: 7), Private Scope (private/static/_name) (encapsulation: 7)
- `fineract-branch/src/main/java/org/apache/fineract/organisation/teller/domain/Teller.java` (JAVA) | Magnitude: 62.88 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 88), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Immutability (const/readonly/final) (immutability_locks: 26), Variable Declarations (core_var_decl: 23)
- `fineract-provider/src/main/java/org/apache/fineract/portfolio/repaymentwithpostdatedchecks/data/PostDatedChecksData.java` (JAVA) | Magnitude: 17.26 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 25), Space Indentation (indent_spaces: 23), Private Scope (private/static/_name) (encapsulation: 9), State Mutation (state_mutation: 8)
- `fineract-provider/src/main/java/org/apache/fineract/organisation/office/starter/OrganisationOfficeConfiguration.java` (JAVA) | Magnitude: 12.24 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 27), Imports & Includes (import: 19), Space Indentation (indent_spaces: 19), Public / Exported Surface (api: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `fineract-provider/src/test/java/org/apache/fineract/batch/command/internal/GetReagePreviewByLoanIdCommandStrategyTest.java` (JAVA) | Magnitude: 49.62 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 106), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Immutability (const/readonly/final) (immutability_locks: 31), Test Assertions (test: 30)
- `fineract-provider/src/test/java/org/apache/fineract/batch/command/internal/GetReagePreviewByLoanExternalIdCommandStrategyTest.java` (JAVA) | Magnitude: 49.6 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 109), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Immutability (const/readonly/final) (immutability_locks: 31), Test Assertions (test: 30)
- `fineract-provider/src/main/java/org/apache/fineract/infrastructure/reportmailingjob/ReportMailingJobConstants.java` (JAVA) | Magnitude: 35.16 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Immutability (const/readonly/final) (immutability_locks: 36), Public / Exported Surface (api: 33), Global State (globals: 32)
- `fineract-core/src/main/java/org/apache/fineract/infrastructure/configuration/api/GlobalConfigurationConstants.java` (JAVA) | Magnitude: 65.42 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Public / Exported Surface (api: 63), Immutability (const/readonly/final) (immutability_locks: 63), Space Indentation (indent_spaces: 63), Global State (globals: 62)
- `fineract-investor/src/main/java/org/apache/fineract/investor/api/ExternalAssetOwnerLoanProductAttributesApiConstants.java` (JAVA) | Magnitude: 2.4 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Immutability (const/readonly/final) (immutability_locks: 6), Global State (globals: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `fineract-provider/src/main/java/org/apache/fineract/infrastructure/bulkimport/constants/TemplatePopulateImportConstants.java` (JAVA) | Magnitude: 97.06 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 95), Public / Exported Surface (api: 94), Immutability (const/readonly/final) (immutability_locks: 94), Global State (globals: 93)
- `fineract-e2e-tests-core/src/test/java/org/apache/fineract/test/data/AccountTypeExpenseOptions.java` (JAVA) | Magnitude: 4.8 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `fineract-e2e-tests-core/src/test/java/org/apache/fineract/test/data/AccountTypeLiabilityOptions.java` (JAVA) | Magnitude: 4.8 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `fineract-e2e-tests-core/src/test/java/org/apache/fineract/test/data/ChargeOffBehaviour.java` (JAVA) | Magnitude: 4.8 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `fineract-core/src/main/java/org/apache/fineract/portfolio/search/data/SearchData.java` (JAVA) | Magnitude: 17.94 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Immutability (const/readonly/final) (immutability_locks: 22), State Mutation (state_mutation: 11), Private Scope (private/static/_name) (encapsulation: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `.github/workflows/stale.yml` (YAML) | Magnitude: 15.42 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Calls & Signatures With Arguments (args: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Event Channels (emit/subscribe/poll) (events: 2)
- `fineract-accounting/src/main/java/org/apache/fineract/accounting/journalentry/exception/JournalEntryRuntimeException.java` (JAVA) | Magnitude: 4.04 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanproduct/exception/LoanProductGeneralRuleException.java` (JAVA) | Magnitude: 4.04 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Documentation Blocks (doc: 2)
- `fineract-provider/src/main/java/org/apache/fineract/infrastructure/campaigns/sms/exception/SmsRuntimeException.java` (JAVA) | Magnitude: 4.04 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `fineract-provider/src/main/java/org/apache/fineract/interoperation/exception/InteropKycDataNotFoundException.java` (JAVA) | Magnitude: 4.04 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `.github/workflows/verify-api-backward-compatibility.yml` (YAML) | Magnitude: 55.08 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 185), Branches & Conditionals (branch: 31), Variable Declarations (core_var_decl: 23), snake_case Names (design_snake_case: 18)
- `fineract-core/src/main/java/org/apache/fineract/infrastructure/core/serialization/DatatableCommandFromApiJsonDeserializer.java` (JAVA) | Magnitude: 113.48 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 237), Structural Keywords (return/def/void/export) (structural_boundaries: 88), Immutability (const/readonly/final) (immutability_locks: 64), Imports & Includes (import: 58)
- `fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/serialization/LoanApplicationValidator.java` (JAVA) | Magnitude: 1105.92 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1797), Variable Declarations (core_var_decl: 376), camelCase Names (design_camel_case: 318), Branches & Conditionals (branch: 299)
- `fineract-provider/src/main/java/org/apache/fineract/portfolio/savings/api/SavingsAccountsApiResource.java` (JAVA) | Magnitude: 303.22 | Delta: **0.137** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 480), Decorators, Annotations & Attributes (decorators: 171), Structural Keywords (return/def/void/export) (structural_boundaries: 120), Immutability (const/readonly/final) (immutability_locks: 120)
- `fineract-provider/src/main/java/org/apache/fineract/portfolio/savings/service/SavingsApplicationProcessWritePlatformServiceJpaRepositoryImpl.java` (JAVA) | Magnitude: 300.84 | Delta: **0.14** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 504), Structural Keywords (return/def/void/export) (structural_boundaries: 121), Variable Declarations (core_var_decl: 106), Immutability (const/readonly/final) (immutability_locks: 105)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `fineract-provider/src/main/java/org/apache/fineract/infrastructure/bulkimport/populator/loanrepayment/LoanRepaymentWorkbookPopulator.java` (JAVA) | Magnitude: 146.66 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 221), State Mutation (state_mutation: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 54), Variable Declarations (core_var_decl: 54)
- `integration-tests/src/test/java/org/apache/fineract/integrationtests/ClientLoanMultipleDisbursementsIntegrationTest.java` (JAVA) | Magnitude: 121.82 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 268), Variable Declarations (core_var_decl: 107), camelCase Names (design_camel_case: 89), Immutability (const/readonly/final) (immutability_locks: 63)
- `integration-tests/src/test/java/org/apache/fineract/integrationtests/RolesTest.java` (JAVA) | Magnitude: 29.82 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 96), Test Assertions (test: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Variable Declarations (core_var_decl: 25)
- `fineract-provider/src/main/java/org/apache/fineract/useradministration/service/PermissionReadPlatformServiceImpl.java` (JAVA) | Magnitude: 21.14 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Immutability (const/readonly/final) (immutability_locks: 19), Variable Declarations (core_var_decl: 11)
- `integration-tests/src/test/java/org/apache/fineract/integrationtests/common/fixeddeposit/FixedDepositAccountHelper.java` (JAVA) | Magnitude: 281.96 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 433), Immutability (const/readonly/final) (immutability_locks: 151), Variable Declarations (core_var_decl: 92), Structural Keywords (return/def/void/export) (structural_boundaries: 81)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `fineract-provider/src/main/java/org/apache/fineract/portfolio/savings/data/SavingsAccountTransactionDataValidator.java` (JAVA) | Magnitude: 133.72 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 204), Structural Keywords (return/def/void/export) (structural_boundaries: 74), Immutability (const/readonly/final) (immutability_locks: 53), Variable Declarations (core_var_decl: 53)
- `fineract-provider/src/main/java/org/apache/fineract/accounting/journalentry/service/AccrualBasedAccountingProcessorForLoan.java` (JAVA) | Magnitude: 1489.06 | Delta: **0.146** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1704), Variable Declarations (core_var_decl: 419), Branches & Conditionals (branch: 403), Immutability (const/readonly/final) (immutability_locks: 378)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `fineract-savings/src/main/java/org/apache/fineract/portfolio/savings/domain/DepositAccountTermAndPreClosure.java` (JAVA) | Magnitude: 232.66 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 221), Structural Keywords (return/def/void/export) (structural_boundaries: 65), State Mutation (state_mutation: 46), Immutability (const/readonly/final) (immutability_locks: 45)
- `integration-tests/src/test/java/org/apache/fineract/integrationtests/ClientExternalIdTest.java` (JAVA) | Magnitude: 58.0 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 190), Variable Declarations (core_var_decl: 59), camelCase Names (design_camel_case: 59), Test Assertions (test: 49)
- `fineract-provider/src/test/java/org/apache/fineract/infrastructure/dataqueries/service/DatatableExportUtilTest.java` (JAVA) | Magnitude: 21.08 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 64), Test Assertions (test: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Imports & Includes (import: 12)
- `fineract-investor/src/main/java/org/apache/fineract/investor/service/search/mapper/ExternalAssetOwnerSearchDataMapper.java` (JAVA) | Magnitude: 16.02 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Decorators, Annotations & Attributes (decorators: 14), Imports & Includes (import: 11)
- `integration-tests/src/test/java/org/apache/fineract/integrationtests/loan/reamortization/LoanReAmortizationIntegrationTest.java` (JAVA) | Magnitude: 150.2 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 788), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 150), State Mutation (state_mutation: 78), Calls & Signatures With Arguments (args: 69)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `fineract-provider/src/main/java/org/apache/fineract/portfolio/shareproducts/service/ShareProductDividendAssembler.java` (JAVA) | Magnitude: 77.88 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 77), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Variable Declarations (core_var_decl: 25), camelCase Names (design_camel_case: 21)
- `fineract-provider/src/main/java/org/apache/fineract/accounting/journalentry/service/CashBasedAccountingProcessorForShares.java` (JAVA) | Magnitude: 88.5 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Immutability (const/readonly/final) (immutability_locks: 32), Branches & Conditionals (branch: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 17)
- `fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/service/LoanProductInterestRecalculationDetailsAssembler.java` (JAVA) | Magnitude: 37.54 | Delta: **0.095** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Variable Declarations (core_var_decl: 29), camelCase Names (design_camel_case: 29), Long Names (design_long_vars: 15)
- `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/service/ReplayedTransactionBusinessEventServiceImpl.java` (JAVA) | Magnitude: 15.54 | Delta: **0.252** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Imports & Includes (import: 7), Immutability (const/readonly/final) (immutability_locks: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `fineract-core/src/main/java/org/apache/fineract/commands/service/CommandWrapperBuilder.java` -> Churn: **62.79%** | Cog Load: 89.4132% | Debt: 0.0%
- `.github/workflows/verify-liquibase-backward-compatibility.yml` -> Churn: **62.06%** | Cog Load: 7.3588% | Debt: 79.35%
- `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/loanschedule/domain/LoanApplicationTerms.java` -> Churn: **57.14%** | Cog Load: 85.1014% | Debt: 8.8223%
- `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/domain/LoanRepaymentScheduleInstallment.java` -> Churn: **51.33%** | Cog Load: 75.6942% | Debt: 7.9261%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/loanschedule/domain/AbstractCumulativeLoanScheduleGenerator.java` -> **Attila Budai** (100.0% isolated ownership) | Magnitude: 2468.54
- `integration-tests/src/test/java/org/apache/fineract/integrationtests/common/loans/LoanTransactionHelper.java` -> **Jose Alberto Hernandez** (100.0% isolated ownership) | Magnitude: 1513.46
- `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/service/LoanChargeService.java` -> **Jose Alberto Hernandez** (100.0% isolated ownership) | Magnitude: 1039.76
- `fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/service/LoanChargeWritePlatformServiceImpl.java` -> **Jose Alberto Hernandez** (100.0% isolated ownership) | Magnitude: 900.04
- `integration-tests/src/test/java/org/apache/fineract/integrationtests/common/loans/LoanProductTestBuilder.java` -> **Monica** (100.0% isolated ownership) | Magnitude: 772.92

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/domain/Loan.java` -> **Severity: 0.328** (Bridge: 0.0034 * Flux: 95.2332%)
- `fineract-savings/src/main/java/org/apache/fineract/portfolio/savings/domain/SavingsAccount.java` -> **Severity: 0.095** (Bridge: 0.0009 * Flux: 99.7021%)
- `fineract-core/src/main/java/org/apache/fineract/useradministration/domain/AppUser.java` -> **Severity: 0.086** (Bridge: 0.0009 * Flux: 98.9808%)
- `fineract-core/src/main/java/org/apache/fineract/portfolio/group/domain/Group.java` -> **Severity: 0.084** (Bridge: 0.0008 * Flux: 99.7275%)
- `fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/api/LoanTransactionsApiResource.java` -> **Severity: 0.082** (Bridge: 0.0008 * Flux: 98.2888%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `fineract-core/src/main/java/org/apache/fineract/infrastructure/core/service/DateUtils.java` -> **Severity: 13.104** (Embedded: 0.1638 * Error Risk: 80.0%)
- `fineract-core/src/main/java/org/apache/fineract/infrastructure/core/api/JsonCommand.java` -> **Severity: 12.332** (Embedded: 0.1541 * Error Risk: 80.0%)
- `fineract-core/src/main/java/org/apache/fineract/infrastructure/core/service/MathUtil.java` -> **Severity: 12.11** (Embedded: 0.1435 * Error Risk: 84.3715%)
- `fineract-core/src/main/java/org/apache/fineract/infrastructure/core/exception/AbstractPlatformException.java` -> **Severity: 11.568** (Embedded: 0.1598 * Error Risk: 72.3729%)
- `fineract-core/src/main/java/org/apache/fineract/infrastructure/core/service/ThreadLocalContextUtil.java` -> **Severity: 11.151** (Embedded: 0.1437 * Error Risk: 77.619%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `fineract-core/src/main/java/org/apache/fineract/infrastructure/core/exception/AbstractPlatformException.java` -> **Severity: 4128.8** (Blast Radius: 41.288 * Doc Risk: 100.0%)
- `fineract-core/src/main/java/org/apache/fineract/infrastructure/core/api/JsonCommand.java` -> **Severity: 1549.682** (Blast Radius: 15.946 * Doc Risk: 97.1831%)
- `fineract-core/src/main/java/org/apache/fineract/infrastructure/core/data/CommandProcessingResult.java` -> **Severity: 1377.4** (Blast Radius: 13.774 * Doc Risk: 100.0%)
- `fineract-core/src/main/java/org/apache/fineract/infrastructure/core/domain/AbstractPersistableCustom.java` -> **Severity: 1079.2** (Blast Radius: 10.792 * Doc Risk: 100.0%)
- `fineract-core/src/main/java/org/apache/fineract/infrastructure/core/service/DateUtils.java` -> **Severity: 1048.549** (Blast Radius: 11.064 * Doc Risk: 94.7712%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 2528 literal sites + 229 sites through wrappers = 2757

- `fail` (function, panics_and_aborts, primitive): 103 call sites in 21 files -- `fineract-client-feign/src/main/java/org/apache/fineract/client/feign/util/FeignCalls.java`
- `toJson` (function, panics_and_aborts, primitive): 19 call sites in 1 files -- `fineract-e2e-tests-core/src/test/java/org/apache/fineract/test/stepdef/common/BatchApiStepDef.java`
- `handleDataIntegrityIssues` (function, panics_and_aborts, primitive): 13 call sites in 1 files -- `fineract-provider/src/main/java/org/apache/fineract/portfolio/shareaccounts/service/ShareAccountWritePlatformServiceJpaRepositoryImpl.java`
- `raiseValidationError` (function, panics_and_aborts, primitive): 9 call sites in 1 files -- `fineract-progressive-loan/src/main/java/org/apache/fineract/portfolio/loanproduct/domain/AdvancedPaymentAllocationsValidator.java`
- `failVoid` (function, panics_and_aborts, primitive): 8 call sites in 1 files -- `fineract-client-feign/src/main/java/org/apache/fineract/client/feign/util/FeignCalls.java`
- `fromJson` (function, panics_and_aborts, primitive): 8 call sites in 1 files -- `fineract-e2e-tests-core/src/test/java/org/apache/fineract/test/stepdef/common/BatchApiStepDef.java`
- `raiseValidationError` (function, panics_and_aborts, primitive): 8 call sites in 1 files -- `fineract-working-capital-loan/src/main/java/org/apache/fineract/portfolio/workingcapitalloanproduct/domain/WorkingCapitalAdvancedPaymentAllocationsValidator.java`
- `raiseValidationError` (function, panics_and_aborts, primitive): 6 call sites in 1 files -- `fineract-progressive-loan/src/main/java/org/apache/fineract/portfolio/loanproduct/domain/CreditAllocationsValidator.java`
- `write` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `fineract-document/src/test/java/org/apache/fineract/infrastructure/contentstore/processor/ContentProcessorTest.java`
- `handleAPIIntegrityIssues` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `fineract-provider/src/main/java/org/apache/fineract/infrastructure/creditbureau/service/ThitsaWorksCreditBureauIntegrationWritePlatformServiceImpl.java`
- `handleTokenDataIntegrityIssues` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `fineract-provider/src/main/java/org/apache/fineract/infrastructure/creditbureau/service/CreditReportWritePlatformServiceImpl.java`
- `sleep` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `integration-tests/src/test/java/org/apache/fineract/integrationtests/common/Utils.java`
*(+21 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 185406 call pairs -- scoped 43.5%, unique 0.2%, ambiguous 23.4%, external 33.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| java | 184982 | 43.5% | 0.2% | 23.4% | 32.9% |
| groovy | 356 | 2.0% | 0.0% | 37.9% | 60.1% |
| shell | 46 | 10.9% | 0.0% | 0.0% | 89.1% |
| html | 22 | 13.6% | 0.0% | 0.0% | 86.4% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 5214 source files by call graph, 0 headers by include count, 1188 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `fineract-core/src/main/java/org/apache/fineract/infrastructure/core/service/DateUtils.java` | 227 (+119 possible) | 494 | 548 |
| `fineract-security/src/main/java/org/apache/fineract/infrastructure/security/service/SpringSecurityPlatformSecurityContext.java` | 222 | 603 | 963 |
| `fineract-core/src/main/java/org/apache/fineract/infrastructure/core/exception/AbstractPlatformDomainRuleException.java` | 202 | 219 | 393 |
| `fineract-core/src/main/java/org/apache/fineract/infrastructure/core/exception/PlatformApiDataValidationException.java` | 191 (+14 possible) | 328 | 177 |
| `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/domain/Loan.java` | 190 (+47 possible) | 622 | 732 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| lombok.RequiredArgsConstructor | 1168 | 1168 | 0 |
| org.junit | 593 | 2411 | 0 |
| lombok.extern | 514 | 514 | 0 |
| lombok.Getter | 467 | 467 | 0 |
| com.google.gson | 446 | 848 | 0 |
| org.apache.commons.lang3 | 435 | 495 | 0 |
| lombok.NoArgsConstructor | 360 | 360 | 0 |
| jakarta.ws | 349 | 1981 | 0 |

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
