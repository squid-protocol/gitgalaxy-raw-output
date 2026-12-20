# ARCHITECTURAL_BRIEF: spock
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/spockframework/spock` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1374 analyzed artifact(s), 73901 LOC.
- **Load-bearing artifact:** `spock-core/src/main/java/spock/lang/Specification.java` -- 279 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `spock-core/src/main/java/org/spockframework/mock/runtime/ByteBuddyMockFactory.java` -- pulls in 32 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `config/code-signing-secring.gpg` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 1420 |
| Analyzed Artifacts (Scanned) | 1374 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 46 |
| Total LOC | 73901 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 96.8% |
| Dominant Lang | JAVA |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5797 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.205 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 10.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 6.2015 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 101 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVA | 668 | 31035 | 48.6% |
| GROOVY | 606 | 41411 | 44.1% |
| PLAINTEXT | 46 | 1 | 3.3% |
| MARKDOWN | 20 | 0 | 1.5% |
| YAML | 11 | 607 | 0.8% |
| XML | 11 | 1 | 0.8% |
| KOTLIN | 5 | 616 | 0.4% |
| JSON | 2 | 47 | 0.1% |
| SHELL | 2 | 104 | 0.1% |
| BATCH | 2 | 74 | 0.1% |
| HTML | 1 | 5 | 0.1% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 1373 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 16%, State Mutators Files 14%, Interface Declarations Files 13%, Declarative / Non-Code 12%, Encapsulated Accessors Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1307 | 95.1% |
| Unknown | 1 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 65 | 4.7% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 46*

**Composition by Extension & Reason:**
- `no_extension`: 12x Unsupported Format (.undeterminable), 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unresolved Ambiguity (No Retainable Structure)
- `.txt`: 8x Excluded (ignored directory: docs)
- `.xml`: 5x Excluded (ignored directory: .idea), 1x Excluded (ignored directory: docs)
- `.png`: 4x Excluded (Explicitly Denied Extension: '.png')
- `.imockmaker`: 2x Unsupported Format (.imockmaker)
- `.lines`: 1x Excluded (Unsupported Extension: '.lines')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.jar`: 1x Excluded (Explicitly Denied Extension: '.jar')
- `.testengine`: 1x Unsupported Format (.testengine)
- `.dsld`: 1x Unsupported Format (.dsld)
- `.gdsl`: 1x Unsupported Format (.gdsl)
- `.factories`: 1x Unsupported Format (.factories)
- `.handlers`: 1x Unsupported Format (.handlers)
- `.schemas`: 1x Unsupported Format (.schemas)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 9.1 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 83.9 | 30.7 | 44.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 17.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 2.9 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 9.9 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 14.1 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 30.8 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.5 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 1.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 76.6 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1230 | 348 | 2 | `spock-specs/src/test/groovy/org/spockframework/smoke/mock/GroovySpiesThatAreGlobal.groovy` |
| cleanup | 135 | 60 | 0 | `spock-specs/src/test/groovy/org/spockframework/mock/runtime/mockito/MockitoStaticMocksSpec.groovy` |
| guards | 5234 | 667 | 10 | `spock-core/src/main/java/org/spockframework/runtime/DataIteratorFactory.java` |
| danger | 3001 | 553 | 6 | `spock-core/src/main/java/org/spockframework/runtime/SpecInternals.java` |
| concurrency | 293 | 80 | 0 | `spock-specs/src/test/groovy/spock/mock/MockingApiInvalidUsageSpec.groovy` |
| connectivity | 4287 | 772 | 7 | `spock-core/src/main/java/org/spockframework/compiler/AstNodeCache.java` |
| io | 145 | 36 | 0 | `spock-specs/src/test/groovy/org/spockframework/smoke/extension/TempDirExtensionSpec.groovy` |
| crypto | 0 | 0 | 0 | - |
| ipc | 4 | 2 | 0 | `gradlew` |
| time | 24 | 8 | 0 | `spock-core/src/main/java/spock/util/time/MutableClock.java` |
| serialization | 9 | 7 | 0 | `spock-core/src/main/java/org/spockframework/runtime/SpecRunHistory.java` |
| regex | 64 | 34 | 0 | `build-logic/asciidoc-extensions/src/main/java/org/spockframework/plugins/asciidoctor/IncludedSourceLinker.java` |
| events | 19 | 7 | 0 | `spock-specs/src/test/groovy/spock/util/concurrent/PollingConditionsSpec.groovy` |
| tests | 6256 | 461 | 12 | `spock-specs/src/test/groovy/org/spockframework/smoke/mock/GroovySpiesThatAreGlobal.groovy` |
| docs | 1268 | 501 | 2 | `spock-core/src/main/java/spock/mock/MockingApi.java` |
| debt | 853 | 151 | 1 | `spock-core/src/main/groovy/spock/util/SourceToAstNodeAndSourceTranspiler.groovy` |
| mutation | 10433 | 861 | 20 | `spock-specs/src/test/groovy/org/spockframework/smoke/mock/GroovySpiesThatAreGlobal.groovy` |
| dead_code | 4354 | 899 | 8 | `spock-specs/src/test/groovy/org/spockframework/smoke/condition/ConditionEvaluation.groovy` |
| credential | 1 | 1 | 0 | `spock-specs/src/test/groovy/org/spockframework/util/ExceptionUtilSpec.groovy` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 109 | 35 | 0 | `spock-specs/src/test/groovy/org/spockframework/docs/datadriven/DataSpec.groovy` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `spock-specs/src/test/groovy/org/spockframework/smoke/extension/TempDirExtensionSpec.groovy` (Hits: 32)
- `build.gradle` (Hits: 18)
- `build-logic/base/src/test/groovy/org/spockframework/gradle/AsciiDocLinkVerifierTest.groovy` (Hits: 7)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Specification.java** (`spock-core/src/main/java/spock/lang/Specification.java`) — 279 inbound connections
2. **EmbeddedSpecification.groovy** (`spock-specs/src/test/groovy/org/spockframework/EmbeddedSpecification.groovy`) — 104 inbound connections
3. **Issue.java** (`spock-core/src/main/java/spock/lang/Issue.java`) — 74 inbound connections
4. **SpockRuntime.java** (`spock-core/src/main/java/org/spockframework/runtime/SpockRuntime.java`) — 65 inbound connections
5. **SpecInfo.java** (`spock-core/src/main/java/org/spockframework/runtime/model/SpecInfo.java`) — 65 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **ByteBuddyMockFactory.java** (`spock-core/src/main/java/org/spockframework/mock/runtime/ByteBuddyMockFactory.java`) — 32 outbound dependencies
2. **MockMakerRegistry.java** (`spock-core/src/main/java/org/spockframework/mock/runtime/MockMakerRegistry.java`) — 28 outbound dependencies
3. **MockitoMockMakerImpl.java** (`spock-core/src/main/java/org/spockframework/mock/runtime/mockito/MockitoMockMakerImpl.java`) — 26 outbound dependencies
4. **SpockMockPostprocessor.java** (`spock-spring/src/main/java/org/spockframework/spring/mock/SpockMockPostprocessor.java`) — 26 outbound dependencies
5. **ConditionRewriter.java** (`spock-core/src/main/java/org/spockframework/compiler/ConditionRewriter.java`) — 25 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `register` **(Stateful Encapsulated Methods)** (@ `build-logic/asciidoc-extensions/src/main/java/org/spockframework/plugins/asciidoctor/IncludedSourceLinker.java`) -> Impact: **160.3** | LOC: 632
- `filterForTags` **(Many-Argument Workhorses)** (@ `build-logic/asciidoc-extensions/src/main/java/org/spockframework/plugins/asciidoctor/IncludedSourceLinker.java`) -> Impact: **99.4** | LOC: 136
  * *Intent:* /** * Filter the includee's text for the specified tags and push the result. * */
