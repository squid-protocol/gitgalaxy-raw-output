# ARCHITECTURAL_BRIEF: gradle
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/gradle/gradle` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 24797 analyzed artifact(s), 1371095 LOC.
- **Load-bearing artifact:** `platforms/core-runtime/base-services/src/main/java/org/gradle/api/Action.java` -- 1096 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `platforms/ide/tooling-api/src/main/java/org/gradle/tooling/internal/consumer/parameters/BuildProgressListenerAdapter.java` -- pulls in 261 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `platforms/documentation/docs/src/snippets/signing/configurations/common/secKeyRingFile.gpg` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 26690 |
| Analyzed Artifacts (Scanned) | 24797 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1893 |
| Total LOC | 1371095 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 92.9% |
| Dominant Lang | JAVA |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6423 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1217 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 9.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | n/a (not computed) | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1064 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVA | 11408 | 553967 | 46.0% |
| GROOVY | 8169 | 654686 | 32.9% |
| KOTLIN | 2994 | 143915 | 12.1% |
| PLAINTEXT | 816 | 17 | 3.3% |
| XML | 708 | 1 | 2.9% |
| MARKDOWN | 384 | 0 | 1.5% |
| CPP | 92 | 9310 | 0.4% |
| SCALA | 66 | 569 | 0.3% |
| C | 35 | 244 | 0.1% |
| YAML | 31 | 1045 | 0.1% |
| HTML | 21 | 611 | 0.1% |
| JAVASCRIPT | 16 | 993 | 0.1% |
| CSS | 16 | 4200 | 0.1% |
| SWIFT | 13 | 90 | 0.1% |
| PHP | 8 | 170 | 0.0% |
| OBJECTIVE-C | 6 | 45 | 0.0% |
| SHELL | 5 | 192 | 0.0% |
| JSON | 3 | 778 | 0.0% |
| CSV | 2 | 180 | 0.0% |
| ASSEMBLY | 2 | 17 | 0.0% |
| BATCH | 1 | 64 | 0.0% |
| RUBY | 1 | 1 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 24780 |
| unknown | unknown | 17 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 28%, State Mutators Files 13%, Declarative / Non-Code 11%, Large Core Modules 10%, Generic / Templated Code Files 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 23596 | 95.2% |
| Unknown | 17 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1183 | 4.8% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1893*

**Composition by Extension & Reason:**
- `.conf`: 715x Unsupported Format (.conf)
- `.png`: 269x Excluded (Explicitly Denied Extension: '.png')
- `.kts`: 10x Excluded (Machine-Generated Source Code Signature: 44 LOC), 6x Excluded (Machine-Generated Source Code Signature: 45 LOC), 6x Excluded (Machine-Generated Source Code Signature: 40 LOC)
- `.java`: 138x Excluded (ignored directory: build), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 80x Unsupported Format (.undeterminable), 11x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: dist)
- `.toml`: 63x Unsupported Format (.toml), 4x Excluded (Unsupported Extension: '.toml')
- `.jar`: 32x Excluded (Explicitly Denied Extension: '.jar')
- `.sha1`: 32x Unsupported Format (.sha1)
- `.dot`: 28x Unsupported Format (.dot)
- `.md5`: 26x Unsupported Format (.md5)
- `.groovy`: 14x Excluded (ignored directory: build), 1x Excluded (Saturation: Line 24 exceeds 500 chars), 1x Excluded (Saturation: Line 33 exceeds 500 chars)
- `.xml`: 7x Excluded (ignored directory: .idea), 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Saturation: Line 31 exceeds 500 chars)
- `.graffle`: 12x Excluded (Binary Format Detected), 2x Unsupported Format (.graffle)
- `.lib`: 14x Excluded (Explicitly Denied Extension: '.lib')
- `.pom`: 13x Unsupported Format (.pom)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 6.3 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 92.3 | 28.3 | 42.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 19.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 2.8 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 14.0 | 2.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 3.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 13.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 99.9 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 100.0 | 0.6 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 2.4 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 62.6 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 19585 | 4426 | 2 | `platforms/core-configuration/file-collections/src/test/groovy/org/gradle/api/internal/file/collections/DefaultConfigurableFileCollectionSpec.groovy` |
| cleanup | 3082 | 1202 | 0 | `platforms/core-execution/persistent-cache/src/test/groovy/org/gradle/cache/internal/LockOnDemandCrossProcessCacheAccessTest.groovy` |
| guards | 103874 | 10612 | 12 | `platforms/core-configuration/model-core/src/main/java/org/gradle/internal/instantiation/generator/AsmBackedClassGenerator.java` |
| danger | 36908 | 6955 | 4 | `platforms/ide/tooling-api/src/main/java/org/gradle/tooling/internal/consumer/parameters/BuildProgressListenerAdapter.java` |
| concurrency | 9714 | 1991 | 0 | `subprojects/core/src/test/groovy/org/gradle/execution/plan/DefaultExecutionPlanParallelTest.groovy` |
| connectivity | 77237 | 12444 | 8 | `platforms/core-configuration/model-core/src/test/groovy/org/gradle/internal/instantiation/generator/AsmBackedClassGeneratorTest.java` |
| io | 23646 | 3553 | 2 | `subprojects/core/src/integTest/groovy/org/gradle/api/tasks/CopyTaskIntegrationSpec.groovy` |
| crypto | 0 | 0 | 0 | - |
| ipc | 34 | 15 | 0 | `subprojects/core/src/main/java/org/gradle/internal/classpath/Instrumented.java` |
| time | 478 | 195 | 0 | `platforms/documentation/docs/src/snippets/writing-tasks/custom-test-task/common/plugin/src/main/java/com/example/CustomTest.java` |
| serialization | 109 | 55 | 0 | `platforms/core-runtime/build-operations-trace/src/main/java/org/gradle/internal/operations/trace/BuildOperationTrace.java` |
| regex | 806 | 355 | 0 | `build-logic/documentation/src/main/groovy/gradlebuild/docs/dsl/docbook/BasicJavadocLexer.java` |
| events | 3247 | 723 | 0 | `platforms/core-runtime/logging/src/test/groovy/org/gradle/internal/logging/sink/GroupingProgressLogEventGeneratorTest.groovy` |
| tests | 106446 | 5627 | 11 | `subprojects/core/src/test/groovy/org/gradle/execution/plan/DefaultExecutionPlanParallelTest.groovy` |
| docs | 20604 | 6852 | 2 | `subprojects/core-api/src/main/java/org/gradle/api/Project.java` |
| debt | 8713 | 2750 | 1 | `platforms/native/language-native/src/test/groovy/org/gradle/language/internal/DefaultBinaryCollectionTest.groovy` |
| mutation | 186015 | 15177 | 20 | `platforms/core-configuration/model-core/src/testFixtures/groovy/org/gradle/api/internal/provider/PropertySpec.groovy` |
| dead_code | 48120 | 9847 | 6 | `platforms/core-configuration/model-core/src/test/groovy/org/gradle/internal/instantiation/generator/AsmBackedClassGeneratorTest.java` |
| credential | 195 | 126 | 0 | `testing/internal-performance-testing/src/test/groovy/org/gradle/performance/mutator/ClearArtifactTransformCacheWithoutInstrumentedJarsMutatorTest.groovy` |
| threat | 54 | 35 | 0 | `platforms/jvm/language-java/src/test/groovy/org/gradle/api/internal/tasks/compile/incremental/transaction/CompileTransactionTest.groovy` |
| ml_ai | 566 | 196 | 0 | `subprojects/core/src/main/java/org/gradle/internal/typeconversion/DefaultTypeConverter.java` |
| ui | 591 | 150 | 0 | `platforms/documentation/docs/src/docs/css/manual.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `subprojects/core/src/integTest/groovy/org/gradle/api/tasks/CopyTaskIntegrationSpec.groovy` (Hits: 293)
- `platforms/documentation/samples/src/integTest/groovy/org/gradle/integtests/samples/files/SamplesCopyIntegrationTest.groovy` (Hits: 134)
- `platforms/core-configuration/file-collections/src/test/groovy/org/gradle/api/internal/file/collections/DefaultConfigurableFileCollectionSpec.groovy` (Hits: 126)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Action.java** (`platforms/core-runtime/base-services/src/main/java/org/gradle/api/Action.java`) — 1096 inbound connections
2. **AbstractIntegrationSpec.groovy** (`testing/internal-integ-testing/src/main/groovy/org/gradle/integtests/fixtures/AbstractIntegrationSpec.groovy`) — 911 inbound connections
3. **Scope.java** (`platforms/core-runtime/stdlib-java-extensions/src/main/java/org/gradle/internal/service/scopes/Scope.java`) — 833 inbound connections
4. **ServiceScope.java** (`platforms/core-runtime/stdlib-java-extensions/src/main/java/org/gradle/internal/service/scopes/ServiceScope.java`) — 777 inbound connections
5. **Rule.java** (`subprojects/core-api/src/main/java/org/gradle/api/Rule.java`) — 771 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **BuildProgressListenerAdapter.java** (`platforms/ide/tooling-api/src/main/java/org/gradle/tooling/internal/consumer/parameters/BuildProgressListenerAdapter.java`) — 261 outbound dependencies
2. **BuildScopeServices.java** (`subprojects/core/src/main/java/org/gradle/internal/service/scopes/BuildScopeServices.java`) — 245 outbound dependencies
3. **DefaultDependencyManagementServices.java** (`platforms/software/dependency-management/src/main/java/org/gradle/api/internal/artifacts/DefaultDependencyManagementServices.java`) — 141 outbound dependencies
4. **DefaultProject.java** (`subprojects/core/src/main/java/org/gradle/api/internal/project/DefaultProject.java`) — 132 outbound dependencies
5. **ConfigurationCacheCodecs.kt** (`platforms/core-configuration/configuration-cache/src/main/kotlin/org/gradle/internal/cc/impl/serialize/ConfigurationCacheCodecs.kt`) — 131 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `startElement` **(Many-Argument Workhorses)** (@ `platforms/software/dependency-management/src/main/java/org/gradle/api/internal/artifacts/ivyservice/ivyresolve/parser/IvyXmlModuleDescriptorParser.java`) -> Impact: **148.9** | LOC: 72
- `visitINVOKESTATIC` **(Many-Argument Workhorses)** (@ `subprojects/core/src/main/java/org/gradle/internal/classpath/transforms/AdhocInterceptors.java`) -> Impact: **115.0** | LOC: 95
- `write` **(Defensive Guards)** (@ `platforms/core-configuration/model-core/src/main/java/org/gradle/internal/snapshot/impl/SnapshotSerializer.java`) -> Impact: **101.3** | LOC: 121
- `build` **(Defensive Guards)** (@ `platforms/software/dependency-management/src/testFixtures/groovy/org/gradle/integtests/fixtures/publish/ModuleVersionSpec.groovy`) -> Impact: **98.9** | LOC: 167
- `endElement` **(Many-Argument Workhorses)** (@ `platforms/software/dependency-management/src/main/java/org/gradle/api/internal/artifacts/ivyservice/ivyresolve/parser/IvyXmlModuleDescriptorParser.java`) -> Impact: **89.2** | LOC: 64
- `validate` **(Compute Cores)** (@ `testing/internal-distribution-testing/src/main/groovy/org/gradle/integtests/fixtures/executer/ResultAssertion.java`) -> Impact: **86.0** | LOC: 91
- `publishTo` **(Many-Argument Workhorses)** (@ `testing/internal-distribution-testing/src/main/groovy/org/gradle/test/fixtures/gradle/GradleFileModuleAdapter.groovy`) -> Impact: **83.8** | LOC: 186
- `modify` **(Many-Argument Workhorses)** (@ `platforms/core-runtime/collections/src/main/java/org/gradle/internal/collect/PersistentMapTrie.java`) -> Impact: **79.9** | LOC: 98
- `startElement` **(Many-Argument Workhorses)** (@ `platforms/software/dependency-management/src/main/java/org/gradle/api/internal/artifacts/verification/serializer/DependencyVerificationsXmlReader.java`) -> Impact: **72.0** | LOC: 98
- `escapeJavaStyleString` **(Many-Argument Workhorses)** (@ `platforms/core-runtime/base-services/src/main/java/org/gradle/util/internal/TextUtil.java`) -> Impact: **68.9** | LOC: 81

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `platforms/documentation/docs/src/snippets/signing/gnupg-signatory/groovy/gnupg-home` | 3 | 15000.0 | 0.0% | 0.0% |
| `platforms/documentation/docs/src/snippets/signing/gnupg-signatory/kotlin/gnupg-home` | 3 | 15000.0 | 0.0% | 0.0% |
| `platforms/documentation/docs/src/snippets/signing/maven-publish/kotlin` | 4 | 5046.9 | 8.89% | 0.0% |
| `platforms/documentation/docs/src/snippets/signing/maven-publish/groovy` | 4 | 5037.5 | 8.54% | 0.0% |
| `platforms/software/signing/src/integTest/resources/org/gradle/plugins/signing/keys/default` | 3 | 5002.0 | 0.0% | 0.0% |
| `platforms/software/signing/src/integTest/resources/org/gradle/plugins/signing/keys/subkey` | 3 | 5002.0 | 0.0% | 0.0% |
| `platforms/software/signing/src/testFixtures/resources/keys/gradle` | 3 | 5002.0 | 0.0% | 0.0% |
| `platforms/software/signing/src/testFixtures/resources/keys/invalid-key-ring` | 3 | 5002.0 | 0.0% | 0.0% |
| `platforms/software/signing/src/testFixtures/resources/keys/rfc9580v6sample` | 3 | 5002.0 | 0.0% | 0.0% |
| `platforms/documentation/docs/src/snippets/signing/configurations/common` | 2 | 5001.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `build-logic/performance-testing/src/main/groovy/gradlebuild/performance/junit4/JUnit4ObjectFactory.groovy` -> **100.0%** Exposure
- `build-logic/performance-testing/src/main/groovy/gradlebuild/performance/junit4/JUnit4Testsuites.groovy` -> **100.0%** Exposure
- `platforms/core-configuration/configuration-cache/src/integTest/groovy/org/gradle/internal/cc/impl/ConfigurationCacheBuildOperationsIntegrationTest.groovy` -> **100.0%** Exposure
- `platforms/core-configuration/configuration-cache/src/integTest/groovy/org/gradle/internal/cc/impl/inputs/process/instrument/AbstractProcessInstrumentationIntegrationTest.groovy` -> **100.0%** Exposure
- `platforms/core-configuration/configuration-cache/src/integTest/groovy/org/gradle/internal/cc/impl/inputs/undeclared/UndeclaredFileAccess.groovy` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `gradlew` -> **100.0%** Exposure
- `platforms/core-runtime/process-services/src/test/groovy/org/gradle/api/internal/tasks/util/DefaultJavaForkOptionsTest.groovy` -> **100.0%** Exposure
- `platforms/documentation/docs/src/snippets/groovy/library-publishing/common/my-library/src/main/groovy/org/gradle/sample/list/LinkedList.groovy` -> **100.0%** Exposure
- `platforms/documentation/docs/src/snippets/groovy/library-publishing/common/my-library/src/main/groovy/org/gradle/sample/utilities/SplitUtils.groovy` -> **100.0%** Exposure
- `platforms/extensibility/plugin-development/src/integTest/resources/org/gradle/compile/daemon/ParallelCompilerDaemonIntegrationTest/shared/GroovyClass.groovy` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `platforms/core-configuration/model-core/src/test/groovy/org/gradle/internal/instantiation/generator/AsmBackedClassGeneratorTest.java` -> **101** Orphaned Functions | **34** Duplicates
- `subprojects/core/src/main/java/org/gradle/api/internal/project/MutableStateAccessAwareProject.java` -> **104** Orphaned Functions | **0** Duplicates
- `platforms/core-configuration/model-core/src/test/groovy/org/gradle/api/internal/provider/MapPropertySpec.groovy` -> **102** Orphaned Functions | **0** Duplicates
- `subprojects/core/src/test/groovy/org/gradle/execution/plan/DefaultExecutionPlanParallelTest.groovy` -> **99** Orphaned Functions | **0** Duplicates
- `platforms/core-configuration/model-core/src/test/groovy/org/gradle/api/internal/provider/CollectionPropertySpec.groovy` -> **97** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `platforms/documentation/docs/src/snippets/buildCache/configure-built-in-caches/groovy/settings.gradle` -> **99.9993%** Exposure
- `platforms/documentation/docs/src/snippets/buildCache/configure-built-in-caches/kotlin/settings.gradle.kts` -> **99.9993%** Exposure
- `platforms/software/security/src/test/groovy/org/gradle/security/internal/SecuritySupportSpec.groovy` -> **99.9735%** Exposure
- `platforms/software/resources-s3/src/integTest/groovy/org/gradle/integtests/resource/s3/S3ClientIntegrationTest.groovy` -> **99.6391%** Exposure
- `platforms/core-execution/build-cache-http/src/integTest/groovy/org/gradle/caching/http/internal/HttpBuildCacheServiceIntegrationTest.groovy` -> **38.5006%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `84` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `127721` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `platforms/documentation/docs/src/snippets/signing/configurations/common/secKeyRingFile.gpg` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platforms/documentation/docs/src/snippets/signing/gnupg-signatory/groovy/gnupg-home/pubring.gpg` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platforms/documentation/docs/src/snippets/signing/gnupg-signatory/groovy/gnupg-home/secring.gpg` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platforms/documentation/docs/src/snippets/signing/gnupg-signatory/groovy/gnupg-home/trustdb.gpg` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platforms/documentation/docs/src/snippets/signing/gnupg-signatory/kotlin/gnupg-home/pubring.gpg` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platforms/documentation/docs/src/snippets/signing/gnupg-signatory/kotlin/gnupg-home/secring.gpg` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platforms/documentation/docs/src/snippets/signing/gnupg-signatory/kotlin/gnupg-home/trustdb.gpg` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platforms/documentation/docs/src/snippets/signing/maven-publish/groovy/secKeyRingFile.gpg` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platforms/documentation/docs/src/snippets/signing/maven-publish/kotlin/secKeyRingFile.gpg` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platforms/documentation/docs/src/snippets/signing/tasks/common/secKeyRingFile.gpg` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platforms/software/dependency-management/src/integTest/resources/org/gradle/integtests/resolve/verification/DependencyVerificationSignatureWriteIntegTest/invalid-utf8-secret-key.asc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platforms/software/signing/src/integTest/resources/org/gradle/plugins/signing/keys/default/secring.gpg` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platforms/software/signing/src/integTest/resources/org/gradle/plugins/signing/keys/subkey/secring.gpg` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platforms/software/signing/src/testFixtures/resources/keys/gradle/secring.gpg` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platforms/software/signing/src/testFixtures/resources/keys/invalid-key-ring/secring.gpg` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platforms/software/signing/src/testFixtures/resources/keys/rfc9580v6sample/secring.gpg` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `testing/internal-integ-testing/src/main/resources/sshd-config/test-dsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platforms/software/build-init/src/main/java/org/gradle/buildinit/plugins/internal/BuildScriptBuilder.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.242)
- **Top Global Matches:** file_cluster_5: 7.242, file_cluster_12: 8.449, file_cluster_7: 9.936
- **Magnitude:** 1331.14 | **LOC:** 2469 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **43**; blast radius 0.105; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (95.3%), Mutation Surface (formerly State Flux) (84.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.1%)
- **Documentation Coverage:** 86.6279% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `printStatement` **(Stateful Encapsulated Methods)** (Impact: 20.3)
  * `with` **(Compute Cores)** (Impact: 15.9)
  * `forInsecureProtocolOption` **(Compute Cores)** (Impact: 14.7)
  * `expressionValue` **(Stateful Encapsulated Methods)** (Impact: 10.8)
  * `platformDependency` **(Compute Cores)** (Impact: 10.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 37 instances
* *Api Near Db Sink:* 9 instances
* *Async & Concurrency (weighted view):* 44
* *State Mutation (weighted view):* 257
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 136`, Structural Keywords (return/def/void/export) `structural_boundaries: 572`, Calls & Signatures With Arguments `args: 307`, Function Declarations `func_start: 302`, Class / Struct Declarations `class_start: 55`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 84`, State Mutation `state_mutation: 183`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 27`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 215`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 37`, Immutability (const/readonly/final) `immutability_locks: 128`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.105
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 22):` com.google.common.base.Objects, com.google.common.base.Splitter, com.google.common.collect.ListMultimap, com.google.common.collect.MultimapBuilder, java.io.File, java.io.PrintWriter, java.io.StringWriter, java.net.URI...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `subprojects/core/src/main/java/org/gradle/groovy/scripts/internal/GradleResolveVisitor.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 11.019)
- **Top Global Matches:** file_cluster_6: 11.019, file_cluster_4: 13.58, file_cluster_5: 17.512
- **Magnitude:** 1163.3 | **LOC:** 1670 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **57**; blast radius 0.025; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (75.3%), Guard Balance (formerly Safety Score) (72.0%), Debt Markers (formerly Tech Debt) (19.2%)
- **Documentation Coverage:** 95.0413% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolveFromModule` **(Many-Argument Workhorses)** (Impact: 48.8)
  * `resolve` **(Many-Argument Workhorses)** (Impact: 35.9)
  * `checkCyclicInheritance` **(Stateful Encapsulated Methods)** (Impact: 34.0)
  * `resolveNestedClass` **(Compute Cores)** (Impact: 30.0)
  * `transform` **(Defensive Guards)** (Impact: 29.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 127 instances
* *State Mutation (weighted view):* 435
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 278`, Structural Keywords (return/def/void/export) `structural_boundaries: 317`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 102`, State Mutation `state_mutation: 181`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 57`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 14`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 3):` com.google.common.collect.ImmutableMap, java.lang.annotation.Retention, java.lang.annotation.RetentionPolicy, java.lang.reflect.Modifier, java.util.HashMap, java.util.HashSet, java.util.LinkedHashMap, java.util.LinkedList...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `platforms/software/dependency-management/src/main/java/org/gradle/api/internal/artifacts/ivyservice/ivyresolve/parser/IvyXmlModuleDescriptorParser.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.933)
- **Top Global Matches:** file_cluster_5: 8.933, file_cluster_12: 9.818, file_cluster_7: 10.505
- **Magnitude:** 1007.4 | **LOC:** 1415 | **CtrlFlow:** 23.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **79**; blast radius 0.023; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Complexity Load (formerly Cognitive Load) (71.5%), Guard Balance (formerly Safety Score) (68.3%), Connectivity (formerly Api Exposure) (21.3%)
- **Documentation Coverage:** 97.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `startElement` **(Many-Argument Workhorses)** (Impact: 148.9)
  * `endElement` **(Many-Argument Workhorses)** (Impact: 89.2)
  * `parseDepsConfs` **(Many-Argument Workhorses)** (Impact: 47.4)
  * `parseRule` **(Stateful Encapsulated Methods)** (Impact: 31.9)
  * `confStarted` **(Stateful Encapsulated Methods)** (Impact: 26.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 66 instances
* *State Mutation (weighted view):* 247
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 231`, Structural Keywords (return/def/void/export) `structural_boundaries: 293`, Calls & Signatures With Arguments `args: 96`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 84`, State Mutation `state_mutation: 115`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 52`, Imports & Includes `import: 79`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 23`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.023
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 30):` com.google.common.base.Joiner, com.google.common.collect.Sets, java.io.File, java.io.IOException, java.io.InputStream, java.net.MalformedURLException, java.net.URL, java.text.ParseException...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `subprojects/core/src/test/groovy/org/gradle/execution/plan/DefaultExecutionPlanParallelTest.groovy` (GROOVY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.281)
- **Top Global Matches:** file_cluster_12: 8.281, file_cluster_11: 8.608, file_cluster_13: 8.625
- **Magnitude:** 921.78 | **LOC:** 2486 | **CtrlFlow:** 4.2% | **Authorship Centralization:** 66.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **29**; blast radius 0.019; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (86.3%), Guard Balance (formerly Safety Score) (34.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (34.7%)
- **Documentation Coverage:** 99.2701% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestNode` **(Generic / Templated Code)** (Impact: 8.0)
  * `nodes` **(Defensive Guards)** (Impact: 7.5)
  * `assertTasksReady` **(Defensive Guards)** (Impact: 6.7)
  * `assertNodesReady` **(Defensive Guards)** (Impact: 6.7)
  * `"a task that destroys the output of a task in another project runs first if it is ordered first"` **(Annotated & Test Methods)** (Impact: 6.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 488
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 368`, Calls & Signatures With Arguments `args: 143`, Function Declarations `func_start: 137`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 18`, TODO / Stub Markers `planned_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 99`
* *Architecture:* File & Network I/O `io: 112`, Async & Concurrency `concurrency: 483`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 66`, Documentation Blocks `doc: 1`, Test Assertions `test: 582`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 33):` java.util.function.Consumer, javax.annotation.Nullable, org.gradle.api.DefaultTask, org.gradle.api.Task, org.gradle.api.file.FileCollection, org.gradle.api.internal.TaskInternal, org.gradle.api.internal.project.ProjectInternal, org.gradle.api.internal.project.taskfactory.TestTaskIdentities...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platforms/core-configuration/model-core/src/main/java/org/gradle/internal/instantiation/generator/AbstractClassGenerator.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.779)
- **Top Global Matches:** file_cluster_5: 6.779, file_cluster_12: 8.506, file_cluster_0: 9.446
- **Magnitude:** 909.38 | **LOC:** 1598 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **69**; blast radius 0.02; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.0%), Complexity Load (formerly Cognitive Load) (70.7%), Guard Balance (formerly Safety Score) (60.1%), Debt Markers (formerly Tech Debt) (28.2%)
- **Documentation Coverage:** 93.5018% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `inspectType` **(Many-Argument Workhorses)** (Impact: 41.1)
  * `generateUnderLock` **(Compute Cores)** (Impact: 25.7)
  * `validateMethod` **(Many-Argument Workhorses)** (Impact: 25.7)
  * `AbstractClassGenerator` **(Stateful Encapsulated Methods)** (Impact: 17.2)
  * `claimPropertyImplementation` **(Compute Cores)** (Impact: 17.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 50 instances
* *State Mutation (weighted view):* 187
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 168`, Structural Keywords (return/def/void/export) `structural_boundaries: 430`, Calls & Signatures With Arguments `args: 173`, Function Declarations `func_start: 171`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, State Mutation `state_mutation: 87`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 72`, Imports & Includes `import: 69`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 12`, Test Assertions `test: 5`, Immutability (const/readonly/final) `immutability_locks: 41`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.02
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 39):` com.google.common.collect.ImmutableCollection, com.google.common.collect.ImmutableList, com.google.common.collect.ImmutableListMultimap, com.google.common.collect.ImmutableMultimap, com.google.common.collect.ImmutableSet, com.google.common.collect.LinkedHashMultimap, com.google.common.collect.Ordering, com.google.common.collect.SetMultimap...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `platforms/core-configuration/model-core/src/test/groovy/org/gradle/internal/instantiation/generator/AsmBackedClassGeneratorTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 10.298)
- **Top Global Matches:** file_cluster_5: 10.298, file_cluster_12: 11.864, file_cluster_7: 12.904
- **Magnitude:** 854.6 | **LOC:** 2149 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **93**; blast radius 0.019; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (49.1%), Complexity Load (formerly Cognitive Load) (18.1%), Connectivity (formerly Api Exposure) (13.2%), Concurrency Surface (formerly Concurrency) (12.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `newInstance` **(Stateful Encapsulated Methods)** (Impact: 15.1)
  * `includesGenericTypeInformationForOverriddenConstructor` **(Type Conversions)** (Impact: 7.9)
  * `getConventionValue` **(Defensive Guards)** (Impact: 5.5)
  * `appliesConventionMappingToGroovyBoolean` **(Annotated & Test Methods)** (Impact: 3.2)
  * `appliesConventionMappingToPropertyWithMultipleSetters` **(Annotated & Test Methods)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *Api Near Db Sink:* 4 instances
* *State Mutation (weighted view):* 115
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 718`, Calls & Signatures With Arguments `args: 291`, Function Declarations `func_start: 287`, Class / Struct Declarations `class_start: 88`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 89`, State Mutation `state_mutation: 111`, Commented-Out Code `dead_code: 7`, Duplicated Logic `duplicate_logic: 34`, Unreferenced Definitions `unreferenced_by_name: 101`
* *Architecture:* Public / Exported Surface `api: 288`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 93`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Test Assertions `test: 318`, Immutability (const/readonly/final) `immutability_locks: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 49):` com.google.common.base.Joiner, groovy.lang.Closure, groovy.lang.GroovyObject, groovy.lang.MissingMethodException, java.io.IOException, java.lang.annotation.Annotation, java.lang.annotation.ElementType, java.lang.annotation.Retention...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platforms/core-configuration/model-core/src/testFixtures/groovy/org/gradle/api/internal/provider/PropertySpec.groovy` (GROOVY | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.768)
- **Top Global Matches:** file_cluster_5: 8.768, file_cluster_12: 9.394, file_cluster_7: 9.716
- **Magnitude:** 845.32 | **LOC:** 3128 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **16**; blast radius 0.027; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (95.0%), Connectivity (formerly Api Exposure) (65.0%), Mutation Surface (formerly State Flux) (63.9%), Guard Balance (formerly Safety Score) (61.9%)
- **Documentation Coverage:** 97.5779% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `namedConsumer` **(Stateful Encapsulated Methods)** (Impact: 12.8)
  * `"calling #consumer throws exception with proper chain if wrapped property sets convention to itself"` **(Generic / Templated Code)** (Impact: 5.1)
  * `"calling #consumer throws exception with proper chain if wrapped property sets convention to itself and discards producer"` **(Generic / Templated Code)** (Impact: 5.1)
  * `"calling #consumer is safe even if wrapped property sets convention to itself"` **(Generic / Templated Code)** (Impact: 5.1)
  * `accept` **(Generic / Templated Code)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 146
