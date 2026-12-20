# ARCHITECTURAL_BRIEF: kotlin
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/JetBrains/kotlin` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 112636 analyzed artifact(s), 3268999 LOC.
- **Load-bearing artifact:** `compiler/util-io/src/org/jetbrains/kotlin/konan/file/File.kt` -- 1628 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `compiler/fir/checkers/src/org/jetbrains/kotlin/fir/analysis/diagnostics/FirErrorsDefaultMessages.kt` -- pulls in 934 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `js/js.parser/src/org/jetbrains/kotlin/js/parser/antlr/generated/JavaScriptParser.java` at magnitude 7458.42 (structural weight, not risk).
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
| Total Artifacts | 119907 |
| Analyzed Artifacts (Scanned) | 112636 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 7271 |
| Total LOC | 3268999 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 93.9% |
| Dominant Lang | KOTLIN |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.7358 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1233 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | n/a (not computed) | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1811 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| KOTLIN | 67983 | 2533441 | 60.4% |
| PLAINTEXT | 36498 | 5 | 32.4% |
| JAVA | 4481 | 565340 | 4.0% |
| MAKEFILE | 493 | 2780 | 0.4% |
| CPP | 483 | 53067 | 0.4% |
| XML | 450 | 0 | 0.4% |
| GROOVY | 379 | 6906 | 0.3% |
| OBJECTIVE-C | 362 | 17254 | 0.3% |
| JAVASCRIPT | 340 | 6016 | 0.3% |
| SWIFT | 288 | 30101 | 0.3% |
| JSON | 253 | 21155 | 0.2% |
| MARKDOWN | 240 | 0 | 0.2% |
| TYPESCRIPT | 162 | 10223 | 0.1% |
| C | 90 | 15901 | 0.1% |
| SHELL | 45 | 1823 | 0.0% |
| BATCH | 19 | 833 | 0.0% |
| PROTO | 17 | 1933 | 0.0% |
| RUBY | 13 | 179 | 0.0% |
| HTML | 7 | 73 | 0.0% |
| M4 | 7 | 9 | 0.0% |
| CSS | 5 | 231 | 0.0% |
| PYTHON | 5 | 1249 | 0.0% |
| DOCKERFILE | 5 | 158 | 0.0% |
| YAML | 4 | 187 | 0.0% |
| PHP | 3 | 99 | 0.0% |
| CSV | 2 | 22 | 0.0% |
| SCALA | 1 | 5 | 0.0% |
| YACC | 1 | 9 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 112633 |
| utf-8 | bom | 3 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 52%, Interface Declarations Files 8%, Declarative / Non-Code 8%, Parameter Forwarders Files 6%, Generic / Templated Code Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 75891 | 67.4% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 36737 | 32.6% |
| Static: Minified & Vendor Opaque Mass | 8 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 7271*

**Composition by Extension & Reason:**
- `.kt`: 286x Excluded (ignored directory: debug), 137x Excluded: Neighborhood Micro-Mass Limit Exceeded, 104x Excluded (Machine-Generated Source Code Signature: 21 LOC)
- `.info`: 1041x Excluded (Unsupported Extension: '.info')
- `.txt`: 863x Excluded: Neighborhood Micro-Mass Limit Exceeded, 51x Excluded (ignored directory: license), 14x Excluded (ignored directory: licenses)
- `no_extension`: 229x Unsupported Format (.undeterminable), 155x Excluded (Unsupported Extension: '.instructions'), 25x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.args`: 449x Excluded (Unsupported Extension: '.args')
- `.disabled`: 373x Unsupported Format (.disabled)
- `.def`: 55x Statistical Anomaly (Z-Score: -3372.50 < -4.55), 48x Statistical Anomaly (Z-Score: -5620.83 < -4.55), 35x Statistical Anomaly (Z-Score: -50587.50 < -4.55)
- `.new`: 202x Excluded (Unsupported Extension: '.new'), 3x Unsupported Format (.new)
- `.pom`: 192x Unsupported Format (.pom)
- `.values`: 153x Excluded (Unsupported Extension: '.values')
- `.java`: 56x Excluded (ignored directory: third-party), 12x Excluded (ignored directory: build), 7x Excluded (Saturation: Line 6 exceeds 500 chars)
- `.iml`: 113x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (ignored directory: .idea)
- `.xml`: 99x Excluded (ignored directory: .idea), 2x Excluded (Saturation: Line 7 exceeds 500 chars), 2x Excluded (Saturation: Line 31 exceeds 500 chars)
- `.dot`: 106x Excluded (Unsupported Extension: '.dot'), 1x Unsupported Format (.dot)
- `.class`: 94x Excluded (Explicitly Denied Extension: '.class')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 6.5 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 100.0 | 18.8 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 29.6 | 36.8 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.5 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 3.4 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 10.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 23.1 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 0.9 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 79.3 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 96.1 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 52255 | 11058 | 0 | `compiler/testData/codegen/box/primitiveTypes/crossTypeEquals.kt` |
| cleanup | 2144 | 801 | 0 | `js/js.parser/src/org/jetbrains/kotlin/js/parser/antlr/generated/JavaScriptParser.java` |
| guards | 222879 | 25251 | 4 | `analysis/analysis-api-fir/gen/org/jetbrains/kotlin/analysis/api/fir/diagnostics/KaFirDiagnosticsImpl.kt` |
| danger | 90595 | 19614 | 2 | `analysis/analysis-api-fir/gen/org/jetbrains/kotlin/analysis/api/fir/diagnostics/KaFirDataClassConverters.kt` |
| concurrency | 16733 | 2801 | 0 | `libraries/stdlib/test/concurrent/atomics/AtomicArrayCommonTest.kt` |
| connectivity | 185909 | 21379 | 2 | `js/js.parser/src/org/jetbrains/kotlin/js/parser/antlr/generated/JavaScriptParser.java` |
| io | 5706 | 1468 | 0 | `settings.gradle` |
| crypto | 1 | 1 | 0 | `kotlin-native/tools/llvm_builder/package.py` |
| ipc | 115 | 67 | 0 | `compiler/tests-common/testFixtures/com/intellij/execution/configurations/GeneralCommandLine.java` |
| time | 1680 | 272 | 0 | `libraries/stdlib/test/time/DurationTest.kt` |
| serialization | 186 | 64 | 0 | `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/Kotlin2JsGradlePluginIT.kt` |
| regex | 8782 | 1304 | 0 | `compiler/tests-spec/tests/org/jetbrains/kotlin/spec/checkers/DiagnosticsTestSpecGenerated.java` |
| events | 1304 | 391 | 0 | `kotlin-native/llvmDebugInfoC/src/scripts/konan_lldb.py` |
| tests | 212572 | 14004 | 1 | `analysis/analysis-api-fir/tests-gen/org/jetbrains/kotlin/analysis/api/fir/test/cases/generated/cases/components/resolver/FirIdeNormalAnalysisSourceModuleResolveCallTestGenerated.java` |
| docs | 31205 | 7182 | 0 | `libraries/stdlib/common/src/generated/_UArrays.kt` |
| debt | 48467 | 8963 | 0 | `js/js.parser/src/org/jetbrains/kotlin/js/parser/antlr/generated/JavaScriptParser.java` |
| mutation | 496292 | 45636 | 8 | `compiler/fir/raw-fir/psi2fir/src/org/jetbrains/kotlin/fir/builder/PsiRawFirBuilder.kt` |
| dead_code | 178507 | 51016 | 2 | `analysis/analysis-api-fir/tests-gen/org/jetbrains/kotlin/analysis/api/fir/test/cases/generated/cases/components/resolver/FirIdeNormalAnalysisSourceModuleResolveCallTestGenerated.java` |
| credential | 326 | 115 | 0 | `js/js.translator/testData/package-lock.json` |
| threat | 2376 | 92 | 0 | `js/js.parser/src/org/jetbrains/kotlin/js/parser/antlr/generated/JavaScriptLexer.java` |
| ml_ai | 5358 | 809 | 0 | `kotlin-native/performance/startup/src/commonMain/kotlin/org/jetbrains/startup/SingletonInitBenchmark.kt` |
| ui | 2011 | 454 | 0 | `plugins/compose/compiler-hosted/runtime-tests/src/commonTest/kotlin/androidx/compose/compiler/test/CompositionTests.kt` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `settings.gradle` (Hits: 237)
- `libraries/stdlib/jvm/test/io/Files.kt` (Hits: 205)
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/Kotlin2JsGradlePluginIT.kt` (Hits: 51)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **File.kt** (`compiler/util-io/src/org/jetbrains/kotlin/konan/file/File.kt`) — 1628 inbound connections
2. **Name.java** (`core/compiler.common/src/org/jetbrains/kotlin/name/Name.java`) — 1479 inbound connections
3. **FqName.kt** (`core/compiler.common/src/org/jetbrains/kotlin/name/FqName.kt`) — 953 inbound connections
4. **TestMetadata.java** (`compiler/test-infrastructure-utils.common/testFixtures/org/jetbrains/kotlin/test/TestMetadata.java`) — 923 inbound connections
5. **KtTestUtil.java** (`compiler/test-infrastructure-utils/testFixtures/org/jetbrains/kotlin/test/util/KtTestUtil.java`) — 891 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **FirErrorsDefaultMessages.kt** (`compiler/fir/checkers/src/org/jetbrains/kotlin/fir/analysis/diagnostics/FirErrorsDefaultMessages.kt`) — 934 outbound dependencies
2. **loadInterpreter.kt** (`plugins/kotlin-dataframe/kotlin-dataframe.k2/src/org/jetbrains/kotlinx/dataframe/plugin/loadInterpreter.kt`) — 328 outbound dependencies
3. **FirErrors.kt** (`compiler/fir/checkers/gen/org/jetbrains/kotlin/fir/analysis/diagnostics/FirErrors.kt`) — 142 outbound dependencies
4. **FirJvmErrorsDefaultMessages.kt** (`compiler/fir/checkers/checkers.jvm/src/org/jetbrains/kotlin/fir/analysis/diagnostics/jvm/FirJvmErrorsDefaultMessages.kt`) — 124 outbound dependencies
5. **KaFirCompilerFacility.kt** (`analysis/analysis-api-fir/src/org/jetbrains/kotlin/analysis/api/fir/components/KaFirCompilerFacility.kt`) — 110 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `init` **(Compute Cores)** (@ `compiler/tests-spec/testData/diagnostics/notLinked/dfa/pos/1.fir.kt`) -> Impact: **895.8** | LOC: 736
- `init` **(Compute Cores)** (@ `compiler/tests-spec/testData/diagnostics/notLinked/dfa/pos/1.fir.kt`) -> Impact: **895.8** | LOC: 736
- `init` **(Compute Cores)** (@ `compiler/tests-spec/testData/diagnostics/notLinked/dfa/pos/1.fir.kt`) -> Impact: **895.8** | LOC: 735
- `init` **(Compute Cores)** (@ `compiler/tests-spec/testData/diagnostics/notLinked/dfa/pos/1.kt`) -> Impact: **895.8** | LOC: 736
- `init` **(Compute Cores)** (@ `compiler/tests-spec/testData/diagnostics/notLinked/dfa/pos/1.kt`) -> Impact: **895.8** | LOC: 736
- `init` **(Compute Cores)** (@ `compiler/tests-spec/testData/diagnostics/notLinked/dfa/pos/1.kt`) -> Impact: **895.8** | LOC: 735
- `elf_add` **(Many-Argument Workhorses)** (@ `kotlin-native/runtime/src/libbacktrace/c/elf.c`) -> Impact: **716.5** | LOC: 806
  * *Intent:* base_address is determined. */
- `PrintStack` **(Many-Argument Workhorses)** (@ `kotlin-native/tools/minidump-analyzer/src/main/cpp/main.cc`) -> Impact: **543.8** | LOC: 638
  * *Intent:* // PrintStack prints the call stack in |stack| to stdout, in a reasonably // useful form. Module, function, and source file names are displayed if // ...
- `init` **(Compute Cores)** (@ `compiler/tests-spec/testData/diagnostics/notLinked/dfa/pos/1.fir.kt`) -> Impact: **384.1** | LOC: 302
- `init` **(Compute Cores)** (@ `compiler/tests-spec/testData/diagnostics/notLinked/dfa/pos/1.kt`) -> Impact: **384.1** | LOC: 302

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `compiler/ir/serialization.common/src/org/jetbrains/kotlin/backend/common/serialization/proto` | 171 | 28065.9 | 17.29% | 95.69% |
| `analysis/analysis-api-fir/tests-gen/org/jetbrains/kotlin/analysis/api/fir/test/cases/generated/cases/components/resolver` | 27 | 24656.58 | 0.0% | 0.0% |
| `analysis/analysis-api-standalone/tests-gen/org/jetbrains/kotlin/analysis/api/standalone/fir/test/cases/generated/cases/components/resolver` | 11 | 13184.02 | 0.0% | 0.0% |
| `analysis/analysis-api-fe10/tests-gen/org/jetbrains/kotlin/analysis/api/fe10/test/cases/generated/cases/components/resolver` | 8 | 12907.76 | 0.0% | 0.0% |
| `kotlin-native/runtime/src/libbacktrace/c` | 13 | 10313.28 | 64.27% | 24.63% |
| `libraries/stdlib/common/src/generated` | 13 | 10305.78 | 28.78% | 44.37% |
| `analysis/low-level-api-fir/tests-gen/org/jetbrains/kotlin/analysis/low/level/api/fir` | 42 | 10116.86 | 0.0% | 98.62% |
| `js/js.parser/src/org/jetbrains/kotlin/js/parser/antlr/generated` | 6 | 9655.24 | 5.47% | 85.73% |
| `kotlin-native/runtime/src/main/cpp` | 132 | 8930.32 | 18.37% | 44.2% |
| `compiler/frontend/src/org/jetbrains/kotlin/resolve` | 89 | 8617.62 | 15.55% | 28.58% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `analysis/analysis-api-fir/src/org/jetbrains/kotlin/analysis/api/fir/projectStructure/KaFirLibraryTargetPlatformContentScopeRefiner.kt` -> **100.0%** Exposure
- `analysis/analysis-api/testData/components/compilerFacility/compilation/codeFragments/capturing/localFunctionWithMultiFileClass.kt` -> **100.0%** Exposure
- `analysis/analysis-api/testData/components/compilerFacility/compilation/codeFragments/capturing/localFunctionsInNestedClass.kt` -> **100.0%** Exposure
- `analysis/analysis-api/testData/components/compilerFacility/compilation/defaultImpls.kt` -> **100.0%** Exposure
- `analysis/analysis-api/testData/components/compilerFacility/compilation/defaultImplsCLIOnly.kt` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `analysis/analysis-api-fe10/src/org/jetbrains/kotlin/analysis/api/descriptors/KaFe10Session.kt` -> **100.0%** Exposure
- `analysis/analysis-api-fe10/src/org/jetbrains/kotlin/analysis/api/descriptors/utils/InlineDelegatedPropertyAccessorsAnalyzer.kt` -> **100.0%** Exposure
- `analysis/analysis-api-fe10/src/org/jetbrains/kotlin/analysis/api/descriptors/utils/InlineFunctionAnalyzer.kt` -> **100.0%** Exposure
- `analysis/analysis-api-fir/src/org/jetbrains/kotlin/analysis/api/fir/components/compilation/CodeFragmentContextDeclarationCache.kt` -> **100.0%** Exposure
- `analysis/analysis-api-fir/src/org/jetbrains/kotlin/analysis/api/fir/components/inlineStackDataUtils.kt` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `analysis/analysis-api-fir/tests-gen/org/jetbrains/kotlin/analysis/api/fir/test/cases/generated/cases/components/resolver/FirIdeNormalAnalysisSourceModuleResolveCallTestGenerated.java` -> **976** Orphaned Functions | **122** Duplicates
- `analysis/analysis-api-fir/tests-gen/org/jetbrains/kotlin/analysis/api/fir/test/cases/generated/cases/components/resolver/FirIdeNormalAnalysisSourceModuleResolveCandidatesTestGenerated.java` -> **976** Orphaned Functions | **122** Duplicates
- `analysis/analysis-api-fir/tests-gen/org/jetbrains/kotlin/analysis/api/fir/test/cases/generated/cases/components/resolver/FirIdeNormalAnalysisSourceModuleResolveReferenceTestGenerated.java` -> **976** Orphaned Functions | **122** Duplicates
- `analysis/analysis-api-fir/tests-gen/org/jetbrains/kotlin/analysis/api/fir/test/cases/generated/cases/components/resolver/FirIdeNormalAnalysisSourceModuleResolveSymbolTestGenerated.java` -> **976** Orphaned Functions | **122** Duplicates
- `analysis/low-level-api-fir/tests-gen/org/jetbrains/kotlin/analysis/low/level/api/fir/resolve/SourceResolveCandidatesFirTreeConsistencyTestGenerated.java` -> **975** Orphaned Functions | **122** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `libraries/scripting/dependencies-maven/test/kotlin/script/experimental/test/AetherResolveSessionTest.kt` -> **96.1253%** Exposure
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/apple/SwiftPMImportPopularSwiftPMDependenciesTests.kt` -> **21.4523%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `61` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `185261` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `js/js.parser/src/org/jetbrains/kotlin/js/parser/antlr/generated/JavaScriptParser.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 11.263)
- **Top Global Matches:** file_cluster_5: 11.263, file_cluster_12: 11.94, file_cluster_7: 13.308
- **Magnitude:** 7458.42 | **LOC:** 11868 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **10**; blast radius 0.022; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (58.4%), Guard Balance (formerly Safety Score) (54.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `singleExpressionImpl` **(Many-Argument Workhorses)** (Impact: 198.8)
  * `importFromBlock` **(Compute Cores)** (Impact: 128.8)
  * `arrayElement` **(Compute Cores)** (Impact: 91.1)
  * `arrayItemList` **(I/O & Config Routines)** (Impact: 70.3)
  * `keyword` **(I/O & Config Routines)** (Impact: 69.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 257 instances
* *State Mutation (weighted view):* 849
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1906`, Structural Keywords (return/def/void/export) `structural_boundaries: 3139`, Calls & Signatures With Arguments `args: 1506`, Function Declarations `func_start: 1506`, Class / Struct Declarations `class_start: 167`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 536`, State Mutation `state_mutation: 335`, Duplicated Logic `duplicate_logic: 483`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 1678`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 678`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 110`, Resource Cleanup (close/free/dispose) `cleanup: 99`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.022
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 4):` java.util.ArrayList, java.util.Iterator, java.util.List, org.antlr.v4.runtime.*, org.antlr.v4.runtime.atn.*, org.antlr.v4.runtime.dfa.DFA, org.antlr.v4.runtime.misc.*, org.antlr.v4.runtime.tree.*...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `kotlin-native/runtime/src/libbacktrace/c/elf.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.692)
- **Top Global Matches:** file_cluster_6: 6.692, file_cluster_4: 8.567, file_cluster_16: 15.533
- **Magnitude:** 4586.82 | **LOC:** 4920 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `elf_add` **(Many-Argument Workhorses)** (Impact: 716.5)
    * *Intent:* base_address is determined. */
  * `elf_uncompress_lzma_block` **(Many-Argument Workhorses)** (Impact: 308.6)
    * *Intent:* decompression. */
  * `elf_zlib_inflate` **(Many-Argument Workhorses)** (Impact: 296.7)
    * *Intent:* /* Inflate a zlib stream from PIN/SIN to POUT/SOUT. Return 1 on success, 0 on some error parsing the...
  * `elf_zlib_inflate_table` **(Many-Argument Workhorses)** (Impact: 100.4)
    * *Intent:* Returns 1 on success, 0 on error. */
  * `elf_uncompress_lzma` **(Many-Argument Workhorses)** (Impact: 76.4)
    * *Intent:* will carry on in that case. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 781 instances