- `respond` **(Compute Cores)** (@ `spock-core/src/main/java/org/spockframework/mock/EmptyOrDummyResponse.java`) -> Impact: **53.0** | LOC: 70
- `verify` **(Many-Argument Workhorses)** (@ `spock-core/src/main/java/org/spockframework/runtime/SpockRuntime.java`) -> Impact: **48.1** | LOC: 62
- `writeString` **(Compute Cores)** (@ `spock-core/src/main/java/org/spockframework/util/JsonWriter.java`) -> Impact: **39.1** | LOC: 74
- `render` **(Many-Argument Workhorses)** (@ `spock-core/src/main/java/org/spockframework/runtime/condition/EditPathRenderer.java`) -> Impact: **38.6** | LOC: 53
- `verifyMethodCondition` **(Many-Argument Workhorses)** (@ `spock-core/src/main/java/org/spockframework/runtime/SpockRuntime.java`) -> Impact: **37.6** | LOC: 30
  * *Intent:* // method calls with spread-dot operator are not rewritten, hence this method doesn't have to care about spread-dot
- `processBlocks` **(Many-Argument Workhorses)** (@ `build-logic/asciidoc-extensions/src/main/java/org/spockframework/plugins/asciidoctor/IncludedSourceLinker.java`) -> Impact: **34.4** | LOC: 133
- `doInvokeMethod` **(Many-Argument Workhorses)** (@ `spock-core/src/main/java/org/spockframework/mock/runtime/GroovyMockMetaClass.java`) -> Impact: **31.8** | LOC: 48
- `handleImplicitCondition` **(Stateful Encapsulated Methods)** (@ `spock-core/src/main/java/org/spockframework/compiler/DeepBlockRewriter.java`) -> Impact: **28.7** | LOC: 37

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `config` | 1 | 5000.0 | 0.0% | 0.0% |
| `spock-core/src/main/java/org/spockframework/runtime` | 82 | 4255.88 | 20.96% | 46.32% |
| `spock-core/src/main/java/org/spockframework/compiler` | 26 | 3191.66 | 23.37% | 46.05% |
| `spock-specs/src/test/groovy/org/spockframework/smoke/mock` | 62 | 2211.24 | 14.25% | 0.0% |
| `spock-core/src/main/java/org/spockframework/util` | 50 | 1950.34 | 12.8% | 20.01% |
| `spock-core/src/main/java/org/spockframework/mock/runtime` | 44 | 1646.8 | 22.58% | 46.34% |
| `spock-core/src/main/java/org/spockframework/runtime/extension/builtin` | 53 | 1482.6 | 15.9% | 18.69% |
| `spock-specs/src/test/groovy/org/spockframework/smoke/extension` | 37 | 1295.4 | 10.22% | 0.0% |
| `spock-core/src/main/java/org/spockframework/runtime/model` | 40 | 1183.6 | 7.57% | 29.32% |
| `spock-specs/src/test/groovy/org/spockframework/smoke` | 45 | 936.36 | 4.24% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `spock-core/src/main/java/org/spockframework/buildsupport/SpecClassFileVisitor.java` -> **100.0%** Exposure
- `spock-core/src/main/java/org/spockframework/compiler/AbstractSpecVisitor.java` -> **100.0%** Exposure
- `spock-core/src/main/java/org/spockframework/compiler/model/BlockParseInfo.java` -> **100.0%** Exposure
- `spock-core/src/main/java/org/spockframework/compiler/model/ISpecVisitor.java` -> **100.0%** Exposure
- `spock-core/src/main/java/org/spockframework/mock/runtime/IMockMaker.java` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `gradlew` -> **100.0%** Exposure
- `spock-specs/src/test/groovy/org/spockframework/util/AbstractMultisetSpec.groovy` -> **100.0%** Exposure
- `spock-specs/src/test/groovy/spock/util/concurrent/BlockingVariablesSpec.groovy` -> **100.0%** Exposure
- `spock-core/src/main/java/org/spockframework/runtime/FailedStringComparisonRenderer.java` -> **100.0%** Exposure
- `spock-core/src/main/java/org/spockframework/runtime/SpecInfoBuilder.java` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `spock-specs/src/test/groovy/org/spockframework/smoke/condition/ConditionEvaluation.groovy` -> **56** Orphaned Functions | **0** Duplicates
- `spock-specs/src/test/groovy/org/spockframework/smoke/condition/ConditionRendering.groovy` -> **53** Orphaned Functions | **0** Duplicates
- `spock-core/src/main/groovy/spock/util/SourceToAstNodeAndSourceTranspiler.groovy` -> **47** Orphaned Functions | **4** Duplicates
- `spock-specs/src/test/groovy/org/spockframework/smoke/parameterization/InvalidWhereBlocks.groovy` -> **48** Orphaned Functions | **0** Duplicates
- `spock-core/src/main/java/org/spockframework/compiler/ExpressionReplacingVisitorSupport.java` -> **48** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `3` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `4873` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `config/code-signing-secring.gpg` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.32
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `spock-core/src/main/groovy/spock/util/SourceToAstNodeAndSourceTranspiler.groovy` (GROOVY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.495)
- **Top Global Matches:** file_cluster_12: 7.495, file_cluster_15: 8.635, file_cluster_10: 8.722
- **Magnitude:** 598.58 | **LOC:** 1381 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **20**; blast radius 0.744; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (92.7%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (63.3%), Guard Balance (formerly Safety Score) (53.0%)
- **Documentation Coverage:** 97.037% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visitMethod` **(Many-Argument Workhorses)** (Impact: 20.4)
  * `visitConstantExpression` **(Defensive Guards)** (Impact: 16.7)
  * `compileScript` **(Many-Argument Workhorses)** (Impact: 16.5)
    * *Intent:* * * @param script * the source code to be compiled. If invalid, a compile error occurs * @param comp...
  * `visitGStringExpression` **(Defensive Guards)** (Impact: 15.5)
  * `visitMethod` **(I/O & Config Routines)** (Impact: 13.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 80
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 124`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 119`, Function Declarations `func_start: 114`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 34`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 47`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 15`, Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.744
  * `Betweenness (structural):` 6.2e-05 | `Closeness (structural):` 0.004892
  * `Imports (Out-Degree: 2):` groovy.transform.*, java.lang.reflect.Modifier, java.security.CodeSource, java.util.Collections.disjoint, org.apache.groovy.io.StringBuilderWriter, org.codehaus.groovy.ast.*, org.codehaus.groovy.ast.expr.*, org.codehaus.groovy.ast.stmt.*...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `build-logic/asciidoc-extensions/src/main/java/org/spockframework/plugins/asciidoctor/IncludedSourceLinker.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 10.191)
- **Top Global Matches:** file_cluster_6: 10.191, file_cluster_4: 13.393, file_cluster_8: 17.378
- **Magnitude:** 541.06 | **LOC:** 713 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **19**; blast radius 0.591; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.0%), Complexity Load (formerly Cognitive Load) (53.3%)
- **Documentation Coverage:** 44.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `register` **(Stateful Encapsulated Methods)** (Impact: 160.3)
  * `filterForTags` **(Many-Argument Workhorses)** (Impact: 99.4)
    * *Intent:* /** * Filter the includee's text for the specified tags and push the result. * */
  * `processBlocks` **(Many-Argument Workhorses)** (Impact: 34.4)
  * `determineTagsToFilterFor` **(Stateful Encapsulated Methods)** (Impact: 21.6)
    * *Intent:* /** * Determine the tags to filter for from the attributes. * To be consistent with the Asciidoctor ...
  * `filterForLines` **(Many-Argument Workhorses)** (Impact: 20.4)
    * *Intent:* /** * Filter the includee's text for the specified line ranges and push the result. * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 121
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 51`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 17`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.591
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000728
  * `Imports (Out-Degree: 0):` java.io.IOException, java.lang.Boolean.parseBoolean, java.lang.String.format, java.lang.String.join, java.nio.charset.StandardCharsets.UTF_8, java.nio.file.Files.readString, java.nio.file.Path, java.util.*...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `spock-specs/src/test/groovy/org/spockframework/smoke/mock/GroovySpiesThatAreGlobal.groovy` (GROOVY | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.935)
- **Top Global Matches:** file_cluster_11: 7.935, file_cluster_15: 8.108, file_cluster_12: 8.777
- **Magnitude:** 523.86 | **LOC:** 2144 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.32; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (45.4%), Complexity Load (formerly Cognitive Load) (38.5%), Connectivity (formerly Api Exposure) (1.5%)
- **Documentation Coverage:** 99.2248% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `"Accessing real fields through global spy works like in reality"` **(I/O & Config Routines)** (Impact: 8.5)
    * *Intent:* /** * This test should verify that the resolution logic around fields and properties * works identic...
  * `"type casts are not swallowed"` **(Type Conversions)** (Impact: 6.8)
  * `overwriteSuperField` **(Parameter Forwarders)** (Impact: 3.3)
  * `"calls real method if mocked call provides no result"` **(I/O & Config Routines)** (Impact: 2.6)
  * `"does not call real method if mocked call provides result"` **(I/O & Config Routines)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 296
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 171`, Calls & Signatures With Arguments `args: 126`, Function Declarations `func_start: 126`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 280`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Test Assertions `test: 453`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.32
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` java.lang.reflect.Modifier, java.util.regex.Pattern, org.spockframework.runtime.GroovyRuntimeUtil, spock.lang.*, spock.util.environment.Jvm
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `spock-core/src/main/java/org/spockframework/runtime/DataIteratorFactory.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.133)
- **Top Global Matches:** file_cluster_5: 7.133, file_cluster_7: 9.573, file_cluster_12: 9.878
- **Magnitude:** 475.42 | **LOC:** 998 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 0.588; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Debt Markers (formerly Tech Debt) (95.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.6%)
- **Documentation Coverage:** 92.5234% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `next` **(I/O & Config Routines)** (Impact: 14.9)
  * `DataProviderMultiplier` **(Many-Argument Workhorses)** (Impact: 12.7)
    * *Intent:* /** * Creates a new data provider multiplier that handles two sets of plain data providers as factor...
  * `DataProviderMultiplier` **(Many-Argument Workhorses)** (Impact: 12.7)
    * *Intent:* /** * Creates a new data provider multiplier that handles one data provider multiplier * and a set o...
  * `createDataProviderIterators` **(I/O & Config Routines)** (Impact: 12.6)
  * `haveNext` **(Stateful Encapsulated Methods)** (Impact: 11.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 176
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 80`, Structural Keywords (return/def/void/export) `structural_boundaries: 187`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 70`, State Mutation `state_mutation: 86`, Duplicated Logic `duplicate_logic: 15`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 52`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 18`, Immutability (const/readonly/final) `immutability_locks: 32`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.588
  * `Betweenness (structural):` 0.000484 | `Closeness (structural):` 0.017327
  * `Imports (Out-Degree: 19):` java.io.PrintWriter, java.io.StringWriter, java.util.*, java.util.Collections.emptyIterator, java.util.Collections.singletonList, java.util.stream.Collectors.toList, org.jetbrains.annotations.NotNull, org.spockframework.runtime.GroovyRuntimeUtil.closeQuietly...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `spock-core/src/main/java/org/spockframework/compiler/ConditionRewriter.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.102)
