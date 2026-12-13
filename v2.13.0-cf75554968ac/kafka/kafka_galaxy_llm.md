# ARCHITECTURAL_BRIEF: kafka
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/apache/kafka` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 7007 analyzed artifact(s), 1158075 LOC.
- **Load-bearing artifact:** `clients/src/main/java/org/apache/kafka/common/TopicPartition.java` -- 935 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `server/src/main/java/org/apache/kafka/network/RequestConvertToJson.java` -- pulls in 370 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `group-coordinator/src/test/java/org/apache/kafka/coordinator/group/GroupMetadataManagerTest.java` at magnitude 8795.32 (structural weight, not risk).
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
| Total Artifacts | 7200 |
| Analyzed Artifacts (Scanned) | 7007 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 193 |
| Total LOC | 1158075 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 97.3% |
| Dominant Lang | JAVA |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5846 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1076 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 16.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 6.7821 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 249 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVA | 5838 | 1006015 | 83.3% |
| SCALA | 305 | 116341 | 4.4% |
| JSON | 300 | 8184 | 4.3% |
| PYTHON | 166 | 17722 | 2.4% |
| MARKDOWN | 122 | 0 | 1.7% |
| SHELL | 74 | 2261 | 1.1% |
| YAML | 72 | 3347 | 1.0% |
| PLAINTEXT | 59 | 5 | 0.8% |
| BATCH | 36 | 265 | 0.5% |
| XML | 24 | 0 | 0.3% |
| DOCKERFILE | 4 | 273 | 0.1% |
| GROOVY | 3 | 3499 | 0.0% |
| HTML | 3 | 16 | 0.0% |
| RUBY | 1 | 147 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 7002 |
| unknown | unknown | 5 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 19%, Data / Markup / Trivial 16%, Generic / Templated Code Files 16%, Encapsulated Accessors Files 12%, Declarative / Non-Code 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 6826 | 97.4% |
| Unknown | 5 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 176 | 2.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 193*

**Composition by Extension & Reason:**
- `no_extension`: 60x Unsupported Format (.undeterminable), 16x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (Binary Format Detected)
- `.png`: 47x Excluded (Explicitly Denied Extension: '.png')
- `.converter`: 16x Unsupported Format (.converter)
- `.py`: 9x Excluded (ignored directory: release), 1x Excluded (Machine-Generated Source Code Signature: 93 LOC), 1x Excluded (Saturation: Line 40 exceeds 500 chars)
- `.jpg`: 7x Excluded (Explicitly Denied Extension: '.jpg')
- `.conf`: 3x Excluded (Unsupported Extension: '.conf'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.conf)
- `.md`: 1x Excluded (Lexical Monotony: High structural repetition detected in 7236 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 2707 LOC), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.predicate`: 3x Unsupported Format (.predicate)
- `.json`: 1x Excluded (Massive Static Asset Blob: 2572 LOC), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.xml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.0`: 2x Excluded (Unsupported Extension: '.0')
- `.cfg`: 2x Excluded (Unsupported Extension: '.cfg')
- `.local`: 2x Excluded (Unsupported Extension: '.local')
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.header`: 1x Excluded (Unsupported Extension: '.header')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 12.4 | 5.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 96.2 | 41.9 | 51.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 10.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 2.3 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 22.5 | 8.3 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 23.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 56.6 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.9 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 4.9 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 69.2 | 99.2 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 11875 | 2226 | 4 | `streams/integration-tests/src/test/java/org/apache/kafka/streams/integration/IQv2StoreIntegrationTest.java` |
| cleanup | 11013 | 1839 | 4 | `clients/src/test/java/org/apache/kafka/clients/admin/KafkaAdminClientTest.java` |
| guards | 132330 | 5098 | 46 | `streams/src/test/java/org/apache/kafka/streams/processor/internals/TaskManagerTest.java` |
| danger | 49126 | 3904 | 17 | `core/src/test/scala/integration/kafka/api/PlaintextAdminIntegrationTest.scala` |
| concurrency | 5893 | 973 | 2 | `core/src/test/java/kafka/server/share/SharePartitionTest.java` |
| connectivity | 73148 | 6160 | 23 | `group-coordinator/src/test/java/org/apache/kafka/coordinator/group/GroupMetadataManagerTest.java` |
| io | 1769 | 410 | 0 | `streams/src/test/java/org/apache/kafka/streams/processor/internals/RecordCollectorTest.java` |
| crypto | 1 | 1 | 0 | `tests/kafkatest/tests/connect/connect_test.py` |
| ipc | 74 | 26 | 0 | `docker/test/docker_sanity_test.py` |
| time | 4510 | 768 | 1 | `streams/integration-tests/src/test/java/org/apache/kafka/streams/integration/IQv2StoreIntegrationTest.java` |
| serialization | 346 | 97 | 0 | `connect/runtime/src/test/java/org/apache/kafka/connect/util/clusters/EmbeddedConnect.java` |
| regex | 1222 | 350 | 0 | `server-common/src/test/java/org/apache/kafka/server/share/persister/PersisterStateManagerTest.java` |
| events | 7277 | 943 | 1 | `clients/clients-integration-tests/src/test/java/org/apache/kafka/clients/consumer/ShareConsumerTest.java` |
| tests | 108805 | 1999 | 33 | `core/src/test/java/kafka/server/share/SharePartitionTest.java` |
| docs | 16828 | 3550 | 6 | `group-coordinator/src/main/java/org/apache/kafka/coordinator/group/GroupMetadataManager.java` |
| debt | 3867 | 692 | 0 | `.github/scripts/develocity_reports.py` |
| mutation | 277841 | 5392 | 89 | `group-coordinator/src/test/java/org/apache/kafka/coordinator/group/GroupMetadataManagerTest.java` |
| dead_code | 29211 | 3113 | 10 | `group-coordinator/src/test/java/org/apache/kafka/coordinator/group/GroupMetadataManagerTest.java` |
| credential | 206 | 62 | 0 | `clients/src/test/java/org/apache/kafka/common/security/ssl/DefaultSslEngineFactoryTest.java` |
| threat | 22 | 7 | 0 | `clients/clients-integration-tests/src/test/java/org/apache/kafka/clients/consumer/PlaintextConsumerTest.java` |
| ml_ai | 1531 | 446 | 0 | `connect/json/src/test/java/org/apache/kafka/connect/json/JsonConverterTest.java` |
| ui | 149 | 39 | 0 | `core/src/test/scala/unit/kafka/server/ReplicaManagerTest.scala` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.5714**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `streams/src/test/java/org/apache/kafka/streams/processor/internals/RecordCollectorTest.java` (Hits: 141)
- `clients/clients-integration-tests/src/test/java/org/apache/kafka/clients/consumer/ShareConsumerTest.java` (Hits: 131)
- `tests/docker/Dockerfile` (Hits: 58)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **TopicPartition.java** (`clients/src/main/java/org/apache/kafka/common/TopicPartition.java`) — 935 inbound connections
2. **Utils.java** (`clients/src/main/java/org/apache/kafka/common/utils/Utils.java`) — 756 inbound connections
3. **Errors.java** (`clients/src/main/java/org/apache/kafka/common/protocol/Errors.java`) — 601 inbound connections
4. **Time.java** (`clients/src/main/java/org/apache/kafka/common/utils/Time.java`) — 582 inbound connections
5. **Uuid.java** (`clients/src/main/java/org/apache/kafka/common/Uuid.java`) — 564 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **RequestConvertToJson.java** (`server/src/main/java/org/apache/kafka/network/RequestConvertToJson.java`) — 370 outbound dependencies
2. **KafkaAdminClientTest.java** (`clients/src/test/java/org/apache/kafka/clients/admin/KafkaAdminClientTest.java`) — 307 outbound dependencies
3. **RequestResponseTest.java** (`clients/src/test/java/org/apache/kafka/common/requests/RequestResponseTest.java`) — 305 outbound dependencies
4. **KafkaAdminClient.java** (`clients/src/main/java/org/apache/kafka/clients/admin/KafkaAdminClient.java`) — 287 outbound dependencies
5. **GroupMetadataManagerTest.java** (`group-coordinator/src/test/java/org/apache/kafka/coordinator/group/GroupMetadataManagerTest.java`) — 232 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `endTransaction` **(Many-Argument Workhorses)** (@ `core/src/main/scala/kafka/coordinator/transaction/TransactionCoordinator.scala`) -> Impact: **297.5** | LOC: 250
  * *Intent:* */ /** * Handling the endTxn request above the Transaction Version 2. * */
- `testFromPropsInvalid` **(Compute Cores)** (@ `core/src/test/scala/unit/kafka/server/KafkaConfigTest.scala`) -> Impact: **290.4** | LOC: 327
- `__init__` **(Many-Argument Workhorses)** (@ `tests/kafkatest/services/kafka/kafka.py`) -> Impact: **240.2** | LOC: 279
- `endTransactionWithTV1` **(Many-Argument Workhorses)** (@ `core/src/main/scala/kafka/coordinator/transaction/TransactionCoordinator.scala`) -> Impact: **195.1** | LOC: 168
  * *Intent:* /** * Handling the endTxn request under the Transaction Version 1. * */