* *State Mutation (weighted view):* 175
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 613`, Calls & Signatures With Arguments `args: 156`, Function Declarations `func_start: 156`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 149`, State Mutation `state_mutation: 171`, TODO / Stub Markers `planned_debt: 7`
* *Architecture:* Public / Exported Surface `api: 134`, Async & Concurrency `concurrency: 51`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 5`, Test Assertions `test: 576`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.027
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 21):` java.util.concurrent.Callable, java.util.function.Consumer, org.gradle.api.Action, org.gradle.api.Task, org.gradle.api.Transformer, org.gradle.api.internal.provider.CircularEvaluationSpec.CircularChainEvaluationSpec, org.gradle.api.internal.provider.CircularEvaluationSpec.ProviderConsumer.GET_PRODUCER, org.gradle.api.provider.Provider...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `platforms/core-runtime/service-registry-impl/src/main/java/org/gradle/internal/service/DefaultServiceRegistry.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 5.885)
- **Top Global Matches:** file_cluster_5: 5.885, file_cluster_12: 9.833, file_cluster_7: 10.179
- **Magnitude:** 831.7 | **LOC:** 1498 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **43** in-repo importer(s); it depends on **31**; blast radius 0.263; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.7%), Complexity Load (formerly Cognitive Load) (51.9%)
- **Documentation Coverage:** 89.3382% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getService` **(Generic / Templated Code)** (Impact: 17.5)
  * `collectProvidersForClassHierarchyOf` **(Stateful Encapsulated Methods)** (Impact: 17.4)
  * `instanceRealized` **(Defensive Guards)** (Impact: 17.1)
  * `ConstructorService` **(Stateful Encapsulated Methods)** (Impact: 13.2)
  * `applyConfigureMethod` **(Stateful Encapsulated Methods)** (Impact: 11.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 49 instances
* *State Mutation (weighted view):* 185
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 144`, Structural Keywords (return/def/void/export) `structural_boundaries: 356`, Calls & Signatures With Arguments `args: 158`, Function Declarations `func_start: 153`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 82`, State Mutation `state_mutation: 87`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* Public / Exported Surface `api: 95`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 12`, Test Assertions `test: 13`, Locks & Synchronization `sync_locks: 7`, Immutability (const/readonly/final) `immutability_locks: 41`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.263
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 14):` java.io.Closeable, java.lang.annotation.Annotation, java.lang.reflect.Constructor, java.lang.reflect.InvocationTargetException, java.lang.reflect.Modifier, java.lang.reflect.ParameterizedType, java.lang.reflect.Type, java.lang.reflect.WildcardType...
  * `Imported By (In-Degree: 43):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `platforms/native/language-native/src/integTest/groovy/org/gradle/language/fixtures/app/DuplicateObjectiveCBaseNamesTestApp.groovy` (GROOVY) | Magnitude: 0.01 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 4)
- `platforms/enterprise/enterprise-operations/src/main/java/org/gradle/initialization/LoadBuildBuildOperationType.java` (JAVA) | Magnitude: 5.44 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 7), Class / Struct Declarations (class_start: 3), Public / Exported Surface (api: 3)
- `platforms/jvm/code-quality/src/integTest/groovy/org/gradle/api/plugins/quality/pmd/AbstractPmdPluginVersionIntegrationTest.groovy` (GROOVY) | Magnitude: 13.98 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 7), Branches & Conditionals (branch: 6)
- `platforms/core-configuration/kotlin-dsl/src/main/kotlin/org/gradle/kotlin/dsl/accessors/AccessorsClassPath.kt` (KOTLIN) | Magnitude: 236.88 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 405), Structural Keywords (return/def/void/export) (structural_boundaries: 178), Private Scope (private/static/_name) (encapsulation: 105), Calls & Signatures With Arguments (args: 79)
- `platforms/software/platform-base/src/main/java/org/gradle/platform/base/internal/registry/BinaryTasksModelRuleExtractor.java` (JAVA) | Magnitude: 37.44 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 77), Structural Keywords (return/def/void/export) (structural_boundaries: 64), Generics & Type Parameters (generics: 33), Imports & Includes (import: 32)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `platforms/core-runtime/process-memory-services/src/test/groovy/org/gradle/process/internal/health/memory/DefaultMemoryManagerTest.groovy` (GROOVY) | Magnitude: 54.44 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 216), Structural Keywords (return/def/void/export) (structural_boundaries: 57), Test Assertions (test: 39), Variable Declarations (core_var_decl: 36)
- `platforms/ide/tooling-api/src/crossVersionTest/groovy/org/gradle/integtests/tooling/r33/BuildProgressCrossVersionSpec.groovy` (GROOVY) | Magnitude: 22.1 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Test Assertions (test: 14), Variable Declarations (core_var_decl: 11)
- `platforms/jvm/scala/src/integTest/groovy/org/gradle/scala/ScalaConcurrencyIntegrationTest.groovy` (GROOVY) | Magnitude: 5.22 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Imports & Includes (import: 6), File & Network I/O (io: 4)
- `platforms/documentation/docs/src/snippets/dependencyManagement/dependencyLocking-lockingAllConfigurations/groovy/build.gradle` (GROOVY) | Magnitude: 15.34 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Closures & Lambdas (closures: 2), Defensive Checks (assert/try/guards) (safety: 1), Comprehensions & Collection Pipelines (comprehensions: 1)
- `platforms/native/platform-native/src/test/groovy/org/gradle/nativeplatform/toolchain/internal/swift/SwiftLinkerTest.groovy` (GROOVY) | Magnitude: 28.56 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 149), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Variable Declarations (core_var_decl: 33), camelCase Names (design_camel_case: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `subprojects/core/src/integTest/groovy/org/gradle/api/tasks/CachedTaskExecutionIntegrationTest.groovy` (GROOVY) | Magnitude: 67.58 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 321), Test Assertions (test: 85), Structural Keywords (return/def/void/export) (structural_boundaries: 55), Variable Declarations (core_var_decl: 24)
- `platforms/core-runtime/logging/src/test/groovy/org/gradle/internal/logging/console/MultiLineBuildProgressAreaTest.groovy` (GROOVY) | Magnitude: 72.5 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 213), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Test Assertions (test: 32), Variable Declarations (core_var_decl: 22)
- `subprojects/core/src/test/groovy/org/gradle/cache/internal/AbstractCrossBuildInMemoryCacheTest.groovy` (GROOVY) | Magnitude: 12.5 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Variable Declarations (core_var_decl: 24), snake_case Names (design_snake_case: 23)
- `platforms/core-configuration/declarative-dsl-provider/src/testFixtures/groovy/org/gradle/features/internal/builders/definitions/ProjectFeatureDefinitionClassBuilder.groovy` (GROOVY) | Magnitude: 48.26 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Calls & Signatures With Arguments (args: 18), Function Declarations (func_start: 18)
- `subprojects/core/src/test/groovy/org/gradle/execution/plan/DefaultExecutionPlanTest.groovy` (GROOVY) | Magnitude: 479.4 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 879), Variable Declarations (core_var_decl: 257), Async & Concurrency (concurrency: 232), snake_case Names (design_snake_case: 224)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `platforms/software/dependency-management/src/test/groovy/org/gradle/api/internal/artifacts/ivyservice/resolveengine/graph/conflicts/DefaultCapabilitiesConflictHandlerTest.groovy` (GROOVY) | Magnitude: 18.92 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Variable Declarations (core_var_decl: 18), Imports & Includes (import: 17)
- `platforms/jvm/testing-jvm/src/test/groovy/org/gradle/api/internal/tasks/testing/detection/DefaultTestClassScannerTest.groovy` (GROOVY) | Magnitude: 8.38 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Test Assertions (test: 9), Imports & Includes (import: 8)
- `subprojects/core/src/main/java/org/gradle/internal/xml/SimpleXmlWriter.java` (JAVA) | Magnitude: 11.88 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Space Indentation (indent_spaces: 15), Imports & Includes (import: 6), Calls & Signatures With Arguments (args: 4)
- `platforms/software/software-diagnostics/src/main/java/org/gradle/api/tasks/diagnostics/internal/configurations/spec/AbstractConfigurationReportSpec.java` (JAVA) | Magnitude: 39.88 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Public / Exported Surface (api: 17), Calls & Signatures With Arguments (args: 16), Function Declarations (func_start: 16)
- `platforms/ide/tooling-api/src/crossVersionTest/groovy/org/gradle/integtests/tooling/r940/FetchBuildActionCrossVersionSpec.groovy` (GROOVY) | Magnitude: 4.76 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Test Assertions (test: 4), Imports & Includes (import: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `platforms/software/dependency-management/src/integTest/groovy/org/gradle/integtests/resolve/rules/VariantAttributesRulesIntegrationTest.groovy` (GROOVY) | Magnitude: 210.96 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 297), Calls & Signatures With Arguments (args: 54), Duplicated Logic (duplicate_logic: 23), Test Assertions (test: 22)
- `subprojects/composite-builds/src/integTest/groovy/org/gradle/integtests/composite/CompositeBuildCommandLineArgsIntegrationTest.groovy` (GROOVY) | Magnitude: 26.1 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 94), Test Assertions (test: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Calls & Signatures With Arguments (args: 8)
- `platforms/core-runtime/service-registry-impl/src/main/java/org/gradle/internal/service/AbstractServiceRegistry.java` (JAVA) | Magnitude: 1.18 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Class / Struct Declarations (class_start: 1)
- `testing/internal-integ-testing/src/test/groovy/org/gradle/integtests/fixtures/extensions/MultiTestLifecycleSpec.groovy` (GROOVY) | Magnitude: 0.02 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Calls & Signatures With Arguments (args: 13), Function Declarations (func_start: 13)
- `platforms/software/dependency-management/src/main/java/org/gradle/internal/resolve/result/ComponentSelectionContext.java` (JAVA) | Magnitude: 21.2 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 17), Public / Exported Surface (api: 9), Space Indentation (indent_spaces: 9), Calls & Signatures With Arguments (args: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `platforms/core-runtime/logging/src/test/groovy/org/gradle/internal/logging/serializer/LogEventSerializerTest.groovy` (GROOVY) | Magnitude: 8.76 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 11), Variable Declarations (core_var_decl: 10)
- `testing/internal-distribution-testing/src/main/groovy/org/gradle/integtests/fixtures/timeout/IntegrationTestTimeoutInterceptor.groovy` (GROOVY) | Magnitude: 0.01 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 9), Imports & Includes (import: 9)
- `platforms/jvm/jvm-services/src/test/groovy/org/gradle/jvm/toolchain/internal/MavenToolchainsInstallationSupplierTest.groovy` (GROOVY) | Magnitude: 75.28 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 210), Structural Keywords (return/def/void/export) (structural_boundaries: 70), Test Assertions (test: 48), Variable Declarations (core_var_decl: 44)
- `platforms/core-configuration/kotlin-dsl/src/main/kotlin/org/gradle/kotlin/dsl/InitScriptApi.kt` (KOTLIN) | Magnitude: 34.02 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Decorators, Annotations & Attributes (decorators: 23), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 22)
- `platforms/core-configuration/kotlin-dsl/src/main/kotlin/org/gradle/kotlin/dsl/SettingsScriptApi.kt` (KOTLIN) | Magnitude: 34.7 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Decorators, Annotations & Attributes (decorators: 24), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `platforms/software/dependency-management/src/test/groovy/org/gradle/api/internal/artifacts/ivyservice/resolutionstrategy/ModuleForcingResolveRuleSpec.groovy` (GROOVY) | Magnitude: 12.24 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Test Assertions (test: 10), Imports & Includes (import: 7)
- `platforms/native/platform-native/src/test/groovy/org/gradle/nativeplatform/toolchain/internal/gcc/GccToolChainTest.groovy` (GROOVY) | Magnitude: 5.72 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Imports & Includes (import: 16), Defensive Checks (assert/try/guards) (safety: 7)
- `platforms/core-configuration/configuration-cache/src/main/kotlin/org/gradle/internal/cc/impl/InstrumentedExecutionAccessListener.kt` (KOTLIN) | Magnitude: 4.38 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Private Scope (private/static/_name) (encapsulation: 6), Imports & Includes (import: 4), Space Indentation (indent_spaces: 4)
- `platforms/software/dependency-management/src/integTest/groovy/org/gradle/integtests/resolve/transform/ArtifactTransformIntegrationTest.groovy` (GROOVY) | Magnitude: 184.28 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 911), Test Assertions (test: 264), Structural Keywords (return/def/void/export) (structural_boundaries: 98), Calls & Signatures With Arguments (args: 57)
- `platforms/core-runtime/files/src/main/java/org/gradle/internal/file/Deleter.java` (JAVA) | Magnitude: 10.36 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Documentation Blocks (doc: 6), Calls & Signatures With Arguments (args: 5), Function Declarations (func_start: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `platforms/software/build-init/src/testFixtures/groovy/org/gradle/buildinit/plugins/fixtures/WrapperTestFixture.groovy` (GROOVY) | Magnitude: 0.01 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), File & Network I/O (io: 9), Test Assertions (test: 9), Public / Exported Surface (api: 6)
- `platforms/documentation/docs/src/snippets/build-organization/composite-builds-basic/groovy/my-utils/string-utils/src/main/java/org/sample/stringutils/Strings.java` (JAVA) | Magnitude: 5.7 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)
- `platforms/documentation/docs/src/snippets/build-organization/composite-builds-basic/kotlin/my-utils/string-utils/src/main/java/org/sample/stringutils/Strings.java` (JAVA) | Magnitude: 5.7 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)
- `platforms/documentation/docs/src/snippets/build-organization/composite-builds-hierarchical-multirepo/groovy/modules/string-utils/src/main/java/org/sample/stringutils/Strings.java` (JAVA) | Magnitude: 5.7 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)
- `platforms/documentation/docs/src/snippets/build-organization/composite-builds-hierarchical-multirepo/kotlin/modules/string-utils/src/main/java/org/sample/stringutils/Strings.java` (JAVA) | Magnitude: 5.7 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `platforms/core-configuration/encryption-services/src/main/kotlin/org/gradle/internal/encryption/impl/Logger.kt` (KOTLIN) | Magnitude: 14.12 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Imports & Includes (import: 3), Private Scope (private/static/_name) (encapsulation: 3), Public / Exported Surface (api: 1)
- `testing/performance/src/templates/cpp-source/lib.h` (C) | Magnitude: 13.12 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 2)
- `platforms/core-configuration/kotlin-dsl/src/main/kotlin/org/gradle/kotlin/dsl/support/KotlinScriptHashing.kt` (KOTLIN) | Magnitude: 4.28 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Space Indentation (indent_spaces: 4), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)
- `build-logic/performance-testing/src/main/groovy/gradlebuild/performance/generator/MavenScope.groovy` (GROOVY) | Magnitude: 2.24 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `platforms/ide/ide-native/src/testFixtures/groovy/org/gradle/ide/xcode/fixtures/SchemeFile.groovy` (GROOVY) | Magnitude: 0.01 | Delta: **0.095** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 4), State Mutation (state_mutation: 3), Immutability (const/readonly/final) (immutability_locks: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `platforms/core-runtime/messaging/src/test/groovy/org/gradle/internal/remote/internal/hub/ConnectionSetTest.groovy` (GROOVY) | Magnitude: 7.7 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 11)
- `build-logic/documentation/src/main/groovy/gradlebuild/docs/dsl/docbook/ClassDocGenerationException.java` (JAVA) | Magnitude: 4.04 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `platforms/core-runtime/daemon-messaging/src/main/java/org/gradle/launcher/daemon/protocol/ReportStatus.java` (JAVA) | Magnitude: 4.04 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `platforms/core-runtime/daemon-messaging/src/main/java/org/gradle/launcher/daemon/protocol/Stop.java` (JAVA) | Magnitude: 4.04 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `platforms/core-runtime/daemon-messaging/src/main/java/org/gradle/launcher/daemon/protocol/StopWhenIdle.java` (JAVA) | Magnitude: 4.04 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `platforms/core-runtime/internal-instrumentation-processor/src/main/java/org/gradle/internal/instrumentation/processor/modelreader/impl/TypeUtils.java` (JAVA) | Magnitude: 65.98 | Delta: **0.248** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Branches & Conditionals (branch: 21), Imports & Includes (import: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `subprojects/core/src/test/groovy/org/gradle/execution/selection/DefaultBuildTaskSelectorTest.groovy` (GROOVY) | Magnitude: 64.52 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 255), Structural Keywords (return/def/void/export) (structural_boundaries: 69), Test Assertions (test: 40), Variable Declarations (core_var_decl: 30)
- `subprojects/core-api/src/main/java/org/gradle/api/file/RelativePath.java` (JAVA) | Magnitude: 177.34 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 201), Structural Keywords (return/def/void/export) (structural_boundaries: 62), Branches & Conditionals (branch: 34), Variable Declarations (core_var_decl: 30)
- `subprojects/core/src/integTest/groovy/org/gradle/api/internal/DynamicModulesClassPathProviderTest.groovy` (GROOVY) | Magnitude: 8.76 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Imports & Includes (import: 11), Test Assertions (test: 10)
- `platforms/documentation/docs/src/snippets/dependencyManagement/artifactTransforms-simple/groovy/build.gradle` (GROOVY) | Magnitude: 4.44 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 5), Closures & Lambdas (closures: 5)
- `build-logic/documentation/src/main/groovy/gradlebuild/docs/GenerateDocInfo.java` (JAVA) | Magnitude: 13.4 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Imports & Includes (import: 19), Calls & Signatures With Arguments (args: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `platforms/core-runtime/native/src/main/java/org/gradle/internal/nativeintegration/console/ConsoleMetaData.java` (JAVA) | Magnitude: 58.36 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Short-Circuit Boolean Operators (short_circuit: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Branches & Conditionals (branch: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `platforms/core-execution/build-cache/src/integTest/groovy/org/gradle/caching/internal/BuildCacheBuildOperationsIntegrationTest.groovy` (GROOVY) | Magnitude: 58.7 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 220), Structural Keywords (return/def/void/export) (structural_boundaries: 66), Variable Declarations (core_var_decl: 41), camelCase Names (design_camel_case: 39)
- `platforms/documentation/docs/src/snippets/tutorial/gradleProperties/groovy/build.gradle` (GROOVY) | Magnitude: 2.32 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Print / Console Output (debug_prints: 5), Space Indentation (indent_spaces: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2)
- `subprojects/core/src/main/java/org/gradle/internal/composite/IncludedRootBuild.java` (JAVA) | Magnitude: 26.02 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Public / Exported Surface (api: 9), Calls & Signatures With Arguments (args: 8)
- `subprojects/core/src/main/resources/org/gradle/reporting/base-style.css` (CSS) | Magnitude: 0.89 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Class / Struct Declarations (class_start: 36), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 4), Global State (globals: 2)
- `platforms/software/dependency-management/src/main/java/org/gradle/api/internal/artifacts/ivyservice/modulecache/InMemoryModuleMetadataCache.java` (JAVA) | Magnitude: 30.92 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 5), Public / Exported Surface (api: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `platforms/core-runtime/launcher/src/main/java/org/gradle/launcher/daemon/server/exec/EstablishBuildEnvironment.java` (JAVA) | Magnitude: 27.02 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Imports & Includes (import: 13), Variable Declarations (core_var_decl: 6)
- `platforms/core-configuration/declarative-dsl-evaluator/src/main/kotlin/org/gradle/internal/declarativedsl/evaluator/conversion/AnalysisAndConversionStepRunner.kt` (KOTLIN) | Magnitude: 23.9 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Private Scope (private/static/_name) (encapsulation: 18), Imports & Includes (import: 17)
- `platforms/software/dependency-management/src/test/groovy/org/gradle/api/internal/artifacts/configurations/ConfigurationRoleSpec.groovy` (GROOVY) | Magnitude: 11.7 | Delta: **0.152** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Short-Circuit Boolean Operators (short_circuit: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Test Assertions (test: 4)
- `platforms/software/dependency-management/src/main/java/org/gradle/api/internal/artifacts/ivyservice/resolveengine/graph/DependencyGraphPathResolver.java` (JAVA) | Magnitude: 68.24 | Delta: **0.231** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Branches & Conditionals (branch: 14), Variable Declarations (core_var_decl: 13)
- `build-logic-commons/gradle-plugin/src/main/kotlin/gradlebuild/BuildScanInfoCollectingServices.kt` (KOTLIN) | Magnitude: 24.28 | Delta: **0.253** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Branches & Conditionals (branch: 6), Imports & Includes (import: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `platforms/core-runtime/wrapper-main/src/integTest/groovy/org/gradle/integtests/WrapperGenerationIntegrationTest.groovy` -> Churn: **70.87%** | Cog Load: 21.6365% | Debt: 99.9279%
- `platforms/documentation/docs/build.gradle.kts` -> Churn: **68.46%** | Cog Load: 12.2959% | Debt: 81.3147%
- `platforms/core-runtime/logging/src/integTest/groovy/org/gradle/internal/logging/console/TaskbarProgressResetFunctionalTest.groovy` -> Churn: **58.86%** | Cog Load: 0.0% | Debt: 97.0688%
- `platforms/core-runtime/wrapper-main/src/integTest/groovy/org/gradle/integtests/WrapperHttpIntegrationTest.groovy` -> Churn: **58.86%** | Cog Load: 8.1425% | Debt: 96.1564%
- `platforms/core-configuration/declarative-dsl-provider/src/main/kotlin/org/gradle/internal/declarativedsl/dependencycollectors/dependencyConfigurationSchema.kt` -> Churn: **58.86%** | Cog Load: 0.0% | Debt: 99.593%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `platforms/core-runtime/service-registry-impl/src/main/java/org/gradle/internal/service/DefaultServiceRegistry.java` -> **Alex Semin** (100.0% isolated ownership) | Magnitude: 831.7
- `platforms/core-configuration/model-core/src/main/java/org/gradle/internal/instantiation/generator/AsmBackedClassGenerator.java` -> **Sterling Greene** (100.0% isolated ownership) | Magnitude: 822.38
- `platforms/software/dependency-management/src/main/java/org/gradle/api/internal/artifacts/configurations/DefaultConfiguration.java` -> **Gary Hale** (100.0% isolated ownership) | Magnitude: 810.14
- `subprojects/core/src/main/java/org/gradle/api/internal/project/DefaultProject.java` -> **Gary Hale** (100.0% isolated ownership) | Magnitude: 724.9
- `platforms/software/dependency-management/src/main/java/org/gradle/api/internal/artifacts/ivyservice/resolveengine/graph/builder/NodeState.java` -> **Justin Van Dort** (100.0% isolated ownership) | Magnitude: 704.12

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `testing/internal-testing/src/main/groovy/org/gradle/test/fixtures/file/TestFile.java` -> **Severity: 805.398** (Blast Radius: 10.159 * Doc Risk: 79.2793%)
- `testing/internal-integ-testing/src/main/groovy/org/gradle/integtests/fixtures/AbstractIntegrationSpec.groovy` -> **Severity: 584.669** (Blast Radius: 6.624 * Doc Risk: 88.2653%)
- `platforms/core-execution/hashing/src/main/java/org/gradle/internal/hash/HashCode.java` -> **Severity: 419.778** (Blast Radius: 4.673 * Doc Risk: 89.8305%)
- `platforms/core-runtime/stdlib-java-extensions/src/main/java/org/gradle/api/GradleException.java` -> **Severity: 315.067** (Blast Radius: 4.726 * Doc Risk: 66.6667%)
- `platforms/core-runtime/native/src/main/java/org/gradle/internal/nativeintegration/filesystem/services/GenericFileSystem.java` -> **Severity: 212.1** (Blast Radius: 2.121 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1845 literal sites + 47 sites through wrappers = 1892
- **`memory_alloc`:** 49 literal sites + 8 sites through wrappers = 57
- **`panics_and_aborts`:** 6496 literal sites + 559 sites through wrappers = 7055

- `undefined` (function, panics_and_aborts, primitive): 64 call sites in 1 files -- `platforms/core-configuration/configuration-cache/src/test/kotlin/org/gradle/internal/cc/impl/fingerprint/ConfigurationCacheFingerprintCheckerTest.kt`
- `shouldNotBeUsed` (function, panics_and_aborts, primitive): 30 call sites in 1 files -- `platforms/core-configuration/configuration-cache/src/main/kotlin/org/gradle/internal/cc/impl/ProblemReportingCrossProjectModelAccess.kt`
- `assertHasNoError` (function, panics_and_aborts, primitive): 18 call sites in 6 files -- `build-logic/binary-compatibility/src/test/kotlin/gradlebuild/binarycompatibility/AbstractBinaryCompatibilityTest.kt`
- `throwVersionCatalogProblemException` (function, panics_and_aborts, primitive): 13 call sites in 1 files -- `platforms/software/dependency-management/src/main/java/org/gradle/api/internal/catalog/DefaultVersionCatalogBuilder.java`
- `failureOnUnexpectedOutput` (function, panics_and_aborts, primitive): 12 call sites in 2 files -- `testing/internal-distribution-testing/src/main/groovy/org/gradle/integtests/fixtures/executer/OutputScrapingExecutionResult.java`
- `failWithUnsupportedMethod` (function, panics_and_aborts, primitive): 10 call sites in 1 files -- `subprojects/core/src/main/java/org/gradle/api/internal/tasks/TaskInputsDeprecationSupport.java`
- `println` (function, debug_prints, primitive): 10 call sites in 1 files -- `testing/internal-integ-testing/src/main/groovy/org/gradle/integtests/fixtures/executer/ForkingGradleHandle.java`
- `throwVersionCatalogProblemException` (function, panics_and_aborts, primitive): 10 call sites in 1 files -- `subprojects/core/src/main/java/org/gradle/api/internal/catalog/parser/TomlCatalogFileParser.java`
- `uncheckedCall` (function, panics_and_aborts, primitive): 10 call sites in 8 files -- `platforms/core-runtime/stdlib-java-extensions/src/main/java/org/gradle/internal/UncheckedException.java`
- `illegalStateFor` (function, panics_and_aborts, primitive): 7 call sites in 1 files -- `platforms/core-configuration/configuration-cache/src/main/kotlin/org/gradle/internal/cc/impl/fingerprint/ConfigurationCacheFingerprintController.kt`
- `internalError` (function, panics_and_aborts, primitive): 7 call sites in 6 files -- `platforms/core-configuration/kotlin-dsl/src/main/kotlin/org/gradle/kotlin/dsl/support/Exceptions.kt`
- `throwParameterValidationError` (function, panics_and_aborts, primitive): 7 call sites in 1 files -- `platforms/ide/tooling-api/src/main/java/org/gradle/tooling/internal/consumer/connection/ToolingParameterProxy.java`
*(+247 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 351521 call pairs -- scoped 35.7%, unique 1.8%, ambiguous 37.9%, external 24.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| groovy | 172084 | 32.2% | 1.8% | 39.2% | 26.8% |
| java | 147888 | 39.6% | 1.8% | 36.8% | 21.8% |
| kotlin | 30032 | 37.5% | 2.3% | 36.2% | 24.0% |
| cpp | 955 | 16.1% | 0.0% | 33.6% | 50.3% |
| javascript | 337 | 20.2% | 0.0% | 0.3% | 79.5% |
| scala | 116 | 13.8% | 0.0% | 55.2% | 31.0% |
| c | 30 | 0.0% | 16.7% | 10.0% | 73.3% |
| shell | 29 | 17.2% | 0.0% | 0.0% | 82.8% |
| html | 27 | 3.7% | 0.0% | 0.0% | 96.3% |
| objective-c | 15 | 13.3% | 0.0% | 13.3% | 73.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 17918 source files by call graph, 70 headers by include count, 6809 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `testing/internal-integ-testing/src/main/groovy/org/gradle/integtests/fixtures/executer/AbstractGradleExecuter.java` | 399 (+72 possible) | 899 | 302 |
| `platforms/core-runtime/stdlib-java-extensions/src/main/java/org/gradle/api/GradleException.java` | 230 | 341 | 648 |
| `platforms/core-runtime/base-services/src/main/java/org/gradle/util/internal/GUtil.java` | 198 (+128 possible) | 260 | 160 |
| `subprojects/core-api/src/main/java/org/gradle/api/file/RelativePath.java` | 156 (+64 possible) | 259 | 221 |
| `platforms/core-runtime/base-services/src/main/java/org/gradle/util/internal/VersionNumber.java` | 153 (+99 possible) | 216 | 102 |

| Header | Files that include it |
|---|---|
| `testing/performance/src/templates/native-dependents-resources/googleTest/libs/googleTest/1.7.0/include/gtest/internal/gtest-port.h` | 14 |
| `testing/performance/src/templates/native-dependents-resources/googleTest/libs/googleTest/1.7.0/include/gtest/internal/gtest-internal.h` | 10 |
| `testing/performance/src/templates/native-dependents-resources/googleTest/libs/googleTest/1.7.0/include/gtest/internal/gtest-string.h` | 8 |
| `testing/performance/src/templates/native-dependents-resources/googleTest/libs/googleTest/1.7.0/include/gtest/gtest.h` | 6 |
| `testing/performance/src/templates/native-dependents-resources/googleTest/libs/googleTest/1.7.0/include/gtest/gtest-message.h` | 4 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| org.jspecify | 2652 | 2900 | 0 |
| com.google.common | 1558 | 2596 | 0 |
| groovy.lang | 270 | 409 | 0 |
| org.junit | 247 | 759 | 0 |
| org.slf4j | 247 | 490 | 0 |
| org.apache.commons.lang3 | 169 | 189 | 0 |
| org.apache.commons.io | 83 | 99 | 0 |
| org.objectweb | 82 | 375 | 0 |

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