- **Top Global Matches:** file_cluster_5: 7.102, file_cluster_12: 7.248, file_cluster_7: 8.124
- **Magnitude:** 458.6 | **LOC:** 868 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **25**; blast radius 0.348; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.5%)
- **Documentation Coverage:** 98.1132% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rewriteCondition` **(Stateful Encapsulated Methods)** (Impact: 17.2)
  * `extractVariableNumber` **(Type Conversions)** (Impact: 12.1)
    * *Intent:* // extractVariableNumber(record(expr)) == // extractVariableNumber($spock_valueRecorder.record($spoc...
  * `visitMethodCallExpression` **(Compute Cores)** (Impact: 11.3)
  * `rewriteStaticMethodCondition` **(Stateful Encapsulated Methods)** (Impact: 10.6)
  * `rewriteMethodCondition` **(Stateful Encapsulated Methods)** (Impact: 10.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 176
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 228`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, State Mutation `state_mutation: 114`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 35`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.348
  * `Betweenness (structural):` 0.00222 | `Closeness (structural):` 0.068873
  * `Imports (Out-Degree: 11):` java.lang.reflect.Constructor, java.lang.reflect.Method, java.util.ArrayList, java.util.Arrays.asList, java.util.Collections.singletonList, java.util.List, java.util.regex.Pattern, org.codehaus.groovy.ast.ClassNode...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `spock-core/src/main/java/org/spockframework/compiler/WhereBlockRewriter.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 5.661)
- **Top Global Matches:** file_cluster_5: 5.661, file_cluster_12: 7.86, file_cluster_7: 9.673
- **Magnitude:** 416.68 | **LOC:** 984 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **21**; blast radius 0.364; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.5%), Complexity Load (formerly Cognitive Load) (29.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rewriteBinaryWhereStat` **(Defensive Guards)** (Impact: 23.7)
  * `rewriteTableLikeParameterization` **(Stateful Encapsulated Methods)** (Impact: 17.7)
  * `rewriteMultiParameterization` **(Stateful Encapsulated Methods)** (Impact: 14.9)
  * `rewrite` **(I/O & Config Routines)** (Impact: 14.5)
  * `turnIntoSimpleParameterization` **(Compute Cores)** (Impact: 14.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 119
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 93`, Structural Keywords (return/def/void/export) `structural_boundaries: 217`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, State Mutation `state_mutation: 57`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 15`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.364
  * `Betweenness (structural):` 0.001566 | `Closeness (structural):` 0.078691
  * `Imports (Out-Degree: 17):` java.lang.Boolean.FALSE, java.lang.Boolean.TRUE, java.util.*, java.util.function.Function, java.util.function.Function.identity, java.util.stream.Collectors, java.util.stream.Collectors.*, org.codehaus.groovy.ast.*...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `spock-core/src/main/java/org/spockframework/compiler/SpecRewriter.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.681)
- **Top Global Matches:** file_cluster_5: 6.681, file_cluster_12: 7.49, file_cluster_7: 7.879
- **Magnitude:** 385.86 | **LOC:** 893 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **21**; blast radius 1.296; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (72.9%), Guard Balance (formerly Safety Score) (67.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visitMethodAgain` **(Defensive Guards)** (Impact: 14.2)
  * `transformRhsExpressionIfNecessary` **(Stateful Encapsulated Methods)** (Impact: 9.6)
  * `visitCleanupBlock` **(Compute Cores)** (Impact: 9.0)
    * *Intent:* */
  * `moveVariableDeclarations` **(Stateful Encapsulated Methods)** (Impact: 8.1)
    * *Intent:* /* * Moves variable declarations from one statement list to another. Initializer * expressions are k...
  * `handleWhereBlock` **(Stateful Encapsulated Methods)** (Impact: 8.0)
    * *Intent:* // where block must be rewritten before all other blocks // s.t. missing method parameters are added...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 137
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 222`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, State Mutation `state_mutation: 75`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.296
  * `Betweenness (structural):` 0.024148 | `Closeness (structural):` 0.092156
  * `Imports (Out-Degree: 25):` java.lang.reflect.InvocationTargetException, java.util.*, java.util.Arrays.asList, java.util.Collections.singletonList, org.codehaus.groovy.ast.*, org.codehaus.groovy.ast.expr.*, org.codehaus.groovy.ast.stmt.*, org.codehaus.groovy.syntax.Token...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `spock-core/src/main/java/org/spockframework/runtime/SpockRuntime.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.559)
- **Top Global Matches:** file_cluster_5: 9.559, file_cluster_7: 11.938, file_cluster_12: 12.644
- **Magnitude:** 340.62 | **LOC:** 448 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **65** in-repo importer(s); it depends on **25**; blast radius 17.426; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (42.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `verify` **(Many-Argument Workhorses)** (Impact: 48.1)
  * `verifyMethodCondition` **(Many-Argument Workhorses)** (Impact: 37.6)
    * *Intent:* // method calls with spread-dot operator are not rewritten, hence this method doesn't have to care a...
  * `parse` **(Compute Cores)** (Impact: 23.2)
  * `conditionFailedWithException` **(Many-Argument Workhorses)** (Impact: 18.3)
  * `matchCollectionsInAnyOrder` **(Type Conversions)** (Impact: 14.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 109`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 53`, State Mutation `state_mutation: 33`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 2`, Test Assertions `test: 4`, Immutability (const/readonly/final) `immutability_locks: 28`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.426
  * `Betweenness (structural):` 0.005748 | `Closeness (structural):` 0.047307
  * `Imports (Out-Degree: 20):` groovy.lang.Closure, groovy.lang.DelegatesTo, groovy.transform.stc.ClosureParams, groovy.transform.stc.FromString, java.util.*, java.util.function.Consumer, java.util.function.Function, java.util.stream.Collectors...
  * `Imported By (In-Degree: 65):` (Excluded from Brief to save tokens)

### `spock-core/src/main/java/org/spockframework/runtime/PlatformSpecRunner.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.814)
- **Top Global Matches:** file_cluster_12: 7.814, file_cluster_7: 7.909, file_cluster_5: 8.423
- **Magnitude:** 257.08 | **LOC:** 454 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **12**; blast radius 0.479; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.7%), Complexity Load (formerly Cognitive Load) (37.2%)
- **Documentation Coverage:** 96.2963% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `invoke` **(Stateful Encapsulated Methods)** (Impact: 21.9)
  * `runFeature` **(Compute Cores)** (Impact: 7.9)
  * `createSpecInstance` **(Defensive Guards)** (Impact: 6.3)
  * `doRunSetup` **(Stateful Encapsulated Methods)** (Impact: 5.6)
  * `doRunCleanup` **(Stateful Encapsulated Methods)** (Impact: 5.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 84
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 46`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.479
  * `Betweenness (structural):` 0.000439 | `Closeness (structural):` 0.017669
  * `Imports (Out-Degree: 16):` java.lang.System.arraycopy, java.util.Arrays, java.util.Arrays.copyOfRange, java.util.Collections, java.util.List, org.spockframework.runtime.extension.IMethodInterceptor, org.spockframework.runtime.extension.MethodInvocation, org.spockframework.runtime.model.*...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `spock-core/src/main/java/org/spockframework/runtime/model/SpecInfo.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 5.955)