- `doParseRequest` **(Many-Argument Workhorses)** (@ `clients/src/main/java/org/apache/kafka/common/requests/AbstractRequest.java`) -> Impact: **193.2** | LOC: 185
- `parseResponse` **(Many-Argument Workhorses)** (@ `clients/src/main/java/org/apache/kafka/common/requests/AbstractResponse.java`) -> Impact: **193.2** | LOC: 185
- `response` **(Type Conversions)** (@ `server/src/main/java/org/apache/kafka/network/RequestConvertToJson.java`) -> Impact: **168.1** | LOC: 176
- `getRequest` **(Compute Cores)** (@ `clients/src/test/java/org/apache/kafka/common/requests/RequestResponseTest.java`) -> Impact: **164.0** | LOC: 94
- `getResponse` **(Compute Cores)** (@ `clients/src/test/java/org/apache/kafka/common/requests/RequestResponseTest.java`) -> Impact: **164.0** | LOC: 94
- `requestBuilder` **(Compute Cores)** (@ `core/src/test/scala/unit/kafka/server/RequestQuotaTest.scala`) -> Impact: **152.0** | LOC: 495

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Type Conversions**: cast- and conversion-heavy function

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `streams/src/main/java/org/apache/kafka/streams/state/internals` | 203 | 14586.32 | 14.99% | 38.23% |
| `group-coordinator/src/test/java/org/apache/kafka/coordinator/group` | 18 | 14202.32 | 16.87% | 0.0% |
| `clients/src/main/java/org/apache/kafka/clients/consumer/internals` | 98 | 14082.76 | 18.18% | 33.41% |
| `core/src/test/scala/unit/kafka/server` | 103 | 13611.56 | 14.77% | 0.0% |
| `clients/src/test/java/org/apache/kafka/clients/consumer/internals` | 67 | 13456.48 | 14.67% | 0.0% |
| `streams/src/test/java/org/apache/kafka/streams/state/internals` | 151 | 12878.28 | 10.54% | 0.0% |
| `streams/src/main/java/org/apache/kafka/streams/processor/internals` | 95 | 12334.28 | 18.13% | 34.49% |
| `streams/integration-tests/src/test/java/org/apache/kafka/streams/integration` | 87 | 11224.3 | 27.48% | 0.0% |
| `streams/src/test/java/org/apache/kafka/streams/processor/internals` | 73 | 10193.98 | 8.96% | 0.0% |
| `docker/examples/fixtures/secrets` | 2 | 10000.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `clients/src/main/java/org/apache/kafka/common/record/internal/AbstractLegacyRecordBatch.java` -> **100.0%** Exposure
- `clients/src/main/java/org/apache/kafka/common/record/internal/CompressionType.java` -> **100.0%** Exposure
- `core/src/main/java/kafka/docker/Log4jConfiguration.java` -> **100.0%** Exposure
- `generator/src/main/java/org/apache/kafka/message/FieldType.java` -> **100.0%** Exposure
- `metadata/src/main/java/org/apache/kafka/image/node/printer/MetadataNodeRedactionCriteria.java` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `.github/scripts/checkstyle.py` -> **100.0%** Exposure
- `.github/scripts/develocity_reports.py` -> **100.0%** Exposure
- `.github/scripts/format-test-catalog.py` -> **100.0%** Exposure
- `.github/scripts/junit.py` -> **100.0%** Exposure
- `.github/scripts/pr-format.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `group-coordinator/src/test/java/org/apache/kafka/coordinator/group/GroupMetadataManagerTest.java` -> **405** Orphaned Functions | **0** Duplicates
- `clients/src/test/java/org/apache/kafka/clients/admin/KafkaAdminClientTest.java` -> **276** Orphaned Functions | **0** Duplicates
- `core/src/test/scala/unit/kafka/server/KafkaApisTest.scala` -> **270** Orphaned Functions | **2** Duplicates
- `core/src/test/java/kafka/server/share/SharePartitionTest.java` -> **262** Orphaned Functions | **0** Duplicates
- `core/src/test/scala/integration/kafka/api/AuthorizerIntegrationTest.scala` -> **185** Orphaned Functions | **4** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `clients/src/main/java/org/apache/kafka/common/security/oauthbearer/internals/secured/assertion/AssertionUtils.java` -> **100.0%** Exposure
- `clients/src/test/java/org/apache/kafka/common/security/ssl/DefaultSslEngineFactoryTest.java` -> **100.0%** Exposure
- `test-common/test-common-runtime/src/main/java/org/apache/kafka/common/test/JaasUtils.java` -> **100.0%** Exposure
- `clients/src/main/java/org/apache/kafka/common/security/ssl/DefaultSslEngineFactory.java` -> **98.9215%** Exposure
- `clients/src/test/java/org/apache/kafka/common/security/oauthbearer/ClientAssertionKeycloakIntegrationTest.java` -> **97.3232%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `27` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `94623` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `group-coordinator/src/test/java/org/apache/kafka/coordinator/group/GroupMetadataManagerTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.294)
- **Top Global Matches:** file_cluster_12: 9.294, file_cluster_5: 10.641, file_cluster_13: 11.1
- **Magnitude:** 8795.32 | **LOC:** 27677 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 52.2%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **232**; blast radius 0.054; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (97.5%), Guard Balance (formerly Safety Score) (60.5%), Complexity Load (formerly Cognitive Load) (59.6%), Connectivity (formerly Api Exposure) (11.3%)
- **Documentation Coverage:** 99.7587% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testLastStaticConsumerProtocolMemberReplacedByClassicProtocolMember` **(Compute Cores)** (Impact: 24.4)
  * `testReconciliationProcess` **(I/O & Config Routines)** (Impact: 23.1)
  * `testStreamsReconciliationProcess` **(I/O & Config Routines)** (Impact: 22.5)
  * `testReconciliationInJoiningConsumerGroupWithCooperativeProtocol` **(I/O & Config Routines)** (Impact: 17.9)
  * `testConsumerGroupMemberJoinsRefreshTopicAuthorization` **(I/O & Config Routines)** (Impact: 13.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 6096
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 4112`, Calls & Signatures With Arguments `args: 734`, Function Declarations `func_start: 424`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 429`, State Mutation `state_mutation: 6002`, Unreferenced Definitions `unreferenced_by_name: 405`
* *Architecture:* Public / Exported Surface `api: 407`, Imports & Includes `import: 232`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 2`, Test Assertions `test: 2456`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.054
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 100):` java.nio.ByteBuffer, java.util.ArrayList, java.util.Arrays, java.util.Collections, java.util.Comparator, java.util.HashMap, java.util.HashSet, java.util.LinkedHashSet...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docker/examples/fixtures/client-secrets/client.keystore.jks` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.054
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docker/examples/fixtures/secrets/kafka.truststore.jks` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.054
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docker/examples/fixtures/secrets/kafka01.keystore.jks` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.054
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/docker/ssh/id_rsa` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.054
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/docker/ssh/id_rsa.pub` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.054
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `clients/src/test/java/org/apache/kafka/clients/admin/KafkaAdminClientTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.992)
- **Top Global Matches:** file_cluster_5: 7.992, file_cluster_12: 8.99, file_cluster_7: 10.124
- **Magnitude:** 3838.88 | **LOC:** 11791 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **307**; blast radius 0.055; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (61.7%), Complexity Load (formerly Cognitive Load) (48.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (40.1%), Connectivity (formerly Api Exposure) (9.5%)
- **Documentation Coverage:** 98.5185% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prepareDescribeQuorumResponse` **(Many-Argument Workhorses)** (Impact: 30.1)
  * `testAddRaftVoterRequest` **(Many-Argument Workhorses)** (Impact: 25.0)
  * `testRemoveRaftVoterRequest` **(Many-Argument Workhorses)** (Impact: 24.7)
  * `testDescribeTopicsWithDescribeTopicPartitionsApiEdgeCase` **(Annotated & Test Methods)** (Impact: 17.9)
  * `testDescribeTopicsWithDescribeTopicPartitionsApiBasic` **(Annotated & Test Methods)** (Impact: 12.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 61 instances
* *State Mutation (weighted view):* 2165
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 123`, Structural Keywords (return/def/void/export) `structural_boundaries: 3269`, Calls & Signatures With Arguments `args: 596`, Function Declarations `func_start: 362`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 472`, State Mutation `state_mutation: 2043`, Unreferenced Definitions `unreferenced_by_name: 276`
* *Architecture:* Public / Exported Surface `api: 292`, Imports & Includes `import: 307`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 95`, Documentation Blocks `doc: 6`, Test Assertions `test: 1110`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 447`, Resource Cleanup (close/free/dispose) `cleanup: 260`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.055
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.000257
  * `Imports (Out-Degree: 283):` java.net.InetSocketAddress, java.nio.ByteBuffer, java.time.Duration, java.util.ArrayList, java.util.Arrays, java.util.Arrays.asList, java.util.Collection, java.util.Collections...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `group-coordinator/src/main/java/org/apache/kafka/coordinator/group/GroupMetadataManager.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.282)
- **Top Global Matches:** file_cluster_5: 7.282, file_cluster_12: 8.452, file_cluster_7: 10.785
- **Magnitude:** 3570.38 | **LOC:** 8993 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 48.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **231**; blast radius 0.07; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Mutation Surface (formerly State Flux) (98.6%), Guard Balance (formerly Safety Score) (61.7%), Complexity Load (formerly Cognitive Load) (16.6%)
- **Documentation Coverage:** 15.2439% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `streamsGroupHeartbeat` **(Many-Argument Workhorses)** (Impact: 130.7)
    * *Intent:* */
  * `consumerGroupHeartbeat` **(Many-Argument Workhorses)** (Impact: 56.2)
    * *Intent:* * or null. * or null. * * a list of records to update the state machine. */...
  * `classicGroupJoinExistingMember` **(Many-Argument Workhorses)** (Impact: 54.1)
    * *Intent:* /** * Handle a join group request for an existing member. * * */
  * `maybeUpdateRegularExpressions` **(Many-Argument Workhorses)** (Impact: 49.4)
    * *Intent:* /** * Check whether the member has updated its subscribed topic regular expression and * may trigger...
  * `classicGroupJoinToConsumerGroup` **(Many-Argument Workhorses)** (Impact: 43.8)
    * *Intent:* /** * Handle a JoinGroupRequest to a ConsumerGroup. * * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 228 instances
* *State Mutation (weighted view):* 1008
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 662`, Structural Keywords (return/def/void/export) `structural_boundaries: 1117`, Calls & Signatures With Arguments `args: 376`, Function Declarations `func_start: 256`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 251`, State Mutation `state_mutation: 552`
* *Architecture:* Public / Exported Surface `api: 74`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 231`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 158`, Documentation Blocks `doc: 241`, Immutability (const/readonly/final) `immutability_locks: 70`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.07
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.019117
  * `Imports (Out-Degree: 92):` java.nio.ByteBuffer, java.util.ArrayList, java.util.Collections, java.util.HashMap, java.util.HashSet, java.util.List, java.util.Map, java.util.Objects...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `clients/src/main/java/org/apache/kafka/clients/admin/KafkaAdminClient.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.055)
