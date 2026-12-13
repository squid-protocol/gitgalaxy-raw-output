# ARCHITECTURAL_BRIEF: elasticsearch
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/elastic/elasticsearch` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 12066 analyzed artifact(s), 916463 LOC.
- **Load-bearing artifact:** `test/framework/src/main/java/org/elasticsearch/test/ESTestCase.java` -- 2089 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `test/framework/src/main/java/org/elasticsearch/test/ESIntegTestCase.java` -- pulls in 259 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `build-tools-internal/src/main/resources/run.ssl/private-ca.key` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 39212 |
| Analyzed Artifacts (Scanned) | 12066 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 27146 |
| Total LOC | 916463 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 30.8% |
| Dominant Lang | JAVA |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.685 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1062 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 8.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.7652 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 492 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVA | 6189 | 841140 | 51.3% |
| MARKDOWN | 2347 | 0 | 19.5% |
| PLAINTEXT | 2229 | 59 | 18.5% |
| JSON | 457 | 50538 | 3.8% |
| GROOVY | 424 | 17046 | 3.5% |
| XML | 301 | 231 | 2.5% |
| SHELL | 67 | 2359 | 0.6% |
| SQLITE | 13 | 300 | 0.1% |
| CSV | 11 | 2834 | 0.1% |
| DOCKERFILE | 7 | 188 | 0.1% |
| BATCH | 5 | 337 | 0.0% |
| PYTHON | 5 | 445 | 0.0% |
| TYPESCRIPT | 5 | 257 | 0.0% |
| CSS | 3 | 294 | 0.0% |
| POWERSHELL | 2 | 49 | 0.0% |
| RUBY | 1 | 386 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 12008 |
| unknown | unknown | 58 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 47%, Encapsulated Accessors Files 14%, Large Core Modules (3) 10%, Declarative / Non-Code 5%, State Mutators Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 7259 | 60.2% |
| Unknown | 58 | 0.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 4517 | 37.4% |
| Static: Minified & Vendor Opaque Mass | 232 | 1.9% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 27146*

**Composition by Extension & Reason:**
- `.java`: 21541x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 22x Excluded (ignored directory: release), 14x Excluded (ignored directory: third-party)
- `.json`: 1012x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Static Asset Blob without Intent: 1607 LOC), 1x Excluded (Static Asset Blob without Intent: 1031 LOC)
- `.txt`: 862x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 7x Excluded (ignored directory: licenses), 1x Unsupported Format (.undeterminable)
- `.csv`: 470x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.expected`: 329x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yml`: 298x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (Saturation: Line 67 exceeds 500 chars), 3x Excluded (ignored directory: third-party)
- `.md`: 228x Excluded (ignored directory: docs), 57x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 5x Excluded (ignored directory: release)
- `.crt`: 232x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 27x Unsupported Format (.crt), 2x Excluded (Binary Format Detected)
- `no_extension`: 207x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 47x Unsupported Format (.undeterminable), 1x Excluded (Binary Format Detected)
- `.esql`: 255x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.zip`: 222x Excluded (Explicitly Denied Extension: '.zip')
- `.gradle`: 201x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 5x Excluded (ignored directory: third-party)
- `.csv-spec`: 151x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 34x Unsupported Format (.undeterminable), 3x Excluded (ignored directory: docs)
- `.png`: 149x Excluded (Explicitly Denied Extension: '.png')
- `.gz`: 85x Excluded (Explicitly Denied Extension: '.gz')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 12.5 | 5.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.0 | 39.5 | 51.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 13.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.4 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 14.5 | 5.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 5.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 18.1 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 99.8 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.7 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 45.5 | 1.1 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 71.6 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.4 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 10942 | 2275 | 2 | `x-pack/plugin/transform/qa/single-node-tests/src/javaRestTest/java/org/elasticsearch/xpack/transform/integration/TransformPivotRestIT.java` |
| cleanup | 5103 | 1381 | 1 | `x-pack/plugin/blob-cache/src/test/java/org/elasticsearch/blobcache/shared/SharedBlobCacheServiceTests.java` |
| guards | 79247 | 5401 | 18 | `test/framework/src/main/java/org/elasticsearch/test/rest/ESRestTestCase.java` |
| danger | 41017 | 4004 | 9 | `modules/parent-join/src/internalClusterTest/java/org/elasticsearch/join/query/ChildQuerySearchIT.java` |
| concurrency | 5042 | 1057 | 0 | `modules/data-streams/src/internalClusterTest/java/org/elasticsearch/datastreams/DataStreamIT.java` |
| connectivity | 55972 | 6054 | 12 | `test/framework/src/main/java/org/elasticsearch/test/ESTestCase.java` |
| io | 2146 | 509 | 0 | `build-tools/src/testFixtures/groovy/org/elasticsearch/gradle/fixtures/AbstractGradleFuncTest.groovy` |
| crypto | 0 | 0 | 0 | - |
| ipc | 102 | 46 | 0 | `dev-tools/delete_branch_jobs.sh` |
| time | 2557 | 471 | 0 | `modules/aggregations/src/test/java/org/elasticsearch/aggregations/bucket/histogram/AutoDateHistogramAggregatorTests.java` |
| serialization | 203 | 58 | 0 | `qa/packaging/src/test/java/org/elasticsearch/packaging/util/docker/Docker.java` |
| regex | 1043 | 370 | 0 | `x-pack/plugin/autoscaling/src/internalClusterTest/java/org/elasticsearch/xpack/autoscaling/storage/ReactiveStorageIT.java` |
| events | 3394 | 696 | 0 | `test/framework/src/main/java/org/elasticsearch/snapshots/SnapshotStressTestsHelper.java` |
| tests | 58272 | 2212 | 10 | `x-pack/plugin/async-search/src/internalClusterTest/java/org/elasticsearch/xpack/search/CrossClusterAsyncSearchIT.java` |
| docs | 9185 | 2702 | 2 | `test/framework/src/main/java/org/elasticsearch/test/ESTestCase.java` |
| debt | 2409 | 795 | 0 | `test/framework/src/main/java/org/elasticsearch/transport/AbstractSimpleTransportTestCase.java` |
| mutation | 176968 | 5817 | 41 | `x-pack/plugin/blob-cache/src/test/java/org/elasticsearch/blobcache/shared/SharedBlobCacheServiceTests.java` |
| dead_code | 23105 | 3962 | 6 | `x-pack/plugin/sql/src/test/java/org/elasticsearch/xpack/sql/analysis/analyzer/VerifierErrorMessagesTests.java` |
| credential | 196 | 68 | 0 | `docs/src/yamlRestTest/resources/normalized-T1117-AtomicRed-regsvr32.json` |
| threat | 414 | 8 | 0 | `x-pack/plugin/eql/src/main/java/org/elasticsearch/xpack/eql/parser/EqlBaseLexer.java` |
| ml_ai | 2062 | 504 | 0 | `x-pack/plugin/sql/qa/jdbc/src/main/java/org/elasticsearch/xpack/sql/qa/jdbc/ResultSetTestCase.java` |
| ui | 7 | 3 | 0 | `x-pack/qa/rolling-upgrade/src/test/java/org/elasticsearch/upgrades/SemanticTextUpgradeIT.java` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `build-tools/src/testFixtures/groovy/org/elasticsearch/gradle/fixtures/AbstractGradleFuncTest.groovy` (Hits: 50)
- `libs/entitlement/qa/entitlement-test-plugin/src/main/java/org/elasticsearch/entitlement/qa/test/NioFilesActions.java` (Hits: 45)
- `build-tools-internal/src/integTest/groovy/org/elasticsearch/gradle/internal/PublishPluginFuncTest.groovy` (Hits: 35)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **ESTestCase.java** (`test/framework/src/main/java/org/elasticsearch/test/ESTestCase.java`) — 2089 inbound connections
2. **XContentBuilder.java** (`libs/x-content/src/main/java/org/elasticsearch/xcontent/XContentBuilder.java`) — 588 inbound connections
3. **TimeValue.java** (`libs/core/src/main/java/org/elasticsearch/core/TimeValue.java`) — 529 inbound connections
4. **XContentType.java** (`libs/x-content/src/main/java/org/elasticsearch/xcontent/XContentType.java`) — 372 inbound connections
5. **ESRestTestCase.java** (`test/framework/src/main/java/org/elasticsearch/test/rest/ESRestTestCase.java`) — 367 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **ESIntegTestCase.java** (`test/framework/src/main/java/org/elasticsearch/test/ESIntegTestCase.java`) — 259 outbound dependencies
2. **ESTestCase.java** (`test/framework/src/main/java/org/elasticsearch/test/ESTestCase.java`) — 229 outbound dependencies
3. **AggregatorTestCase.java** (`test/framework/src/main/java/org/elasticsearch/search/aggregations/AggregatorTestCase.java`) — 184 outbound dependencies
4. **InternalTestCluster.java** (`test/framework/src/main/java/org/elasticsearch/test/InternalTestCluster.java`) — 157 outbound dependencies
5. **AbstractCoordinatorTestCase.java** (`test/framework/src/main/java/org/elasticsearch/cluster/coordination/AbstractCoordinatorTestCase.java`) — 146 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `randomSearchSourceBuilder` **(Many-Argument Workhorses)** (@ `test/framework/src/main/java/org/elasticsearch/search/RandomSearchRequestGenerator.java`) -> Impact: **244.0** | LOC: 276
- `create` **(Compute Cores)** (@ `modules/analysis-common/src/main/java/org/elasticsearch/analysis/common/StemmerTokenFilterFactory.java`) -> Impact: **218.0** | LOC: 203
- `compile` **(Many-Argument Workhorses)** (@ `test/framework/src/main/java/org/elasticsearch/script/MockScriptEngine.java`) -> Impact: **178.9** | LOC: 314
- `buildBlocks` **(Many-Argument Workhorses)** (@ `benchmarks/src/main/java/org/elasticsearch/benchmark/compute/operator/BlockBenchmark.java`) -> Impact: **175.5** | LOC: 430
- `addNumericField` **(Many-Argument Workhorses)** (@ `x-pack/plugin/old-lucene-versions/src/main/java/org/elasticsearch/xpack/lucene/bwc/codecs/lucene54/Lucene54DocValuesConsumer.java`) -> Impact: **148.2** | LOC: 204
- `read` **(Many-Argument Workhorses)** (@ `x-pack/plugin/old-lucene-versions/src/main/java/org/elasticsearch/xpack/lucene/bwc/codecs/lucene62/Lucene62SegmentInfoFormat.java`) -> Impact: **147.5** | LOC: 177
- `parse` **(Many-Argument Workhorses)** (@ `test/yaml-rest-runner/src/main/java/org/elasticsearch/test/rest/yaml/restspec/ClientYamlSuiteRestApiParser.java`) -> Impact: **145.5** | LOC: 242
- `checkGrouped` **(Many-Argument Workhorses)** (@ `benchmarks/src/main/java/org/elasticsearch/benchmark/compute/operator/AggregatorBenchmark.java`) -> Impact: **144.5** | LOC: 139
- `checkExpected` **(Many-Argument Workhorses)** (@ `benchmarks/src/main/java/org/elasticsearch/benchmark/compute/operator/EvalBenchmark.java`) -> Impact: **136.6** | LOC: 204
- `handle` **(Many-Argument Workhorses)** (@ `test/fixtures/s3-fixture/src/main/java/fixture/s3/S3HttpHandler.java`) -> Impact: **127.9** | LOC: 351

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `x-pack/plugin/security/qa/jwt-realm/src/javaRestTest/resources/ssl` | 6 | 30000.0 | 0.0% | 0.0% |
| `x-pack/plugin/security/qa/multi-cluster/src/javaRestTest/resources/ssl` | 6 | 30000.0 | 0.0% | 0.0% |
| `x-pack/plugin/security/qa/smoke-test-all-realms/src/javaRestTest/resources/ssl` | 5 | 25000.0 | 0.0% | 0.0% |
| `x-pack/plugin/security/qa/tls-basic/src/javaRestTest/resources/ssl` | 4 | 20000.0 | 0.0% | 0.0% |
| `x-pack/qa/smoke-test-plugins-ssl/src/yamlRestTest/resources` | 4 | 20000.0 | 0.0% | 0.0% |
| `build-tools-internal/src/main/resources/run.ssl` | 4 | 15001.1 | 0.0% | 0.0% |
| `modules/data-streams/src/javaRestTest/resources/ssl` | 4 | 15001.0 | 0.0% | 0.0% |
| `x-pack/qa/reindex-tests-with-security/src/yamlRestTest/resources/ssl` | 4 | 15001.0 | 0.0% | 0.0% |
| `x-pack/plugin/security/qa/saml-rest-tests/src/javaRestTest/resources/ssl` | 3 | 15000.0 | 0.0% | 0.0% |
| `x-pack/plugin/security/qa/service-account/src/javaRestTest/resources/ssl` | 3 | 15000.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `build-tools-internal/src/main/java/org/elasticsearch/gradle/internal/docker/DockerResult.java` -> **100.0%** Exposure
- `build-tools/src/main/java/org/elasticsearch/gradle/testclusters/TestClusterConfiguration.java` -> **100.0%** Exposure
- `libs/logstash-bridge/src/main/java/org/elasticsearch/logstashbridge/ingest/IngestDocumentBridge.java` -> **100.0%** Exposure
- `libs/native/src/main/java/org/elasticsearch/nativeaccess/NoopNativeAccess.java` -> **100.0%** Exposure
- `libs/x-content/src/main/java/org/elasticsearch/xcontent/FilterXContentParser.java` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `.buildkite/hooks/pre-command` -> **100.0%** Exposure
- `.buildkite/scripts/dra-workflow.sh` -> **100.0%** Exposure
- `.buildkite/scripts/dra-workflow.trigger.sh` -> **100.0%** Exposure
- `.buildkite/scripts/gradle-build-cache-validation.sh` -> **100.0%** Exposure
- `.buildkite/scripts/setup-monitoring.sh` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `x-pack/plugin/sql/src/test/java/org/elasticsearch/xpack/sql/analysis/analyzer/VerifierErrorMessagesTests.java` -> **204** Orphaned Functions | **0** Duplicates
- `x-pack/plugin/sql/jdbc/src/main/java/org/elasticsearch/xpack/sql/jdbc/JdbcDatabaseMetaData.java` -> **175** Orphaned Functions | **0** Duplicates
- `test/framework/src/main/java/org/elasticsearch/transport/AbstractSimpleTransportTestCase.java` -> **57** Orphaned Functions | **97** Duplicates
- `libs/entitlement/qa/entitlement-test-plugin/src/main/java/org/elasticsearch/entitlement/qa/test/DummyImplementations.java` -> **82** Orphaned Functions | **26** Duplicates
- `libs/entitlement/qa/entitlement-test-plugin/src/main/java/org/elasticsearch/entitlement/qa/test/FileCheckActions.java` -> **105** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `.buildkite/scripts/third-party-test-credentials.sh` -> **100.0%** Exposure
- `build-tools-internal/src/main/groovy/elasticsearch.run-ccs.gradle` -> **100.0%** Exposure
- `docs/build.gradle` -> **100.0%** Exposure
- `x-pack/plugin/transform/qa/multi-cluster-tests-with-security/build.gradle` -> **100.0%** Exposure
- `x-pack/plugin/transform/qa/multi-node-tests/build.gradle` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `41` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `103632` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `build-tools-internal/src/main/resources/run.ssl/private-ca.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `build-tools-internal/src/main/resources/run.ssl/private-cert1.p12` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `build-tools-internal/src/main/resources/run.ssl/private-cert2.p12` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/httpCa.p12` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/reference/setup/install/docker/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/transport.p12` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `modules/data-streams/src/javaRestTest/resources/ssl/ca.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `modules/data-streams/src/javaRestTest/resources/ssl/ca.p12` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `modules/data-streams/src/javaRestTest/resources/ssl/node.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/fixtures/azure-fixture/src/main/resources/fixture/azure/azure-http-fixture.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `x-pack/plugin/core/snapshot.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `x-pack/plugin/identity-provider/qa/idp-rest-tests/src/javaRestTest/resources/idp-sign.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `x-pack/plugin/security/qa/basic-enable-security/src/javaRestTest/resources/ssl/ca.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `x-pack/plugin/security/qa/basic-enable-security/src/javaRestTest/resources/ssl/transport.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `x-pack/plugin/security/qa/jwt-realm/src/javaRestTest/resources/ssl/ca-transport.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `x-pack/plugin/security/qa/jwt-realm/src/javaRestTest/resources/ssl/ca.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `x-pack/plugin/security/qa/jwt-realm/src/javaRestTest/resources/ssl/ca.p12` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `x-pack/plugin/security/qa/jwt-realm/src/javaRestTest/resources/ssl/http.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `x-pack/plugin/security/qa/jwt-realm/src/javaRestTest/resources/ssl/pki.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `x-pack/plugin/security/qa/jwt-realm/src/javaRestTest/resources/ssl/transport.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `x-pack/plugin/security/qa/microsoft-graph-authz-tests/src/javaRestTest/resources/saml/signing.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `x-pack/plugin/security/qa/microsoft-graph-authz-tests/src/javaRestTest/resources/server/cert.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `x-pack/plugin/security/qa/multi-cluster/src/javaRestTest/resources/signing/signing.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `x-pack/plugin/security/qa/multi-cluster/src/javaRestTest/resources/ssl/remote-cluster-ca.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `x-pack/plugin/security/qa/multi-cluster/src/javaRestTest/resources/ssl/remote-cluster-client-ca.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `x-pack/plugin/autoscaling/src/test/java/org/elasticsearch/xpack/autoscaling/action/CapacityResponseCacheTests.java` (JAVA) | Magnitude: 114.86 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 190), Structural Keywords (return/def/void/export) (structural_boundaries: 94), Variable Declarations (core_var_decl: 53), Calls & Signatures With Arguments (args: 43)
- `build-tools-internal/src/main/java/org/elasticsearch/gradle/internal/precommit/ValidateRestSpecPlugin.java` (JAVA) | Magnitude: 11.44 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Calls & Signatures With Arguments (args: 6), State Mutation (state_mutation: 6)
- `libs/entitlement/src/test/java/org/elasticsearch/entitlement/initialization/DynamicInstrumentationUtils.java` (JAVA) | Magnitude: 11.0 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 24), Space Indentation (indent_spaces: 22), Imports & Includes (import: 10), Calls & Signatures With Arguments (args: 6)
- `x-pack/plugin/sql/src/main/java/org/elasticsearch/xpack/sql/expression/function/scalar/datetime/DayName.java` (JAVA) | Magnitude: 9.28 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Space Indentation (indent_spaces: 11), Imports & Includes (import: 5), Public / Exported Surface (api: 4)
- `x-pack/plugin/sql/src/main/java/org/elasticsearch/xpack/sql/expression/function/scalar/datetime/DayOfMonth.java` (JAVA) | Magnitude: 9.28 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Space Indentation (indent_spaces: 11), Imports & Includes (import: 5), Public / Exported Surface (api: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `x-pack/plugin/sql/qa/jdbc/src/main/java/org/elasticsearch/xpack/sql/qa/jdbc/PreparedStatementTestCase.java` (JAVA) | Magnitude: 220.62 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 419), Variable Declarations (core_var_decl: 121), Structural Keywords (return/def/void/export) (structural_boundaries: 112), State Mutation (state_mutation: 106)
- `build-tools-internal/src/test/groovy/org/elasticsearch/gradle/internal/info/GlobalBuildInfoPluginSpec.groovy` (GROOVY) | Magnitude: 22.68 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Variable Declarations (core_var_decl: 18), Imports & Includes (import: 17)
- `build-tools/src/test/groovy/org/elasticsearch/gradle/testclusters/SslTrustResolverSpec.groovy` (GROOVY) | Magnitude: 13.4 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Variable Declarations (core_var_decl: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 21), camelCase Names (design_camel_case: 13)
- `build-tools-internal/src/main/java/org/elasticsearch/gradle/internal/InternalDistributionArchiveSetupPlugin.java` (JAVA) | Magnitude: 52.2 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 93), Structural Keywords (return/def/void/export) (structural_boundaries: 52), State Mutation (state_mutation: 23), Calls & Signatures With Arguments (args: 21)
- `benchmarks/src/test/java/org/elasticsearch/benchmark/vector/scorer/VectorScorerInt7uOperationBenchmarkTests.java` (JAVA) | Magnitude: 30.12 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Imports & Includes (import: 11), Calls & Signatures With Arguments (args: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `qa/packaging/src/test/java/org/elasticsearch/packaging/test/RpmMetadataTests.java` (JAVA) | Magnitude: 6.48 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 13), Imports & Includes (import: 8), Regex & String Matching (regex_execution: 4)
- `modules/percolator/src/test/java/org/elasticsearch/percolator/QueryAnalyzerTests.java` (JAVA) | Magnitude: 559.06 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1118), Structural Keywords (return/def/void/export) (structural_boundaries: 508), Test Assertions (test: 457), State Mutation (state_mutation: 358)
- `x-pack/plugin/eql/src/main/java/org/elasticsearch/xpack/eql/execution/search/NanosTimestamp.java` (JAVA) | Magnitude: 8.64 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `x-pack/plugin/ccr/src/main/java/org/elasticsearch/xpack/ccr/CcrSettings.java` (JAVA) | Magnitude: 44.92 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 112), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Public / Exported Surface (api: 15), Calls & Signatures With Arguments (args: 12)
- `build-tools-internal/src/integTest/groovy/org/elasticsearch/gradle/internal/transport/TransportVersionGenerationFuncTest.groovy` (GROOVY) | Magnitude: 89.5 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 385), Test Assertions (test: 198), Structural Keywords (return/def/void/export) (structural_boundaries: 76), Calls & Signatures With Arguments (args: 39)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `x-pack/plugin/enrich/src/main/java/org/elasticsearch/xpack/enrich/action/TransportDeleteEnrichPolicyAction.java` (JAVA) | Magnitude: 54.78 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 120), Structural Keywords (return/def/void/export) (structural_boundaries: 55), Imports & Includes (import: 36), Variable Declarations (core_var_decl: 11)
- `x-pack/plugin/transform/src/internalClusterTest/java/org/elasticsearch/xpack/transform/checkpoint/TransformGetCheckpointTests.java` (JAVA) | Magnitude: 124.02 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 216), Structural Keywords (return/def/void/export) (structural_boundaries: 114), Imports & Includes (import: 57), Variable Declarations (core_var_decl: 44)
- `modules/ingest-common/src/main/java/org/elasticsearch/ingest/common/FingerprintProcessor.java` (JAVA) | Magnitude: 161.92 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 264), Structural Keywords (return/def/void/export) (structural_boundaries: 101), Variable Declarations (core_var_decl: 37), Branches & Conditionals (branch: 34)
- `x-pack/plugin/esql-datasource-ndjson/src/test/java/org/elasticsearch/xpack/esql/datasource/ndjson/NdJsonPageIteratorTests.java` (JAVA) | Magnitude: 136.8 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 398), Structural Keywords (return/def/void/export) (structural_boundaries: 254), Variable Declarations (core_var_decl: 127), snake_case Names (design_snake_case: 113)
- `x-pack/plugin/transform/src/test/java/org/elasticsearch/xpack/transform/transforms/common/DocumentConversionUtilsTests.java` (JAVA) | Magnitude: 19.6 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 77), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Test Assertions (test: 15), Imports & Includes (import: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `test/external-modules/multi-project/src/main/java/org/elasticsearch/multiproject/TestOnlyMultiProjectFeatureSpecification.java` (JAVA) | Magnitude: 3.42 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 4), Space Indentation (indent_spaces: 4), Public / Exported Surface (api: 2)
- `x-pack/plugin/logsdb/src/javaRestTest/java/org/elasticsearch/xpack/logsdb/qa/BulkDynamicMappingChallengeRestIT.java` (JAVA) | Magnitude: 7.04 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 3), Public / Exported Surface (api: 3)
- `x-pack/plugin/dlm-frozen-transition/src/main/java/org/elasticsearch/xpack/dlm/frozen/DlmFrozenTransitionRunnable.java` (JAVA) | Magnitude: 1.18 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Class / Struct Declarations (class_start: 1)
- `x-pack/plugin/autoscaling/src/main/java/org/elasticsearch/xpack/autoscaling/storage/NodeDecision.java` (JAVA) | Magnitude: 24.3 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Imports & Includes (import: 10), Calls & Signatures With Arguments (args: 8)
- `x-pack/plugin/spatial/src/main/java/org/elasticsearch/xpack/spatial/search/aggregations/metrics/CartesianBoundsAggregatorFactory.java` (JAVA) | Magnitude: 10.44 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Imports & Includes (import: 11), Calls & Signatures With Arguments (args: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `modules/reindex/src/test/java/org/elasticsearch/reindex/BulkByPaginatedSearchParallelizationHelperTests.java` (JAVA) | Magnitude: 28.0 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Imports & Includes (import: 29), Variable Declarations (core_var_decl: 25)
- `x-pack/plugin/eql/src/test/java/org/elasticsearch/xpack/eql/expression/function/scalar/string/SubstringFunctionProcessorTests.java` (JAVA) | Magnitude: 6.38 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 5), Calls & Signatures With Arguments (args: 4)
- `modules/ingest-common/src/test/java/org/elasticsearch/ingest/common/FingerprintProcessorFactoryTests.java` (JAVA) | Magnitude: 31.5 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 81), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Variable Declarations (core_var_decl: 30), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 24)
- `x-pack/plugin/eql/src/test/java/org/elasticsearch/xpack/eql/execution/search/OrdinalTests.java` (JAVA) | Magnitude: 38.58 | Delta: **0.139** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 104), Variable Declarations (core_var_decl: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 45), snake_case Names (design_snake_case: 40)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `qa/mixed-cluster/src/test/java/org/elasticsearch/backwards/HotThreadsIT.java` (JAVA) | Magnitude: 9.72 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 9), Immutability (const/readonly/final) (immutability_locks: 8)
- `test/framework/src/main/java/org/elasticsearch/repositories/blobstore/BlobStoreCorruptionUtils.java` (JAVA) | Magnitude: 36.84 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Imports & Includes (import: 17), Immutability (const/readonly/final) (immutability_locks: 7)
- `qa/lucene-index-compatibility/src/javaRestTest/java/org/elasticsearch/lucene/RollingUpgradeSearchableSnapshotIndexCompatibilityIT.java` (JAVA) | Magnitude: 28.6 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 99), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Structured Logging (telemetry: 18), Variable Declarations (core_var_decl: 13)
- `libs/native/src/main/java/org/elasticsearch/nativeaccess/PosixNativeAccess.java` (JAVA) | Magnitude: 103.12 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 157), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Variable Declarations (core_var_decl: 29), Branches & Conditionals (branch: 20)
- `build-tools-internal/src/main/java/org/elasticsearch/gradle/internal/dependencies/rules/ComponentMetadataRulesPlugin.java` (JAVA) | Magnitude: 32.06 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 263), Space Indentation (indent_spaces: 261), Imports & Includes (import: 4), Calls & Signatures With Arguments (args: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `test/framework/src/main/java/org/elasticsearch/search/aggregations/metrics/AbstractGeoTestCase.java` (JAVA) | Magnitude: 171.88 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 227), State Mutation (state_mutation: 52), Variable Declarations (core_var_decl: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 46)
- `x-pack/plugin/ilm/src/test/java/org/elasticsearch/xpack/ilm/PhaseStatsTests.java` (JAVA) | Magnitude: 22.3 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Imports & Includes (import: 7), Calls & Signatures With Arguments (args: 6)
- `modules/data-streams/src/javaRestTest/java/org/elasticsearch/datastreams/DisabledSecurityDataStreamTestCase.java` (JAVA) | Magnitude: 12.38 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Imports & Includes (import: 9), Public / Exported Surface (api: 5)
- `libs/x-content/src/test/java/org/elasticsearch/xcontent/XContentParserTests.java` (JAVA) | Magnitude: 212.12 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 667), Test Assertions (test: 179), Structural Keywords (return/def/void/export) (structural_boundaries: 149), Variable Declarations (core_var_decl: 138)
- `modules/data-streams/src/internalClusterTest/java/org/elasticsearch/datastreams/LogsDataStreamIT.java` (JAVA) | Magnitude: 98.24 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 326), Structural Keywords (return/def/void/export) (structural_boundaries: 94), Immutability (const/readonly/final) (immutability_locks: 71), Variable Declarations (core_var_decl: 48)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `x-pack/plugin/searchable-snapshots/src/internalClusterTest/java/org/elasticsearch/xpack/searchablesnapshots/SearchableSnapshotsRecoverFromSnapshotIntegTests.java` (JAVA) | Magnitude: 14.18 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Imports & Includes (import: 16), Variable Declarations (core_var_decl: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `test/fixtures/hdfs-fixture/build.gradle` (GROOVY) | Magnitude: 0.05 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 215), State Mutation (state_mutation: 20), Variable Declarations (core_var_decl: 18), Calls & Signatures With Arguments (args: 14)
- `x-pack/plugin/searchable-snapshots/src/main/java/org/elasticsearch/xpack/searchablesnapshots/cache/common/CacheKey.java` (JAVA) | Magnitude: 8.78 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Defensive Checks (assert/try/guards) (safety: 4), State Mutation (state_mutation: 4)
- `libs/ssl-config/build.gradle` (GROOVY) | Magnitude: 15.4 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Closures & Lambdas (closures: 2), Dependency Injection (dependency_injection: 2), Calls & Signatures With Arguments (args: 1)
- `build-tools/src/main/java/org/elasticsearch/gradle/FileSystemOperationsAware.java` (JAVA) | Magnitude: 3.6 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `build-tools-internal/src/integTest/groovy/org/elasticsearch/gradle/internal/transport/ResolveTransportVersionConflictFuncTest.groovy` (GROOVY) | Magnitude: 19.82 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 110), Test Assertions (test: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Variable Declarations (core_var_decl: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `plugins/examples/custom-suggester/src/main/java/org/elasticsearch/example/customsuggester/CustomSuggestionBuilder.java` (JAVA) | Magnitude: 82.56 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Branches & Conditionals (branch: 18), Variable Declarations (core_var_decl: 17)
- `x-pack/plugin/transform/src/main/java/org/elasticsearch/xpack/transform/action/TransportUpdateTransformAction.java` (JAVA) | Magnitude: 117.32 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 228), Structural Keywords (return/def/void/export) (structural_boundaries: 86), Imports & Includes (import: 50), Branches & Conditionals (branch: 24)
- `test/framework/src/test/java/org/elasticsearch/test/test/InternalTestClusterTests.java` (JAVA) | Magnitude: 206.6 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 411), Structural Keywords (return/def/void/export) (structural_boundaries: 100), Variable Declarations (core_var_decl: 83), camelCase Names (design_camel_case: 56)
- `libs/geo/src/main/java/org/elasticsearch/geometry/utils/WellKnownBinary.java` (JAVA) | Magnitude: 367.9 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 341), Structural Keywords (return/def/void/export) (structural_boundaries: 106), Branches & Conditionals (branch: 82), Variable Declarations (core_var_decl: 41)
- `libs/dissect/src/main/java/org/elasticsearch/dissect/DissectKey.java` (JAVA) | Magnitude: 137.56 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 137), Variable Declarations (core_var_decl: 35), State Mutation (state_mutation: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 25)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `modules/analysis-common/src/main/java/org/elasticsearch/analysis/common/SynonymGraphTokenFilterFactory.java` (JAVA) | Magnitude: 30.06 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Imports & Includes (import: 16), Calls & Signatures With Arguments (args: 8)
- `qa/smoke-test-http/src/internalClusterTest/java/org/elasticsearch/http/HttpStatsIT.java` (JAVA) | Magnitude: 18.36 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Test Assertions (test: 27), Imports & Includes (import: 17)
- `x-pack/plugin/wildcard/src/internalClusterTest/java/org/elasticsearch/xpack/wildcard/search/WildcardSearchIT.java` (JAVA) | Magnitude: 74.56 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 112), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Variable Declarations (core_var_decl: 21), Imports & Includes (import: 18)
- `x-pack/plugin/sql/jdbc/src/test/java/org/elasticsearch/xpack/sql/jdbc/VersionParityTests.java` (JAVA) | Magnitude: 23.3 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Imports & Includes (import: 13), Variable Declarations (core_var_decl: 6)
- `qa/packaging/src/test/java/org/elasticsearch/packaging/test/EnrollmentProcessTests.java` (JAVA) | Magnitude: 30.42 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 105), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Imports & Includes (import: 23), Variable Declarations (core_var_decl: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `libs/ssl-config/src/main/java/org/elasticsearch/common/ssl/PemUtils.java` (JAVA) | Magnitude: 363.94 | Delta: **0.164** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 489), Variable Declarations (core_var_decl: 159), Structural Keywords (return/def/void/export) (structural_boundaries: 157), Branches & Conditionals (branch: 122)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `x-pack/plugin/eql/src/main/java/org/elasticsearch/xpack/eql/expression/function/scalar/string/StringContainsFunctionProcessor.java` (JAVA) | Magnitude: 48.14 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Public / Exported Surface (api: 12), Calls & Signatures With Arguments (args: 11)
- `x-pack/plugin/transform/qa/single-node-tests/src/javaRestTest/java/org/elasticsearch/xpack/transform/integration/TransformTaskFailedStateIT.java` (JAVA) | Magnitude: 26.66 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 135), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Test Assertions (test: 32), Variable Declarations (core_var_decl: 22)
- `x-pack/plugin/sql/src/test/java/org/elasticsearch/xpack/sql/expression/function/scalar/string/StringFunctionProcessorTests.java` (JAVA) | Magnitude: 78.08 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 195), Test Assertions (test: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Calls & Signatures With Arguments (args: 26)
- `x-pack/plugin/rollup/src/main/java/org/elasticsearch/xpack/rollup/action/TransportTaskHelper.java` (JAVA) | Magnitude: 17.6 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Branches & Conditionals (branch: 5), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 4)
- `x-pack/plugin/sql/src/test/java/org/elasticsearch/xpack/sql/parser/SqlParserTests.java` (JAVA) | Magnitude: 147.24 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 390), Structural Keywords (return/def/void/export) (structural_boundaries: 134), Test Assertions (test: 94), Variable Declarations (core_var_decl: 76)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `x-pack/plugin/spatial/src/test/java/org/elasticsearch/xpack/spatial/common/H3SphericalGeometryTests.java` (JAVA) | Magnitude: 45.1 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Variable Declarations (core_var_decl: 24), Imports & Includes (import: 19)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `test/framework/src/main/java/org/elasticsearch/test/InternalTestCluster.java` -> **Iraklis Psaroudakis** (100.0% isolated ownership) | Magnitude: 1273.2
- `test/framework/src/main/java/org/elasticsearch/transport/AbstractSimpleTransportTestCase.java` -> **Brian Seeders** (100.0% isolated ownership) | Magnitude: 1270.18
- `x-pack/plugin/blob-cache/src/main/java/org/elasticsearch/blobcache/shared/SharedBlobCacheService.java` -> **Chris Hegarty** (100.0% isolated ownership) | Magnitude: 1183.66
- `test/framework/src/main/java/org/elasticsearch/cluster/coordination/AbstractCoordinatorTestCase.java` -> **David Turner** (100.0% isolated ownership) | Magnitude: 1060.18
- `x-pack/plugin/blob-cache/src/test/java/org/elasticsearch/blobcache/shared/SharedBlobCacheServiceTests.java` -> **Chris Hegarty** (100.0% isolated ownership) | Magnitude: 763.66

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `x-pack/plugin/sql/src/main/java/org/elasticsearch/xpack/sql/session/SqlSession.java` -> **Severity: 0.018** (Bridge: 0.0003 * Flux: 70.5313%)
- `x-pack/plugin/eql/src/main/java/org/elasticsearch/xpack/eql/execution/assembler/ExecutionManager.java` -> **Severity: 0.015** (Bridge: 0.0002 * Flux: 99.9651%)
- `x-pack/plugin/sql/src/main/java/org/elasticsearch/xpack/sql/execution/PlanExecutor.java` -> **Severity: 0.015** (Bridge: 0.0002 * Flux: 95.1217%)
- `libs/entitlement/src/main/java/org/elasticsearch/entitlement/runtime/policy/PolicyParser.java` -> **Severity: 0.014** (Bridge: 0.0001 * Flux: 95.3137%)
- `x-pack/plugin/sql/src/main/java/org/elasticsearch/xpack/sql/execution/search/Querier.java` -> **Severity: 0.013** (Bridge: 0.0001 * Flux: 90.1623%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `libs/x-content/src/main/java/org/elasticsearch/xcontent/XContentBuilder.java` -> **Severity: 11.058** (Embedded: 0.1382 * Error Risk: 80.0%)
- `test/framework/src/main/java/org/elasticsearch/test/ESTestCase.java` -> **Severity: 8.296** (Embedded: 0.1461 * Error Risk: 56.7886%)
- `libs/core/src/main/java/org/elasticsearch/core/TimeValue.java` -> **Severity: 7.476** (Embedded: 0.1276 * Error Risk: 58.5734%)
- `libs/x-content/src/main/java/org/elasticsearch/xcontent/XContentType.java` -> **Severity: 7.0** (Embedded: 0.128 * Error Risk: 54.6867%)
- `libs/x-content/src/main/java/org/elasticsearch/xcontent/ParsedMediaType.java` -> **Severity: 6.993** (Embedded: 0.1175 * Error Risk: 59.5014%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `test/framework/src/main/java/org/elasticsearch/test/ESTestCase.java` -> **Severity: 1080.916** (Blast Radius: 24.782 * Doc Risk: 43.617%)
- `libs/x-content/src/main/java/org/elasticsearch/xcontent/XContentBuilder.java` -> **Severity: 935.068** (Blast Radius: 11.921 * Doc Risk: 78.4387%)
- `libs/core/src/main/java/org/elasticsearch/core/TimeValue.java` -> **Severity: 834.25** (Blast Radius: 10.011 * Doc Risk: 83.3333%)
- `libs/core/src/main/java/org/elasticsearch/core/RestApiVersion.java` -> **Severity: 664.1** (Blast Radius: 6.641 * Doc Risk: 100.0%)
- `libs/geo/src/main/java/org/elasticsearch/geometry/utils/WellKnownText.java` -> **Severity: 462.163** (Blast Radius: 4.781 * Doc Risk: 96.6667%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 352 literal sites + 7 sites through wrappers = 359
- **`panics_and_aborts`:** 5753 literal sites + 351 sites through wrappers = 6104

- `readCefMessageFile` (function, panics_and_aborts, primitive): 28 call sites in 1 files -- `modules/ingest-common/src/test/java/org/elasticsearch/ingest/common/CefProcessorTests.java`
- `failAndThrow` (function, panics_and_aborts, primitive): 22 call sites in 2 files -- `test/fixtures/gcs-fixture/src/main/java/fixture/gcs/MockGcsBlobStore.java`
- `expectZipException` (function, panics_and_aborts, primitive): 16 call sites in 1 files -- `libs/entitlement/qa/entitlement-test-plugin/src/main/java/org/elasticsearch/entitlement/qa/test/FileCheckActions.java`
- `requestHandlerShouldNotBeCalled` (function, panics_and_aborts, primitive): 16 call sites in 1 files -- `test/framework/src/test/java/org/elasticsearch/transport/DisruptableMockTransportTests.java`
- `throwDefinitionFailure` (function, panics_and_aborts, primitive): 15 call sites in 1 files -- `build-tools-internal/src/main/java/org/elasticsearch/gradle/internal/transport/ValidateTransportVersionResourcesTask.java`
- `callSingleDistanceFloat` (function, panics_and_aborts, primitive): 9 call sites in 1 files -- `libs/native/src/main/java/org/elasticsearch/nativeaccess/jdk/JdkVectorLibrary.java`
- `mv` (function, panics_and_aborts, primitive): 9 call sites in 4 files -- `qa/packaging/src/test/java/org/elasticsearch/packaging/util/FileUtils.java`
- `parseValue` (function, panics_and_aborts, primitive): 8 call sites in 1 files -- `x-pack/plugin/sql/sql-client/src/main/java/org/elasticsearch/xpack/sql/client/ConnectionConfiguration.java`
- `assertUnblockIn10s` (function, panics_and_aborts, primitive): 7 call sites in 1 files -- `x-pack/plugin/rollup/src/test/java/org/elasticsearch/xpack/rollup/job/RollupJobTaskTests.java`
- `nativeSimilarityBulk` (function, panics_and_aborts, primitive): 7 call sites in 1 files -- `libs/native/src/test/java/org/elasticsearch/nativeaccess/jdk/JDKVectorLibraryBBQTests.java`
- `responseException` (function, panics_and_aborts, primitive): 7 call sites in 3 files -- `x-pack/plugin/monitoring/src/test/java/org/elasticsearch/xpack/monitoring/exporter/http/AbstractPublishableHttpResourceTestCase.java`
- `similarityBulk` (function, panics_and_aborts, primitive): 7 call sites in 1 files -- `libs/native/src/test/java/org/elasticsearch/nativeaccess/jdk/JDKVectorLibraryInt4Tests.java`
*(+111 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 332407 call pairs -- scoped 31.8%, unique 1.1%, ambiguous 24.3%, external 42.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| java | 328922 | 31.9% | 1.1% | 24.3% | 42.7% |
| groovy | 2658 | 22.0% | 1.4% | 34.1% | 42.5% |
| shell | 502 | 13.3% | 0.0% | 0.0% | 86.7% |
| python | 193 | 18.1% | 0.0% | 0.0% | 81.9% |
| typescript | 73 | 26.0% | 0.0% | 0.0% | 74.0% |
| ruby | 59 | 28.8% | 0.0% | 0.0% | 71.2% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 6189 source files by call graph, 0 headers by include count, 5877 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `libs/x-content/src/main/java/org/elasticsearch/xcontent/XContentBuilder.java` | 463 (+164 possible) | 1055 | 1427 |
| `libs/core/src/main/java/org/elasticsearch/core/TimeValue.java` | 328 (+76 possible) | 755 | 1053 |
| `x-pack/plugin/wildcard/src/main/java/org/elasticsearch/xpack/wildcard/mapper/WildcardFieldMapper.java` | 189 (+2 possible) | 358 | 239 |
| `modules/reindex/src/main/java/org/elasticsearch/reindex/AbstractAsyncBulkByScrollAction.java` | 187 (+52 possible) | 519 | 185 |
| `build-tools-internal/src/main/java/org/elasticsearch/gradle/internal/precommit/CheckForbiddenApisTask.java` | 175 (+85 possible) | 294 | 236 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| org.hamcrest | 1493 | 4716 | 0 |
| org.apache.lucene | 984 | 4200 | 0 |
| org.junit | 979 | 1608 | 0 |
| org.apache.logging | 385 | 791 | 0 |
| com.carrotsearch | 316 | 506 | 0 |
| org.mockito | 266 | 929 | 0 |
| org.gradle | 260 | 2012 | 0 |
| org.apache.http | 225 | 492 | 0 |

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