* *State Mutation (weighted view):* 2480
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 531`, Structural Keywords (return/def/void/export) `structural_boundaries: 363`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 54`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 918`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 11`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 114`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 9):` backtrace.h, config.h, errno.h, internal.h, link.h, stdio.h, stdlib.h, string.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `libraries/stdlib/common/src/generated/_UArrays.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.427)
- **Top Global Matches:** file_cluster_0: 8.427, file_cluster_13: 8.886, file_cluster_16: 9.027
- **Magnitude:** 4500.54 | **LOC:** 11751 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.0%), Complexity Load (formerly Cognitive Load) (27.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `take` **(Defensive Guards)** (Impact: 9.3)
    * *Intent:* /** * Returns a list containing first [n] elements. * * */
  * `take` **(Defensive Guards)** (Impact: 9.3)
    * *Intent:* /** * Returns a list containing first [n] elements. * * */
  * `take` **(Defensive Guards)** (Impact: 9.3)
    * *Intent:* /** * Returns a list containing first [n] elements. * * */
  * `take` **(Defensive Guards)** (Impact: 9.3)
    * *Intent:* /** * Returns a list containing first [n] elements. * * */
  * `maxBy` **(Stateful Encapsulated Methods)** (Impact: 8.1)
    * *Intent:* /** * Returns the first element yielding the largest value of the given [selector] function. * * If ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 388 instances
* *State Mutation (weighted view):* 1164
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 868`, Structural Keywords (return/def/void/export) `structural_boundaries: 1657`, Calls & Signatures With Arguments `args: 712`, Function Declarations `func_start: 688`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 52`, State Mutation `state_mutation: 388`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 704`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 704`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 5):` kotlin.contracts.*, kotlin.random.*, kotlin.ranges.contains, kotlin.ranges.reversed
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `kotlin-native/runtime/src/libbacktrace/c/dwarf.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.645)
- **Top Global Matches:** file_cluster_6: 6.645, file_cluster_8: 11.724, file_cluster_4: 13.733
- **Magnitude:** 3841.7 | **LOC:** 4416 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 0.029; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.1%), Guard Balance (formerly Safety Score) (73.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read_attribute` **(Many-Argument Workhorses)** (Impact: 244.7)
    * *Intent:* *IS_VALID to 1. We don't try to store the value of other attribute forms, because we don't care abou...
  * `read_function_entry` **(Many-Argument Workhorses)** (Impact: 211.9)
    * *Intent:* /* Read one entry plus all its children. Add function addresses to VEC. Returns 1 on success, 0 on e...
  * `find_address_ranges` **(Many-Argument Workhorses)** (Impact: 152.6)
    * *Intent:* read, 0 if there is some error. */
  * `dwarf_lookup_pc` **(Many-Argument Workhorses)** (Impact: 123.3)
    * *Intent:* 0 if not. */
  * `add_ranges_from_rnglists` **(Many-Argument Workhorses)** (Impact: 109.5)
    * *Intent:* /* Call ADD_RANGE for each range read from .debug_rnglists, as used in DWARF version 5. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 549 instances
* *State Mutation (weighted view):* 1738
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 573`, Structural Keywords (return/def/void/export) `structural_boundaries: 812`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 159`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 640`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 150`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 7):` backtrace.h, config.h, errno.h, filenames.h, internal.h, stdlib.h, string.h, types.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `compiler/tests-spec/tests/org/jetbrains/kotlin/spec/checkers/DiagnosticsTestSpecGenerated.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.613)
- **Top Global Matches:** file_cluster_13: 7.613, file_cluster_11: 8.705, file_cluster_16: 9.68
- **Magnitude:** 3323.36 | **LOC:** 8140 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **8**; blast radius 0.012; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (37.2%), Connectivity (formerly Api Exposure) (12.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runTest` **(Encapsulated Accessors)** (Impact: 1.6)
  * `runTest` **(Encapsulated Accessors)** (Impact: 1.6)
  * `runTest` **(Encapsulated Accessors)** (Impact: 1.6)
  * `runTest` **(Encapsulated Accessors)** (Impact: 1.6)
  * `runTest` **(Encapsulated Accessors)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2915`, Calls & Signatures With Arguments `args: 1398`, Function Declarations `func_start: 1398`, Class / Struct Declarations `class_start: 377`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Duplicated Logic `duplicate_logic: 377`, Unreferenced Definitions `unreferenced_by_name: 158`
* *Architecture:* Public / Exported Surface `api: 1398`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 1776`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.012
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 4):` com.intellij.testFramework.TestDataPath, java.io.File, java.util.regex.Pattern, org.jetbrains.kotlin.test.JUnit3RunnerWithInners, org.jetbrains.kotlin.test.KotlinTestUtils, org.jetbrains.kotlin.test.TestMetadata, org.jetbrains.kotlin.test.util.KtTestUtil, org.junit.runner.RunWith
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `compiler/fir/raw-fir/psi2fir/src/org/jetbrains/kotlin/fir/builder/PsiRawFirBuilder.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.207)
- **Top Global Matches:** file_cluster_4: 8.207, file_cluster_12: 8.798, file_cluster_16: 10.257
- **Magnitude:** 2864.5 | **LOC:** 3963 | **CtrlFlow:** 13.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **54**; blast radius 0.015; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.3%)
- **Documentation Coverage:** 97.6271% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visitNamedFunction` **(Many-Argument Workhorses)** (Impact: 67.6)
  * `extractSuperTypeListEntriesTo` **(Many-Argument Workhorses)** (Impact: 66.3)
  * `toFirPropertyAccessor` **(Many-Argument Workhorses)** (Impact: 65.0)
  * `toFirConstructor` **(Many-Argument Workhorses)** (Impact: 57.2)
    * *Intent:* /** */
  * `toFirProperty` **(Many-Argument Workhorses)** (Impact: 49.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 293 instances
* *State Mutation (weighted view):* 1433
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 388`, Structural Keywords (return/def/void/export) `structural_boundaries: 324`, Calls & Signatures With Arguments `args: 192`, Function Declarations `func_start: 136`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 55`, State Mutation `state_mutation: 847`, TODO / Stub Markers `planned_debt: 9`
* *Architecture:* Public / Exported Surface `api: 52`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 54`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 204`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 50):` com.intellij.extapi.psi.StubBasedPsiElementBase, com.intellij.psi.PsiElement, com.intellij.psi.PsiErrorElement, com.intellij.psi.tree.IElementType, com.intellij.psi.util.childrenOfType, com.intellij.util.AstLoadingFilter, org.jetbrains.kotlin.*, org.jetbrains.kotlin.builtins.StandardNames...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `analysis/analysis-api-fir/tests-gen/org/jetbrains/kotlin/analysis/api/fir/test/cases/generated/cases/components/resolver/FirIdeNormalAnalysisSourceModuleResolveCallTestGenerated.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.431)
- **Top Global Matches:** file_cluster_13: 7.431, file_cluster_12: 9.05, file_cluster_2: 10.105
- **Magnitude:** 2776.4 | **LOC:** 7341 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (33.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.9%), Connectivity (formerly Api Exposure) (15.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.9%)
- **Documentation Coverage:** 99.9161% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getConfigurator` **(Annotated & Test Methods)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1366`, Calls & Signatures With Arguments `args: 1192`, Function Declarations `func_start: 1192`, Class / Struct Declarations `class_start: 77`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 78`, Duplicated Logic `duplicate_logic: 122`, Unreferenced Definitions `unreferenced_by_name: 976`
* *Architecture:* Public / Exported Surface `api: 1192`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 2382`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 13):` com.intellij.testFramework.TestDataPath, java.io.File, java.util.regex.Pattern, org.jetbrains.annotations.NotNull, org.jetbrains.kotlin.analysis.api.fir.test.configurators.AnalysisApiFirTestConfiguratorFactory, org.jetbrains.kotlin.analysis.api.impl.base.test.cases.components.resolver.AbstractResolveCallTest, org.jetbrains.kotlin.analysis.test.framework.services.TargetPlatformEnum, org.jetbrains.kotlin.analysis.test.framework.test.configurators.AnalysisApiMode...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `analysis/analysis-api-fir/tests-gen/org/jetbrains/kotlin/analysis/api/fir/test/cases/generated/cases/components/resolver/FirIdeNormalAnalysisSourceModuleResolveCandidatesTestGenerated.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.431)
- **Top Global Matches:** file_cluster_13: 7.431, file_cluster_12: 9.05, file_cluster_2: 10.105
- **Magnitude:** 2776.4 | **LOC:** 7341 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (33.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.9%), Connectivity (formerly Api Exposure) (15.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.9%)
- **Documentation Coverage:** 99.9161% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getConfigurator` **(Annotated & Test Methods)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1366`, Calls & Signatures With Arguments `args: 1192`, Function Declarations `func_start: 1192`, Class / Struct Declarations `class_start: 77`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 78`, Duplicated Logic `duplicate_logic: 122`, Unreferenced Definitions `unreferenced_by_name: 976`
* *Architecture:* Public / Exported Surface `api: 1192`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 2382`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 13):` com.intellij.testFramework.TestDataPath, java.io.File, java.util.regex.Pattern, org.jetbrains.annotations.NotNull, org.jetbrains.kotlin.analysis.api.fir.test.configurators.AnalysisApiFirTestConfiguratorFactory, org.jetbrains.kotlin.analysis.api.impl.base.test.cases.components.resolver.AbstractResolveCandidatesTest, org.jetbrains.kotlin.analysis.test.framework.services.TargetPlatformEnum, org.jetbrains.kotlin.analysis.test.framework.test.configurators.AnalysisApiMode...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `analysis/analysis-api-fir/tests-gen/org/jetbrains/kotlin/analysis/api/fir/test/cases/generated/cases/components/resolver/FirIdeNormalAnalysisSourceModuleResolveReferenceTestGenerated.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.431)
- **Top Global Matches:** file_cluster_13: 7.431, file_cluster_12: 9.05, file_cluster_2: 10.105
- **Magnitude:** 2776.4 | **LOC:** 7341 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (33.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.9%), Connectivity (formerly Api Exposure) (15.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.9%)
- **Documentation Coverage:** 99.9161% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getConfigurator` **(Annotated & Test Methods)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1366`, Calls & Signatures With Arguments `args: 1192`, Function Declarations `func_start: 1192`, Class / Struct Declarations `class_start: 77`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 78`, Duplicated Logic `duplicate_logic: 122`, Unreferenced Definitions `unreferenced_by_name: 976`
* *Architecture:* Public / Exported Surface `api: 1192`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 2382`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 13):` com.intellij.testFramework.TestDataPath, java.io.File, java.util.regex.Pattern, org.jetbrains.annotations.NotNull, org.jetbrains.kotlin.analysis.api.fir.test.configurators.AnalysisApiFirTestConfiguratorFactory, org.jetbrains.kotlin.analysis.api.impl.base.test.cases.components.resolver.AbstractResolveReferenceTest, org.jetbrains.kotlin.analysis.test.framework.services.TargetPlatformEnum, org.jetbrains.kotlin.analysis.test.framework.test.configurators.AnalysisApiMode...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `analysis/analysis-api-fir/tests-gen/org/jetbrains/kotlin/analysis/api/fir/test/cases/generated/cases/components/resolver/FirIdeNormalAnalysisSourceModuleResolveSymbolTestGenerated.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.431)
- **Top Global Matches:** file_cluster_13: 7.431, file_cluster_12: 9.05, file_cluster_2: 10.105
- **Magnitude:** 2776.4 | **LOC:** 7341 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (33.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.9%), Connectivity (formerly Api Exposure) (15.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.9%)
- **Documentation Coverage:** 99.9161% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getConfigurator` **(Annotated & Test Methods)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1366`, Calls & Signatures With Arguments `args: 1192`, Function Declarations `func_start: 1192`, Class / Struct Declarations `class_start: 77`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 78`, Duplicated Logic `duplicate_logic: 122`, Unreferenced Definitions `unreferenced_by_name: 976`
* *Architecture:* Public / Exported Surface `api: 1192`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 2382`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 13):` com.intellij.testFramework.TestDataPath, java.io.File, java.util.regex.Pattern, org.jetbrains.annotations.NotNull, org.jetbrains.kotlin.analysis.api.fir.test.configurators.AnalysisApiFirTestConfiguratorFactory, org.jetbrains.kotlin.analysis.api.impl.base.test.cases.components.resolver.AbstractResolveSymbolTest, org.jetbrains.kotlin.analysis.test.framework.services.TargetPlatformEnum, org.jetbrains.kotlin.analysis.test.framework.test.configurators.AnalysisApiMode...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `analysis/low-level-api-fir/tests-gen/org/jetbrains/kotlin/analysis/low/level/api/fir/resolve/SourceResolveCandidatesFirTreeConsistencyTestGenerated.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.452)
- **Top Global Matches:** file_cluster_13: 7.452, file_cluster_12: 9.061, file_cluster_2: 10.116
- **Magnitude:** 2773.34 | **LOC:** 7317 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (33.2%), Connectivity (formerly Api Exposure) (15.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 99.958% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1354`, Calls & Signatures With Arguments `args: 1191`, Function Declarations `func_start: 1191`, Class / Struct Declarations `class_start: 77`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 78`, Duplicated Logic `duplicate_logic: 122`, Unreferenced Definitions `unreferenced_by_name: 975`
* *Architecture:* Public / Exported Surface `api: 1191`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 2382`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 9):` com.intellij.testFramework.TestDataPath, java.io.File, java.util.regex.Pattern, org.jetbrains.kotlin.test.TestMetadata, org.jetbrains.kotlin.test.util.KtTestUtil, org.junit.jupiter.api.Nested, org.junit.jupiter.api.Test
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `analysis/analysis-api-fe10/tests-gen/org/jetbrains/kotlin/analysis/api/fe10/test/cases/generated/cases/components/resolver/Fe10IdeNormalAnalysisSourceModuleResolveCallTestGenerated.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.419)
- **Top Global Matches:** file_cluster_13: 7.419, file_cluster_12: 9.052, file_cluster_2: 10.096
- **Magnitude:** 2757.56 | **LOC:** 7291 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (33.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.9%), Connectivity (formerly Api Exposure) (15.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.9%)
- **Documentation Coverage:** 99.9155% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getConfigurator` **(Annotated & Test Methods)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1356`, Calls & Signatures With Arguments `args: 1184`, Function Declarations `func_start: 1184`, Class / Struct Declarations `class_start: 76`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 77`, Duplicated Logic `duplicate_logic: 122`, Unreferenced Definitions `unreferenced_by_name: 969`
* *Architecture:* Public / Exported Surface `api: 1184`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 2366`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 13):` com.intellij.testFramework.TestDataPath, java.io.File, java.util.regex.Pattern, org.jetbrains.annotations.NotNull, org.jetbrains.kotlin.analysis.api.fe10.test.configurator.AnalysisApiFe10TestConfiguratorFactory, org.jetbrains.kotlin.analysis.api.impl.base.test.cases.components.resolver.AbstractResolveCallTest, org.jetbrains.kotlin.analysis.test.framework.services.TargetPlatformEnum, org.jetbrains.kotlin.analysis.test.framework.test.configurators.AnalysisApiMode...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `analysis/analysis-api-fe10/tests-gen/org/jetbrains/kotlin/analysis/api/fe10/test/cases/generated/cases/components/resolver/Fe10IdeNormalAnalysisSourceModuleResolveCandidatesTestGenerated.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.419)
- **Top Global Matches:** file_cluster_13: 7.419, file_cluster_12: 9.052, file_cluster_2: 10.096
- **Magnitude:** 2757.56 | **LOC:** 7291 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (33.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.9%), Connectivity (formerly Api Exposure) (15.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.9%)
- **Documentation Coverage:** 99.9155% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getConfigurator` **(Annotated & Test Methods)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1356`, Calls & Signatures With Arguments `args: 1184`, Function Declarations `func_start: 1184`, Class / Struct Declarations `class_start: 76`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 77`, Duplicated Logic `duplicate_logic: 122`, Unreferenced Definitions `unreferenced_by_name: 969`
* *Architecture:* Public / Exported Surface `api: 1184`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 2366`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 13):` com.intellij.testFramework.TestDataPath, java.io.File, java.util.regex.Pattern, org.jetbrains.annotations.NotNull, org.jetbrains.kotlin.analysis.api.fe10.test.configurator.AnalysisApiFe10TestConfiguratorFactory, org.jetbrains.kotlin.analysis.api.impl.base.test.cases.components.resolver.AbstractResolveCandidatesTest, org.jetbrains.kotlin.analysis.test.framework.services.TargetPlatformEnum, org.jetbrains.kotlin.analysis.test.framework.test.configurators.AnalysisApiMode...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `analysis/analysis-api-fe10/tests-gen/org/jetbrains/kotlin/analysis/api/fe10/test/cases/generated/cases/components/resolver/Fe10IdeNormalAnalysisSourceModuleResolveReferenceTestGenerated.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.419)
- **Top Global Matches:** file_cluster_13: 7.419, file_cluster_12: 9.052, file_cluster_2: 10.096
- **Magnitude:** 2757.56 | **LOC:** 7291 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (33.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.9%), Connectivity (formerly Api Exposure) (15.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.9%)
- **Documentation Coverage:** 99.9155% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getConfigurator` **(Annotated & Test Methods)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1356`, Calls & Signatures With Arguments `args: 1184`, Function Declarations `func_start: 1184`, Class / Struct Declarations `class_start: 76`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 77`, Duplicated Logic `duplicate_logic: 122`, Unreferenced Definitions `unreferenced_by_name: 969`
* *Architecture:* Public / Exported Surface `api: 1184`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 2366`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 13):` com.intellij.testFramework.TestDataPath, java.io.File, java.util.regex.Pattern, org.jetbrains.annotations.NotNull, org.jetbrains.kotlin.analysis.api.fe10.test.configurator.AnalysisApiFe10TestConfiguratorFactory, org.jetbrains.kotlin.analysis.api.impl.base.test.cases.components.resolver.AbstractResolveReferenceTest, org.jetbrains.kotlin.analysis.test.framework.services.TargetPlatformEnum, org.jetbrains.kotlin.analysis.test.framework.test.configurators.AnalysisApiMode...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `analysis/analysis-api-fe10/tests-gen/org/jetbrains/kotlin/analysis/api/fe10/test/cases/generated/cases/components/resolver/Fe10IdeNormalAnalysisSourceModuleResolveSymbolTestGenerated.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.419)
- **Top Global Matches:** file_cluster_13: 7.419, file_cluster_12: 9.052, file_cluster_2: 10.096
- **Magnitude:** 2757.56 | **LOC:** 7291 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (33.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.9%), Connectivity (formerly Api Exposure) (15.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.9%)
- **Documentation Coverage:** 99.9155% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getConfigurator` **(Annotated & Test Methods)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1356`, Calls & Signatures With Arguments `args: 1184`, Function Declarations `func_start: 1184`, Class / Struct Declarations `class_start: 76`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 77`, Duplicated Logic `duplicate_logic: 122`, Unreferenced Definitions `unreferenced_by_name: 969`
* *Architecture:* Public / Exported Surface `api: 1184`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 2366`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 13):` com.intellij.testFramework.TestDataPath, java.io.File, java.util.regex.Pattern, org.jetbrains.annotations.NotNull, org.jetbrains.kotlin.analysis.api.fe10.test.configurator.AnalysisApiFe10TestConfiguratorFactory, org.jetbrains.kotlin.analysis.api.impl.base.test.cases.components.resolver.AbstractResolveSymbolTest, org.jetbrains.kotlin.analysis.test.framework.services.TargetPlatformEnum, org.jetbrains.kotlin.analysis.test.framework.test.configurators.AnalysisApiMode...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `analysis/analysis-api-standalone/tests-gen/org/jetbrains/kotlin/analysis/api/standalone/fir/test/cases/generated/cases/components/resolver/FirStandaloneNormalAnalysisSourceModuleResolveCallTestGenerated.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.419)
- **Top Global Matches:** file_cluster_13: 7.419, file_cluster_12: 9.052, file_cluster_2: 10.096
- **Magnitude:** 2757.56 | **LOC:** 7291 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (33.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.9%), Connectivity (formerly Api Exposure) (15.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.9%)
- **Documentation Coverage:** 99.9155% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getConfigurator` **(Annotated & Test Methods)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1356`, Calls & Signatures With Arguments `args: 1184`, Function Declarations `func_start: 1184`, Class / Struct Declarations `class_start: 76`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 77`, Duplicated Logic `duplicate_logic: 122`, Unreferenced Definitions `unreferenced_by_name: 969`
* *Architecture:* Public / Exported Surface `api: 1184`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 2366`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 13):` com.intellij.testFramework.TestDataPath, java.io.File, java.util.regex.Pattern, org.jetbrains.annotations.NotNull, org.jetbrains.kotlin.analysis.api.impl.base.test.cases.components.resolver.AbstractResolveCallTest, org.jetbrains.kotlin.analysis.api.standalone.fir.test.configurators.AnalysisApiFirStandaloneModeTestConfiguratorFactory, org.jetbrains.kotlin.analysis.test.framework.services.TargetPlatformEnum, org.jetbrains.kotlin.analysis.test.framework.test.configurators.AnalysisApiMode...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `analysis/analysis-api-standalone/tests-gen/org/jetbrains/kotlin/analysis/api/standalone/fir/test/cases/generated/cases/components/resolver/FirStandaloneNormalAnalysisSourceModuleResolveCandidatesTestGenerated.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.419)
- **Top Global Matches:** file_cluster_13: 7.419, file_cluster_12: 9.052, file_cluster_2: 10.096
- **Magnitude:** 2757.56 | **LOC:** 7291 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (33.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.9%), Connectivity (formerly Api Exposure) (15.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.9%)
- **Documentation Coverage:** 99.9155% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getConfigurator` **(Annotated & Test Methods)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1356`, Calls & Signatures With Arguments `args: 1184`, Function Declarations `func_start: 1184`, Class / Struct Declarations `class_start: 76`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 77`, Duplicated Logic `duplicate_logic: 122`, Unreferenced Definitions `unreferenced_by_name: 969`
* *Architecture:* Public / Exported Surface `api: 1184`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 2366`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 13):` com.intellij.testFramework.TestDataPath, java.io.File, java.util.regex.Pattern, org.jetbrains.annotations.NotNull, org.jetbrains.kotlin.analysis.api.impl.base.test.cases.components.resolver.AbstractResolveCandidatesTest, org.jetbrains.kotlin.analysis.api.standalone.fir.test.configurators.AnalysisApiFirStandaloneModeTestConfiguratorFactory, org.jetbrains.kotlin.analysis.test.framework.services.TargetPlatformEnum, org.jetbrains.kotlin.analysis.test.framework.test.configurators.AnalysisApiMode...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `analysis/analysis-api-standalone/tests-gen/org/jetbrains/kotlin/analysis/api/standalone/fir/test/cases/generated/cases/components/resolver/FirStandaloneNormalAnalysisSourceModuleResolveReferenceTestGenerated.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.419)
- **Top Global Matches:** file_cluster_13: 7.419, file_cluster_12: 9.052, file_cluster_2: 10.096
- **Magnitude:** 2757.56 | **LOC:** 7291 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (33.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.9%), Connectivity (formerly Api Exposure) (15.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.9%)
- **Documentation Coverage:** 99.9155% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getConfigurator` **(Annotated & Test Methods)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1356`, Calls & Signatures With Arguments `args: 1184`, Function Declarations `func_start: 1184`, Class / Struct Declarations `class_start: 76`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 77`, Duplicated Logic `duplicate_logic: 122`, Unreferenced Definitions `unreferenced_by_name: 969`
* *Architecture:* Public / Exported Surface `api: 1184`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 2366`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 13):` com.intellij.testFramework.TestDataPath, java.io.File, java.util.regex.Pattern, org.jetbrains.annotations.NotNull, org.jetbrains.kotlin.analysis.api.impl.base.test.cases.components.resolver.AbstractResolveReferenceTest, org.jetbrains.kotlin.analysis.api.standalone.fir.test.configurators.AnalysisApiFirStandaloneModeTestConfiguratorFactory, org.jetbrains.kotlin.analysis.test.framework.services.TargetPlatformEnum, org.jetbrains.kotlin.analysis.test.framework.test.configurators.AnalysisApiMode...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `analysis/analysis-api-standalone/tests-gen/org/jetbrains/kotlin/analysis/api/standalone/fir/test/cases/generated/cases/components/resolver/FirStandaloneNormalAnalysisSourceModuleResolveSymbolTestGenerated.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.419)
- **Top Global Matches:** file_cluster_13: 7.419, file_cluster_12: 9.052, file_cluster_2: 10.096
- **Magnitude:** 2757.56 | **LOC:** 7291 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (33.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.9%), Connectivity (formerly Api Exposure) (15.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.9%)
- **Documentation Coverage:** 99.9155% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getConfigurator` **(Annotated & Test Methods)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1356`, Calls & Signatures With Arguments `args: 1184`, Function Declarations `func_start: 1184`, Class / Struct Declarations `class_start: 76`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 77`, Duplicated Logic `duplicate_logic: 122`, Unreferenced Definitions `unreferenced_by_name: 969`
* *Architecture:* Public / Exported Surface `api: 1184`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 2366`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 13):` com.intellij.testFramework.TestDataPath, java.io.File, java.util.regex.Pattern, org.jetbrains.annotations.NotNull, org.jetbrains.kotlin.analysis.api.impl.base.test.cases.components.resolver.AbstractResolveSymbolTest, org.jetbrains.kotlin.analysis.api.standalone.fir.test.configurators.AnalysisApiFirStandaloneModeTestConfiguratorFactory, org.jetbrains.kotlin.analysis.test.framework.services.TargetPlatformEnum, org.jetbrains.kotlin.analysis.test.framework.test.configurators.AnalysisApiMode...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `compiler/tests-gen/org/jetbrains/kotlin/jvm/compiler/LoadJavaTestGenerated.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.469)
- **Top Global Matches:** file_cluster_12: 8.469, file_cluster_13: 8.871, file_cluster_7: 9.42
- **Magnitude:** 2314.98 | **LOC:** 5317 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **79** in-repo importer(s); it depends on **8**; blast radius 0.055; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (40.9%), Connectivity (formerly Api Exposure) (14.6%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runTest` **(Encapsulated Accessors)** (Impact: 1.6)
  * `runTest` **(Encapsulated Accessors)** (Impact: 1.6)
  * `runTest` **(Encapsulated Accessors)** (Impact: 1.6)
  * `runTest` **(Encapsulated Accessors)** (Impact: 1.6)
  * `runTest` **(Encapsulated Accessors)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1411`, Calls & Signatures With Arguments `args: 998`, Function Declarations `func_start: 999`, Class / Struct Declarations `class_start: 101`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 101`, Duplicated Logic `duplicate_logic: 97`, Unreferenced Definitions `unreferenced_by_name: 523`
* *Architecture:* Public / Exported Surface `api: 1000`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 1099`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.055
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 4):` com.intellij.testFramework.TestDataPath, java.io.File, java.util.regex.Pattern, org.jetbrains.kotlin.test.JUnit3RunnerWithInners, org.jetbrains.kotlin.test.KotlinTestUtils, org.jetbrains.kotlin.test.TestMetadata, org.jetbrains.kotlin.test.util.KtTestUtil, org.junit.runner.RunWith
  * `Imported By (In-Degree: 79):` (Excluded from Brief to save tokens)

### `compiler/tests-gen/org/jetbrains/kotlin/jvm/compiler/javac/LoadJavaUsingJavacTestGenerated.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.469)
- **Top Global Matches:** file_cluster_12: 8.469, file_cluster_13: 8.871, file_cluster_7: 9.42
- **Magnitude:** 2314.98 | **LOC:** 5317 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (40.9%), Connectivity (formerly Api Exposure) (14.6%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runTest` **(Encapsulated Accessors)** (Impact: 1.6)
  * `runTest` **(Encapsulated Accessors)** (Impact: 1.6)
  * `runTest` **(Encapsulated Accessors)** (Impact: 1.6)
  * `runTest` **(Encapsulated Accessors)** (Impact: 1.6)
  * `runTest` **(Encapsulated Accessors)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1411`, Calls & Signatures With Arguments `args: 998`, Function Declarations `func_start: 999`, Class / Struct Declarations `class_start: 101`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 101`, Duplicated Logic `duplicate_logic: 97`, Unreferenced Definitions `unreferenced_by_name: 523`
* *Architecture:* Public / Exported Surface `api: 1000`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 1099`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 4):` com.intellij.testFramework.TestDataPath, java.io.File, java.util.regex.Pattern, org.jetbrains.kotlin.test.JUnit3RunnerWithInners, org.jetbrains.kotlin.test.KotlinTestUtils, org.jetbrains.kotlin.test.TestMetadata, org.jetbrains.kotlin.test.util.KtTestUtil, org.junit.runner.RunWith
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `plugins/compose/compiler-hosted/src/main/java/androidx/compose/compiler/plugins/kotlin/lower/ComposableFunctionBodyTransformer.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.269)
- **Top Global Matches:** file_cluster_4: 7.269, file_cluster_12: 8.243, file_cluster_16: 8.99
- **Magnitude:** 2270.9 | **LOC:** 5145 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **45**; blast radius 0.011; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (56.8%), Guard Balance (formerly Safety Score) (56.5%)
- **Documentation Coverage:** 98.8679% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `buildPreambleStatementsAndReturnIfSkippingPossible` **(Many-Argument Workhorses)** (Impact: 137.5)
  * `visitNonRestartableComposableFunction` **(Many-Argument Workhorses)** (Impact: 67.7)
    * *Intent:* // At a high level, without useNonSkippingGroupOptimization, a non-restartable composable // functio...
  * `visitWhen` **(Compute Cores)** (Impact: 54.7)
  * `visitComposableLambda` **(Many-Argument Workhorses)** (Impact: 54.6)
    * *Intent:* // Composable lambdas are always wrapped with a ComposableLambda class, which has its own // group i...
  * `visitRestartableComposableFunction` **(Many-Argument Workhorses)** (Impact: 51.6)
    * *Intent:* // Most composable function declarations will be restartable. At a high level, this means // that fo...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 169 instances