- **Top Global Matches:** file_cluster_5: 7.055, file_cluster_12: 9.521, file_cluster_7: 11.441
- **Magnitude:** 3022.1 | **LOC:** 5180 | **CtrlFlow:** 12.8% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **287**; blast radius 0.107; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (94.6%), Guard Balance (formerly Safety Score) (63.7%), Debt Markers (formerly Tech Debt) (51.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.3%)
- **Documentation Coverage:** 88.4527% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `alterPartitionReassignments` **(Many-Argument Workhorses)** (Impact: 54.2)
  * `getCreateTopicsCall` **(Many-Argument Workhorses)** (Impact: 47.3)
  * `generateDescribeTopicsCallWithDescribeTopicPartitionsApi` **(Many-Argument Workhorses)** (Impact: 44.5)
  * `alterUserScramCredentials` **(Defensive Guards)** (Impact: 44.3)
  * `updateFeatures` **(Compute Cores)** (Impact: 35.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 180 instances
* *State Mutation (weighted view):* 708
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 500`, Structural Keywords (return/def/void/export) `structural_boundaries: 1277`, Calls & Signatures With Arguments `args: 386`, Function Declarations `func_start: 322`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 193`, State Mutation `state_mutation: 348`, Duplicated Logic `duplicate_logic: 43`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 110`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 287`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 68`, Test Assertions `test: 2`, Locks & Synchronization `sync_locks: 17`, Immutability (const/readonly/final) `immutability_locks: 315`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.107
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.067396
  * `Imports (Out-Degree: 294):` java.security.InvalidKeyException, java.security.NoSuchAlgorithmException, java.time.Duration, java.util.ArrayList, java.util.Arrays, java.util.Collection, java.util.Collections, java.util.Comparator...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `core/src/test/scala/unit/kafka/server/KafkaApisTest.scala` (SCALA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.713)
- **Top Global Matches:** file_cluster_5: 7.713, file_cluster_12: 8.939, file_cluster_0: 10.948
- **Magnitude:** 2628.3 | **LOC:** 14799 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 11.8%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **222**; blast radius 0.054; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (92.3%), Guard Balance (formerly Safety Score) (54.7%), Connectivity (formerly Api Exposure) (9.9%), Complexity Load (formerly Cognitive Load) (9.6%)
- **Documentation Coverage:** 98.2456% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testFindCoordinatorWithTopicCreation` **(Many-Argument Workhorses)** (Impact: 35.3)
  * `testListGroupsRequest` **(Compute Cores)** (Impact: 31.9)
  * `testHandleOffsetFetchAuthorization` **(Compute Cores)** (Impact: 30.9)
  * `testHandleShareFetchRequestSuccessfulShareSessionLifecycle` **(I/O & Config Routines)** (Impact: 24.4)
  * `testHandleOffsetFetchWithMultipleGroups` **(Compute Cores)** (Impact: 20.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 605
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 224`, Structural Keywords (return/def/void/export) `structural_boundaries: 2703`, Calls & Signatures With Arguments `args: 543`, Function Declarations `func_start: 333`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 399`, State Mutation `state_mutation: 565`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 270`
* *Architecture:* Public / Exported Surface `api: 300`, Imports & Includes `import: 104`
* *Defense:* Documentation Blocks `doc: 6`, Test Assertions `test: 596`, Resource Cleanup (close/free/dispose) `cleanup: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.054
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 131):` java.lang.Byte, java.net.InetAddress, java.nio.ByteBuffer, java.nio.charset.StandardCharsets, java.util, java.util.Comparator, java.util.Optional, java.util.OptionalInt...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/kafkatest/services/kafka/kafka.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.868)
- **Top Global Matches:** file_cluster_4: 6.868, file_cluster_12: 8.509, file_cluster_15: 10.076
- **Magnitude:** 2530.28 | **LOC:** 2048 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **61** in-repo importer(s); it depends on **18**; blast radius 0.876; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (86.3%), Connectivity (formerly Api Exposure) (62.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (46.9%), Complexity Load (formerly Cognitive Load) (27.2%)
- **Documentation Coverage:** 61.326% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 240.2)
  * `start` **(Many-Argument Workhorses)** (Impact: 66.7)
    * *Intent:* """ Start the Kafka broker and wait until it registers its ID in ZooKeeper Startup will be skipped f...
  * `start_node` **(Many-Argument Workhorses)** (Impact: 66.4)
  * `kafka_topics_cmd_with_optional_security_settings` **(Many-Argument Workhorses)** (Impact: 36.3)
  * `security_config` **(Compute Cores)** (Impact: 34.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 363 instances
* *State Mutation (weighted view):* 1222
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 328`, Structural Keywords (return/def/void/export) `structural_boundaries: 222`, Calls & Signatures With Arguments `args: 100`, Function Declarations `func_start: 94`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 496`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 89`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 38`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.876
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.010021
  * `Imports (Out-Degree: 10):` .config, ducktape.cluster.remoteaccount, ducktape.services.service, ducktape.utils.util, json, kafkatest.directory_layout.kafka_path, kafkatest.services.kafka, kafkatest.services.kafka.util...
  * `Imported By (In-Degree: 61):` (Excluded from Brief to save tokens)

### `clients/src/test/java/org/apache/kafka/common/requests/RequestResponseTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 8.698)
- **Top Global Matches:** file_cluster_16: 8.698, file_cluster_12: 8.746, file_cluster_13: 10.313
- **Magnitude:** 2448.4 | **LOC:** 4029 | **CtrlFlow:** 7.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **305**; blast radius 0.054; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.9%), Guard Balance (formerly Safety Score) (67.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (10.4%)
- **Documentation Coverage:** 99.322% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getRequest` **(Compute Cores)** (Impact: 164.0)
  * `getResponse` **(Compute Cores)** (Impact: 164.0)
  * `verifyDescribeConfigsResponse` **(Stateful Encapsulated Methods)** (Impact: 15.7)
  * `createFetchResponse` **(Stateful Encapsulated Methods)** (Impact: 13.2)
  * `createListOffsetRequest` **(Stateful Encapsulated Methods)** (Impact: 9.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 96 instances
* *State Mutation (weighted view):* 1427
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 256`, Structural Keywords (return/def/void/export) `structural_boundaries: 1645`, Calls & Signatures With Arguments `args: 278`, Function Declarations `func_start: 252`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 43`, State Mutation `state_mutation: 1235`, Unreferenced Definitions `unreferenced_by_name: 41`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 305`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Test Assertions `test: 195`, Immutability (const/readonly/final) `immutability_locks: 13`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.054
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 163):` java.nio.BufferUnderflowException, java.nio.ByteBuffer, java.nio.charset.StandardCharsets, java.util.ArrayList, java.util.Arrays, java.util.Arrays.asList, java.util.Collections, java.util.Collections.emptyList...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `core/src/main/scala/kafka/server/KafkaApis.scala` (SCALA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.388)
- **Top Global Matches:** file_cluster_4: 10.388, file_cluster_6: 10.627, file_cluster_5: 15.179
- **Magnitude:** 2350.96 | **LOC:** 4290 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 15.4%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **109**; blast radius 0.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (84.3%), Mutation Surface (formerly State Flux) (75.2%), Guard Balance (formerly Safety Score) (57.9%), Complexity Load (formerly Cognitive Load) (20.4%)
- **Documentation Coverage:** 91.9679% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle` **(Compute Cores)** (Impact: 151.1)
    * *Intent:* /** * Top-level method that handles all requests and multiplexes to the right api */
  * `handleShareFetchRequest` **(Compute Cores)** (Impact: 75.4)
    * *Intent:* /** * Handle a shareFetch request */
  * `handleFetchRequest` **(Compute Cores)** (Impact: 68.7)
    * *Intent:* /** * Handle a fetch request */
  * `handleProduceRequest` **(Many-Argument Workhorses)** (Impact: 63.6)
    * *Intent:* /** * Handle a produce request */
  * `handleAddPartitionsToTxnRequest` **(Compute Cores)** (Impact: 50.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 97 instances
* *State Mutation (weighted view):* 314
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 718`, Structural Keywords (return/def/void/export) `structural_boundaries: 405`, Calls & Signatures With Arguments `args: 506`, Function Declarations `func_start: 136`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 87`, State Mutation `state_mutation: 120`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 112`, Imports & Includes `import: 66`
* *Defense:* Documentation Blocks `doc: 11`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.058
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.022348
  * `Imports (Out-Degree: 90):` java.util, java.util.Collections, java.util.Optional, java.util.concurrent.CompletableFuture, java.util.concurrent.ConcurrentHashMap, java.util.concurrent.atomic.AtomicInteger, java.util.stream.Collectors, kafka.coordinator.transaction.InitProducerIdResult...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `core/src/test/java/kafka/server/share/SharePartitionTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.985)