- **Top Global Matches:** file_cluster_5: 5.955, file_cluster_12: 9.539, file_cluster_0: 10.277
- **Magnitude:** 248.26 | **LOC:** 422 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **65** in-repo importer(s); it depends on **14**; blast radius 6.389; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.1%), Connectivity (formerly Api Exposure) (81.5%), Guard Balance (formerly Safety Score) (62.6%), Complexity Load (formerly Cognitive Load) (31.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `isInitializerOrFixtureMethod` **(Compute Cores)** (Impact: 7.5)
  * `collectAll` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `toFeatureName` **(Annotated & Test Methods)** (Impact: 4.6)
  * `filterFeatures` **(Compute Cores)** (Impact: 4.5)
  * `collectSpecHierarchy` **(Stateful Encapsulated Methods)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 32`
* *Architecture:* Public / Exported Surface `api: 70`, Imports & Includes `import: 13`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.389
  * `Betweenness (structural):` 0.006775 | `Closeness (structural):` 0.157663
  * `Imports (Out-Degree: 12):` java.util.*, java.util.Comparator.comparingInt, java.util.function.BiConsumer, java.util.function.Function, java.util.function.Supplier, org.spockframework.runtime.IFeatureFilter, org.spockframework.runtime.IFeatureSortOrder, org.spockframework.runtime.IMethodNameMapper...
  * `Imported By (In-Degree: 65):` (Excluded from Brief to save tokens)

### `spock-core/src/main/java/org/spockframework/compiler/AstUtil.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.833)
- **Top Global Matches:** file_cluster_5: 8.833, file_cluster_7: 9.383, file_cluster_14: 9.467
- **Magnitude:** 242.6 | **LOC:** 402 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **14**; blast radius 3.712; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.8%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (78.2%)
- **Documentation Coverage:** 84.8837% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `toArgumentArray` **(Generic / Templated Code)** (Impact: 10.1)
    * *Intent:* /** * Turns an argument list obtained from AstUtil.getArguments() into an Object[] array * suitable ...
  * `isJavaIdentifier` **(Compute Cores)** (Impact: 9.0)
  * `getInvocationTarget` **(Type Conversions)** (Impact: 7.6)
  * `getAnnotation` **(Type Conversions)** (Impact: 7.4)
  * `isDynamicTypedExpression` **(Stateful Encapsulated Methods)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 122`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 49`, State Mutation `state_mutation: 21`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.712
  * `Betweenness (structural):` 0.025615 | `Closeness (structural):` 0.110932
  * `Imports (Out-Degree: 4):` java.util.*, java.util.Collections.emptyList, java.util.Collections.singletonList, java.util.regex.Pattern, org.codehaus.groovy.ast.*, org.codehaus.groovy.ast.expr.*, org.codehaus.groovy.ast.stmt.*, org.codehaus.groovy.runtime.dgmimpl.arrays.IntegerArrayGetAtMetaMethod...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `spock-core/src/main/java/org/spockframework/runtime/SpecInternals.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 10.384)
- **Top Global Matches:** file_cluster_5: 10.384, file_cluster_14: 12.221, file_cluster_7: 13.611
- **Magnitude:** 242.48 | **LOC:** 354 | **CtrlFlow:** 5.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **14**; blast radius 0.94; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (81.5%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (69.9%), Debt Markers (formerly Tech Debt) (64.3%)
- **Documentation Coverage:** 99.1071% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createMockImpl` **(Stateful Encapsulated Methods)** (Impact: 13.1)
  * `checkExceptionThrown` **(Generic / Templated Code)** (Impact: 7.8)
  * `GroovySpyImpl` **(Generic / Templated Code)** (Impact: 7.8)
  * `createStaticMockImpl` **(Stateful Encapsulated Methods)** (Impact: 7.2)
  * `createMock` **(Stateful Encapsulated Methods)** (Impact: 6.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 104`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 68`, State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 16`
* *Architecture:* Public / Exported Surface `api: 59`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.94
  * `Betweenness (structural):` 0.000364 | `Closeness (structural):` 0.004458
  * `Imports (Out-Degree: 9):` groovy.lang.Closure, groovy.transform.stc.ClosureParams, groovy.transform.stc.SecondParam, groovy.transform.stc.ThirdParam, java.lang.reflect.Type, java.util.*, java.util.Collections.emptyMap, java.util.Collections.singletonMap...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `spock-core/src/main/java/org/spockframework/compiler/ExpressionReplacingVisitorSupport.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.384)
- **Top Global Matches:** file_cluster_12: 7.384, file_cluster_7: 7.734, file_cluster_5: 7.909
- **Magnitude:** 232.88 | **LOC:** 419 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.32; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.8%)
- **Documentation Coverage:** 98.1818% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `replaceExpr` **(Compute Cores)** (Impact: 3.2)
  * `visitArrayExpression` **(Annotated & Test Methods)** (Impact: 3.2)
  * `replaceAllExprs` **(Encapsulated Accessors)** (Impact: 3.1)
  * `visitPropertyExpression` **(Annotated & Test Methods)** (Impact: 2.1)
  * `visitRangeExpression` **(Annotated & Test Methods)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 71
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 65`, Unreferenced Definitions `unreferenced_by_name: 48`
* *Architecture:* Public / Exported Surface `api: 56`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.32
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` java.util.List, java.util.ListIterator, org.codehaus.groovy.ast.expr.*, org.codehaus.groovy.ast.stmt.*, org.codehaus.groovy.classgen.BytecodeExpression
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `spock-core/src/main/java/org/spockframework/util/ReflectionUtil.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.656)
- **Top Global Matches:** file_cluster_5: 7.656, file_cluster_7: 11.04, file_cluster_12: 11.537
- **Magnitude:** 229.94 | **LOC:** 417 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **47** in-repo importer(s); it depends on **9**; blast radius 13.855; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (96.1%), Guard Balance (formerly Safety Score) (79.7%), Mutation Surface (formerly State Flux) (75.5%), Complexity Load (formerly Cognitive Load) (61.8%)
- **Documentation Coverage:** 80.3419% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getDefaultValue` **(Defensive Guards)** (Impact: 26.3)
  * `isClassVisibleInClassloader` **(Defensive Guards)** (Impact: 7.8)
    * *Intent:* /** * Checks if the {@code classToCheck} is visible by the passed {@code classLoader} * */
  * `hasValidArguments` **(Generic / Templated Code)** (Impact: 7.5)
  * `collectAnnotationRecursive` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `getClassFile` **(Generic / Templated Code)** (Impact: 6.2)
    * *Intent:* /** * Returns the class file for the given class (which has been verified to exist in the returned l...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 13.855
  * `Betweenness (structural):` 0.000982 | `Closeness (structural):` 0.190913
  * `Imports (Out-Degree: 4):` java.io.File, java.io.IOException, java.lang.annotation.Annotation, java.lang.reflect.*, java.net.URL, java.security.CodeSource, java.util.*, java.util.Arrays.asList...
  * `Imported By (In-Degree: 47):` (Excluded from Brief to save tokens)

### `spock-core/src/main/java/org/spockframework/compiler/DeepBlockRewriter.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.655)
- **Top Global Matches:** file_cluster_12: 7.655, file_cluster_16: 8.726, file_cluster_4: 9.3
- **Magnitude:** 222.3 | **LOC:** 370 | **CtrlFlow:** 25.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 0.436; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.9%), Complexity Load (formerly Cognitive Load) (47.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleImplicitCondition` **(Stateful Encapsulated Methods)** (Impact: 28.7)
  * `doVisitBinaryExpression` **(Stateful Encapsulated Methods)** (Impact: 12.8)
  * `handleThrownCall` **(Stateful Encapsulated Methods)** (Impact: 9.6)
  * `doVisitMethodCallExpression` **(Stateful Encapsulated Methods)** (Impact: 9.0)
  * `handleInteraction` **(Stateful Encapsulated Methods)** (Impact: 8.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 23`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.436
  * `Betweenness (structural):` 0.003633 | `Closeness (structural):` 0.078957
  * `Imports (Out-Degree: 12):` java.util.List, org.codehaus.groovy.ast.Parameter, org.codehaus.groovy.ast.expr.*, org.codehaus.groovy.ast.expr.MethodCallExpression.NO_ARGUMENTS, org.codehaus.groovy.ast.stmt.AssertStatement, org.codehaus.groovy.ast.stmt.ExpressionStatement, org.codehaus.groovy.ast.stmt.Statement, org.codehaus.groovy.syntax.Types...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `spock-core/src/main/java/org/spockframework/runtime/ExpressionInfoConverter.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.058)
- **Top Global Matches:** file_cluster_12: 7.058, file_cluster_5: 7.216, file_cluster_7: 7.701
- **Magnitude:** 196.0 | **LOC:** 422 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **15**; blast radius 0.503; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.9%), Mutation Surface (formerly State Flux) (99.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `startOf` **(Stateful Encapsulated Methods)** (Impact: 7.6)
    * *Intent:* // searches for token backwards from beginning of node (exclusive) // IDEA: move to class TextPositi...
  * `visitMethodCallExpression` **(Generic / Templated Code)** (Impact: 3.6)
  * `visitArrayExpression` **(Generic / Templated Code)** (Impact: 3.5)
  * `visitBinaryExpression` **(Annotated & Test Methods)** (Impact: 3.4)
  * `visitPropertyExpression` **(Annotated & Test Methods)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 52`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 14`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.503
  * `Betweenness (structural):` 0.000454 | `Closeness (structural):` 0.035112
  * `Imports (Out-Degree: 5):` java.util.ArrayList, java.util.Arrays, java.util.Arrays.asList, java.util.Collections.emptyList, java.util.Collections.singletonList, java.util.List, org.codehaus.groovy.ast.ASTNode, org.codehaus.groovy.ast.expr.*...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `spock-core/src/main/java/org/spockframework/compiler/SpecParser.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.107)
- **Top Global Matches:** file_cluster_5: 7.107, file_cluster_12: 7.397, file_cluster_7: 8.298
- **Magnitude:** 182.92 | **LOC:** 300 | **CtrlFlow:** 20.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 0.358; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `buildBlocks` **(Stateful Encapsulated Methods)** (Impact: 13.6)
  * `visitMethod` **(Compute Cores)** (Impact: 11.9)
  * `buildFixtureMethod` **(Stateful Encapsulated Methods)** (Impact: 9.7)
  * `addBlock` **(Stateful Encapsulated Methods)** (Impact: 9.6)
  * `isFixtureMethod` **(Stateful Encapsulated Methods)** (Impact: 8.0)
    * *Intent:* // IDEA: check for misspellings other than wrong capitalization
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 31`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.358
  * `Betweenness (structural):` 2.2e-05 | `Closeness (structural):` 0.000728
  * `Imports (Out-Degree: 13):` java.util.List, org.codehaus.groovy.ast.*, org.codehaus.groovy.ast.expr.ConstantExpression, org.codehaus.groovy.ast.stmt.Statement, org.spockframework.compiler.AstUtil.hasAnnotation, org.spockframework.compiler.model.*, org.spockframework.util.Identifiers.*, spock.lang.Shared...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `spock-core/src/main/java/org/spockframework/runtime/model/FeatureInfo.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.6)
- **Top Global Matches:** file_cluster_5: 7.6, file_cluster_0: 9.42, file_cluster_12: 9.482
- **Magnitude:** 180.7 | **LOC:** 445 | **CtrlFlow:** 5.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **60** in-repo importer(s); it depends on **10**; blast radius 8.512; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (72.1%), Mutation Surface (formerly State Flux) (65.0%), Guard Balance (formerly Safety Score) (56.7%)
- **Documentation Coverage:** 69.0909% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `hasBytecodeName` **(Compute Cores)** (Impact: 14.6)
    * *Intent:* /** * Tells if any of the methods associated with this feature has the specified * name in bytecode....
  * `addImpliedFeature` **(Generic / Templated Code)** (Impact: 6.4)
    * *Intent:* /** * Adds the given feature as implied by this feature. * The given feature must be within the same...
  * `addScopedMethodInterceptor` **(Callbacks & Closures)** (Impact: 3.9)
    * *Intent:* * featureInfo.addScopedMethodInterceptor(featureInfo.getParent().getInitializerMethod(), invocation ...
  * `isParameterized` **(Interface Declarations)** (Impact: 2.1)
  * `setDeclarationOrder` **(Parameter Forwarders)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 55`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 16`, Immutability (const/readonly/final) `immutability_locks: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 8.512
  * `Betweenness (structural):` 0.009837 | `Closeness (structural):` 0.173415
  * `Imports (Out-Degree: 12):` java.lang.reflect.AnnotatedElement, java.util.*, org.spockframework.runtime.extension.IBlockListener, org.spockframework.runtime.extension.IDataDriver, org.spockframework.runtime.extension.IMethodInterceptor, org.spockframework.runtime.model.parallel.ExclusiveResource, org.spockframework.runtime.model.parallel.ExecutionMode, org.spockframework.util.Beta...
  * `Imported By (In-Degree: 60):` (Excluded from Brief to save tokens)

### `spock-core/src/main/java/org/spockframework/compiler/InteractionRewriter.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.971)
- **Top Global Matches:** file_cluster_5: 7.971, file_cluster_7: 8.017, file_cluster_12: 8.461
- **Magnitude:** 178.78 | **LOC:** 396 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 0.348; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (88.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.3%), Complexity Load (formerly Cognitive Load) (24.5%)
- **Documentation Coverage:** 93.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseCall` **(Defensive Guards)** (Impact: 20.4)
  * `setCall` **(Stateful Encapsulated Methods)** (Impact: 12.1)
  * `isInteraction` **(Compute Cores)** (Impact: 10.8)
  * `addArgs` **(Stateful Encapsulated Methods)** (Impact: 10.8)
  * `addArg` **(Stateful Encapsulated Methods)** (Impact: 9.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 18`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.348
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.068873
  * `Imports (Out-Degree: 7):` java.util.*, java.util.Arrays.asList, org.codehaus.groovy.ast.*, org.codehaus.groovy.ast.expr.*, org.codehaus.groovy.ast.stmt.ExpressionStatement, org.codehaus.groovy.syntax.Types, org.spockframework.compiler.AstUtil.createDirectMethodCall, org.spockframework.compiler.AstUtil.primitiveConstExpression...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `spock-spring/src/main/java/org/spockframework/spring/mock/SpockMockPostprocessor.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 5.327)
- **Top Global Matches:** file_cluster_5: 5.327, file_cluster_12: 7.742, file_cluster_7: 9.415
- **Magnitude:** 177.98 | **LOC:** 411 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **26**; blast radius 0.793; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.7%), Complexity Load (formerly Cognitive Load) (15.9%)
- **Documentation Coverage:** 79.4872% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getBeanName` **(Stateful Encapsulated Methods)** (Impact: 12.3)
  * `determinePrimaryCandidate` **(Stateful Encapsulated Methods)** (Impact: 8.8)
  * `register` **(Stateful Encapsulated Methods)** (Impact: 8.4)
  * `getExistingBeans` **(Stateful Encapsulated Methods)** (Impact: 7.5)
  * `registerSpy` **(Stateful Encapsulated Methods)** (Impact: 6.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.793
  * `Betweenness (structural):` 0.000141 | `Closeness (structural):` 0.002183
  * `Imports (Out-Degree: 8):` java.util.*, java.util.Arrays.asList, java.util.concurrent.ConcurrentHashMap, org.spockframework.runtime.model.FieldInfo, org.spockframework.spring.SpringBean, org.spockframework.spring.SpringExtensionException, org.spockframework.spring.SpringSpy, org.springframework.aop.scope.ScopedProxyUtils...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `spock-core/src/main/java/org/spockframework/util/TeePrintStream.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.173)
- **Top Global Matches:** file_cluster_13: 5.173, file_cluster_11: 6.654, file_cluster_15: 6.933
- **Magnitude:** 174.56 | **LOC:** 353 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 0.517; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (78.9%), Guard Balance (formerly Safety Score) (50.0%), Mutation Surface (formerly State Flux) (13.9%), Connectivity (formerly Api Exposure) (11.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `printf` **(Parameter Forwarders)** (Impact: 4.4)
  * `format` **(Parameter Forwarders)** (Impact: 4.4)
  * `append` **(Parameter Forwarders)** (Impact: 4.4)
  * `write` **(Parameter Forwarders)** (Impact: 4.3)
  * `printf` **(Annotated & Test Methods)** (Impact: 3.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 44`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.517
  * `Betweenness (structural):` 0.0001 | `Closeness (structural):` 0.002588
  * `Imports (Out-Degree: 2):` groovy.lang.MissingMethodException, java.io.*, java.util.*, java.util.Arrays.asList, java.util.concurrent.CopyOnWriteArrayList, org.spockframework.runtime.GroovyRuntimeUtil
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `spock-core/src/main/java/org/spockframework/compiler/SpecialMethodCall.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.328)
- **Top Global Matches:** file_cluster_5: 6.328, file_cluster_12: 7.922, file_cluster_7: 8.39
- **Magnitude:** 168.24 | **LOC:** 310 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **17**; blast radius 0.653; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (93.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.2%), Connectivity (formerly Api Exposure) (46.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 19.6)
  * `checkIsConditionBlock` **(Stateful Encapsulated Methods)** (Impact: 6.6)
  * `hasCastedConstructorArg` **(Stateful Encapsulated Methods)** (Impact: 6.1)
  * `isMatch` **(Annotated & Test Methods)** (Impact: 4.6)
  * `wrapCastedConstructorArgs` **(Stateful Encapsulated Methods)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 23`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.653
  * `Betweenness (structural):` 0.000537 | `Closeness (structural):` 0.079177
  * `Imports (Out-Degree: 6):` java.util.ArrayList, java.util.Collection, java.util.List, java.util.stream.Collectors.toList, java.util.stream.Stream, org.codehaus.groovy.ast.AnnotationNode, org.codehaus.groovy.ast.ClassNode, org.codehaus.groovy.ast.MethodNode...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `spock-core/src/main/java/org/spockframework/mock/runtime/InteractionBuilder.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.407)
- **Top Global Matches:** file_cluster_15: 7.407, file_cluster_12: 7.844, file_cluster_11: 8.313
- **Magnitude:** 167.24 | **LOC:** 201 | **CtrlFlow:** 11.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.353; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.1%), Complexity Load (formerly Cognitive Load) (63.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setRangeCount` **(Defensive Guards)** (Impact: 8.3)
  * `convertCount` **(Stateful Encapsulated Methods)** (Impact: 7.4)
  * `setArgListKind` **(Compute Cores)** (Impact: 5.7)
  * `setFixedCount` **(Defensive Guards)** (Impact: 4.7)
  * `addEqualPropertyName` **(Compute Cores)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 21`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.353
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.00097
  * `Imports (Out-Degree: 3):` groovy.lang.Closure, java.util.*, org.spockframework.lang.*, org.spockframework.mock.*, org.spockframework.mock.constraint.*, org.spockframework.mock.response.*, org.spockframework.runtime.InvalidSpecException
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `spock-core/src/main/java/org/spockframework/util/inspector/AstInspector.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.383)
- **Top Global Matches:** file_cluster_5: 6.383, file_cluster_12: 9.497, file_cluster_7: 9.716
- **Magnitude:** 164.1 | **LOC:** 531 | **CtrlFlow:** 8.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **17**; blast radius 1.157; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.4%), Guard Balance (formerly Safety Score) (65.8%), Mutation Surface (formerly State Flux) (51.4%), Complexity Load (formerly Cognitive Load) (11.6%)
- **Documentation Coverage:** 43.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visitAnnotations` **(Type Conversions)** (Impact: 8.0)
  * `doVisitMethodCall` **(Stateful Encapsulated Methods)** (Impact: 7.5)
  * `visitConstructorOrMethod` **(Stateful Encapsulated Methods)** (Impact: 5.7)
  * `getNode` **(Encapsulated Accessors)** (Impact: 5.5)
  * `visitStatement` **(Type Conversions)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 16`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 36`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 23`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.157
  * `Betweenness (structural):` 0.000311 | `Closeness (structural):` 0.005095
  * `Imports (Out-Degree: 2):` groovy.lang.GroovyClassLoader, java.io.File, java.io.IOException, java.security.CodeSource, java.util.ArrayList, java.util.Collections.emptyList, java.util.HashMap, java.util.List...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `spock-core/src/main/java/org/spockframework/runtime/condition/DiffedCollectionRenderer.java` (JAVA) | Magnitude: 5.54 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Public / Exported Surface (api: 2), Branches & Conditionals (branch: 1)
- `spock-core/src/main/java/org/spockframework/builder/PojoBuilder.java` (JAVA) | Magnitude: 7.26 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 11), Imports & Includes (import: 4), Public / Exported Surface (api: 3)
- `spock-core/src/main/java/org/spockframework/compiler/model/Spec.java` (JAVA) | Magnitude: 55.04 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Public / Exported Surface (api: 17), Calls & Signatures With Arguments (args: 16)
- `spock-core/src/main/java/org/spockframework/runtime/extension/builtin/RetryConditionContext.java` (JAVA) | Magnitude: 9.42 | Delta: **0.134** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `spock-specs/src/test/groovy/org/spockframework/smoke/RecorderScope.groovy` (GROOVY) | Magnitude: 18.8 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Calls & Signatures With Arguments (args: 12), Test Assertions (test: 11)
- `spock-specs/src/test/groovy/org/spockframework/smoke/extension/TimeoutExtension.groovy` (GROOVY) | Magnitude: 61.84 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 199), Test Assertions (test: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Function Declarations (func_start: 23)
- `spock-specs/src/test/resources/snapshots/org/spockframework/smoke/ast/condition/VerifyAllMethodsAstSpec/methods_without_condition_declarations_stay_unchanged.groovy` (GROOVY) | Magnitude: 3.72 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `spock-specs/src/test/resources/snapshots/org/spockframework/smoke/ast/condition/VerifyMethodsAstSpec/methods_without_condition_declarations_stay_unchanged.groovy` (GROOVY) | Magnitude: 3.72 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `spock-specs/src/test/groovy/org/spockframework/smoke/mock/MockCreationWithClosure.groovy` (GROOVY) | Magnitude: 17.22 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 65), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Calls & Signatures With Arguments (args: 11), Function Declarations (func_start: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `spock-specs/src/test/groovy/org/spockframework/smoke/extension/PendingFeatureExtensionSpec.groovy` (GROOVY) | Magnitude: 136.0 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 423), Test Assertions (test: 80), Structural Keywords (return/def/void/export) (structural_boundaries: 65), Calls & Signatures With Arguments (args: 53)
- `spock-specs/src/test/groovy/org/spockframework/mock/AutoAttachSpec.groovy` (GROOVY) | Magnitude: 3.7 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Imports & Includes (import: 3), State Mutation (state_mutation: 2)
- `spock-guice/src/test/groovy/org/spockframework/guice/InjectionExamples.groovy` (GROOVY) | Magnitude: 16.14 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 77), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Decorators, Annotations & Attributes (decorators: 16), Defensive Checks (assert/try/guards) (safety: 15)
- `spock-specs/src/test/groovy/org/spockframework/smoke/ast/AstSpec.groovy` (GROOVY) | Magnitude: 41.76 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 95), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Test Assertions (test: 32), Variable Declarations (core_var_decl: 14)
- `spock-specs/src/test/groovy/org/spockframework/smoke/SharedFieldsInSuperclass.groovy` (GROOVY) | Magnitude: 5.94 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Decorators, Annotations & Attributes (decorators: 5), Calls & Signatures With Arguments (args: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `spock-core/src/main/java/org/spockframework/util/GenericTypeReflectorUtil.java` (JAVA) | Magnitude: 37.68 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Imports & Includes (import: 9), Branches & Conditionals (branch: 7)
- `spock-specs/src/test/groovy/org/spockframework/docs/interaction/GlobalMockDocSpec.groovy` (GROOVY) | Magnitude: 10.46 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Test Assertions (test: 9), Variable Declarations (core_var_decl: 6)
- `spock-core/src/main/java/org/spockframework/buildsupport/SpecClassFileVisitor.java` (JAVA) | Magnitude: 40.78 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Calls & Signatures With Arguments (args: 12), Function Declarations (func_start: 12)
- `build-logic/preprocess-workflows/src/main/groovy/org/spockframework/gradle/DetermineImportedFilesWorkAction.groovy` (GROOVY) | Magnitude: 11.98 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Imports & Includes (import: 17), Closures & Lambdas (closures: 13)
- `spock-core/src/main/java/org/spockframework/runtime/extension/MethodInvocation.java` (JAVA) | Magnitude: 78.3 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 92), Structural Keywords (return/def/void/export) (structural_boundaries: 27), State Mutation (state_mutation: 21), Calls & Signatures With Arguments (args: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `spock-core/src/main/java/org/spockframework/runtime/condition/DiffedArrayRenderer.java` (JAVA) | Magnitude: 8.54 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Public / Exported Surface (api: 2), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 2)
- `spock-testkit/src/test/groovy/spock/testkit/testsources/ExampleTestCase.groovy` (GROOVY) | Magnitude: 3.68 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `spock-spring/src/main/java/org/spockframework/spring/xml/WrapWithSpyBeanDefinitionParser.java` (JAVA) | Magnitude: 9.06 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Public / Exported Surface (api: 4), Calls & Signatures With Arguments (args: 3)
- `spock-testkit/src/test/groovy/spock/testkit/testsources/InheritedParentTestCase.groovy` (GROOVY) | Magnitude: 3.7 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `spock-spring/src/test/java/org/spockframework/spring/mock/imported/example/ExampleExtraInterface.java` (JAVA) | Magnitude: 2.18 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Class / Struct Declarations (class_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `spock-core/src/main/java/org/spockframework/mock/constraint/RegexPropertyNameConstraint.java` (JAVA) | Magnitude: 11.96 | Delta: **0.124** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 5), Public / Exported Surface (api: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `build-logic/settings.gradle` (GROOVY) | Magnitude: 11.66 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), State Mutation (state_mutation: 3), Branches & Conditionals (branch: 2), Calls & Signatures With Arguments (args: 2)
- `spock-core/src/main/java/spock/config/ParallelConfiguration.java` (JAVA) | Magnitude: 27.58 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Public / Exported Surface (api: 10), Math & Scientific Calls (scientific: 10)
- `spock-specs/src/test/groovy/org/spockframework/mock/runtime/JavaMockFactorySpec.groovy` (GROOVY) | Magnitude: 19.2 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Branches & Conditionals (branch: 8), Calls & Signatures With Arguments (args: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `spock-junit4/src/test/groovy/org/spockframework/junit4/junit/JUnitFixtureMethods.groovy` (GROOVY) | Magnitude: 40.48 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 109), Calls & Signatures With Arguments (args: 18), Function Declarations (func_start: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `spock-core/src/main/java/org/spockframework/compiler/model/FixtureMethod.java` (JAVA) | Magnitude: 4.04 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `spock-core/src/main/java/org/spockframework/compiler/model/HelperMethod.java` (JAVA) | Magnitude: 4.04 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `spock-specs/src/test/groovy/org/spockframework/groovy/GroovyVarArgs.groovy` (GROOVY) | Magnitude: 3.7 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2), Space Indentation (indent_spaces: 2)
- `spock-core/src/main/java/org/spockframework/util/IncompatibleGroovyVersionException.java` (JAVA) | Magnitude: 3.74 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)
- `spock-spring/src/main/java/org/spockframework/spring/mock/Definition.java` (JAVA) | Magnitude: 2.3 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2), Space Indentation (indent_spaces: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `spock-core/src/main/java/org/spockframework/mock/ClosureParameterTypeFromVariableType.java` (JAVA) | Magnitude: 46.24 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Imports & Includes (import: 12), State Mutation (state_mutation: 9)
- `spock-core/src/main/java/org/spockframework/runtime/FeatureNode.java` (JAVA) | Magnitude: 44.14 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 81), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Calls & Signatures With Arguments (args: 16), Comprehensions & Collection Pipelines (comprehensions: 14)
- `spock-specs/src/test/groovy/org/spockframework/runtime/extension/AnnotationDrivenExtensionSpec.groovy` (GROOVY) | Magnitude: 34.64 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Decorators, Annotations & Attributes (decorators: 17), Calls & Signatures With Arguments (args: 13)
- `spock-core/src/main/java/org/spockframework/compiler/InteractionRewriter.java` (JAVA) | Magnitude: 178.78 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 276), Structural Keywords (return/def/void/export) (structural_boundaries: 79), Branches & Conditionals (branch: 53), Private Scope (private/static/_name) (encapsulation: 37)
- `spock-core/src/main/java/org/spockframework/util/IoUtil.java` (JAVA) | Magnitude: 71.38 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 92), Structural Keywords (return/def/void/export) (structural_boundaries: 52), Calls & Signatures With Arguments (args: 15), Function Declarations (func_start: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `spock-junit4/src/main/java/org/spockframework/junit4/JUnitDescriptionGenerator.java` (JAVA) | Magnitude: 20.32 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Branches & Conditionals (branch: 4), Calls & Signatures With Arguments (args: 4)
- `spock-core/src/main/java/org/spockframework/runtime/FailedEqualityComparisonRenderer.java` (JAVA) | Magnitude: 44.12 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Branches & Conditionals (branch: 10), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 7)
- `spock-specs/src/test/groovy/org/spockframework/smoke/condition/ConditionRendering.groovy` (GROOVY) | Magnitude: 140.46 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 535), Structural Keywords (return/def/void/export) (structural_boundaries: 160), Variable Declarations (core_var_decl: 87), snake_case Names (design_snake_case: 83)
- `spock-spring/spring5-test/src/test/groovy/org/spockframework/spring5/NoMockConfig.groovy` (GROOVY) | Magnitude: 24.1 | Delta: **0.164** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Async & Concurrency (concurrency: 5), Calls & Signatures With Arguments (args: 4)
- `spock-spring/spring6-test/src/test/groovy/org/spockframework/spring6/NoMockConfig.groovy` (GROOVY) | Magnitude: 24.1 | Delta: **0.164** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Async & Concurrency (concurrency: 5), Calls & Signatures With Arguments (args: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `spock-specs/src/test-groovy-ge-4.0/groovy/org/spockframework/smoke/condition/ConditionG4Spec.groovy` (GROOVY) | Magnitude: 8.34 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Branches & Conditionals (branch: 5), Calls & Signatures With Arguments (args: 4)
- `spock-core/src/main/java/org/spockframework/runtime/extension/ExtensionUtil.java` (JAVA) | Magnitude: 19.32 | Delta: **0.182** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Branches & Conditionals (branch: 5), Public / Exported Surface (api: 2)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `settings.gradle` -> Churn: **100.0%** | Cog Load: 52.5058% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `spock-core/src/main/java/org/spockframework/runtime/SpockRuntime.java` -> **Christoph Loy** (100.0% isolated ownership) | Magnitude: 340.62
- `spock-spring/spring.gradle` -> **Björn Kautler** (100.0% isolated ownership) | Magnitude: 146.1
- `spock-specs/src/test/groovy/org/spockframework/smoke/condition/ConditionEvaluation.groovy` -> **Christoph Loy** (100.0% isolated ownership) | Magnitude: 119.58
- `spock-specs/src/test/groovy/org/spockframework/smoke/mock/TooFewInvocations.groovy` -> **Leonard Brünings** (100.0% isolated ownership) | Magnitude: 111.64
- `spock-core/src/main/java/org/spockframework/mock/runtime/MockInteraction.java` -> **Leonard Brünings** (100.0% isolated ownership) | Magnitude: 108.94

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `spock-core/src/main/java/org/spockframework/compiler/AstUtil.java` -> **Severity: 2.454** (Bridge: 0.0256 * Flux: 95.8004%)
- `spock-core/src/main/java/org/spockframework/compiler/SpecRewriter.java` -> **Severity: 2.41** (Bridge: 0.0241 * Flux: 99.8045%)
- `spock-core/src/main/java/org/spockframework/mock/ClosureParameterTypeFromVariableType.java` -> **Severity: 2.331** (Bridge: 0.0237 * Flux: 98.474%)
- `spock-core/src/main/java/spock/lang/Specification.java` -> **Severity: 1.956** (Bridge: 0.0442 * Flux: 44.2886%)
- `spock-core/src/main/java/org/spockframework/runtime/SpockExecutionContext.java` -> **Severity: 0.669** (Bridge: 0.0068 * Flux: 98.8634%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `spock-core/src/main/java/spock/lang/Specification.java` -> **Severity: 17.308** (Embedded: 0.2517 * Error Risk: 68.7597%)
- `spock-core/src/main/java/org/spockframework/util/ExceptionUtil.java` -> **Severity: 17.113** (Embedded: 0.2139 * Error Risk: 80.0%)
- `spock-core/src/main/java/org/spockframework/runtime/GroovyRuntimeUtil.java` -> **Severity: 15.263** (Embedded: 0.2071 * Error Risk: 73.6893%)
- `spock-core/src/main/java/org/spockframework/util/ReflectionUtil.java` -> **Severity: 15.21** (Embedded: 0.1909 * Error Risk: 79.6689%)
- `spock-core/src/main/java/org/spockframework/util/ObjectUtil.java` -> **Severity: 14.236** (Embedded: 0.178 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `spock-core/src/main/java/org/spockframework/runtime/SpockRuntime.java` -> **Severity: 1742.6** (Blast Radius: 17.426 * Doc Risk: 100.0%)
- `spock-core/src/main/java/org/spockframework/util/ExceptionUtil.java` -> **Severity: 1379.84** (Blast Radius: 17.248 * Doc Risk: 80.0%)
- `spock-specs/src/test/groovy/org/spockframework/EmbeddedSpecification.groovy` -> **Severity: 1230.8** (Blast Radius: 12.308 * Doc Risk: 100.0%)
- `spock-core/src/main/java/org/spockframework/runtime/GroovyRuntimeUtil.java` -> **Severity: 1182.635** (Blast Radius: 19.326 * Doc Risk: 61.194%)
- `spock-core/src/main/java/org/spockframework/util/ReflectionUtil.java` -> **Severity: 1113.137** (Blast Radius: 13.855 * Doc Risk: 80.3419%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 254 literal sites + 3 sites through wrappers = 257
- **`panics_and_aborts`:** 585 literal sites + 69 sites through wrappers = 654

- `unsupported` (function, panics_and_aborts, primitive): 23 call sites in 3 files -- `spock-core/src/main/java/org/spockframework/util/AbstractExpressionConverter.java`
- `clone` (function, panics_and_aborts, primitive): 11 call sites in 1 files -- `spock-core/src/main/java/org/spockframework/runtime/SpockExecutionContext.java`
- `execute` (function, panics_and_aborts, primitive): 7 call sites in 1 files -- `spock-core/src/main/java/org/spockframework/runtime/NamespacedExtensionStore.java`
- `sneakyThrow` (function, panics_and_aborts, primitive): 6 call sites in 3 files -- `spock-core/src/main/java/org/spockframework/util/ExceptionUtil.java`
- `threadLocalMockData` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `spock-core/src/main/java/org/spockframework/mock/runtime/mockito/MockitoMockMakerImpl.java`
- `createCondition` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `spock-core/src/main/java/org/spockframework/runtime/extension/builtin/ConditionalExtension.java`
- `getMockMakerId` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `spock-core/src/main/java/org/spockframework/mock/runtime/MockMakerRegistry.java`
- `iterationConditionResult` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `spock-core/src/main/java/org/spockframework/runtime/extension/builtin/ConditionalExtension.java`
- `syncWithThread` (function, debug_prints, primitive): 2 call sites in 1 files -- `spock-core/src/main/java/org/spockframework/runtime/extension/builtin/TimeoutInterceptor.java`
- `c` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `spock-specs/src/test/groovy/org/spockframework/smoke/GroovyCallChain.groovy`
- `c` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `spock-specs/src/test/java/org/spockframework/smoke/JavaCallChain.java`
- `currentProcessId` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `spock-core/src/main/java/org/spockframework/util/JavaProcessThreadDumpCollector.java`
*(+11 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 17339 call pairs -- scoped 32.5%, unique 1.5%, ambiguous 24.9%, external 41.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| java | 10015 | 38.8% | 2.2% | 18.9% | 40.2% |
| groovy | 7261 | 23.9% | 0.5% | 33.4% | 42.2% |
| kotlin | 50 | 18.0% | 0.0% | 16.0% | 66.0% |
| shell | 13 | 23.1% | 0.0% | 0.0% | 76.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1178 source files by call graph, 0 headers by include count, 196 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `spock-core/src/main/java/org/spockframework/runtime/SpockRuntime.java` | 65 | 68 | 68 |
| `spock-core/src/main/java/org/spockframework/runtime/SpecificationContext.java` | 61 | 65 | 67 |
| `spock-core/src/main/java/org/spockframework/mock/runtime/MockController.java` | 53 (+2 possible) | 53 | 54 |
| `spock-core/src/main/java/org/spockframework/runtime/model/SpecInfo.java` | 52 (+2 possible) | 99 | 115 |
| `spock-core/src/main/java/org/spockframework/runtime/ValueRecorder.java` | 50 | 54 | 52 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| groovy.lang | 59 | 72 | 0 |
| org.junit | 38 | 108 | 0 |
| org.springframework | 37 | 100 | 0 |
| org.opentest4j | 20 | 21 | 0 |
| org.jetbrains | 12 | 14 | 0 |
| groovy.transform | 8 | 19 | 0 |
| org.apache.tapestry5 | 6 | 10 | 0 |
| org.objectweb | 6 | 7 | 0 |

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