* *State Mutation (weighted view):* 680
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 453`, Structural Keywords (return/def/void/export) `structural_boundaries: 461`, Calls & Signatures With Arguments `args: 269`, Function Declarations `func_start: 207`, Class / Struct Declarations `class_start: 31`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 46`, State Mutation `state_mutation: 342`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 9`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 45`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 151`, Documentation Blocks `doc: 20`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.011
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 37):` androidx.compose.compiler.plugins.kotlin.*, androidx.compose.compiler.plugins.kotlin.analysis.*, kotlin.math.abs, kotlin.math.absoluteValue, kotlin.math.ceil, kotlin.math.min, org.jetbrains.kotlin.backend.common.FileLoweringPass, org.jetbrains.kotlin.backend.common.extensions.IrPluginContext...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `analysis/analysis-api-fir/tests-gen/org/jetbrains/kotlin/analysis/api/fir/test/cases/generated/cases/components/resolver/FirIdeNormalAnalysisLibrarySourceModuleResolveCallTestGenerated.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.414)
- **Top Global Matches:** file_cluster_13: 7.414, file_cluster_12: 8.997, file_cluster_2: 10.099
- **Magnitude:** 2257.78 | **LOC:** 5977 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (33.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.9%), Connectivity (formerly Api Exposure) (14.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.9%)
- **Documentation Coverage:** 99.8968% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getConfigurator` **(Annotated & Test Methods)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1117`, Calls & Signatures With Arguments `args: 969`, Function Declarations `func_start: 969`, Class / Struct Declarations `class_start: 64`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 65`, Duplicated Logic `duplicate_logic: 80`, Unreferenced Definitions `unreferenced_by_name: 816`
* *Architecture:* Public / Exported Surface `api: 969`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 1936`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 13):` com.intellij.testFramework.TestDataPath, java.io.File, java.util.regex.Pattern, org.jetbrains.annotations.NotNull, org.jetbrains.kotlin.analysis.api.fir.test.configurators.AnalysisApiFirTestConfiguratorFactory, org.jetbrains.kotlin.analysis.api.impl.base.test.cases.components.resolver.AbstractResolveCallTest, org.jetbrains.kotlin.analysis.test.framework.services.TargetPlatformEnum, org.jetbrains.kotlin.analysis.test.framework.test.configurators.AnalysisApiMode...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `analysis/analysis-api-fir/tests-gen/org/jetbrains/kotlin/analysis/api/fir/test/cases/generated/cases/components/resolver/FirIdeNormalAnalysisLibrarySourceModuleResolveCandidatesTestGenerated.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.414)
- **Top Global Matches:** file_cluster_13: 7.414, file_cluster_12: 8.997, file_cluster_2: 10.099
- **Magnitude:** 2257.78 | **LOC:** 5977 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (33.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.9%), Connectivity (formerly Api Exposure) (14.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.9%)
- **Documentation Coverage:** 99.8968% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getConfigurator` **(Annotated & Test Methods)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1117`, Calls & Signatures With Arguments `args: 969`, Function Declarations `func_start: 969`, Class / Struct Declarations `class_start: 64`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 65`, Duplicated Logic `duplicate_logic: 80`, Unreferenced Definitions `unreferenced_by_name: 816`
* *Architecture:* Public / Exported Surface `api: 969`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 1936`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 13):` com.intellij.testFramework.TestDataPath, java.io.File, java.util.regex.Pattern, org.jetbrains.annotations.NotNull, org.jetbrains.kotlin.analysis.api.fir.test.configurators.AnalysisApiFirTestConfiguratorFactory, org.jetbrains.kotlin.analysis.api.impl.base.test.cases.components.resolver.AbstractResolveCandidatesTest, org.jetbrains.kotlin.analysis.test.framework.services.TargetPlatformEnum, org.jetbrains.kotlin.analysis.test.framework.test.configurators.AnalysisApiMode...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `analysis/analysis-api-fir/tests-gen/org/jetbrains/kotlin/analysis/api/fir/test/cases/generated/cases/components/resolver/FirIdeNormalAnalysisLibrarySourceModuleResolveReferenceTestGenerated.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.414)
- **Top Global Matches:** file_cluster_13: 7.414, file_cluster_12: 8.997, file_cluster_2: 10.099
- **Magnitude:** 2257.78 | **LOC:** 5977 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (33.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.9%), Connectivity (formerly Api Exposure) (14.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.9%)
- **Documentation Coverage:** 99.8968% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getConfigurator` **(Annotated & Test Methods)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
  * `run` **(Encapsulated Accessors)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1117`, Calls & Signatures With Arguments `args: 969`, Function Declarations `func_start: 969`, Class / Struct Declarations `class_start: 64`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 65`, Duplicated Logic `duplicate_logic: 80`, Unreferenced Definitions `unreferenced_by_name: 816`