- **Top Global Matches:** file_cluster_13: 7.985, file_cluster_0: 8.774, file_cluster_16: 9.008
- **Magnitude:** 2237.36 | **LOC:** 12683 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 28.6%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **94**; blast radius 0.054; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (66.4%), Guard Balance (formerly Safety Score) (34.6%), Complexity Load (formerly Cognitive Load) (13.1%), Connectivity (formerly Api Exposure) (9.9%)
- **Documentation Coverage:** 97.307% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testRecordArchivedWithWriteStateRPCFailure` **(I/O & Config Routines)** (Impact: 14.8)
  * `testDeliveryCompleteCountOnLockExpiryAndWriteFailureOnBatchLastDelivery` **(Annotated & Test Methods)** (Impact: 12.2)
  * `testAcquisitionLockTimeoutMultipleRecordBatchInRecordLimitMode` **(Annotated & Test Methods)** (Impact: 12.2)
  * `testAcquisitionLockTimeoutCauseMaxDeliveryCountExceed` **(Annotated & Test Methods)** (Impact: 11.6)
  * `assertionFailedMessage` **(Stateful Encapsulated Methods)** (Impact: 11.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 751
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 1867`, Calls & Signatures With Arguments `args: 493`, Function Declarations `func_start: 292`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, State Mutation `state_mutation: 723`, Unreferenced Definitions `unreferenced_by_name: 262`
* *Architecture:* Public / Exported Surface `api: 266`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 94`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 8`, Test Assertions `test: 3907`, Locks & Synchronization `sync_locks: 111`, Immutability (const/readonly/final) `immutability_locks: 18`, Resource Cleanup (close/free/dispose) `cleanup: 120`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.054
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 59):` java.nio.ByteBuffer, java.util.ArrayList, java.util.HashMap, java.util.Iterator, java.util.List, java.util.Map, java.util.Optional, java.util.OptionalInt...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `group-coordinator/src/test/java/org/apache/kafka/coordinator/group/GroupCoordinatorServiceTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.899)
- **Top Global Matches:** file_cluster_5: 7.899, file_cluster_12: 8.668, file_cluster_7: 10.042
- **Magnitude:** 2000.68 | **LOC:** 5962 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **141**; blast radius 0.054; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (63.6%), Complexity Load (formerly Cognitive Load) (57.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (39.0%), Concurrency Surface (formerly Concurrency) (12.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testFetchOffsets` **(Many-Argument Workhorses)** (Impact: 15.2)
  * `testStreamsHeartbeatRequestValidation` **(I/O & Config Routines)** (Impact: 15.1)
  * `testFetchOffsetsWithWrappedError` **(Many-Argument Workhorses)** (Impact: 10.8)
  * `testConsumerHeartbeatRequestValidation` **(I/O & Config Routines)** (Impact: 8.8)
  * `testFetchOffsetsWhenNotStarted` **(Many-Argument Workhorses)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 1306
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 1391`, Calls & Signatures With Arguments `args: 212`, Function Declarations `func_start: 140`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 196`, State Mutation `state_mutation: 1270`, Unreferenced Definitions `unreferenced_by_name: 128`
* *Architecture:* Public / Exported Surface `api: 134`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 141`
* *Defense:* Test Assertions `test: 481`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.054
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 70):` java.net.InetAddress, java.util.Arrays, java.util.HashSet, java.util.List, java.util.Map, java.util.Optional, java.util.OptionalInt, java.util.Properties...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `raft/src/main/java/org/apache/kafka/raft/KafkaRaftClient.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.305)
- **Top Global Matches:** file_cluster_5: 7.305, file_cluster_12: 7.724, file_cluster_4: 9.475
- **Magnitude:** 1700.6 | **LOC:** 4153 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **105**; blast radius 0.172; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (81.2%), Guard Balance (formerly Safety Score) (59.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (51.4%), Complexity Load (formerly Cognitive Load) (18.0%)
- **Documentation Coverage:** 86.2245% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `maybeHandleCommonResponse` **(Many-Argument Workhorses)** (Impact: 58.6)
    * *Intent:* * that handling. Specifically: * * - Optional.empty means that the response was not handled here and...
  * `handleFetchResponse` **(Many-Argument Workhorses)** (Impact: 46.5)
  * `handleFetchSnapshotResponse` **(Many-Argument Workhorses)** (Impact: 43.2)
  * `handleVoteResponse` **(Many-Argument Workhorses)** (Impact: 38.7)
  * `initialize` **(Many-Argument Workhorses)** (Impact: 37.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 84 instances
* *State Mutation (weighted view):* 342
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 409`, Structural Keywords (return/def/void/export) `structural_boundaries: 517`, Calls & Signatures With Arguments `args: 226`, Function Declarations `func_start: 164`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 100`, State Mutation `state_mutation: 174`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 33`, Imports & Includes `import: 105`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 26`, Locks & Synchronization `sync_locks: 9`, Immutability (const/readonly/final) `immutability_locks: 69`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.172
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.044446
  * `Imports (Out-Degree: 86):` java.net.InetSocketAddress, java.nio.ByteBuffer, java.util.Collection, java.util.HexFormat, java.util.IdentityHashMap, java.util.Iterator, java.util.List, java.util.Map...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `core/src/main/java/kafka/server/share/SharePartition.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.381)
- **Top Global Matches:** file_cluster_5: 8.381, file_cluster_12: 8.842, file_cluster_4: 10.213
- **Magnitude:** 1421.58 | **LOC:** 3427 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **73**; blast radius 0.066; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (70.2%), Guard Balance (formerly Safety Score) (62.1%), Complexity Load (formerly Cognitive Load) (21.5%)
- **Documentation Coverage:** 62.3853% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `acquire` **(Many-Argument Workhorses)** (Impact: 111.6)
    * *Intent:* * (the offset from which the log was read) with the first base offset of the fetch response. Any * b...
  * `acquireSubsetBatchRecords` **(Many-Argument Workhorses)** (Impact: 59.2)
  * `acknowledgePerOffsetBatchRecords` **(Many-Argument Workhorses)** (Impact: 42.0)
  * `acknowledgeBatchRecords` **(Many-Argument Workhorses)** (Impact: 38.4)
  * `maybeInitialize` **(I/O & Config Routines)** (Impact: 30.7)
    * *Intent:* /** * May initialize the share partition by reading the state from the persister. The share partitio...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 98 instances
* *State Mutation (weighted view):* 396
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 292`, Structural Keywords (return/def/void/export) `structural_boundaries: 412`, Calls & Signatures With Arguments `args: 125`, Function Declarations `func_start: 101`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 86`, State Mutation `state_mutation: 200`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 73`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 75`, Locks & Synchronization `sync_locks: 92`, Immutability (const/readonly/final) `immutability_locks: 29`, Resource Cleanup (close/free/dispose) `cleanup: 41`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.066
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.02854
  * `Imports (Out-Degree: 51):` java.util.ArrayList, java.util.Comparator, java.util.HashMap, java.util.HashSet, java.util.Iterator, java.util.List, java.util.Map, java.util.NavigableMap...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `clients/clients-integration-tests/src/test/java/org/apache/kafka/clients/consumer/ShareConsumerTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.345)
- **Top Global Matches:** file_cluster_5: 7.345, file_cluster_12: 8.913, file_cluster_7: 9.786
- **Magnitude:** 1392.62 | **LOC:** 4753 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 27.3%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **107**; blast radius 0.056; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.3%), Guard Balance (formerly Safety Score) (59.3%), Complexity Load (formerly Cognitive Load) (31.8%), Concurrency Surface (formerly Concurrency) (23.3%)
- **Documentation Coverage:** 94.6237% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `consumeMessages` **(Many-Argument Workhorses)** (Impact: 20.1)
  * `testShareConsumerAfterCoordinatorMovement` **(I/O & Config Routines)** (Impact: 14.2)
  * `testFetchWithThrottledDeliveryValidateDeliveryCount` **(Callbacks & Closures)** (Impact: 12.7)
  * `ComplexShareConsumer` **(Many-Argument Workhorses)** (Impact: 12.4)
  * `testAlterReadCommittedToReadUncommittedIsolationLevelWithReleaseAck` **(Callbacks & Closures)** (Impact: 12.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 98 instances
* *Async & Concurrency (weighted view):* 60
* *State Mutation (weighted view):* 543
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 106`, Structural Keywords (return/def/void/export) `structural_boundaries: 936`, Calls & Signatures With Arguments `args: 378`, Function Declarations `func_start: 165`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 203`, State Mutation `state_mutation: 347`, Unreferenced Definitions `unreferenced_by_name: 100`
* *Architecture:* File & Network I/O `io: 131`, Public / Exported Surface `api: 117`, Async & Concurrency `concurrency: 15`, Imports & Includes `import: 107`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Documentation Blocks `doc: 9`, Test Assertions `test: 341`, Locks & Synchronization `sync_locks: 15`, Immutability (const/readonly/final) `immutability_locks: 30`, Resource Cleanup (close/free/dispose) `cleanup: 137`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.056
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.000285
  * `Imports (Out-Degree: 64):` com.yammer.metrics.core.Meter, java.nio.ByteBuffer, java.time.Duration, java.util.ArrayList, java.util.Arrays, java.util.Collection, java.util.HashMap, java.util.HashSet...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `metadata/src/main/java/org/apache/kafka/controller/ReplicationControlManager.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.747)
- **Top Global Matches:** file_cluster_5: 7.747, file_cluster_12: 9.098, file_cluster_4: 10.496
- **Magnitude:** 1354.36 | **LOC:** 2550 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **120**; blast radius 0.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Guard Balance (formerly Safety Score) (65.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (42.1%), Complexity Load (formerly Cognitive Load) (31.4%)
- **Documentation Coverage:** 83.8235% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createTopic` **(Many-Argument Workhorses)** (Impact: 78.7)
  * `generateLeaderAndIsrUpdates` **(Many-Argument Workhorses)** (Impact: 41.1)
    * *Intent:* * changes if necessary. * * broker to remove from the ISR and leadership, otherwise. * broker which ...
  * `validateAlterPartitionData` **(Many-Argument Workhorses)** (Impact: 39.5)
    * *Intent:* /** * Validate the partition information included in the alter partition request. * * */
  * `createPartitions` **(Many-Argument Workhorses)** (Impact: 36.8)
  * `alterPartition` **(Many-Argument Workhorses)** (Impact: 34.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 115 instances
* *State Mutation (weighted view):* 440
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 286`, Structural Keywords (return/def/void/export) `structural_boundaries: 564`, Calls & Signatures With Arguments `args: 104`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 97`, State Mutation `state_mutation: 210`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 44`, Imports & Includes `import: 120`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 34`, Immutability (const/readonly/final) `immutability_locks: 28`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.058
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.020897
  * `Imports (Out-Degree: 67):` java.util.AbstractMap.SimpleImmutableEntry, java.util.ArrayList, java.util.Arrays, java.util.Collection, java.util.Collections, java.util.HashMap, java.util.HashSet, java.util.Iterator...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `server-common/src/test/java/org/apache/kafka/server/share/persister/PersisterStateManagerTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.352)
- **Top Global Matches:** file_cluster_5: 7.352, file_cluster_7: 8.264, file_cluster_12: 8.584
- **Magnitude:** 1343.8 | **LOC:** 4939 | **CtrlFlow:** 4.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **60**; blast radius 0.054; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (69.1%), Concurrency Surface (formerly Concurrency) (31.8%), Complexity Load (formerly Cognitive Load) (22.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (7.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testWriteStateRequestFailedMaxRetriesExhausted` **(I/O & Config Routines)** (Impact: 13.8)
  * `testInitializeStateRequestFailedMaxRetriesExhausted` **(I/O & Config Routines)** (Impact: 13.5)
  * `testDeleteStateRequestFailedMaxRetriesExhausted` **(I/O & Config Routines)** (Impact: 13.3)
  * `testWriteStateRequestCoordinatorFoundOnRetry` **(I/O & Config Routines)** (Impact: 13.2)
  * `testReadStateRequestCoordinatorFoundOnRetry` **(I/O & Config Routines)** (Impact: 13.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 20 instances
* *Async & Concurrency (weighted view):* 61
* *State Mutation (weighted view):* 601
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 759`, Calls & Signatures With Arguments `args: 174`, Function Declarations `func_start: 82`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 306`, State Mutation `state_mutation: 561`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 57`
* *Architecture:* Public / Exported Surface `api: 75`, Async & Concurrency `concurrency: 46`, Imports & Includes `import: 60`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 192`, Test Assertions `test: 278`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.054
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 36):` java.util.ArrayList, java.util.List, java.util.Map, java.util.Optional, java.util.concurrent.CompletableFuture, java.util.concurrent.ExecutionException, java.util.concurrent.atomic.AtomicBoolean, java.util.stream.Stream...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `build.gradle` (GROOVY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.68)
- **Top Global Matches:** file_cluster_12: 6.68, file_cluster_10: 8.382, file_cluster_7: 8.903
- **Magnitude:** 1334.08 | **LOC:** 4173 | **CtrlFlow:** 4.0% | **Authorship Centralization:** 13.3%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 0.07; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (80.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.4%)
- **Documentation Coverage:** 47.973% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fineTuneEclipseClasspathFile` **(Callbacks & Closures)** (Impact: 10.2)
  * `mavenJava` **(Callbacks & Closures)** (Impact: 9.2)
  * `integrationTest` **(State Mutators)** (Impact: 6.9)
  * `unitTest` **(State Mutators)** (Impact: 6.8)
  * `determineCommitId` **(Compute Cores)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 52 instances
* *Amplified Cascading Flux:* 162 instances
* *Async & Concurrency (weighted view):* 326
* *State Mutation (weighted view):* 735
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 127`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 236`, Function Declarations `func_start: 72`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 70`, State Mutation `state_mutation: 411`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 55`, Async & Concurrency `concurrency: 66`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 13`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.07
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.002822
  * `Imports (Out-Degree: 1):` wrapper.gradle, java.nio.charset.StandardCharsets, org.ajoberstar.grgit.Grgit
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `core/src/main/scala/kafka/server/ReplicaManager.scala` (SCALA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.242)
- **Top Global Matches:** file_cluster_4: 9.242, file_cluster_5: 9.913, file_cluster_12: 10.51
- **Magnitude:** 1332.68 | **LOC:** 2569 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **35** in-repo importer(s); it depends on **144**; blast radius 0.124; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (76.6%), Mutation Surface (formerly State Flux) (58.1%), Guard Balance (formerly Safety Score) (55.8%), Connectivity (formerly Api Exposure) (34.8%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fetchOffset` **(Many-Argument Workhorses)** (Impact: 112.2)
  * `handleProduceAppend` **(Many-Argument Workhorses)** (Impact: 79.6)
    * *Intent:* * thread calling this method * * The responseCallback is wrapped so that it is scheduled on a reques...
  * `readFromLog` **(Many-Argument Workhorses)** (Impact: 65.2)
    * *Intent:* /** * Read from multiple topic partitions at the given offset up to maxSize bytes */
  * `fetchMessages` **(Many-Argument Workhorses)** (Impact: 48.9)
    * *Intent:* /** * Fetch messages from a replica, and wait until enough data can be fetched and return; * the cal...
  * `applyLocalFollowersDelta` **(Many-Argument Workhorses)** (Impact: 47.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 38 instances
* *Async & Concurrency (weighted view):* 9
* *State Mutation (weighted view):* 128
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 287`, Structural Keywords (return/def/void/export) `structural_boundaries: 261`, Calls & Signatures With Arguments `args: 268`, Function Declarations `func_start: 106`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, State Mutation `state_mutation: 52`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 66`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 67`
* *Defense:* Documentation Blocks `doc: 27`, Locks & Synchronization `sync_locks: 6`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.124
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.036108
  * `Imports (Out-Degree: 92):` com.yammer.metrics.core.Meter, java.io.File, java.lang.Long, java.nio.file.Files, java.nio.file.Paths, java.util, java.util.Collections, java.util.Optional...
  * `Imported By (In-Degree: 35):` (Excluded from Brief to save tokens)

### `clients/src/test/java/org/apache/kafka/clients/consumer/KafkaConsumerTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.164)
- **Top Global Matches:** file_cluster_5: 7.164, file_cluster_12: 9.116, file_cluster_7: 10.78
- **Magnitude:** 1313.84 | **LOC:** 4133 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **165**; blast radius 0.054; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (48.3%), Complexity Load (formerly Cognitive Load) (30.2%), Concurrency Surface (formerly Concurrency) (14.7%)
- **Documentation Coverage:** 98.4615% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `consumerCloseTest` **(Many-Argument Workhorses)** (Impact: 29.0)
  * `testSubscriptionChangesWithAutoCommitEnabled` **(Annotated & Test Methods)** (Impact: 16.8)
    * *Intent:* /** * Verify that when a consumer changes its topic subscription its assigned partitions * do not im...
  * `testFetchProgressWithMissingPartitionPosition` **(Annotated & Test Methods)** (Impact: 11.1)
  * `testReturnRecordsDuringRebalance` **(Annotated & Test Methods)** (Impact: 9.8)
    * *Intent:* // TODO: this test requires rebalance logic which is not yet implemented in the CONSUMER group proto...
  * `prepareOffsetCommitResponse` **(Stateful Encapsulated Methods)** (Impact: 9.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 28 instances
* *Async & Concurrency (weighted view):* 14
* *State Mutation (weighted view):* 484
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 1036`, Calls & Signatures With Arguments `args: 309`, Function Declarations `func_start: 192`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 113`, State Mutation `state_mutation: 428`, TODO / Stub Markers `planned_debt: 34`, FIXME / HACK Markers `fragile_debt: 14`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 126`
* *Architecture:* Public / Exported Surface `api: 151`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 165`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 4`, Test Assertions `test: 524`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 106`, Resource Cleanup (close/free/dispose) `cleanup: 63`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.054
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 100):` java.lang.management.ManagementFactory, java.nio.ByteBuffer, java.time.Duration, java.util.AbstractMap, java.util.ArrayList, java.util.Arrays, java.util.Collection, java.util.Collections...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `connect/runtime/src/main/java/org/apache/kafka/connect/runtime/distributed/DistributedHerder.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.82)
- **Top Global Matches:** file_cluster_5: 7.82, file_cluster_12: 10.706, file_cluster_7: 10.829
- **Magnitude:** 1313.14 | **LOC:** 3033 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **101**; blast radius 0.082; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (93.9%), Guard Balance (formerly Safety Score) (80.0%), Connectivity (formerly Api Exposure) (24.8%), Complexity Load (formerly Cognitive Load) (23.4%)
- **Documentation Coverage:** 86.5285% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tick` **(I/O & Config Routines)** (Impact: 39.4)
    * *Intent:* // public for testing
  * `doFenceZombieSourceTasks` **(Many-Argument Workhorses)** (Impact: 36.4)
  * `validateSourceConnectorExactlyOnceSupport` **(Many-Argument Workhorses)** (Impact: 26.3)
  * `DistributedHerder` **(Many-Argument Workhorses)** (Impact: 24.6)
    * *Intent:* // visible for testing
  * `updateConfigsWithIncrementalCooperative` **(Many-Argument Workhorses)** (Impact: 22.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 88 instances
* *Async & Concurrency (weighted view):* 10
* *State Mutation (weighted view):* 346
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 296`, Structural Keywords (return/def/void/export) `structural_boundaries: 479`, Calls & Signatures With Arguments `args: 198`, Function Declarations `func_start: 129`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 242`, State Mutation `state_mutation: 170`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 67`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 101`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 62`, Documentation Blocks `doc: 22`, Locks & Synchronization `sync_locks: 23`, Immutability (const/readonly/final) `immutability_locks: 102`, Resource Cleanup (close/free/dispose) `cleanup: 39`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.082
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.002007
  * `Imports (Out-Degree: 74):` jakarta.ws.rs.core.Response, jakarta.ws.rs.core.UriBuilder, java.util.ArrayList, java.util.Collection, java.util.HashMap, java.util.HashSet, java.util.List, java.util.Map...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `streams/src/main/java/org/apache/kafka/streams/processor/internals/InternalTopologyBuilder.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.879)
- **Top Global Matches:** file_cluster_5: 6.879, file_cluster_12: 9.898, file_cluster_7: 11.669
- **Magnitude:** 1267.26 | **LOC:** 2354 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **87** in-repo importer(s); it depends on **49**; blast radius 1.033; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (63.2%), Connectivity (formerly Api Exposure) (59.8%), Complexity Load (formerly Cognitive Load) (51.6%), Mutation Surface (formerly State Flux) (36.6%)
- **Documentation Coverage:** 90.4459% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addGlobalStore` **(Many-Argument Workhorses)** (Impact: 27.5)
  * `buildProcessorNode` **(Many-Argument Workhorses)** (Impact: 26.6)
  * `offsetResetStrategy` **(Compute Cores)** (Impact: 25.3)
  * `maybeAddToResetList` **(Stateful Encapsulated Methods)** (Impact: 22.4)
  * `subtopologyToTopicsInfo` **(I/O & Config Routines)** (Impact: 20.7)
    * *Intent:* /** * Returns the map of topic groups keyed by the group id. * A topic group is a group of topics in...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 79 instances
* *State Mutation (weighted view):* 332
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 244`, Structural Keywords (return/def/void/export) `structural_boundaries: 450`, Calls & Signatures With Arguments `args: 188`, Function Declarations `func_start: 176`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 89`, State Mutation `state_mutation: 174`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 140`, Imports & Includes `import: 49`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 12`, Locks & Synchronization `sync_locks: 16`, Immutability (const/readonly/final) `immutability_locks: 492`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.033
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.052905
  * `Imports (Out-Degree: 42):` java.io.Serializable, java.time.Duration, java.util.ArrayList, java.util.Arrays, java.util.Collection, java.util.Collections, java.util.Comparator, java.util.HashMap...
  * `Imported By (In-Degree: 87):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `group-coordinator/src/main/java/org/apache/kafka/coordinator/group/modern/ModernGroupMember.java` (JAVA) | Magnitude: 48.38 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Public / Exported Surface (api: 21), Documentation Blocks (doc: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 13)
- `tools/src/test/java/org/apache/kafka/tools/LeaderElectionCommandTest.java` (JAVA) | Magnitude: 0.06 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 275), Structural Keywords (return/def/void/export) (structural_boundaries: 78), Variable Declarations (core_var_decl: 68), camelCase Names (design_camel_case: 35)
- `streams/src/test/java/org/apache/kafka/streams/state/NoOpWindowStore.java` (JAVA) | Magnitude: 54.96 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Immutability (const/readonly/final) (immutability_locks: 24), Public / Exported Surface (api: 21)
- `clients/src/test/java/org/apache/kafka/clients/consumer/ShareConsumerConfigTest.java` (JAVA) | Magnitude: 10.0 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Imports & Includes (import: 6), State Mutation (state_mutation: 4)
- `streams/src/test/java/org/apache/kafka/streams/processor/internals/assignment/RackAwareTaskAssignorTest.java` (JAVA) | Magnitude: 235.78 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 937), Structural Keywords (return/def/void/export) (structural_boundaries: 263), Immutability (const/readonly/final) (immutability_locks: 226), Variable Declarations (core_var_decl: 174)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `group-coordinator/src/test/java/org/apache/kafka/coordinator/group/GroupCoordinatorConfigTest.java` (JAVA) | Magnitude: 296.28 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 522), State Mutation (state_mutation: 201), Test Assertions (test: 162), Structural Keywords (return/def/void/export) (structural_boundaries: 132)
- `streams/src/test/java/org/apache/kafka/streams/tests/ShutdownDeadlockTest.java` (JAVA) | Magnitude: 17.76 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Imports & Includes (import: 14), Immutability (const/readonly/final) (immutability_locks: 10)
- `core/src/test/scala/kafka/server/LocalLeaderEndPointTest.scala` (SCALA) | Magnitude: 91.38 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 304), Variable Declarations (core_var_decl: 95), Structural Keywords (return/def/void/export) (structural_boundaries: 72), Calls & Signatures With Arguments (args: 44)
- `coordinator-common/src/test/java/org/apache/kafka/coordinator/common/runtime/CoordinatorRuntimeMetricsImplTest.java` (JAVA) | Magnitude: 83.84 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 296), Structural Keywords (return/def/void/export) (structural_boundaries: 105), Variable Declarations (core_var_decl: 74), Test Assertions (test: 49)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `server-common/src/main/java/org/apache/kafka/server/config/QuotaConfig.java` (JAVA) | Magnitude: 92.58 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 167), Public / Exported Surface (api: 61), Immutability (const/readonly/final) (immutability_locks: 55), Variable Declarations (core_var_decl: 50)
- `clients/src/main/java/org/apache/kafka/common/IsolationLevel.java` (JAVA) | Magnitude: 17.02 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Branches & Conditionals (branch: 4), Calls & Signatures With Arguments (args: 4)
- `streams/src/test/java/org/apache/kafka/test/MockKeyValueStoreBuilder.java` (JAVA) | Magnitude: 9.72 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Space Indentation (indent_spaces: 12), Imports & Includes (import: 6), Public / Exported Surface (api: 4)
- `connect/runtime/src/main/java/org/apache/kafka/connect/runtime/WorkerTransactionContext.java` (JAVA) | Magnitude: 38.14 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Variable Declarations (core_var_decl: 11), Calls & Signatures With Arguments (args: 10)
- `generator/src/main/java/org/apache/kafka/message/HeaderGenerator.java` (JAVA) | Magnitude: 25.16 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 6), State Mutation (state_mutation: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `clients/src/main/java/org/apache/kafka/clients/consumer/internals/ShareFetchBuffer.java` (JAVA) | Magnitude: 57.08 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 131), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Locks & Synchronization (sync_locks: 23), Imports & Includes (import: 15)
- `clients/src/test/java/org/apache/kafka/clients/consumer/internals/ShareConsumeRequestManagerTest.java` (JAVA) | Magnitude: 794.24 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2082), Test Assertions (test: 498), Structural Keywords (return/def/void/export) (structural_boundaries: 453), State Mutation (state_mutation: 334)
- `clients/src/test/java/org/apache/kafka/clients/consumer/internals/ShareFetchCollectorTest.java` (JAVA) | Magnitude: 95.26 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 259), Structural Keywords (return/def/void/export) (structural_boundaries: 97), Test Assertions (test: 53), Imports & Includes (import: 46)
- `group-coordinator/src/test/java/org/apache/kafka/coordinator/group/assignor/RangeSetTest.java` (JAVA) | Magnitude: 29.48 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 110), Structural Keywords (return/def/void/export) (structural_boundaries: 59), Test Assertions (test: 50), Variable Declarations (core_var_decl: 27)
- `connect/runtime/src/test/java/org/apache/kafka/connect/util/TestFuture.java` (JAVA) | Magnitude: 40.8 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Public / Exported Surface (api: 9), Calls & Signatures With Arguments (args: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `core/src/test/scala/unit/kafka/server/BrokerMetricNamesTest.scala` (SCALA) | Magnitude: 7.32 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 7), Variable Declarations (core_var_decl: 7)
- `streams/src/test/java/org/apache/kafka/streams/processor/internals/RecordQueueTest.java` (JAVA) | Magnitude: 91.24 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 349), Structural Keywords (return/def/void/export) (structural_boundaries: 185), Test Assertions (test: 115), Variable Declarations (core_var_decl: 47)
- `clients/src/test/java/org/apache/kafka/common/security/oauthbearer/internals/OAuthBearerClientInitialResponseTest.java` (JAVA) | Magnitude: 31.2 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Test Assertions (test: 34), Variable Declarations (core_var_decl: 21)
- `server/src/test/java/org/apache/kafka/server/MonitorablePluginsIntegrationTest.java` (JAVA) | Magnitude: 48.64 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 93), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Imports & Includes (import: 21), Calls & Signatures With Arguments (args: 19)
- `generator/src/test/java/org/apache/kafka/message/checker/MetadataSchemaCheckerToolTest.java` (JAVA) | Magnitude: 18.76 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Variable Declarations (core_var_decl: 10), Imports & Includes (import: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `clients/src/main/java/org/apache/kafka/common/internals/IdempotentCloser.java` (JAVA) | Magnitude: 37.9 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Public / Exported Surface (api: 10), Calls & Signatures With Arguments (args: 9)
- `clients/src/main/java/org/apache/kafka/common/security/ssl/CommonNameLoggingSslEngineFactory.java` (JAVA) | Magnitude: 6.08 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 7), Imports & Includes (import: 4), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 3)
- `clients/src/main/java/org/apache/kafka/clients/admin/AdminClient.java` (JAVA) | Magnitude: 6.42 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 6), Public / Exported Surface (api: 3), Documentation Blocks (doc: 3)
- `storage/src/test/java/org/apache/kafka/storage/internals/log/LogManagerTest.java` (JAVA) | Magnitude: 19.92 | Delta: **0.171** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Test Assertions (test: 20), Imports & Includes (import: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `clients/src/main/java/org/apache/kafka/common/compress/GzipOutputStream.java` (JAVA) | Magnitude: 7.06 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 7), Documentation Blocks (doc: 3), Imports & Includes (import: 3)
- `clients/src/main/java/org/apache/kafka/common/requests/ListGroupsRequest.java` (JAVA) | Magnitude: 46.6 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Imports & Includes (import: 10), Public / Exported Surface (api: 9)
- `tests/kafkatest/services/trogdor/trogdor.py` (PYTHON) | Magnitude: 194.68 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 193), Structural Keywords (return/def/void/export) (structural_boundaries: 64), Variable Declarations (core_var_decl: 44), State Mutation (state_mutation: 38)
- `clients/src/main/java/org/apache/kafka/clients/consumer/internals/ShareFetchMetricsRegistry.java` (JAVA) | Magnitude: 48.18 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Public / Exported Surface (api: 22), State Mutation (state_mutation: 18)
- `streams/src/main/java/org/apache/kafka/streams/StreamsMetrics.java` (JAVA) | Magnitude: 15.28 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Immutability (const/readonly/final) (immutability_locks: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Documentation Blocks (doc: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `streams/integration-tests/src/test/java/org/apache/kafka/streams/integration/ConsistencyVectorIntegrationTest.java` (JAVA) | Magnitude: 53.72 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 122), Structural Keywords (return/def/void/export) (structural_boundaries: 69), Imports & Includes (import: 44), Immutability (const/readonly/final) (immutability_locks: 29)
- `streams/integration-tests/src/test/java/org/apache/kafka/streams/integration/TimeWindowedKStreamIntegrationTest.java` (JAVA) | Magnitude: 151.46 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 354), Structural Keywords (return/def/void/export) (structural_boundaries: 292), Imports & Includes (import: 58), State Mutation (state_mutation: 35)
- `streams/integration-tests/src/test/java/org/apache/kafka/streams/integration/SlidingWindowedKStreamIntegrationTest.java` (JAVA) | Magnitude: 145.4 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 341), Structural Keywords (return/def/void/export) (structural_boundaries: 303), Imports & Includes (import: 53), State Mutation (state_mutation: 34)
- `connect/runtime/src/main/java/org/apache/kafka/connect/tools/TransformationDoc.java` (JAVA) | Magnitude: 0.01 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 56), Space Indentation (indent_spaces: 37), Imports & Includes (import: 18), Calls & Signatures With Arguments (args: 4)
- `streams/integration-tests/src/test/java/org/apache/kafka/streams/integration/KTableKTableForeignKeyJoinDistributedTest.java` (JAVA) | Magnitude: 77.4 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 144), Structural Keywords (return/def/void/export) (structural_boundaries: 77), Imports & Includes (import: 36), Immutability (const/readonly/final) (immutability_locks: 32)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `clients/src/main/java/org/apache/kafka/common/config/TopicConfig.java` (JAVA) | Magnitude: 85.46 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 170), Variable Declarations (core_var_decl: 70), Public / Exported Surface (api: 67), Global State (globals: 66)
- `clients/src/main/java/org/apache/kafka/common/errors/AuthenticationException.java` (JAVA) | Magnitude: 9.38 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Public / Exported Surface (api: 4), Calls & Signatures With Arguments (args: 3)
- `raft/src/main/java/org/apache/kafka/raft/errors/RaftException.java` (JAVA) | Magnitude: 9.38 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Public / Exported Surface (api: 4), Calls & Signatures With Arguments (args: 3)
- `clients/src/main/java/org/apache/kafka/common/errors/SerializationException.java` (JAVA) | Magnitude: 11.54 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Public / Exported Surface (api: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 4)
- `clients/src/main/java/org/apache/kafka/clients/consumer/RetriableCommitFailedException.java` (JAVA) | Magnitude: 9.4 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Public / Exported Surface (api: 4), Calls & Signatures With Arguments (args: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `connect/runtime/src/main/java/org/apache/kafka/connect/storage/PrivilegedWriteException.java` (JAVA) | Magnitude: 4.04 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `clients/src/main/java/org/apache/kafka/common/network/InvalidReceiveException.java` (JAVA) | Magnitude: 3.74 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `clients/src/main/java/org/apache/kafka/common/security/oauthbearer/internals/secured/UnretryableException.java` (JAVA) | Magnitude: 3.74 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `connect/runtime/src/main/java/org/apache/kafka/connect/runtime/distributed/RebalanceNeededException.java` (JAVA) | Magnitude: 3.74 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `storage/src/main/java/org/apache/kafka/storage/internals/log/CorruptSnapshotException.java` (JAVA) | Magnitude: 3.74 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `clients/src/main/java/org/apache/kafka/common/requests/AbstractRequest.java` (JAVA) | Magnitude: 268.9 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 271), Structural Keywords (return/def/void/export) (structural_boundaries: 127), Branches & Conditionals (branch: 96), Public / Exported Surface (api: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `connect/runtime/src/main/java/org/apache/kafka/connect/util/LoggingContext.java` (JAVA) | Magnitude: 46.12 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Documentation Blocks (doc: 13), Public / Exported Surface (api: 10)
- `clients/clients-integration-tests/src/test/java/org/apache/kafka/clients/TransactionsExpirationTest.java` (JAVA) | Magnitude: 46.6 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 197), Structural Keywords (return/def/void/export) (structural_boundaries: 104), Imports & Includes (import: 43), Variable Declarations (core_var_decl: 29)
- `server/src/test/java/org/apache/kafka/server/util/SchedulerTest.java` (JAVA) | Magnitude: 36.86 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 177), Structural Keywords (return/def/void/export) (structural_boundaries: 84), Test Assertions (test: 35), Imports & Includes (import: 33)
- `jmh-benchmarks/src/main/java/org/apache/kafka/jmh/core/TestPurgatoryPerformance.java` (JAVA) | Magnitude: 164.2 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 331), Structural Keywords (return/def/void/export) (structural_boundaries: 107), Variable Declarations (core_var_decl: 62), Calls & Signatures With Arguments (args: 46)
- `clients/src/main/java/org/apache/kafka/common/replica/ReplicaView.java` (JAVA) | Magnitude: 33.94 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Calls & Signatures With Arguments (args: 12), Function Declarations (func_start: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `streams/src/test/java/org/apache/kafka/streams/state/internals/RocksDBGenericOptionsToDbOptionsColumnFamilyOptionsAdapterTest.java` (JAVA) | Magnitude: 209.14 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 265), Structural Keywords (return/def/void/export) (structural_boundaries: 153), Imports & Includes (import: 52), Branches & Conditionals (branch: 43)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `streams/src/main/java/org/apache/kafka/streams/state/internals/ContextualRecord.java` (JAVA) | Magnitude: 28.24 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Immutability (const/readonly/final) (immutability_locks: 9), Calls & Signatures With Arguments (args: 8)
- `core/src/test/java/kafka/security/minikdc/MiniKdcTest.java` (JAVA) | Magnitude: 13.68 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 10), State Mutation (state_mutation: 8), Imports & Includes (import: 5)
- `connect/mirror/src/test/java/org/apache/kafka/connect/mirror/OffsetSyncWriterTest.java` (JAVA) | Magnitude: 12.86 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Test Assertions (test: 16), Imports & Includes (import: 16)
- `clients/src/test/java/org/apache/kafka/clients/producer/RoundRobinPartitionerTest.java` (JAVA) | Magnitude: 34.12 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Variable Declarations (core_var_decl: 19), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 12)
- `server/src/test/java/org/apache/kafka/server/share/CachedSharePartitionTest.java` (JAVA) | Magnitude: 5.44 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Test Assertions (test: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `clients/src/test/java/org/apache/kafka/common/security/oauthbearer/internals/unsecured/OAuthBearerScopeUtilsTest.java` (JAVA) | Magnitude: 15.84 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Branches & Conditionals (branch: 6), Test Assertions (test: 5)
- `streams/integration-tests/src/test/java/org/apache/kafka/streams/integration/TestTaskAssignor.java` (JAVA) | Magnitude: 16.24 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Immutability (const/readonly/final) (immutability_locks: 5), Branches & Conditionals (branch: 4)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `group-coordinator/src/test/java/org/apache/kafka/coordinator/group/GroupMetadataManagerTest.java` -> Churn: **97.46%** | Cog Load: 59.6226% | Debt: 0.0%
- `build.gradle` -> Churn: **80.19%** | Cog Load: 50.0956% | Debt: 0.0%
- `streams/src/main/java/org/apache/kafka/streams/state/internals/MeteredWindowStore.java` -> Churn: **73.54%** | Cog Load: 23.2939% | Debt: 73.2256%
- `streams/test-utils/src/main/java/org/apache/kafka/streams/TopologyTestDriver.java` -> Churn: **73.09%** | Cog Load: 13.3612% | Debt: 99.9997%
- `streams/src/main/java/org/apache/kafka/streams/state/internals/MeteredTimestampedKeyValueStoreWithHeaders.java` -> Churn: **72.04%** | Cog Load: 22.3992% | Debt: 55.7801%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `clients/src/test/java/org/apache/kafka/common/requests/RequestResponseTest.java` -> **Lianet Magrans** (100.0% isolated ownership) | Magnitude: 2448.4
- `server-common/src/test/java/org/apache/kafka/server/share/persister/PersisterStateManagerTest.java` -> **Ken Huang** (100.0% isolated ownership) | Magnitude: 1343.8
- `streams/src/main/java/org/apache/kafka/streams/processor/internals/InternalTopologyBuilder.java` -> **Arpit Goyal** (100.0% isolated ownership) | Magnitude: 1267.26
- `metadata/src/test/java/org/apache/kafka/controller/ReplicationControlManagerTest.java` -> **Mickael Maison** (100.0% isolated ownership) | Magnitude: 1216.14
- `clients/src/test/java/org/apache/kafka/clients/consumer/internals/FetchRequestManagerTest.java` -> **Lianet Magrans** (100.0% isolated ownership) | Magnitude: 1142.42

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `clients/src/main/java/org/apache/kafka/common/utils/Utils.java` -> **Severity: 14.374** (Embedded: 0.2342 * Error Risk: 61.3863%)
- `clients/src/main/java/org/apache/kafka/common/config/ConfigDef.java` -> **Severity: 13.594** (Embedded: 0.1897 * Error Risk: 71.6667%)
- `clients/src/main/java/org/apache/kafka/common/TopicPartition.java` -> **Severity: 11.969** (Embedded: 0.2051 * Error Risk: 58.3496%)
- `clients/src/main/java/org/apache/kafka/common/utils/LogContext.java` -> **Severity: 10.867** (Embedded: 0.1358 * Error Risk: 80.0%)
- `clients/src/main/java/org/apache/kafka/common/Uuid.java` -> **Severity: 10.814** (Embedded: 0.1748 * Error Risk: 61.8535%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `clients/src/main/java/org/apache/kafka/common/KafkaException.java` -> **Severity: 2838.3** (Blast Radius: 37.844 * Doc Risk: 75.0%)
- `clients/src/main/java/org/apache/kafka/common/errors/ApiException.java` -> **Severity: 1370.72** (Blast Radius: 17.134 * Doc Risk: 80.0%)
- `clients/src/main/java/org/apache/kafka/common/TopicPartition.java` -> **Severity: 1139.8** (Blast Radius: 11.398 * Doc Risk: 100.0%)
- `clients/src/main/java/org/apache/kafka/common/config/ConfigDef.java` -> **Severity: 708.378** (Blast Radius: 13.827 * Doc Risk: 51.2315%)
- `streams/src/main/java/org/apache/kafka/streams/errors/StreamsException.java` -> **Severity: 594.0** (Blast Radius: 7.92 * Doc Risk: 75.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 2317 literal sites + 87 sites through wrappers = 2404
- **`panics_and_aborts`:** 7305 literal sites + 311 sites through wrappers = 7616

- `expectConfigRefreshAndSnapshot` (function, panics_and_aborts, primitive): 76 call sites in 1 files -- `connect/runtime/src/test/java/org/apache/kafka/connect/runtime/distributed/DistributedHerderTest.java`
- `addAcls` (function, panics_and_aborts, primitive): 33 call sites in 1 files -- `core/src/test/scala/unit/kafka/security/authorizer/BaseAuthorizerTest.scala`
- `checkThrowsUnsupportedOperation` (function, panics_and_aborts, primitive): 19 call sites in 1 files -- `streams/src/test/java/org/apache/kafka/streams/processor/internals/ProcessorContextImplTest.java`
- `help` (function, debug_prints, primitive): 17 call sites in 9 files -- `vagrant/vagrant-up.sh`
- `help` (function, panics_and_aborts, primitive): 17 call sites in 9 files -- `vagrant/vagrant-up.sh`
- `printError` (function, debug_prints, primitive): 17 call sites in 1 files -- `tools/src/main/java/org/apache/kafka/tools/streams/StreamsGroupCommand.java`
- `cleanup` (function, panics_and_aborts, primitive): 16 call sites in 1 files -- `streams/src/test/java/org/apache/kafka/streams/state/internals/TimeOrderedKeyValueBufferTest.java`
- `commitAndThrow` (function, panics_and_aborts, primitive): 9 call sites in 1 files -- `tools/src/main/java/org/apache/kafka/tools/EndToEndLatency.java`
- `printError` (function, debug_prints, primitive): 8 call sites in 1 files -- `tools/src/main/java/org/apache/kafka/tools/consumer/group/ConsumerGroupCommand.java`
- `enqueueLast` (function, panics_and_aborts, primitive): 7 call sites in 1 files -- `coordinator-common/src/main/java/org/apache/kafka/coordinator/common/runtime/CoordinatorRuntime.java`
- `replicaPartitionState` (function, panics_and_aborts, primitive): 7 call sites in 1 files -- `core/src/test/scala/unit/kafka/server/MockFetcherThread.scala`
- `configEntry` (function, panics_and_aborts, primitive): 6 call sites in 1 files -- `core/src/test/scala/integration/kafka/server/DynamicBrokerReconfigurationTest.scala`
*(+81 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 504498 call pairs -- scoped 45.0%, unique 1.6%, ambiguous 19.6%, external 33.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| java | 444165 | 46.1% | 1.8% | 18.6% | 33.4% |
| scala | 54076 | 36.3% | 0.4% | 29.2% | 34.0% |
| python | 5620 | 42.4% | 0.0% | 5.6% | 52.0% |
| shell | 327 | 32.7% | 0.0% | 0.3% | 67.0% |
| groovy | 237 | 0.4% | 0.0% | 38.0% | 61.6% |
| ruby | 73 | 2.7% | 0.0% | 0.0% | 97.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 6126 source files by call graph, 0 headers by include count, 881 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `clients/src/main/java/org/apache/kafka/common/TopicPartition.java` | 400 (+147 possible) | 1502 | 642 |
| `clients/src/main/java/org/apache/kafka/common/config/AbstractConfig.java` | 360 (+111 possible) | 653 | 943 |
| `clients/src/main/java/org/apache/kafka/common/serialization/Serdes.java` | 284 (+10 possible) | 998 | 646 |
| `server-common/src/main/java/org/apache/kafka/server/share/persister/PartitionData.java` | 277 (+16 possible) | 1188 | 555 |
| `clients/src/main/java/org/apache/kafka/common/protocol/Errors.java` | 276 (+202 possible) | 491 | 606 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| org.junit | 1702 | 8856 | 0 |
| org.slf4j | 725 | 1243 | 0 |
| org.mockito | 410 | 2596 | 0 |
| org.hamcrest | 280 | 896 | 0 |
| com.fasterxml | 209 | 483 | 0 |
| ducktape | 96 | 280 | 0 |
| com.yammer | 54 | 103 | 0 |
| org.openjdk | 50 | 596 | 0 |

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
