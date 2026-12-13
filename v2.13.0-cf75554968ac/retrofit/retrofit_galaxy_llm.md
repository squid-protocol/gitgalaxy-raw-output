# ARCHITECTURAL_BRIEF: retrofit
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/square/retrofit` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 528 analyzed artifact(s), 46374 LOC.
- **Load-bearing artifact:** `retrofit/src/main/java/retrofit2/Retrofit.java` -- 156 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `retrofit/java-test/src/test/java/retrofit2/RequestFactoryTest.java` -- pulls in 49 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `retrofit/android-test/debug.keystore` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 1109 |
| Analyzed Artifacts (Scanned) | 528 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 581 |
| Total LOC | 46374 |
| Volatility Index | 0.002 |
| % Scanned of codebase = | 47.6% |
| Dominant Lang | JAVA |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4418 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.289 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 6.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.1797 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 20 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVA | 306 | 28151 | 58.0% |
| MARKDOWN | 36 | 0 | 6.8% |
| PLAINTEXT | 34 | 1 | 6.4% |
| XML | 32 | 0 | 6.1% |
| JAVASCRIPT | 31 | 1313 | 5.9% |
| GROOVY | 30 | 633 | 5.7% |
| CSS | 30 | 14288 | 5.7% |
| KOTLIN | 16 | 1152 | 3.0% |
| HTML | 4 | 435 | 0.8% |
| JSON | 3 | 29 | 0.6% |
| YAML | 2 | 171 | 0.4% |
| SHELL | 1 | 105 | 0.2% |
| BATCH | 1 | 71 | 0.2% |
| PROTO | 1 | 10 | 0.2% |
| TYPESCRIPT | 1 | 15 | 0.2% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 527 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 27%, Declarative / Non-Code 24%, Generic / Templated Code Files 23%, Large Core Modules (3) 5%, State Mutators Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 457 | 86.6% |
| Unknown | 1 | 0.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 69 | 13.1% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 581*

**Composition by Extension & Reason:**
- `.html`: 41x Excluded (Machine-Generated Source Code Signature: 127 LOC), 29x Excluded (Machine-Generated Source Code Signature: 120 LOC), 24x Excluded (Machine-Generated Source Code Signature: 19 LOC)
- `no_extension`: 26x Unsupported Format (.undeterminable), 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.pro`: 7x Unsupported Format (.pro)
- `.js`: 1x Excluded (Saturation: Line 1 exceeds 500 chars), 1x Excluded (Saturation: Line 3 exceeds 500 chars), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.css`: 1x Excluded (Saturation: Line 9 exceeds 500 chars), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.jar`: 1x Excluded (Explicitly Denied Extension: '.jar')
- `.processors`: 1x Unsupported Format (.processors)
- `.processor`: 1x Unsupported Format (.processor)
- `.release`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.snapshot`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 1x Excluded (Massive Static Asset Blob: 7095 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 10.8 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 82.1 | 36.4 | 48.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 11.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 2.1 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 93.1 | 7.4 | 4.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 12.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.6 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 41.0 | 0.2 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 59.6 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 272 | 93 | 1 | `retrofit/src/main/java/retrofit2/Utils.java` |
| cleanup | 47 | 31 | 0 | `retrofit/src/main/java/retrofit2/BuiltInConverters.java` |
| guards | 2948 | 273 | 14 | `retrofit/java-test/src/test/java/retrofit2/RequestFactoryTest.java` |
| danger | 1820 | 233 | 6 | `retrofit/java-test/src/test/java/retrofit2/RequestFactoryTest.java` |
| concurrency | 327 | 48 | 0 | `retrofit/kotlin-test/src/test/java/retrofit2/KotlinSuspendTest.kt` |
| connectivity | 2616 | 290 | 14 | `retrofit/java-test/src/test/java/retrofit2/RequestFactoryTest.java` |
| io | 106 | 12 | 0 | `website/public/2.x/converter-kotlinx-serialization/kotlinx-serialization/retrofit2.converter.kotlinx.serialization/index.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 2 | 1 | 0 | `gradlew` |
| time | 44 | 4 | 0 | `retrofit-mock/src/test/java/retrofit2/mock/BehaviorDelegateTest.java` |
| serialization | 24 | 8 | 0 | `website/public/2.x/converter-kotlinx-serialization/scripts/platform-content-handler.js` |
| regex | 9 | 4 | 0 | `retrofit/src/main/java/retrofit2/RequestFactory.java` |
| events | 243 | 52 | 0 | `retrofit-adapters/rxjava2/src/test/java/retrofit2/adapter/rxjava2/ObservableTest.java` |
| tests | 2992 | 126 | 16 | `retrofit/java-test/src/test/java/retrofit2/RequestFactoryTest.java` |
| docs | 301 | 112 | 2 | `retrofit/src/main/java/retrofit2/Retrofit.java` |
| debt | 256 | 46 | 0 | `retrofit/java-test/src/test/java/retrofit2/CallTest.java` |
| mutation | 5572 | 289 | 27 | `retrofit/java-test/src/test/java/retrofit2/CallTest.java` |
| dead_code | 1268 | 237 | 7 | `retrofit/java-test/src/test/java/retrofit2/RequestFactoryTest.java` |
| credential | 0 | 0 | 0 | - |
| threat | 1 | 1 | 0 | `website/public/2.x/converter-kotlinx-serialization/scripts/symbol-parameters-wrapper_deferred.js` |
| ml_ai | 12 | 4 | 0 | `retrofit-mock/src/main/java/retrofit2/mock/NetworkBehavior.java` |
| ui | 331 | 59 | 2 | `website/public/2.x/converter-kotlinx-serialization/styles/style.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.5**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `website/public/2.x/converter-kotlinx-serialization/kotlinx-serialization/retrofit2.converter.kotlinx.serialization/index.html` (Hits: 28)
- `website/public/2.x/converter-kotlinx-serialization/kotlinx-serialization/retrofit2.converter.kotlinx.serialization/as-converter-factory.html` (Hits: 27)
- `website/public/2.x/converter-kotlinx-serialization/index.html` (Hits: 26)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Retrofit.java** (`retrofit/src/main/java/retrofit2/Retrofit.java`) — 156 inbound connections
2. **Response.java** (`retrofit/src/main/java/retrofit2/Response.java`) — 115 inbound connections
3. **GET.java** (`retrofit/src/main/java/retrofit2/http/GET.java`) — 97 inbound connections
4. **Converter.java** (`retrofit/src/main/java/retrofit2/Converter.java`) — 59 inbound connections
5. **Call.java** (`retrofit/src/main/java/retrofit2/Call.java`) — 54 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **RequestFactoryTest.java** (`retrofit/java-test/src/test/java/retrofit2/RequestFactoryTest.java`) — 49 outbound dependencies
2. **RetrofitTest.java** (`retrofit/java-test/src/test/java/retrofit2/RetrofitTest.java`) — 45 outbound dependencies
3. **RequestFactory.java** (`retrofit/src/main/java/retrofit2/RequestFactory.java`) — 45 outbound dependencies
4. **MoshiConverterFactoryTest.java** (`retrofit-converters/moshi/src/test/java/retrofit2/converter/moshi/MoshiConverterFactoryTest.java`) — 36 outbound dependencies
5. **CallTest.java** (`retrofit/java-test/src/test/java/retrofit2/CallTest.java`) — 33 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `parseParameterAnnotation` **(Many-Argument Workhorses)** (@ `retrofit/src/main/java/retrofit2/RequestFactory.java`) -> Impact: **262.1** | LOC: 457
- `resolve` **(Many-Argument Workhorses)** (@ `retrofit/src/main/java/retrofit2/Utils.java`) -> Impact: **53.5** | LOC: 71
- `canonicalizeForPath` **(Stateful Encapsulated Methods)** (@ `retrofit/src/main/java/retrofit2/RequestBuilder.java`) -> Impact: **43.2** | LOC: 31
- `equals` **(Defensive Guards)** (@ `retrofit/src/main/java/retrofit2/Utils.java`) -> Impact: **42.0** | LOC: 44
  * *Intent:* /** Returns true if {@code a} and {@code b} are equal. */
- `requestBodyConverter` **(Compute Cores)** (@ `retrofit-converters/scalars/src/main/java/retrofit2/converter/scalars/ScalarsConverterFactory.java`) -> Impact: **41.6** | LOC: 27
- `parseMethodAnnotation` **(Defensive Guards)** (@ `retrofit/src/main/java/retrofit2/RequestFactory.java`) -> Impact: **37.2** | LOC: 37
- `parseAnnotations` **(Many-Argument Workhorses)** (@ `retrofit/src/main/java/retrofit2/HttpServiceMethod.java`) -> Impact: **36.2** | LOC: 85
  * *Intent:* /** * Inspects the annotations on an interface method to construct a reusable service method that * speaks HTTP. This requires potentially-expensive r...
- `getGenericSupertype` **(Many-Argument Workhorses)** (@ `retrofit/src/main/java/retrofit2/Utils.java`) -> Impact: **25.6** | LOC: 31
  * *Intent:* /** * Returns the generic supertype for {@code supertype}. For example, given a class {@code * IntegerSet}, the result for when supertype is {@code Se...
- `enqueue` **(Generic / Templated Code)** (@ `retrofit-mock/src/main/java/retrofit2/mock/BehaviorCall.java`) -> Impact: **22.8** | LOC: 60
- `enqueue` **(Generic / Templated Code)** (@ `samples/src/main/java/com/example/retrofit/ErrorHandlingAdapter.java`) -> Impact: **21.7** | LOC: 38

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Generic / Templated Code**: generic / type-parameterized (templated) function
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `retrofit/android-test` | 2 | 5022.74 | 7.09% | 0.0% |
| `retrofit/src/main/java/retrofit2` | 28 | 2286.82 | 24.8% | 36.09% |
| `retrofit/java-test/src/test/java/retrofit2` | 17 | 1871.84 | 1.42% | 0.0% |
| `retrofit-adapters/rxjava2/src/test/java/retrofit2/adapter/rxjava2` | 27 | 1300.48 | 8.22% | 0.0% |
| `retrofit-adapters/rxjava3/src/test/java/retrofit2/adapter/rxjava3` | 27 | 1298.42 | 8.45% | 0.0% |
| `retrofit-adapters/rxjava/src/test/java/retrofit2/adapter/rxjava` | 19 | 943.28 | 4.37% | 0.0% |
| `website/public/2.x/converter-kotlinx-serialization/kotlinx-serialization/retrofit2.converter.kotlinx.serialization` | 2 | 871.46 | 21.83% | 0.0% |
| `samples/src/main/java/com/example/retrofit` | 14 | 471.52 | 15.88% | 0.0% |
| `website/public/2.x/converter-kotlinx-serialization` | 2 | 456.06 | 9.31% | 0.0% |
| `retrofit-mock/src/test/java/retrofit2/mock` | 5 | 418.38 | 16.84% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `retrofit-adapters/java8/src/main/java/retrofit2/adapter/java8/Java8CallAdapterFactory.java` -> **99.9988%** Exposure
- `retrofit-adapters/guava/src/main/java/retrofit2/adapter/guava/GuavaCallAdapterFactory.java` -> **99.9608%** Exposure
- `retrofit/src/main/java/retrofit2/SkipCallbackExecutorImpl.java` -> **99.9447%** Exposure
- `retrofit/src/main/java/retrofit2/CompletableFutureCallAdapterFactory.java` -> **99.8995%** Exposure
- `retrofit/src/main/java/retrofit2/KotlinExtensions.kt` -> **99.8482%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `gradlew` -> **100.0%** Exposure
- `retrofit/src/main/java/retrofit2/Platform.java` -> **100.0%** Exposure
- `website/public/1.x/converter-jackson/script.js` -> **100.0%** Exposure
- `website/public/1.x/converter-protobuf/script.js` -> **100.0%** Exposure
- `website/public/1.x/converter-simplexml/script.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `retrofit/java-test/src/test/java/retrofit2/RequestFactoryTest.java` -> **168** Orphaned Functions | **26** Duplicates
- `retrofit/java-test/src/test/java/retrofit2/CallTest.java` -> **46** Orphaned Functions | **52** Duplicates
- `retrofit/java-test/src/test/java/retrofit2/RetrofitTest.java` -> **72** Orphaned Functions | **12** Duplicates
- `retrofit-mock/src/test/java/retrofit2/mock/CallsTest.java` -> **16** Orphaned Functions | **15** Duplicates
- `retrofit-adapters/rxjava/src/test/java/retrofit2/adapter/rxjava/ObservableThrowingSafeSubscriberTest.java` -> **10** Orphaned Functions | **11** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `5` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3197` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `retrofit/android-test/debug.keystore` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.91
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `retrofit/java-test/src/test/java/retrofit2/RequestFactoryTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.972)
- **Top Global Matches:** file_cluster_5: 6.972, file_cluster_7: 9.08, file_cluster_12: 10.192
- **Magnitude:** 764.72 | **LOC:** 3422 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **49**; blast radius 0.987; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (45.6%), Connectivity (formerly Api Exposure) (12.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `encodedPathParametersAndPathTraversal` **(Annotated & Test Methods)** (Impact: 2.7)
  * `multipartPartMapWithEncoding` **(Annotated & Test Methods)** (Impact: 2.7)
  * `multipartWithEncoding` **(Annotated & Test Methods)** (Impact: 2.6)
  * `multipartPartMap` **(Annotated & Test Methods)** (Impact: 2.6)
  * `simpleMultipart` **(Annotated & Test Methods)** (Impact: 2.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 877`, Calls & Signatures With Arguments `args: 344`, Function Declarations `func_start: 273`, Class / Struct Declarations `class_start: 176`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 213`, State Mutation `state_mutation: 42`, Duplicated Logic `duplicate_logic: 26`, Unreferenced Definitions `unreferenced_by_name: 168`
* *Architecture:* Public / Exported Surface `api: 172`, Imports & Includes `import: 49`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 147`, Test Assertions `test: 661`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.987
  * `Betweenness (structural):` 7.8e-05 | `Closeness (structural):` 0.001898
  * `Imports (Out-Degree: 26):` com.google.common.truth.Truth.assertThat, java.io.IOException, java.math.BigInteger, java.net.URI, java.util.Arrays, java.util.Arrays.asList, java.util.Collections, java.util.Collections.emptyList...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `retrofit/src/main/java/retrofit2/RequestFactory.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 11.79)
- **Top Global Matches:** file_cluster_6: 11.79, file_cluster_8: 14.421, file_cluster_4: 17.518
- **Magnitude:** 523.86 | **LOC:** 873 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **45**; blast radius 15.498; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.1%), Complexity Load (formerly Cognitive Load) (70.6%), Guard Balance (formerly Safety Score) (58.8%), Debt Markers (formerly Tech Debt) (8.6%)
- **Documentation Coverage:** 97.3684% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseParameterAnnotation` **(Many-Argument Workhorses)** (Impact: 262.1)
  * `parseMethodAnnotation` **(Defensive Guards)** (Impact: 37.2)
  * `parseParameter` **(Stateful Encapsulated Methods)** (Impact: 19.7)
  * `build` **(I/O & Config Routines)** (Impact: 19.2)
  * `parseHeaders` **(Stateful Encapsulated Methods)** (Impact: 16.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 98
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 166`, Structural Keywords (return/def/void/export) `structural_boundaries: 179`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 42`, State Mutation `state_mutation: 48`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Imports & Includes `import: 45`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.498
  * `Betweenness (structural):` 0.012684 | `Closeness (structural):` 0.137354
  * `Imports (Out-Degree: 28):` java.io.IOException, java.lang.annotation.Annotation, java.lang.reflect.Method, java.lang.reflect.ParameterizedType, java.lang.reflect.Type, java.net.URI, java.util.ArrayList, java.util.LinkedHashSet...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `website/public/2.x/converter-kotlinx-serialization/kotlinx-serialization/retrofit2.converter.kotlinx.serialization/index.html` (HTML | Tier 1)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.933)
- **Top Global Matches:** file_cluster_13: 5.933, file_cluster_2: 7.792, file_cluster_17: 8.186
- **Magnitude:** 463.15 | **LOC:** 151 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.91; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.5%), Mutation Surface (formerly State Flux) (30.8%), Complexity Load (formerly Cognitive Load) (19.9%), Connectivity (formerly Api Exposure) (13.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* File & Network I/O `io: 28`, Public / Exported Surface `api: 32`, Async & Concurrency `concurrency: 18`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.91
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` logo-icon.svg, clipboard.js, main.js, navigation-loader.js, platform-content-handler.js, prism.js, sourceset_dependencies.js, symbol-parameters-wrapper_deferred.js...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `retrofit/java-test/src/test/java/retrofit2/RetrofitTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.422)
- **Top Global Matches:** file_cluster_5: 6.422, file_cluster_12: 8.658, file_cluster_0: 9.581
- **Magnitude:** 443.14 | **LOC:** 1806 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **45**; blast radius 0.91; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (44.5%), Concurrency Surface (formerly Concurrency) (20.3%), Connectivity (formerly Api Exposure) (12.7%), Complexity Load (formerly Cognitive Load) (8.4%)
- **Documentation Coverage:** 99.1031% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `annotationParsingFailureObservedByWaitingThreads` **(Annotated & Test Methods)** (Impact: 5.2)
  * `get` **(Generic / Templated Code)** (Impact: 4.9)
  * `requestBodyConverter` **(Generic / Templated Code)** (Impact: 4.9)
  * `stringConverter` **(Generic / Templated Code)** (Impact: 4.3)
  * `callAdapterFactoryQueriedCanDelegateTwiceWithoutRecursion` **(Annotated & Test Methods)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 14
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 483`, Calls & Signatures With Arguments `args: 153`, Function Declarations `func_start: 123`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 48`, State Mutation `state_mutation: 37`, Duplicated Logic `duplicate_logic: 12`, Unreferenced Definitions `unreferenced_by_name: 72`
* *Architecture:* Public / Exported Surface `api: 117`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 45`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 80`, Documentation Blocks `doc: 1`, Test Assertions `test: 197`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 31`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.91
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` com.google.common.truth.Truth.assertThat, java.io.IOException, java.lang.annotation.Annotation, java.lang.annotation.Retention, java.lang.annotation.RetentionPolicy.RUNTIME, java.lang.reflect.ParameterizedType, java.lang.reflect.Type, java.net.MalformedURLException...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `website/public/2.x/converter-kotlinx-serialization/index.html` (HTML | Tier 1)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.93)
- **Top Global Matches:** file_cluster_13: 5.93, file_cluster_2: 7.735, file_cluster_17: 8.146
- **Magnitude:** 438.38 | **LOC:** 147 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.91; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.6%), Mutation Surface (formerly State Flux) (31.7%), Complexity Load (formerly Cognitive Load) (18.6%), Connectivity (formerly Api Exposure) (14.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* File & Network I/O `io: 26`, Public / Exported Surface `api: 32`, Async & Concurrency `concurrency: 18`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.91
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` playground.min.js, logo-icon.svg, clipboard.js, main.js, navigation-loader.js, platform-content-handler.js, prism.js, sourceset_dependencies.js...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `retrofit/java-test/src/test/java/retrofit2/CallTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.694)
- **Top Global Matches:** file_cluster_5: 6.694, file_cluster_12: 9.218, file_cluster_0: 9.477
- **Magnitude:** 408.64 | **LOC:** 1522 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **33**; blast radius 0.91; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (45.6%), Connectivity (formerly Api Exposure) (12.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `conversionProblemIncomingMaskedByConverterIsUnwrapped` **(Annotated & Test Methods)** (Impact: 3.8)
  * `fatalErrorsAreNotCaughtEnqueue` **(Annotated & Test Methods)** (Impact: 3.5)
  * `requestThrowingBeforeEnqueueFailsEnqueue` **(Annotated & Test Methods)** (Impact: 3.4)
  * `requestThrowingNonFatalErrorBeforeEnqueueFailsEnqueue` **(Annotated & Test Methods)** (Impact: 3.4)
  * `requestAfterEnqueueFailingThrows` **(Annotated & Test Methods)** (Impact: 3.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 462`, Calls & Signatures With Arguments `args: 116`, Function Declarations `func_start: 106`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, State Mutation `state_mutation: 56`, Duplicated Logic `duplicate_logic: 52`, Unreferenced Definitions `unreferenced_by_name: 46`