* *Architecture:* Public / Exported Surface `api: 969`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 1936`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 13):` com.intellij.testFramework.TestDataPath, java.io.File, java.util.regex.Pattern, org.jetbrains.annotations.NotNull, org.jetbrains.kotlin.analysis.api.fir.test.configurators.AnalysisApiFirTestConfiguratorFactory, org.jetbrains.kotlin.analysis.api.impl.base.test.cases.components.resolver.AbstractResolveReferenceTest, org.jetbrains.kotlin.analysis.test.framework.services.TargetPlatformEnum, org.jetbrains.kotlin.analysis.test.framework.test.configurators.AnalysisApiMode...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `compiler/tests-common-new/testFixtures/org/jetbrains/kotlin/test/runners/AbstractDirectivesValidatorTest.kt` (KOTLIN) | Magnitude: 19.16 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Imports & Includes (import: 16), Calls & Signatures With Arguments (args: 7)
- `kotlin-native/Interop/StubGenerator/src/org/jetbrains/kotlin/native/interop/gen/defFileDependencies.kt` (KOTLIN) | Magnitude: 69.08 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 133), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Closures & Lambdas (closures: 28), Variable Declarations (core_var_decl: 25)
- `plugins/scripting/scripting-compiler/src/org/jetbrains/kotlin/scripting/compiler/plugin/repl/configuration/IdeReplConfiguration.kt` (KOTLIN) | Magnitude: 14.46 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Imports & Includes (import: 8), State Mutation (state_mutation: 6)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/internal/UnsupportedKotlinLanguageVersionsMetadata.kt` (KOTLIN) | Magnitude: 0.02 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Private Scope (private/static/_name) (encapsulation: 4), Public / Exported Surface (api: 3)
- `plugins/kotlin-dataframe/kotlin-dataframe.k2/src/org/jetbrains/kotlinx/dataframe/plugin/impl/api/merge.kt` (KOTLIN) | Magnitude: 19.9 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Calls & Signatures With Arguments (args: 6), Function Declarations (func_start: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `compiler/testData/codegen/boxJvm/classDelegation/delegationToJavaImplementation.kt` (KOTLIN) | Magnitude: 0.0 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Class / Struct Declarations (class_start: 4), Closures & Lambdas (closures: 4)
- `compiler/testData/diagnostics/testsWithStdLib/contracts/smartcasts/operatorsTests/orOperator.fir.kt` (KOTLIN) | Magnitude: 0.03 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Branches & Conditionals (branch: 8), Calls & Signatures With Arguments (args: 8)
- `compiler/testData/diagnostics/testsWithStdLib/contracts/smartcasts/operatorsTests/orOperator.kt` (KOTLIN) | Magnitude: 0.03 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Branches & Conditionals (branch: 8), Calls & Signatures With Arguments (args: 8)
- `libraries/stdlib/samples/test/samples/generated/issorted/IsSortedUByteArraySamples.kt` (KOTLIN) | Magnitude: 12.8 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Test Assertions (test: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Closures & Lambdas (closures: 8)
- `libraries/stdlib/samples/test/samples/generated/issorted/IsSortedUShortArraySamples.kt` (KOTLIN) | Magnitude: 12.8 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Test Assertions (test: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Closures & Lambdas (closures: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `compiler/testData/diagnostics/tests/smartCasts/smartcastToInvisibleType_kotlin.fir.kt` (KOTLIN) | Magnitude: 0.01 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 11), Calls & Signatures With Arguments (args: 5), Function Declarations (func_start: 5)
- `js/js.translator/testData/box/inlineStdlib/thisInExtension.kt` (KOTLIN) | Magnitude: 0.01 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `js/js.translator/testData/box/nestedTypes/inheritanceFromNestedBuiltIn.kt` (KOTLIN) | Magnitude: 0.0 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Dependency Injection (dependency_injection: 2), Variable Declarations (core_var_decl: 2)
- `compiler/testData/codegen/boxJvm/javaVisibility/package/inheritedPackageStaticFunction.kt` (KOTLIN) | Magnitude: 0.0 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Class / Struct Declarations (class_start: 2), Closures & Lambdas (closures: 2), Imports & Includes (import: 2)
- `compiler/testData/codegen/boxWasmJsInterop/vararg.js` (JAVASCRIPT) | Magnitude: 0.05 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 17), State Mutation (state_mutation: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `core/descriptors.jvm/src/org/jetbrains/kotlin/load/kotlin/DeserializedDescriptorResolver.kt` (KOTLIN) | Magnitude: 41.28 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 92), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Variable Declarations (core_var_decl: 22), Imports & Includes (import: 14)
- `compiler/testData/diagnostics/testsWithStdLib/contracts/propertyAccessors/callsInPlace.kt` (KOTLIN) | Magnitude: 0.01 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Closures & Lambdas (closures: 6), Decorators, Annotations & Attributes (decorators: 5)
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/regressionTests/KotlinJvmFunctionalTest.kt` (KOTLIN) | Magnitude: 0.01 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 7), Decorators, Annotations & Attributes (decorators: 5)
- `core/compiler.common.jvm/src/org/jetbrains/kotlin/load/java/JvmAbi.kt` (KOTLIN) | Magnitude: 34.06 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Variable Declarations (core_var_decl: 24), UPPER_CASE Names (design_upper_case: 23)
- `compiler/incremental-compilation-impl/tests/org/jetbrains/kotlin/incremental/BuildLogParserParametrizedTest.kt` (KOTLIN) | Magnitude: 8.84 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Variable Declarations (core_var_decl: 11), File & Network I/O (io: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `compiler/psi/parser/src/org/jetbrains/kotlin/parsing/SemanticWhitespaceAwarePsiBuilder.java` (JAVA) | Magnitude: 10.5 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Space Indentation (indent_spaces: 9), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 8)
- `analysis/analysis-api/src/org/jetbrains/kotlin/analysis/api/renderer/base/contextReceivers/KaContextReceiversRendererForSource.kt` (KOTLIN) | Magnitude: 19.22 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Space Indentation (indent_spaces: 4), Imports & Includes (import: 3), Variable Declarations (core_var_decl: 3)
- `compiler/tests-common-new/testFixtures/org/jetbrains/kotlin/test/frontend/fir/handlers/FirInferenceLogsHandler.kt` (KOTLIN) | Magnitude: 31.6 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 65), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Imports & Includes (import: 21), Branches & Conditionals (branch: 12)
- `analysis/analysis-api/src/org/jetbrains/kotlin/analysis/api/renderer/declarations/renderers/callables/KaScriptSymbolRenderer.kt` (KOTLIN) | Magnitude: 8.66 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 6), Public / Exported Surface (api: 3)
- `jps/jps-plugin/testData/comparison/jvmOnly/packageFacadeMultifileClassChanged/new2.kt` (KOTLIN) | Magnitude: 0.0 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Private Scope (private/static/_name) (encapsulation: 4), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `compiler/testData/loadJava/compiledKotlin/prop/ExtVarIntTInClass.kt` (KOTLIN) | Magnitude: 0.01 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Error Exits (raise/throw/abort) (panics_and_aborts: 2), Class / Struct Declarations (class_start: 1)
- `compiler/testData/loadJava/compiledKotlin/prop/ExtVarIntTQInClass.kt` (KOTLIN) | Magnitude: 0.01 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Error Exits (raise/throw/abort) (panics_and_aborts: 2), Class / Struct Declarations (class_start: 1)
- `compiler/testData/loadJava/compiledKotlin/prop/ExtVarTIntInClass.kt` (KOTLIN) | Magnitude: 0.01 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Error Exits (raise/throw/abort) (panics_and_aborts: 2), Class / Struct Declarations (class_start: 1)
- `compiler/testData/loadJava/compiledKotlin/prop/ExtVarTQIntInClass.kt` (KOTLIN) | Magnitude: 0.01 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Error Exits (raise/throw/abort) (panics_and_aborts: 2), Class / Struct Declarations (class_start: 1)
- `compiler/testData/codegen/boxInline/defaultValues/lambdaInlining/differentInvokeSignature.kt` (KOTLIN) | Magnitude: 0.0 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2), Class / Struct Declarations (class_start: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `analysis/low-level-api-fir/src/org/jetbrains/kotlin/analysis/low/level/api/fir/transformers/LLFirLazyPhaseResolverByPhase.kt` (KOTLIN) | Magnitude: 14.9 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), State Mutation (state_mutation: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 2)
- `compiler/fir/analysis-tests/testFixtures/org/jetbrains/kotlin/test/runners/AbstractFirLoadCompiledJvmWithAnnotationsInMetadataKotlinTest.kt` (KOTLIN) | Magnitude: 14.6 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 26), Space Indentation (indent_spaces: 26), Imports & Includes (import: 17), Calls & Signatures With Arguments (args: 4)
- `compiler/testData/diagnostics/tests/smartCasts/loops/forLoopWithAssignment.fir.kt` (KOTLIN) | Magnitude: 0.2 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 244), Defensive Checks (assert/try/guards) (safety: 68), Branches & Conditionals (branch: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 36)
- `compiler/testData/diagnostics/tests/smartCasts/loops/forLoopWithAssignment.kt` (KOTLIN) | Magnitude: 0.2 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 244), Defensive Checks (assert/try/guards) (safety: 68), Branches & Conditionals (branch: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 36)
- `compiler/testData/diagnostics/tests/sealed/ExhaustiveWhenOnNullable.kt` (KOTLIN) | Magnitude: 0.0 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Class / Struct Declarations (class_start: 5), Global State (globals: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `analysis/analysis-api/testData/components/resolver/singleByPsi/withErrors/privateMember.kt` (KOTLIN) | Magnitude: 0.0 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2), Space Indentation (indent_spaces: 2)
- `compiler/light-classes/src/org/jetbrains/kotlin/asJava/classes/ultraLightUtils.kt` (KOTLIN) | Magnitude: 272.92 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 307), Structural Keywords (return/def/void/export) (structural_boundaries: 150), Variable Declarations (core_var_decl: 81), Branches & Conditionals (branch: 71)
- `plugins/compose/group-mapping/src/main/kotlin/androidx/compose/compiler/mapping/ComposeMapping.kt` (KOTLIN) | Magnitude: 70.5 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 102), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Branches & Conditionals (branch: 18), Variable Declarations (core_var_decl: 14)
- `native/native.tests/testFixtures/org/jetbrains/kotlin/konan/test/blackbox/support/util/Lipo.kt` (KOTLIN) | Magnitude: 19.74 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 16), Imports & Includes (import: 10)
- `compiler/frontend/src/org/jetbrains/kotlin/resolve/QualifiedExpressionResolver.kt` (KOTLIN) | Magnitude: 490.42 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 683), Structural Keywords (return/def/void/export) (structural_boundaries: 146), Variable Declarations (core_var_decl: 118), Branches & Conditionals (branch: 114)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `compiler/testData/codegen/box/classLiteral/bound/primitives.kt` (KOTLIN) | Magnitude: 0.0 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 19), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 16), Space Indentation (indent_spaces: 9), Test Assertions (test: 8)
- `compiler/fir/checkers/src/org/jetbrains/kotlin/fir/analysis/checkers/config/FirContextParametersLanguageVersionSettingsChecker.kt` (KOTLIN) | Magnitude: 4.6 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Imports & Includes (import: 6), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 3)
- `compiler/fir/checkers/src/org/jetbrains/kotlin/fir/analysis/checkers/FirRootIdePackageInCliDeprecations.kt` (KOTLIN) | Magnitude: 6.72 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 12), Imports & Includes (import: 9), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 5)
- `compiler/testData/diagnostics/tests/modifiers/const/ifConstVal.kt` (KOTLIN) | Magnitude: 0.02 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Branches & Conditionals (branch: 16), Variable Declarations (core_var_decl: 10), Global State (globals: 9), Immutability (const/readonly/final) (immutability_locks: 9)
- `plugins/plugin-sandbox/src/org/jetbrains/kotlin/plugin/sandbox/fir/checkers/DummyNameChecker.kt` (KOTLIN) | Magnitude: 4.42 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 7), Imports & Includes (import: 6), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `analysis/low-level-api-fir/testData/lazyAnnotations/annotations/jvmName_getter_property.kt` (KOTLIN) | Magnitude: 0.01 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2), Decorators, Annotations & Attributes (decorators: 1), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 1), Dependency Injection (dependency_injection: 1)
- `analysis/low-level-api-fir/testData/lazyAnnotations/classIds/jvmName_getter_property.kt` (KOTLIN) | Magnitude: 0.01 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2), Decorators, Annotations & Attributes (decorators: 1), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 1), Dependency Injection (dependency_injection: 1)
- `analysis/low-level-api-fir/testData/lazyAnnotations/contains/jvmName_getter_property.kt` (KOTLIN) | Magnitude: 0.01 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2), Decorators, Annotations & Attributes (decorators: 1), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 1), Dependency Injection (dependency_injection: 1)
- `analysis/low-level-api-fir/testData/lazyAnnotations/get/jvmName_getter_property.kt` (KOTLIN) | Magnitude: 0.01 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2), Decorators, Annotations & Attributes (decorators: 1), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 1), Dependency Injection (dependency_injection: 1)
- `compiler/testData/diagnostics/tests/secondaryConstructors/dataClasses.fir.kt` (KOTLIN) | Magnitude: 0.0 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 3), Class / Struct Declarations (class_start: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `js/js.translator/testData/box/native/valueClassInExternal.kt` (KOTLIN) | Magnitude: 0.06 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Branches & Conditionals (branch: 25), Function Declarations (func_start: 18)
- `plugins/compose/compiler-hosted/src/main/java/androidx/compose/compiler/plugins/kotlin/analysis/Stability.kt` (KOTLIN) | Magnitude: 294.5 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 406), Structural Keywords (return/def/void/export) (structural_boundaries: 102), Branches & Conditionals (branch: 79), Defensive Checks (assert/try/guards) (safety: 61)
- `compiler/fir/resolve/src/org/jetbrains/kotlin/fir/resolve/inference/ConstraintSystemCompleter.kt` (KOTLIN) | Magnitude: 244.92 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 395), Structural Keywords (return/def/void/export) (structural_boundaries: 93), Variable Declarations (core_var_decl: 58), Branches & Conditionals (branch: 54)
- `libraries/stdlib/native-wasm/src/kotlin/text/regex/MatchResultImpl.kt` (KOTLIN) | Magnitude: 130.66 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 129), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Variable Declarations (core_var_decl: 25), Calls & Signatures With Arguments (args: 21)
- `compiler/fir/entrypoint/src/org/jetbrains/kotlin/fir/pipeline/convertToIr.kt` (KOTLIN) | Magnitude: 162.44 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 412), Structural Keywords (return/def/void/export) (structural_boundaries: 105), Imports & Includes (import: 54), Variable Declarations (core_var_decl: 46)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `kotlin-native/backend.native/compiler/ir/backend.native/src/org/jetbrains/kotlin/backend/konan/driver/NativeCompilerDriver.kt` (KOTLIN) | Magnitude: 55.88 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 114), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Imports & Includes (import: 22), Closures & Lambdas (closures: 17)
- `compiler/frontend/src/org/jetbrains/kotlin/resolve/calls/tower/PSICallResolver.kt` (KOTLIN) | Magnitude: 345.66 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 670), Structural Keywords (return/def/void/export) (structural_boundaries: 146), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 114), Variable Declarations (core_var_decl: 109)
- `kotlin-native/runtime/src/main/kotlin/kotlin/native/concurrent/Internal.kt` (KOTLIN) | Magnitude: 70.74 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Decorators, Annotations & Attributes (decorators: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Private Scope (private/static/_name) (encapsulation: 28), Space Indentation (indent_spaces: 28)
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/LanguageSettingsTests.kt` (KOTLIN) | Magnitude: 0.04 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 263), Closures & Lambdas (closures: 44), Variable Declarations (core_var_decl: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 34)
- `compiler/testData/compileJavaAgainstKotlin/class/ImplementsListString.java` (JAVA) | Magnitude: 0.01 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Variable Declarations (core_var_decl: 2), snake_case Names (design_snake_case: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `compiler/backend/src/org/jetbrains/kotlin/codegen/optimization/temporaryVals/TemporaryVariablesEliminationTransformer.kt` (KOTLIN) | Magnitude: 295.2 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 344), Variable Declarations (core_var_decl: 77), Branches & Conditionals (branch: 75), camelCase Names (design_camel_case: 61)
- `compiler/fir/checkers/src/org/jetbrains/kotlin/fir/analysis/cfa/FirCallsEffectAnalyzer.kt` (KOTLIN) | Magnitude: 90.64 | Delta: **0.162** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 130), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Branches & Conditionals (branch: 33), Imports & Includes (import: 27)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `compiler/testData/codegen/box/boxingOptimization/kt46859.kt` (KOTLIN) | Magnitude: 0.01 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 7)
- `compiler/config.jvm/src/org/jetbrains/kotlin/platform/jvm/JvmPlatform.kt` (KOTLIN) | Magnitude: 12.72 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 11), PascalCase Names (design_pascal_case: 10)
- `compiler/testData/codegen/boxJvm/reflection/supertypes/functionSupertype.kt` (KOTLIN) | Magnitude: 0.02 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 46), Space Indentation (indent_spaces: 29), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 24), Calls & Signatures With Arguments (args: 14)
- `compiler/testData/codegen/boxJvm/reflection/mapping/constructor.kt` (KOTLIN) | Magnitude: 0.01 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Defensive Checks (assert/try/guards) (safety: 5), Class / Struct Declarations (class_start: 4)
- `libraries/stdlib/js/src/kotlin/wasmJs/JsException.kt` (KOTLIN) | Magnitude: 16.68 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Decorators, Annotations & Attributes (decorators: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Public / Exported Surface (api: 2), Documentation Blocks (doc: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `compiler/frontend/src/org/jetbrains/kotlin/resolve/checkers/VolatileAnnotationChecker.kt` (KOTLIN) | Magnitude: 17.48 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Imports & Includes (import: 8), Variable Declarations (core_var_decl: 6)
- `analysis/analysis-api-impl-base/src/org/jetbrains/kotlin/analysis/api/impl/base/references/KaBaseSimpleNameReference.kt` (KOTLIN) | Magnitude: 27.82 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Branches & Conditionals (branch: 16), Defensive Checks (assert/try/guards) (safety: 16)
- `compiler/testData/codegen/boxInline/argumentOrder/captured.kt` (KOTLIN) | Magnitude: 0.06 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), State Mutation (state_mutation: 18), Variable Declarations (core_var_decl: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 10)
- `kotlin-native/backend.native/compiler/ir/backend.native/src/org/jetbrains/kotlin/backend/konan/serialization/ModuleDeserializerProvider.kt` (KOTLIN) | Magnitude: 17.92 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Imports & Includes (import: 9), Short-Circuit Boolean Operators (short_circuit: 6)
- `libraries/tools/kotlin-maven-plugin-test/src/test/kotlin/org/jetbrains/kotlin/maven/test/jdk/OsxJavaHomeProvider.kt` (KOTLIN) | Magnitude: 0.02 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 10), Branches & Conditionals (branch: 7)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `compiler/build-tools/kotlin-build-tools-api/src/main/kotlin/org/jetbrains/kotlin/buildtools/api/internal/wrappers/KotlinWrapperPre2_4_0.kt` -> Churn: **100.0%** | Cog Load: 22.3921% | Debt: 96.257%
- `native/swift/swift-export-standalone-integration-tests/coroutines/testData/generation/coroutines/golden_result/main/main.kt` -> Churn: **88.56%** | Cog Load: 16.8888% | Debt: 95.4162%
- `native/swift/swift-export-standalone-integration-tests/coroutines/testData/generation/coroutines/golden_result/KotlinxCoroutinesCore/KotlinxCoroutinesCore.kt` -> Churn: **81.55%** | Cog Load: 46.1248% | Debt: 99.3683%
- `compiler/build-tools/kotlin-build-tools-api/gen/org/jetbrains/kotlin/buildtools/api/arguments/JvmCompilerArguments.kt` -> Churn: **73.25%** | Cog Load: 0.0% | Debt: 64.0359%
- `compiler/build-tools/kotlin-build-tools-compat/gen/org/jetbrains/kotlin/buildtools/internal/compat/arguments/CommonCompilerArgumentsImpl.kt` -> Churn: **73.25%** | Cog Load: 100.0% | Debt: 12.9704%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `analysis/analysis-api-fir/tests-gen/org/jetbrains/kotlin/analysis/api/fir/test/cases/generated/cases/components/resolver/FirIdeNormalAnalysisSourceModuleResolveCallTestGenerated.java` -> **Oleg Makeev** (100.0% isolated ownership) | Magnitude: 2776.4
- `analysis/analysis-api-fir/tests-gen/org/jetbrains/kotlin/analysis/api/fir/test/cases/generated/cases/components/resolver/FirIdeNormalAnalysisSourceModuleResolveCandidatesTestGenerated.java` -> **Oleg Makeev** (100.0% isolated ownership) | Magnitude: 2776.4
- `analysis/analysis-api-fir/tests-gen/org/jetbrains/kotlin/analysis/api/fir/test/cases/generated/cases/components/resolver/FirIdeNormalAnalysisSourceModuleResolveReferenceTestGenerated.java` -> **Oleg Makeev** (100.0% isolated ownership) | Magnitude: 2776.4
- `analysis/analysis-api-fir/tests-gen/org/jetbrains/kotlin/analysis/api/fir/test/cases/generated/cases/components/resolver/FirIdeNormalAnalysisSourceModuleResolveSymbolTestGenerated.java` -> **Oleg Makeev** (100.0% isolated ownership) | Magnitude: 2776.4
- `analysis/analysis-api-fe10/tests-gen/org/jetbrains/kotlin/analysis/api/fe10/test/cases/generated/cases/components/resolver/Fe10IdeNormalAnalysisSourceModuleResolveCallTestGenerated.java` -> **Oleg Makeev** (100.0% isolated ownership) | Magnitude: 2757.56

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `compiler/util-io/src/org/jetbrains/kotlin/konan/file/File.kt` -> **Severity: 578.4** (Blast Radius: 5.784 * Doc Risk: 100.0%)
- `compiler/testData/codegen/box/evaluate/intrinsicConst/kCallableName.kt` -> **Severity: 418.3** (Blast Radius: 4.183 * Doc Risk: 100.0%)
- `core/compiler.common/src/org/jetbrains/kotlin/name/Name.java` -> **Severity: 395.3** (Blast Radius: 3.953 * Doc Risk: 100.0%)
- `core/compiler.common/src/org/jetbrains/kotlin/name/FqName.kt` -> **Severity: 342.5** (Blast Radius: 3.425 * Doc Risk: 100.0%)
- `analysis/stubs/testData/builtins/stubs/kotlin.kotlin_builtins.decompiled.text.kt` -> **Severity: 311.2** (Blast Radius: 3.112 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 9180 literal sites + 379 sites through wrappers = 9559
- **`memory_alloc`:** 3584 literal sites + 53 sites through wrappers = 3637
- **`panics_and_aborts`:** 21660 literal sites + 3118 sites through wrappers = 24778

- `errorWithAttachment` (function, panics_and_aborts, primitive): 164 call sites in 103 files -- `compiler/util/src/org/jetbrains/kotlin/utils/exceptions/ExceptionAttachmentBuilder.kt`
- `irError` (function, panics_and_aborts, primitive): 41 call sites in 24 files -- `compiler/ir/ir.tree/src/org/jetbrains/kotlin/ir/util/IrExceptionUtils.kt`
- `shouldNotBeCalled` (function, panics_and_aborts, primitive): 39 call sites in 1 files -- `compiler/javac-wrapper/src/org/jetbrains/kotlin/javac/resolve/KotlinClassifiersCache.kt`
- `numberFormatError` (function, panics_and_aborts, primitive): 32 call sites in 4 files -- `libraries/stdlib/src/kotlin/text/StringNumberConversions.kt`
- `throwSomeJsException` (function, panics_and_aborts, primitive): 31 call sites in 1 files -- `compiler/testData/codegen/boxWasmJsInterop/jsException.kt`
- `throwSomeJsException` (function, panics_and_aborts, primitive): 31 call sites in 1 files -- `compiler/testData/codegen/boxWasmJsInterop/jsExceptionNewProposal.kt`
- `throwSomeJsException` (function, panics_and_aborts, primitive): 31 call sites in 1 files -- `compiler/testData/codegen/boxWasmJsInterop/jsExceptionNewProposalNoJsTag.kt`
- `throwSomeJsException` (function, panics_and_aborts, primitive): 31 call sites in 1 files -- `compiler/testData/codegen/boxWasmJsInterop/jsExceptionNoJsTag.kt`
- `throwSomeJsPrimitive` (function, panics_and_aborts, primitive): 31 call sites in 1 files -- `compiler/testData/codegen/boxWasmJsInterop/jsException.kt`
- `throwSomeJsPrimitive` (function, panics_and_aborts, primitive): 31 call sites in 1 files -- `compiler/testData/codegen/boxWasmJsInterop/jsExceptionNewProposal.kt`
- `throwSomeJsPrimitive` (function, panics_and_aborts, primitive): 31 call sites in 1 files -- `compiler/testData/codegen/boxWasmJsInterop/jsExceptionNewProposalNoJsTag.kt`
- `throwSomeJsPrimitive` (function, panics_and_aborts, primitive): 31 call sites in 1 files -- `compiler/testData/codegen/boxWasmJsInterop/jsExceptionNoJsTag.kt`
*(+1308 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 700804 call pairs -- scoped 37.6%, unique 0.9%, ambiguous 49.7%, external 11.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| kotlin | 542917 | 33.6% | 0.9% | 55.7% | 9.8% |
| java | 126401 | 57.2% | 0.3% | 33.7% | 8.9% |
| cpp | 14073 | 36.9% | 1.0% | 15.3% | 46.9% |
| swift | 10359 | 18.2% | 6.3% | 9.9% | 65.5% |
| c | 2633 | 7.8% | 5.8% | 0.3% | 86.1% |
| objective-c | 1796 | 26.3% | 20.4% | 10.7% | 42.6% |
| javascript | 993 | 43.6% | 0.0% | 7.4% | 49.0% |
| typescript | 672 | 15.6% | 0.0% | 13.2% | 71.1% |
| python | 437 | 27.2% | 0.0% | 0.9% | 71.9% |
| shell | 246 | 20.3% | 0.0% | 0.0% | 79.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 62007 source files by call graph, 610 headers by include count, 50019 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `libraries/stdlib/src/kotlin/text/Strings.kt` | 404 (+223 possible) | 533 | 909 |
| `compiler/ir/ir.tree/src/org/jetbrains/kotlin/ir/util/IrUtils.kt` | 209 (+187 possible) | 401 | 411 |
| `compiler/fir/tree/src/org/jetbrains/kotlin/fir/builder/FirBuilderDsl.kt` | 180 | 218 | 237 |
| `core/util.runtime/src/org/jetbrains/kotlin/utils/addToStdlib.kt` | 174 (+34 possible) | 238 | 430 |
| `libraries/stdlib/jdk7/src/kotlin/io/path/PathUtils.kt` | 159 (+382 possible) | 328 | 359 |

| Header | Files that include it |
|---|---|
| `kotlin-native/runtime/src/main/cpp/Memory.h` | 75 |
| `kotlin-native/runtime/src/main/cpp/Utils.hpp` | 70 |
| `kotlin-native/runtime/src/main/cpp/Types.h` | 55 |
| `kotlin-native/runtime/src/main/cpp/KAssert.h` | 50 |
| `kotlin-native/runtime/src/mm/cpp/ThreadData.hpp` | 36 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| org.junit | 856 | 1130 | 0 |
| junit.framework | 28 | 34 | 0 |
| kotlin.SinceKotlin | 25 | 25 | 0 |
| kotlin.Pair | 20 | 20 | 0 |
| org.apache.maven | 20 | 107 | 0 |
| test.* | 9 | 9 | 0 |
| lombok.Getter | 8 | 8 | 0 |
| lombok.Setter | 7 | 7 | 0 |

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