* *Architecture:* Public / Exported Surface `api: 104`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Test Assertions `test: 169`, Locks & Synchronization `sync_locks: 15`, Immutability (const/readonly/final) `immutability_locks: 42`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.91
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` com.google.common.truth.Truth.assertThat, java.io.IOException, java.io.InterruptedIOException, java.lang.annotation.Annotation, java.lang.reflect.Type, java.util.concurrent.CountDownLatch, java.util.concurrent.TimeUnit, java.util.concurrent.TimeUnit.SECONDS...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `website/public/2.x/converter-kotlinx-serialization/kotlinx-serialization/retrofit2.converter.kotlinx.serialization/as-converter-factory.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.141)
- **Top Global Matches:** file_cluster_13: 6.141, file_cluster_2: 7.889, file_cluster_17: 8.254
- **Magnitude:** 408.31 | **LOC:** 128 | **CtrlFlow:** 3.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.91; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.8%), Mutation Surface (formerly State Flux) (37.2%), Complexity Load (formerly Cognitive Load) (23.8%), Connectivity (formerly Api Exposure) (14.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* File & Network I/O `io: 27`, Public / Exported Surface `api: 30`, Async & Concurrency `concurrency: 18`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.91
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` logo-icon.svg, clipboard.js, main.js, navigation-loader.js, platform-content-handler.js, prism.js, sourceset_dependencies.js, symbol-parameters-wrapper_deferred.js...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `retrofit/src/main/java/retrofit2/Utils.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.814)
- **Top Global Matches:** file_cluster_5: 8.814, file_cluster_12: 11.111, file_cluster_7: 11.253
- **Magnitude:** 340.5 | **LOC:** 558 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **17**; blast radius 31.793; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (77.3%), Guard Balance (formerly Safety Score) (74.2%), Complexity Load (formerly Cognitive Load) (70.9%)
- **Documentation Coverage:** 76.7123% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolve` **(Many-Argument Workhorses)** (Impact: 53.5)
  * `equals` **(Defensive Guards)** (Impact: 42.0)
    * *Intent:* /** Returns true if {@code a} and {@code b} are equal. */
  * `getGenericSupertype` **(Many-Argument Workhorses)** (Impact: 25.6)
    * *Intent:* /** * Returns the generic supertype for {@code supertype}. For example, given a class {@code * Integ...
  * `WildcardTypeImpl` **(Compute Cores)** (Impact: 14.7)
  * `hasUnresolvableType` **(Defensive Guards)** (Impact: 14.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 99`, Structural Keywords (return/def/void/export) `structural_boundaries: 137`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, State Mutation `state_mutation: 19`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 31.793
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.175627
  * `Imports (Out-Degree: 0):` java.io.IOException, java.lang.annotation.Annotation, java.lang.reflect.Array, java.lang.reflect.GenericArrayType, java.lang.reflect.GenericDeclaration, java.lang.reflect.Method, java.lang.reflect.ParameterizedType, java.lang.reflect.Type...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `retrofit/src/main/java/retrofit2/Retrofit.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 5.941)
- **Top Global Matches:** file_cluster_5: 5.941, file_cluster_12: 8.755, file_cluster_7: 10.194
- **Magnitude:** 263.2 | **LOC:** 717 | **CtrlFlow:** 10.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **156** in-repo importer(s); it depends on **25**; blast radius 81.115; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (79.1%), Guard Balance (formerly Safety Score) (63.9%), Complexity Load (formerly Cognitive Load) (48.3%)
- **Documentation Coverage:** 19.7183% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validateServiceInterface` **(Stateful Encapsulated Methods)** (Impact: 15.7)
  * `nextRequestBodyConverter` **(Many-Argument Workhorses)** (Impact: 15.2)
    * *Intent:* /** * Returns a {@link Converter} for {@code type} to {@link RequestBody} from the available * {@lin...
  * `nextResponseBodyConverter` **(Many-Argument Workhorses)** (Impact: 13.6)
    * *Intent:* /** * Returns a {@link Converter} for {@link ResponseBody} to {@code type} from the available * {@li...
  * `loadServiceMethod` **(Defensive Guards)** (Impact: 12.9)
  * `invoke` **(Compute Cores)** (Impact: 8.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 101
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 49`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 28`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 18`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 81.115
  * `Betweenness (structural):` 0.022666 | `Closeness (structural):` 0.269673
  * `Imports (Out-Degree: 9):` java.lang.annotation.Annotation, java.lang.reflect.InvocationHandler, java.lang.reflect.Method, java.lang.reflect.Modifier, java.lang.reflect.Proxy, java.lang.reflect.Type, java.net.URL, java.util.ArrayDeque...
  * `Imported By (In-Degree: 156):` (Excluded from Brief to save tokens)

### `retrofit/src/main/java/retrofit2/RequestBuilder.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.827)
- **Top Global Matches:** file_cluster_5: 9.827, file_cluster_12: 10.208, file_cluster_7: 10.375
- **Magnitude:** 243.74 | **LOC:** 299 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 1.75; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.0%), Debt Markers (formerly Tech Debt) (88.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `canonicalizeForPath` **(Stateful Encapsulated Methods)** (Impact: 43.2)
  * `RequestBuilder` **(Many-Argument Workhorses)** (Impact: 19.6)
  * `get` **(I/O & Config Routines)** (Impact: 14.9)
  * `canonicalizeForPath` **(Stateful Encapsulated Methods)** (Impact: 14.8)
  * `addQueryParam` **(Many-Argument Workhorses)** (Impact: 10.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 93
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 37`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.75
  * `Betweenness (structural):` 0.00018 | `Closeness (structural):` 0.105548
  * `Imports (Out-Degree: 3):` java.io.IOException, java.util.regex.Pattern, javax.annotation.Nullable, okhttp3.FormBody, okhttp3.Headers, okhttp3.HttpUrl, okhttp3.MediaType, okhttp3.MultipartBody...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `website/public/2.x/converter-kotlinx-serialization/scripts/platform-content-handler.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.738)
- **Top Global Matches:** file_cluster_10: 6.738, file_cluster_15: 8.493, file_cluster_16: 9.212
- **Magnitude:** 208.68 | **LOC:** 372 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 1.141; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Guard Balance (formerly Safety Score) (58.9%), Complexity Load (formerly Cognitive Load) (41.1%), Connectivity (formerly Api Exposure) (29.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `togglePlatformDependent` **(Compute Cores)** (Impact: 20.1)
  * `handleAnchor` **(Callbacks & Closures)** (Impact: 15.4)
  * `searchForContentTarget` **(Compute Cores)** (Impact: 8.8)
  * `scrollToElementInContent` **(Callbacks & Closures)** (Impact: 8.2)
  * `filterButtonHandler` **(Compute Cores)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 68
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 26`
* *Risk/State:* State Mutation `state_mutation: 28`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.141
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.005693
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `retrofit/src/main/java/retrofit2/ParameterHandler.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.904)
- **Top Global Matches:** file_cluster_5: 6.904, file_cluster_7: 10.93, file_cluster_12: 11.165
- **Magnitude:** 205.28 | **LOC:** 459 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 1.363; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.1%), Mutation Surface (formerly State Flux) (54.2%), Complexity Load (formerly Cognitive Load) (25.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `apply` **(Compute Cores)** (Impact: 12.1)
  * `apply` **(Compute Cores)** (Impact: 12.1)
  * `apply` **(Generic / Templated Code)** (Impact: 10.0)
  * `apply` **(Generic / Templated Code)** (Impact: 9.7)
  * `apply` **(Generic / Templated Code)** (Impact: 5.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 49`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 62`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.363
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.105225
  * `Imports (Out-Degree: 3):` java.io.IOException, java.lang.reflect.Array, java.lang.reflect.Method, java.util.Map, java.util.Objects, javax.annotation.Nullable, okhttp3.MultipartBody, okhttp3.RequestBody
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `retrofit-adapters/rxjava/src/test/java/retrofit2/adapter/rxjava/ObservableThrowingSafeSubscriberTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.758)
- **Top Global Matches:** file_cluster_5: 6.758, file_cluster_7: 9.881, file_cluster_12: 10.242
- **Magnitude:** 149.6 | **LOC:** 344 | **CtrlFlow:** 4.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 0.91; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (63.3%), Complexity Load (formerly Cognitive Load) (12.6%), Connectivity (formerly Api Exposure) (11.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bodyThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 5.8)
  * `responseThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 5.8)
  * `resultThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 5.0)
  * `bodyThrowingInOnCompleteDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 4.7)
  * `responseThrowingInOnCompleteDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 11`, Duplicated Logic `duplicate_logic: 11`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 22`, Locks & Synchronization `sync_locks: 8`, Immutability (const/readonly/final) `immutability_locks: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.91
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` com.google.common.truth.Truth.assertThat, java.util.concurrent.atomic.AtomicReference, okhttp3.mockwebserver.MockResponse, okhttp3.mockwebserver.MockWebServer, okhttp3.mockwebserver.SocketPolicy.DISCONNECT_AFTER_REQUEST, org.junit.Before, org.junit.Rule, org.junit.Test...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `retrofit-adapters/rxjava2/src/test/java/retrofit2/adapter/rxjava2/FlowableThrowingTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.471)
- **Top Global Matches:** file_cluster_5: 6.471, file_cluster_7: 9.913, file_cluster_12: 10.525
- **Magnitude:** 139.24 | **LOC:** 348 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 0.91; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (64.3%), Complexity Load (formerly Cognitive Load) (29.4%), Connectivity (formerly Api Exposure) (10.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bodyThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 4.6)
  * `responseThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 4.6)
  * `resultThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.8)
  * `bodyThrowingInOnCompleteDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.5)
  * `responseThrowingInOnCompleteDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 93`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 18`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 19`
* *Defense:* Test Assertions `test: 25`, Locks & Synchronization `sync_locks: 8`, Immutability (const/readonly/final) `immutability_locks: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.91
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` com.google.common.truth.Truth.assertThat, io.reactivex.Flowable, io.reactivex.exceptions.CompositeException, io.reactivex.exceptions.Exceptions, io.reactivex.exceptions.UndeliverableException, io.reactivex.plugins.RxJavaPlugins, java.util.concurrent.atomic.AtomicReference, okhttp3.mockwebserver.MockResponse...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `retrofit-adapters/rxjava2/src/test/java/retrofit2/adapter/rxjava2/ObservableThrowingTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.566)
- **Top Global Matches:** file_cluster_5: 6.566, file_cluster_7: 9.955, file_cluster_12: 10.573
- **Magnitude:** 139.24 | **LOC:** 348 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 0.91; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (64.3%), Complexity Load (formerly Cognitive Load) (29.4%), Connectivity (formerly Api Exposure) (10.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bodyThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 4.6)
  * `responseThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 4.6)
  * `resultThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.8)
  * `bodyThrowingInOnCompleteDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.5)
  * `responseThrowingInOnCompleteDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 93`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 18`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 19`
* *Defense:* Test Assertions `test: 25`, Locks & Synchronization `sync_locks: 8`, Immutability (const/readonly/final) `immutability_locks: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.91
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` com.google.common.truth.Truth.assertThat, io.reactivex.Observable, io.reactivex.Observer, io.reactivex.disposables.Disposable, io.reactivex.exceptions.CompositeException, io.reactivex.exceptions.Exceptions, io.reactivex.exceptions.UndeliverableException, io.reactivex.plugins.RxJavaPlugins...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `retrofit-adapters/rxjava3/src/test/java/retrofit2/adapter/rxjava3/FlowableThrowingTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.515)
- **Top Global Matches:** file_cluster_5: 6.515, file_cluster_7: 9.962, file_cluster_12: 10.62
- **Magnitude:** 138.8 | **LOC:** 338 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 0.91; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (65.2%), Complexity Load (formerly Cognitive Load) (30.5%), Connectivity (formerly Api Exposure) (10.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bodyThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 4.6)
  * `responseThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 4.6)
  * `resultThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.8)
  * `bodyThrowingInOnCompleteDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.4)
  * `responseThrowingInOnCompleteDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 18`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 18`
* *Defense:* Test Assertions `test: 22`, Locks & Synchronization `sync_locks: 8`, Immutability (const/readonly/final) `immutability_locks: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.91
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` com.google.common.truth.Truth.assertThat, io.reactivex.rxjava3.core.Flowable, io.reactivex.rxjava3.exceptions.CompositeException, io.reactivex.rxjava3.exceptions.Exceptions, io.reactivex.rxjava3.plugins.RxJavaPlugins, java.util.concurrent.atomic.AtomicReference, okhttp3.mockwebserver.MockResponse, okhttp3.mockwebserver.MockWebServer...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `retrofit-adapters/rxjava3/src/test/java/retrofit2/adapter/rxjava3/ObservableThrowingTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.586)
- **Top Global Matches:** file_cluster_5: 6.586, file_cluster_7: 10.012, file_cluster_12: 10.665
- **Magnitude:** 138.8 | **LOC:** 338 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 0.91; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (65.2%), Complexity Load (formerly Cognitive Load) (30.5%), Connectivity (formerly Api Exposure) (10.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bodyThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 4.6)
  * `responseThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 4.6)
  * `resultThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.8)
  * `bodyThrowingInOnCompleteDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.4)
  * `responseThrowingInOnCompleteDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 18`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 18`
* *Defense:* Test Assertions `test: 22`, Locks & Synchronization `sync_locks: 8`, Immutability (const/readonly/final) `immutability_locks: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.91
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` com.google.common.truth.Truth.assertThat, io.reactivex.rxjava3.core.Observable, io.reactivex.rxjava3.core.Observer, io.reactivex.rxjava3.disposables.Disposable, io.reactivex.rxjava3.exceptions.CompositeException, io.reactivex.rxjava3.exceptions.Exceptions, io.reactivex.rxjava3.plugins.RxJavaPlugins, java.util.concurrent.atomic.AtomicReference...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `retrofit/src/main/java/retrofit2/OkHttpCall.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.995)
- **Top Global Matches:** file_cluster_5: 6.995, file_cluster_7: 8.427, file_cluster_12: 8.466
- **Magnitude:** 136.32 | **LOC:** 353 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 45.986; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (92.1%), Debt Markers (formerly Tech Debt) (91.6%), Guard Balance (formerly Safety Score) (62.6%), Complexity Load (formerly Cognitive Load) (30.1%)
- **Documentation Coverage:** 97.7273% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `enqueue` **(Defensive Guards)** (Impact: 11.9)
  * `parseResponse` **(Defensive Guards)** (Impact: 8.9)
  * `getRawCall` **(Defensive Guards)** (Impact: 8.2)
    * *Intent:* /** * Returns the raw call, initializing it if necessary. Throws if initializing the raw call throws...
  * `execute` **(Annotated & Test Methods)** (Impact: 3.9)
  * `isCanceled` **(Annotated & Test Methods)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 22`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 7`, Immutability (const/readonly/final) `immutability_locks: 13`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 45.986
  * `Betweenness (structural):` 0.007702 | `Closeness (structural):` 0.125628
  * `Imports (Out-Degree: 4):` java.io.IOException, java.util.Objects, javax.annotation.Nullable, javax.annotation.concurrent.GuardedBy, okhttp3.MediaType, okhttp3.Request, okhttp3.ResponseBody, okio.Buffer...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `retrofit-adapters/rxjava/src/test/java/retrofit2/adapter/rxjava/ObservableThrowingTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.612)
- **Top Global Matches:** file_cluster_5: 6.612, file_cluster_7: 9.629, file_cluster_12: 10.428
- **Magnitude:** 133.62 | **LOC:** 330 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.91; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (65.1%), Complexity Load (formerly Cognitive Load) (12.2%), Connectivity (formerly Api Exposure) (11.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bodyThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 4.8)
  * `responseThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 4.8)
  * `resultThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.9)
  * `bodyThrowingInOnCompleteDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.5)
  * `responseThrowingInOnCompleteDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 11`, Duplicated Logic `duplicate_logic: 11`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 17`
* *Defense:* Test Assertions `test: 22`, Locks & Synchronization `sync_locks: 8`, Immutability (const/readonly/final) `immutability_locks: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.91
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` com.google.common.truth.Truth.assertThat, java.util.concurrent.atomic.AtomicReference, okhttp3.mockwebserver.MockResponse, okhttp3.mockwebserver.MockWebServer, okhttp3.mockwebserver.SocketPolicy.DISCONNECT_AFTER_REQUEST, org.junit.Before, org.junit.Rule, org.junit.Test...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `retrofit-adapters/rxjava/src/test/java/retrofit2/adapter/rxjava/SingleThrowingTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.689)
- **Top Global Matches:** file_cluster_5: 6.689, file_cluster_7: 9.808, file_cluster_12: 10.824
- **Magnitude:** 125.68 | **LOC:** 293 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 0.91; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (69.7%), Complexity Load (formerly Cognitive Load) (14.0%), Connectivity (formerly Api Exposure) (10.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bodyThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 4.8)
  * `responseThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 4.8)
  * `resultThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 4.0)
  * `bodyThrowingInOnSuccessDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.5)
  * `responseThrowingInOnSuccessDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 12`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 20`
* *Defense:* Test Assertions `test: 13`, Locks & Synchronization `sync_locks: 8`, Immutability (const/readonly/final) `immutability_locks: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.91
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` com.google.common.truth.Truth.assertThat, java.util.concurrent.atomic.AtomicReference, okhttp3.mockwebserver.MockResponse, okhttp3.mockwebserver.MockWebServer, okhttp3.mockwebserver.SocketPolicy.DISCONNECT_AFTER_REQUEST, org.junit.Before, org.junit.Ignore, org.junit.Rule...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `retrofit-mock/src/test/java/retrofit2/mock/BehaviorDelegateTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.085)
- **Top Global Matches:** file_cluster_5: 7.085, file_cluster_0: 9.832, file_cluster_12: 10.281
- **Magnitude:** 123.26 | **LOC:** 338 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.91; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.2%), Concurrency Surface (formerly Concurrency) (41.7%), Connectivity (formerly Api Exposure) (9.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `asyncCanBeCanceled` **(Annotated & Test Methods)** (Impact: 2.8)
  * `asyncCanBeCanceledBeforeStart` **(Annotated & Test Methods)** (Impact: 2.6)
  * `asyncFailureTriggersFailureAfterDelay` **(Annotated & Test Methods)** (Impact: 2.5)
  * `asyncSuccessCalledAfterDelay` **(Annotated & Test Methods)** (Impact: 2.5)
  * `asyncFailureCalledAfterDelay` **(Annotated & Test Methods)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Async & Concurrency (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 39`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 24`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Test Assertions `test: 36`, Immutability (const/readonly/final) `immutability_locks: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.91
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` com.google.common.truth.Truth.assertThat, java.io.IOException, java.util.Random, java.util.concurrent.CountDownLatch, java.util.concurrent.TimeUnit, java.util.concurrent.TimeUnit.MILLISECONDS, java.util.concurrent.TimeUnit.SECONDS, java.util.concurrent.atomic.AtomicLong...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `retrofit-adapters/rxjava2/src/test/java/retrofit2/adapter/rxjava2/MaybeThrowingTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.713)
- **Top Global Matches:** file_cluster_5: 6.713, file_cluster_7: 9.991, file_cluster_12: 11.012
- **Magnitude:** 122.66 | **LOC:** 287 | **CtrlFlow:** 3.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 0.91; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (71.7%), Complexity Load (formerly Cognitive Load) (24.6%), Connectivity (formerly Api Exposure) (9.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bodyThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 4.6)
  * `responseThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 4.6)
  * `resultThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.8)
  * `bodyThrowingInOnSuccessDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.4)
  * `responseThrowingInOnSuccessDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 18`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 20`
* *Defense:* Test Assertions `test: 16`, Locks & Synchronization `sync_locks: 8`, Immutability (const/readonly/final) `immutability_locks: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.91
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` com.google.common.truth.Truth.assertThat, io.reactivex.Maybe, io.reactivex.MaybeObserver, io.reactivex.disposables.Disposable, io.reactivex.exceptions.CompositeException, io.reactivex.exceptions.Exceptions, io.reactivex.exceptions.UndeliverableException, io.reactivex.plugins.RxJavaPlugins...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `retrofit-adapters/rxjava3/src/test/java/retrofit2/adapter/rxjava3/MaybeThrowingTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.786)
- **Top Global Matches:** file_cluster_5: 6.786, file_cluster_7: 10.063, file_cluster_12: 11.137
- **Magnitude:** 122.22 | **LOC:** 280 | **CtrlFlow:** 3.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 0.91; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (73.0%), Complexity Load (formerly Cognitive Load) (25.7%), Connectivity (formerly Api Exposure) (9.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bodyThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 4.6)
  * `responseThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 4.6)
  * `resultThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.8)
  * `bodyThrowingInOnSuccessDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.3)
  * `responseThrowingInOnSuccessDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 18`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 19`
* *Defense:* Test Assertions `test: 13`, Locks & Synchronization `sync_locks: 8`, Immutability (const/readonly/final) `immutability_locks: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.91
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` com.google.common.truth.Truth.assertThat, io.reactivex.rxjava3.core.Maybe, io.reactivex.rxjava3.core.MaybeObserver, io.reactivex.rxjava3.disposables.Disposable, io.reactivex.rxjava3.exceptions.CompositeException, io.reactivex.rxjava3.exceptions.Exceptions, io.reactivex.rxjava3.plugins.RxJavaPlugins, java.util.concurrent.atomic.AtomicReference...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `retrofit-adapters/rxjava2/src/test/java/retrofit2/adapter/rxjava2/SingleThrowingTest.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.735)
- **Top Global Matches:** file_cluster_5: 6.735, file_cluster_7: 10.018, file_cluster_12: 11.062
- **Magnitude:** 120.4 | **LOC:** 284 | **CtrlFlow:** 3.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 0.91; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (72.2%), Complexity Load (formerly Cognitive Load) (25.0%), Connectivity (formerly Api Exposure) (9.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bodyThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 4.6)
  * `responseThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 4.6)
  * `resultThrowingInOnErrorDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.8)
  * `bodyThrowingInOnSuccessDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.4)
  * `responseThrowingInOnSuccessDeliveredToPlugin` **(Annotated & Test Methods)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 18`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 20`
* *Defense:* Test Assertions `test: 16`, Locks & Synchronization `sync_locks: 8`, Immutability (const/readonly/final) `immutability_locks: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.91
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` com.google.common.truth.Truth.assertThat, io.reactivex.Single, io.reactivex.SingleObserver, io.reactivex.disposables.Disposable, io.reactivex.exceptions.CompositeException, io.reactivex.exceptions.Exceptions, io.reactivex.exceptions.UndeliverableException, io.reactivex.plugins.RxJavaPlugins...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `samples/src/main/java/com/example/retrofit/JsonAndXmlConverters.java` (JAVA) | Magnitude: 33.42 | Delta: **0.138** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Imports & Includes (import: 19), Decorators, Annotations & Attributes (decorators: 14)
- `retrofit/kotlin-test/src/test/java/retrofit2/KotlinSuspendTest.kt` (KOTLIN) | Magnitude: 117.22 | Delta: **0.168** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 279), Structural Keywords (return/def/void/export) (structural_boundaries: 103), Variable Declarations (core_var_decl: 51), snake_case Names (design_snake_case: 47)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `retrofit/kotlin-test/src/test/java/retrofit2/KotlinUnitTest.java` (JAVA) | Magnitude: 12.14 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Imports & Includes (import: 9), Variable Declarations (core_var_decl: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `retrofit-adapters/rxjava/src/main/java/retrofit2/adapter/rxjava/BodyOnSubscribe.java` (JAVA) | Magnitude: 27.52 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Generics & Type Parameters (generics: 11), Imports & Includes (import: 9)
- `retrofit-adapters/scala/src/main/java/retrofit2/adapter/scala/ScalaCallAdapterFactory.java` (JAVA) | Magnitude: 5.94 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Imports & Includes (import: 9), Branches & Conditionals (branch: 4)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `retrofit/src/main/java/retrofit2/RequestFactory.java` -> **Severity: 1.131** (Bridge: 0.0127 * Flux: 89.1408%)
- `retrofit/src/main/java/retrofit2/OkHttpCall.java` -> **Severity: 0.709** (Bridge: 0.0077 * Flux: 92.0932%)
- `retrofit/src/main/java/retrofit2/Response.java` -> **Severity: 0.097** (Bridge: 0.0083 * Flux: 11.6846%)
- `retrofit-adapters/rxjava2/src/main/java/retrofit2/adapter/rxjava2/RxJava2CallAdapterFactory.java` -> **Severity: 0.019** (Bridge: 0.0002 * Flux: 99.1912%)
- `retrofit-adapters/rxjava3/src/main/java/retrofit2/adapter/rxjava3/RxJava3CallAdapterFactory.java` -> **Severity: 0.019** (Bridge: 0.0002 * Flux: 99.1912%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `retrofit/src/main/java/retrofit2/Retrofit.java` -> **Severity: 17.22** (Embedded: 0.2697 * Error Risk: 63.8559%)
- `retrofit/src/main/java/retrofit2/Utils.java` -> **Severity: 13.029** (Embedded: 0.1756 * Error Risk: 74.186%)
- `retrofit/src/main/java/retrofit2/Converter.java` -> **Severity: 12.537** (Embedded: 0.209 * Error Risk: 60.0%)
- `retrofit/src/main/java/retrofit2/http/GET.java` -> **Severity: 10.47** (Embedded: 0.2019 * Error Risk: 51.8563%)
- `retrofit/src/main/java/retrofit2/http/Header.java` -> **Severity: 9.716** (Embedded: 0.1879 * Error Risk: 51.7136%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `retrofit/src/main/java/retrofit2/OkHttpCall.java` -> **Severity: 4494.088** (Blast Radius: 45.986 * Doc Risk: 97.7273%)
- `retrofit/src/main/java/retrofit2/Utils.java` -> **Severity: 2438.914** (Blast Radius: 31.793 * Doc Risk: 76.7123%)
- `retrofit/src/main/java/retrofit2/Retrofit.java` -> **Severity: 1599.45** (Blast Radius: 81.115 * Doc Risk: 19.7183%)
- `retrofit/src/main/java/retrofit2/RequestFactory.java` -> **Severity: 1509.015** (Blast Radius: 15.498 * Doc Risk: 97.3684%)
- `retrofit/src/main/java/retrofit2/BuiltInConverters.java` -> **Severity: 856.8** (Blast Radius: 8.568 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 44 literal sites + 2 sites through wrappers = 46
- **`panics_and_aborts`:** 542 literal sites + 2 sites through wrappers = 544

- `callFailure` (function, debug_prints, primitive): 2 call sites in 1 files -- `retrofit/src/main/java/retrofit2/OkHttpCall.java`
- `request` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `retrofit/src/main/java/retrofit2/OkHttpCall.java`
- `timeout` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `retrofit/src/main/java/retrofit2/OkHttpCall.java`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 12339 call pairs -- scoped 20.6%, unique 0.3%, ambiguous 18.7%, external 60.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| java | 11448 | 20.9% | 0.3% | 18.5% | 60.4% |
| kotlin | 549 | 16.8% | 0.9% | 34.2% | 48.1% |
| javascript | 294 | 19.0% | 0.0% | 0.0% | 81.0% |
| html | 18 | 0.0% | 0.0% | 0.0% | 100.0% |
| shell | 13 | 23.1% | 0.0% | 0.0% | 76.9% |
| groovy | 11 | 0.0% | 0.0% | 36.4% | 63.6% |
| typescript | 6 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 313 source files by call graph, 0 headers by include count, 215 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `retrofit/src/main/java/retrofit2/Retrofit.java` | 111 (+15 possible) | 256 | 11 |
| `retrofit/src/main/java/retrofit2/RequestBuilder.java` | 48 (+17 possible) | 171 | 3 |
| `retrofit/src/main/java/retrofit2/Utils.java` | 27 (+3 possible) | 33 | 19 |
| `retrofit/src/main/java/retrofit2/Response.java` | 26 (+66 possible) | 65 | 5 |
| `retrofit-adapters/guava/src/main/java/retrofit2/adapter/guava/GuavaCallAdapterFactory.java` | 18 (+1 possible) | 43 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| org.junit | 116 | 410 | 0 |
| com.google.common | 94 | 121 | 0 |
| okhttp3.mockwebserver | 87 | 209 | 0 |
| okhttp3.ResponseBody | 65 | 65 | 0 |
| io.reactivex | 62 | 219 | 0 |
| okhttp3.RequestBody | 45 | 45 | 0 |
| okhttp3.MediaType | 31 | 31 | 0 |
| okhttp3.HttpUrl | 17 | 17 | 0 |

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
