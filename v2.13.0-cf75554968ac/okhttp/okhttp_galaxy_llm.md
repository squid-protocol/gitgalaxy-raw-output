# ARCHITECTURAL_BRIEF: okhttp
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/square/okhttp` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 720 analyzed artifact(s), 102193 LOC.
- **Load-bearing artifact:** `okhttp/src/commonJvmAndroid/kotlin/okhttp3/OkHttpClient.kt` -- 160 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `okhttp/src/jvmTest/kotlin/okhttp3/CallTest.kt` -- pulls in 124 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `okhttp/src/jvmTest/kotlin/okhttp3/URLConnectionTest.kt` at magnitude 923.74 (structural weight, not risk).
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
| Total Artifacts | 794 |
| Analyzed Artifacts (Scanned) | 720 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 74 |
| Total LOC | 102193 |
| Volatility Index | 0.004 |
| % Scanned of codebase = | 90.7% |
| Dominant Lang | KOTLIN |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4686 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1333 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 14.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.4327 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 57 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| KOTLIN | 566 | 97927 | 78.6% |
| JAVA | 70 | 2834 | 9.7% |
| MARKDOWN | 35 | 0 | 4.9% |
| PLAINTEXT | 17 | 0 | 2.4% |
| XML | 11 | 0 | 1.5% |
| JSON | 8 | 449 | 1.1% |
| SHELL | 7 | 342 | 1.0% |
| YAML | 4 | 437 | 0.6% |
| BATCH | 2 | 204 | 0.3% |

## 4.1 SOURCE ENCODINGS
All 720 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 19%, Declarative / Non-Code 17%, Data / Markup / Trivial 16%, Encapsulated Accessors Files 10%, Parameter Forwarders Files 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 668 | 92.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 52 | 7.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 74*

**Composition by Extension & Reason:**
- `.md`: 22x Excluded (ignored directory: docs)
- `.api`: 15x Excluded (Unsupported Extension: '.api')
- `.png`: 9x Excluded (Explicitly Denied Extension: '.png')
- `no_extension`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.pro`: 3x Excluded (Unsupported Extension: '.pro'), 1x Unsupported Format (.pro)
- `.kt`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: .vscode)
- `.properties`: 1x Excluded (Machine-Generated Source Code Signature: 4 LOC), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.config`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.list`: 2x Unsupported Format (.list)
- `.xml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.css`: 1x Excluded (ignored directory: docs)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.jar`: 1x Excluded (Explicitly Denied Extension: '.jar')
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 97.4 | 10.7 | 5.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 88.5 | 34.7 | 48.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 32.8 | 4.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 6.5 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 94.4 | 7.6 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 99.6 | 1.7 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 27.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.5 | 0.3 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 6.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 71.5 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 2.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 977 | 232 | 4 | `okhttp/src/jvmTest/kotlin/okhttp3/HttpUrlTest.kt` |
| cleanup | 671 | 172 | 2 | `okhttp/src/jvmTest/kotlin/okhttp3/internal/cache/DiskLruCacheTest.kt` |
| guards | 4855 | 509 | 18 | `mockwebserver/src/main/kotlin/mockwebserver3/MockWebServer.kt` |
| danger | 2382 | 354 | 7 | `okhttp/src/jvmTest/kotlin/okhttp3/internal/http2/HpackTest.kt` |
| concurrency | 386 | 89 | 1 | `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/cache/DiskLruCache.kt` |
| connectivity | 2015 | 305 | 8 | `mockwebserver/src/main/kotlin/mockwebserver3/MockResponse.kt` |
| io | 191 | 55 | 0 | `mockwebserver/src/test/java/mockwebserver3/MockWebServerTest.kt` |
| crypto | 0 | 0 | 0 | - |
| ipc | 10 | 4 | 0 | `maven-tests/mvnw` |
| time | 373 | 71 | 0 | `okhttp-testing-support/src/main/kotlin/okhttp3/EventListenerAdapter.kt` |
| serialization | 15 | 9 | 0 | `android-test/src/androidDeviceTest/java/okhttp/android/test/OkHttpTest.kt` |
| regex | 219 | 30 | 0 | `okhttp-logging-interceptor/src/test/java/okhttp3/logging/HttpLoggingInterceptorTest.kt` |
| events | 148 | 33 | 0 | `okhttp/src/jvmTest/kotlin/okhttp3/CallTest.kt` |
| tests | 11005 | 219 | 27 | `okhttp/src/jvmTest/kotlin/okhttp3/CallTest.kt` |
| docs | 1853 | 364 | 7 | `okhttp/src/commonJvmAndroid/kotlin/okhttp3/OkHttpClient.kt` |
| debt | 650 | 160 | 2 | `okhttp/src/jvmTest/kotlin/okhttp3/KotlinSourceModernTest.kt` |
| mutation | 19481 | 558 | 69 | `okhttp/src/jvmTest/kotlin/okhttp3/CallTest.kt` |
| dead_code | 3500 | 365 | 11 | `okhttp/src/jvmTest/kotlin/okhttp3/URLConnectionTest.kt` |
| credential | 228 | 18 | 0 | `samples/guide/src/main/java/okhttp3/recipes/CustomTrust.java` |
| threat | 2 | 2 | 0 | `okhttp/src/jvmTest/resources/web-platform-test-toascii.json` |
| ml_ai | 226 | 45 | 0 | `okhttp/src/jvmTest/kotlin/okhttp3/internal/concurrent/TaskRunnerTest.kt` |
| ui | 3 | 1 | 0 | `mockwebserver-junit5/src/main/kotlin/mockwebserver3/junit5/internal/StartStopExtension.kt` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `mockwebserver/src/test/java/mockwebserver3/MockWebServerTest.kt` (Hits: 34)
- `mockwebserver-deprecated/src/test/java/okhttp3/mockwebserver/MockWebServerTest.kt` (Hits: 29)
- `maven-tests/mvnw` (Hits: 11)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **OkHttpClient.kt** (`okhttp/src/commonJvmAndroid/kotlin/okhttp3/OkHttpClient.kt`) — 160 inbound connections
2. **Request.kt** (`okhttp/src/commonJvmAndroid/kotlin/okhttp3/Request.kt`) — 127 inbound connections
3. **Response.kt** (`okhttp/src/commonJvmAndroid/kotlin/okhttp3/Response.kt`) — 94 inbound connections
4. **HttpUrl.kt** (`okhttp/src/commonJvmAndroid/kotlin/okhttp3/HttpUrl.kt`) — 93 inbound connections
5. **Headers.kt** (`okhttp/src/commonJvmAndroid/kotlin/okhttp3/Headers.kt`) — 77 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **CallTest.kt** (`okhttp/src/jvmTest/kotlin/okhttp3/CallTest.kt`) — 124 outbound dependencies
2. **OkHttpTest.kt** (`android-test/src/androidDeviceTest/java/okhttp/android/test/OkHttpTest.kt`) — 96 outbound dependencies
3. **EventListenerTest.kt** (`okhttp/src/jvmTest/kotlin/okhttp3/EventListenerTest.kt`) — 89 outbound dependencies
4. **URLConnectionTest.kt** (`okhttp/src/jvmTest/kotlin/okhttp3/URLConnectionTest.kt`) — 86 outbound dependencies
5. **HttpOverHttp2Test.kt** (`okhttp/src/jvmTest/kotlin/okhttp3/internal/http2/HttpOverHttp2Test.kt`) — 83 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `constructor` **(Many-Argument Workhorses)** (@ `okhttp-testing-support/src/main/kotlin/okhttp3/testing/PlatformRule.kt`) -> Impact: **102.4** | LOC: 455
- `writeCanonicalized` **(Many-Argument Workhorses)** (@ `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/url/-Url.kt`) -> Impact: **101.2** | LOC: 63
- `constructor` **(Stateful Encapsulated Methods)** (@ `okhttp-logging-interceptor/src/main/kotlin/okhttp3/logging/HttpLoggingInterceptor.kt`) -> Impact: **95.5** | LOC: 327
- `constructor` **(Stateful Encapsulated Methods)** (@ `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/http2/Hpack.kt`) -> Impact: **84.5** | LOC: 289
- `constructor` **(Stateful Encapsulated Methods)** (@ `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/http2/Hpack.kt`) -> Impact: **77.7** | LOC: 233
- `intercept` **(Compute Cores)** (@ `okhttp-logging-interceptor/src/main/kotlin/okhttp3/logging/HttpLoggingInterceptor.kt`) -> Impact: **72.0** | LOC: 167
- `parse` **(Many-Argument Workhorses)** (@ `okhttp/src/commonJvmAndroid/kotlin/okhttp3/HttpUrl.kt`) -> Impact: **60.6** | LOC: 172
- `parse` **(Many-Argument Workhorses)** (@ `okhttp/src/commonJvmAndroid/kotlin/okhttp3/Cookie.kt`) -> Impact: **57.0** | LOC: 141
- `messageDone` **(Many-Argument Workhorses)** (@ `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/connection/RealCall.kt`) -> Impact: **55.0** | LOC: 42
  * *Intent:* /** * Releases resources held with the request or response of [exchange]. This should be called when * the request completes normally or when it fails...
- `intercept` **(Compute Cores)** (@ `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/http/CallServerInterceptor.kt`) -> Impact: **53.4** | LOC: 162

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `okhttp/src/jvmTest/kotlin/okhttp3` | 85 | 7215.9 | 9.88% | 81.09% |
| `okhttp/src/commonJvmAndroid/kotlin/okhttp3` | 40 | 3746.0 | 20.7% | 4.57% |
| `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/http2` | 15 | 1921.4 | 14.77% | 16.88% |
| `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/connection` | 21 | 1348.52 | 12.47% | 24.59% |
| `okhttp/src/jvmTest/kotlin/okhttp3/internal/http2` | 9 | 1133.52 | 13.28% | 76.79% |
| `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal` | 12 | 979.08 | 17.59% | 58.86% |
| `okhttp-testing-support/src/main/kotlin/okhttp3` | 30 | 977.28 | 10.53% | 43.54% |
| `mockwebserver/src/main/kotlin/mockwebserver3` | 9 | 966.74 | 13.47% | 0.0% |
| `samples/guide/src/main/java/okhttp3/recipes` | 30 | 750.14 | 7.81% | 59.35% |
| `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/cache` | 5 | 750.06 | 17.39% | 21.03% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `okhttp-testing-support/src/main/kotlin/okhttp3/DelegatingSSLSession.kt` -> **100.0%** Exposure
- `okhttp/src/jvmTest/kotlin/okhttp3/KotlinSourceModernTest.kt` -> **100.0%** Exposure
- `okhttp/src/jvmTest/kotlin/okhttp3/ResponseBodyJvmTest.kt` -> **100.0%** Exposure
- `okhttp/src/jvmTest/kotlin/okhttp3/ResponseBodyTest.kt` -> **100.0%** Exposure
- `samples/guide/src/main/java/okhttp3/recipes/PrintEvents.java` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `build-logic/src/main/kotlin/okhttp.publish-conventions.gradle.kts` -> **100.0%** Exposure
- `mockwebserver-deprecated/src/main/kotlin/okhttp3/mockwebserver/RecordedRequest.kt` -> **100.0%** Exposure
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/publicsuffix/PublicSuffixDatabase.kt` -> **100.0%** Exposure
- `gradlew` -> **100.0%** Exposure
- `build-logic/src/main/kotlin/okhttp.jvm-conventions.gradle.kts` -> **99.9999%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `okhttp/src/jvmTest/kotlin/okhttp3/URLConnectionTest.kt` -> **217** Orphaned Functions | **11** Duplicates
- `okhttp/src/jvmTest/kotlin/okhttp3/CallTest.kt` -> **191** Orphaned Functions | **14** Duplicates
- `okhttp/src/jvmTest/kotlin/okhttp3/CacheTest.kt` -> **154** Orphaned Functions | **0** Duplicates
- `okhttp/src/jvmTest/kotlin/okhttp3/HttpUrlTest.kt` -> **131** Orphaned Functions | **0** Duplicates
- `okhttp/src/jvmTest/kotlin/okhttp3/internal/cache/DiskLruCacheTest.kt` -> **101** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `okhttp-tls/src/main/kotlin/okhttp3/tls/Certificates.kt` -> **100.0%** Exposure
- `okhttp-tls/src/main/kotlin/okhttp3/tls/HeldCertificate.kt` -> **100.0%** Exposure
- `okhttp-tls/src/test/java/okhttp3/tls/HeldCertificateTest.kt` -> **100.0%** Exposure
- `okhttp/src/jvmTest/kotlin/okhttp3/internal/RecordingAuthenticator.kt` -> **100.0%** Exposure
- `okhttp/src/jvmTest/kotlin/okhttp3/internal/tls/HostnameVerifierTest.kt` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `5` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `6603` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `okhttp/src/jvmTest/kotlin/okhttp3/URLConnectionTest.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.78)
- **Top Global Matches:** file_cluster_13: 8.78, file_cluster_12: 9.154, file_cluster_16: 9.328
- **Magnitude:** 923.74 | **LOC:** 4543 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **86**; blast radius 0.596; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.9%), Guard Balance (formerly Safety Score) (45.0%), Mutation Surface (formerly State Flux) (38.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (14.1%)
- **Documentation Coverage:** 92.5806% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `doUpload` **(Stateful Encapsulated Methods)** (Impact: 21.3)
  * `testRedirect` **(Stateful Encapsulated Methods)** (Impact: 17.6)
  * `writeTo` **(Compute Cores)** (Impact: 10.6)
  * `intercept` **(Defensive Guards)** (Impact: 9.1)
  * `authCallsForHeader` **(Stateful Encapsulated Methods)** (Impact: 8.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 195
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 435`, Calls & Signatures With Arguments `args: 327`, Function Declarations `func_start: 309`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 157`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 7`, Duplicated Logic `duplicate_logic: 11`, Unreferenced Definitions `unreferenced_by_name: 217`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 4`, Imports & Includes `import: 86`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 29`, Test Assertions `test: 625`, Locks & Synchronization `sync_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.596
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 29):` assertk.assertThat, assertk.assertions.contains, assertk.assertions.isEqualTo, assertk.assertions.isFalse, assertk.assertions.isGreaterThanOrEqualTo, assertk.assertions.isIn, assertk.assertions.isInstanceOf, assertk.assertions.isLessThan...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `okhttp/src/jvmTest/kotlin/okhttp3/CallTest.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.739)
- **Top Global Matches:** file_cluster_13: 7.739, file_cluster_15: 8.541, file_cluster_11: 8.701
- **Magnitude:** 836.36 | **LOC:** 4983 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **124**; blast radius 0.596; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.0%), Guard Balance (formerly Safety Score) (43.7%), Mutation Surface (formerly State Flux) (40.9%)
- **Documentation Coverage:** 92.79% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `requestBody` **(Stateful Encapsulated Methods)** (Impact: 9.1)
  * `serverHalfClosingBeforeResponse` **(Annotated & Test Methods)** (Impact: 5.5)
  * `configureClientAndServerProxies` **(Stateful Encapsulated Methods)** (Impact: 5.4)
    * *Intent:* /** Use a proxy to fake IPv6 connectivity, even if localhost doesn't have IPv6. */
  * `noRecoveryFromTlsHandshakeFailureWhenTlsFallbackIsDisabled` **(I/O & Config Routines)** (Impact: 5.0)
  * `recoverWhenRetryOnConnectionFailureIsTrue` **(Annotated & Test Methods)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 227
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 500`, Calls & Signatures With Arguments `args: 307`, Function Declarations `func_start: 272`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 201`, FIXME / HACK Markers `fragile_debt: 5`, Duplicated Logic `duplicate_logic: 14`, Unreferenced Definitions `unreferenced_by_name: 191`
* *Architecture:* Imports & Includes `import: 124`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 30`, Test Assertions `test: 807`, Locks & Synchronization `sync_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.596
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 41):` assertk.all, assertk.assertThat, assertk.assertions.contains, assertk.assertions.containsExactly, assertk.assertions.doesNotContain, assertk.assertions.hasMessage, assertk.assertions.hasSize, assertk.assertions.index...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `okhttp/src/commonJvmAndroid/kotlin/okhttp3/HttpUrl.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.238)
- **Top Global Matches:** file_cluster_12: 7.238, file_cluster_5: 8.963, file_cluster_16: 9.486
- **Magnitude:** 679.4 | **LOC:** 1817 | **CtrlFlow:** 12.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **93** in-repo importer(s); it depends on **25**; blast radius 25.221; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (63.7%), Complexity Load (formerly Cognitive Load) (47.6%), Connectivity (formerly Api Exposure) (25.6%)
- **Documentation Coverage:** 64.4928% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 60.6)
  * `schemeDelimiterOffset` **(Stateful Encapsulated Methods)** (Impact: 19.2)
    * *Intent:* /** * Returns the index of the ':' in `input` that is after scheme characters. Returns -1 if * `inpu...
  * `toString` **(I/O & Config Routines)** (Impact: 17.4)
  * `push` **(Stateful Encapsulated Methods)** (Impact: 16.2)
    * *Intent:* /** Adds a path segment. If the input is ".." or equivalent, this pops a path segment. */
  * `resolvePath` **(Stateful Encapsulated Methods)** (Impact: 15.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 76 instances
* *State Mutation (weighted view):* 276
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 113`, Structural Keywords (return/def/void/export) `structural_boundaries: 172`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 86`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 124`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 26`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 50`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 25.221
  * `Betweenness (structural):` 0.006819 | `Closeness (structural):` 0.251597
  * `Imports (Out-Degree: 5):` java.net.MalformedURLException, java.net.URI, java.net.URISyntaxException, java.net.URL, okhttp3.HttpUrl.Companion.toHttpUrl, okhttp3.HttpUrl.Companion.toHttpUrlOrNull, okhttp3.internal.canParseAsIpAddress, okhttp3.internal.delimiterOffset...
  * `Imported By (In-Degree: 93):` (Excluded from Brief to save tokens)

### `okhttp/src/jvmTest/kotlin/okhttp3/KotlinSourceModernTest.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.708)
- **Top Global Matches:** file_cluster_0: 7.708, file_cluster_13: 7.856, file_cluster_11: 8.187
- **Magnitude:** 557.94 | **LOC:** 1466 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **69**; blast radius 1.869; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (99.6%), Guard Balance (formerly Safety Score) (57.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (39.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `eventListener` **(Interface Declarations)** (Impact: 6.2)
  * `withWriteTimeout` **(Compute Cores)** (Impact: 3.5)
  * `call` **(Generic / Templated Code)** (Impact: 2.9)
  * `webSocketListener` **(Annotated & Test Methods)** (Impact: 2.9)
  * `connectFailed` **(Parameter Forwarders)** (Impact: 2.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 257`, Calls & Signatures With Arguments `args: 171`, Function Declarations `func_start: 167`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 257`, TODO / Stub Markers `planned_debt: 123`, Duplicated Logic `duplicate_logic: 7`, Unreferenced Definitions `unreferenced_by_name: 91`
* *Architecture:* File & Network I/O `io: 9`, Imports & Includes `import: 69`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Test Assertions `test: 69`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.869
  * `Betweenness (structural):` 0.003472 | `Closeness (structural):` 0.024008
  * `Imports (Out-Degree: 43):` java.io.File, java.io.IOException, java.math.BigInteger, java.net.CookieHandler, java.net.InetAddress, java.net.InetSocketAddress, java.net.Proxy, java.net.ProxySelector...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `mockwebserver/src/main/kotlin/mockwebserver3/MockWebServer.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.208)
- **Top Global Matches:** file_cluster_4: 6.208, file_cluster_12: 10.037, file_cluster_16: 10.925
- **Magnitude:** 556.34 | **LOC:** 1295 | **CtrlFlow:** 13.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **62** in-repo importer(s); it depends on **66**; blast radius 5.956; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Guard Balance (formerly Safety Score) (59.4%), Complexity Load (formerly Cognitive Load) (55.4%), Connectivity (formerly Api Exposure) (24.7%)
- **Documentation Coverage:** 56.9767% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readRequest` **(Many-Argument Workhorses)** (Impact: 39.5)
  * `readRequest` **(Compute Cores)** (Impact: 32.3)
  * `handle` **(I/O & Config Routines)** (Impact: 27.1)
  * `writeResponse` **(Many-Argument Workhorses)** (Impact: 26.9)
  * `processOneRequest` **(Compute Cores)** (Impact: 22.8)
    * *Intent:* /** * Reads a request and writes its response. Returns true if further calls should be attempted * o...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 60 instances
* *State Mutation (weighted view):* 204
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 190`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 84`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 66`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 26`, Locks & Synchronization `sync_locks: 11`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.956
  * `Betweenness (structural):` 0.00817 | `Closeness (structural):` 0.069841
  * `Imports (Out-Degree: 26):` java.io.Closeable, java.io.IOException, java.net.InetAddress, java.net.InetSocketAddress, java.net.ProtocolException, java.net.Proxy, java.net.ServerSocket, java.net.Socket...
  * `Imported By (In-Degree: 62):` (Excluded from Brief to save tokens)

### `okhttp/src/jvmTest/kotlin/okhttp3/CacheTest.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.873)
- **Top Global Matches:** file_cluster_13: 7.873, file_cluster_12: 8.331, file_cluster_16: 8.573
- **Magnitude:** 491.14 | **LOC:** 4261 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 66.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **53**; blast radius 0.596; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (97.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (65.6%), Guard Balance (formerly Safety Score) (43.2%), Mutation Surface (formerly State Flux) (12.0%)
- **Documentation Coverage:** 91.4439% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assertCached` **(Many-Argument Workhorses)** (Impact: 13.2)
  * `testRequestMethod` **(Many-Argument Workhorses)** (Impact: 12.7)
  * `requestBodyOrNull` **(Stateful Encapsulated Methods)** (Impact: 7.5)
  * `temporaryRedirectCachedWithCachingHeader` **(Stateful Encapsulated Methods)** (Impact: 3.8)
  * `assertClientSuppliedCondition` **(Stateful Encapsulated Methods)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 255`, Calls & Signatures With Arguments `args: 197`, Function Declarations `func_start: 187`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 37`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 154`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 53`
* *Defense:* Documentation Blocks `doc: 19`, Test Assertions `test: 630`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.596
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 23):` assertk.assertThat, assertk.assertions.containsExactly, assertk.assertions.isCloseTo, assertk.assertions.isEmpty, assertk.assertions.isEqualTo, assertk.assertions.isFalse, assertk.assertions.isNotNull, assertk.assertions.isNull...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/cache/DiskLruCache.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.756)
- **Top Global Matches:** file_cluster_12: 7.756, file_cluster_16: 8.4, file_cluster_13: 9.344
- **Magnitude:** 475.6 | **LOC:** 1122 | **CtrlFlow:** 16.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **26**; blast radius 0.875; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (84.9%), Guard Balance (formerly Safety Score) (59.4%), Complexity Load (formerly Cognitive Load) (32.8%), Connectivity (formerly Api Exposure) (18.3%)
- **Documentation Coverage:** 39.5349% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `completeEdit` **(Many-Argument Workhorses)** (Impact: 36.4)
  * `readJournalLine` **(Stateful Encapsulated Methods)** (Impact: 23.6)
  * `edit` **(Compute Cores)** (Impact: 21.9)
    * *Intent:* /** Returns an editor for the entry named [key], or null if another edit is in progress. */
  * `removeEntry` **(Stateful Encapsulated Methods)** (Impact: 12.1)
  * `readJournal` **(I/O & Config Routines)** (Impact: 11.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 50 instances
* *State Mutation (weighted view):* 168
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 175`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 68`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 41`, Test Assertions `test: 3`, Locks & Synchronization `sync_locks: 28`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.875
  * `Betweenness (structural):` 0.000849 | `Closeness (structural):` 0.111913
  * `Imports (Out-Degree: 8):` java.io.Closeable, java.io.EOFException, java.io.Flushable, java.io.IOException, okhttp3.internal.cache.DiskLruCache.Editor, okhttp3.internal.closeQuietly, okhttp3.internal.concurrent.Lockable, okhttp3.internal.concurrent.Task...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `okhttp/src/commonJvmAndroid/kotlin/okhttp3/OkHttpClient.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.73)
- **Top Global Matches:** file_cluster_12: 7.73, file_cluster_5: 8.386, file_cluster_10: 9.624
- **Magnitude:** 436.56 | **LOC:** 1395 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **160** in-repo importer(s); it depends on **31**; blast radius 21.157; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.3%), Complexity Load (formerly Cognitive Load) (46.7%), Connectivity (formerly Api Exposure) (46.5%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `protocols` **(Defensive Guards)** (Impact: 7.2)
    * *Intent:* * * [Protocol.HTTP_1_0] is not supported in this set. Requests are initiated with `HTTP/1.1`. If * t...
  * `init` **(I/O & Config Routines)** (Impact: 6.2)
  * `sslSocketFactory` **(Compute Cores)** (Impact: 5.8)
    * *Intent:* * Trust managers targeting Android must also define a method that has this signature: * * ```java * ...
  * `sslSocketFactory` **(Defensive Guards)** (Impact: 5.2)
    * *Intent:* /** * Sets the socket factory used to secure HTTPS connections. If unset, the system default will * ...
  * `address` **(Compute Cores)** (Impact: 4.1)
    * *Intent:* /** * Creates an [Address] of out of the provided [HttpUrl] * that uses this client’s DNS, TLS, and ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 206
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 83`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 132`
* *Architecture:* Public / Exported Surface `api: 48`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 55`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.157
  * `Betweenness (structural):` 0.051932 | `Closeness (structural):` 0.272703
  * `Imports (Out-Degree: 12):` java.net.Proxy, java.net.ProxySelector, java.net.Socket, java.time.Duration, java.util.Random, java.util.concurrent.ExecutorService, java.util.concurrent.TimeUnit, java.util.concurrent.TimeUnit.MILLISECONDS...
  * `Imported By (In-Degree: 160):` (Excluded from Brief to save tokens)

### `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/http2/Hpack.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.065)
- **Top Global Matches:** file_cluster_4: 7.065, file_cluster_6: 10.574, file_cluster_12: 11.633
- **Magnitude:** 435.62 | **LOC:** 676 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **15**; blast radius 0.802; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Complexity Load (formerly Cognitive Load) (68.6%), Guard Balance (formerly Safety Score) (62.1%), Debt Markers (formerly Tech Debt) (55.3%)
- **Documentation Coverage:** 83.8235% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Stateful Encapsulated Methods)** (Impact: 84.5)
  * `constructor` **(Stateful Encapsulated Methods)** (Impact: 77.7)
  * `writeHeaders` **(Compute Cores)** (Impact: 29.4)
    * *Intent:* /** * This does not use "never indexed" semantics for sensitive headers. * * http://tools.ietf.org/h...
  * `insertIntoDynamicTable` **(Stateful Encapsulated Methods)** (Impact: 12.3)
    * *Intent:* /** index == -1 when new. */
  * `readInt` **(Compute Cores)** (Impact: 9.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 55`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Imports & Includes `import: 15`
* *Defense:* Documentation Blocks `doc: 10`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.802
  * `Betweenness (structural):` 0.000874 | `Closeness (structural):` 0.09066
  * `Imports (Out-Degree: 5):` java.io.IOException, java.util.Arrays, okhttp3.internal.HEADER_LIMIT, okhttp3.internal.and, okhttp3.internal.http2.Header.Companion.RESPONSE_STATUS, okhttp3.internal.http2.Header.Companion.TARGET_AUTHORITY, okhttp3.internal.http2.Header.Companion.TARGET_METHOD, okhttp3.internal.http2.Header.Companion.TARGET_PATH...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/http2/Http2Connection.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.948)
- **Top Global Matches:** file_cluster_16: 7.948, file_cluster_10: 8.138, file_cluster_12: 8.275
- **Magnitude:** 417.76 | **LOC:** 1047 | **CtrlFlow:** 9.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **25**; blast radius 1.096; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.4%), Guard Balance (formerly Safety Score) (57.3%), Complexity Load (formerly Cognitive Load) (28.5%), Connectivity (formerly Api Exposure) (28.0%)
- **Documentation Coverage:** 61.6162% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `newStream` **(Many-Argument Workhorses)** (Impact: 20.2)
  * `applyAndAckSettings` **(Many-Argument Workhorses)** (Impact: 16.4)
    * *Intent:* /** * Apply inbound settings and send an acknowledgement to the peer that provided them. * * We need...
  * `headers` **(Many-Argument Workhorses)** (Impact: 15.8)
  * `writeData` **(Many-Argument Workhorses)** (Impact: 15.4)
    * *Intent:* /** * Callers of this method are not thread safe, and sometimes on application threads. Most often, ...
  * `ping` **(Many-Argument Workhorses)** (Impact: 11.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *Api Near Db Sink:* 4 instances
* *State Mutation (weighted view):* 115
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 140`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 49`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 45`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 35`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.096
  * `Betweenness (structural):` 0.0064 | `Closeness (structural):` 0.134826
  * `Imports (Out-Degree: 16):` java.io.Closeable, java.io.IOException, java.io.InterruptedIOException, java.util.concurrent.TimeUnit, okhttp3.Headers, okhttp3.internal.EMPTY_BYTE_ARRAY, okhttp3.internal.closeQuietly, okhttp3.internal.concurrent.Lockable...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `okhttp/src/jvmTest/kotlin/okhttp3/internal/cache/DiskLruCacheTest.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.0)
- **Top Global Matches:** file_cluster_5: 8.0, file_cluster_7: 8.21, file_cluster_12: 8.27
- **Magnitude:** 407.54 | **LOC:** 2160 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **31**; blast radius 0.596; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.8%), Guard Balance (formerly Safety Score) (47.2%), Mutation Surface (formerly State Flux) (31.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (15.0%)
- **Documentation Coverage:** 97.1631% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createJournalWithHeader` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `trimToSizeWithActiveEdit` **(Annotated & Test Methods)** (Impact: 6.0)
    * *Intent:* /** * We had a long-lived bug where [DiskLruCache.trimToSize] could infinite loop if entries * being...
  * `fun` **(Annotated & Test Methods)** (Impact: 6.0)
  * `fun` **(Annotated & Test Methods)** (Impact: 6.0)
  * `evictAllDoesntInterruptPartialRead` **(Annotated & Test Methods)** (Impact: 5.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 179`, Calls & Signatures With Arguments `args: 159`, Function Declarations `func_start: 141`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 92`, State Mutation `state_mutation: 63`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 101`
* *Architecture:* Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 10`, Test Assertions `test: 450`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 62`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.596
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` app.cash.burst.Burst, assertk.assertThat, assertk.assertions.isEqualTo, assertk.assertions.isFalse, assertk.assertions.isNull, assertk.assertions.isSameInstanceAs, assertk.assertions.isTrue, assertk.fail...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `okhttp/src/jvmTest/kotlin/okhttp3/EventListenerTest.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.652)
- **Top Global Matches:** file_cluster_12: 8.652, file_cluster_13: 9.032, file_cluster_0: 9.297
- **Magnitude:** 364.64 | **LOC:** 2538 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **89**; blast radius 0.596; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (97.1%), Debt Markers (formerly Tech Debt) (66.3%), Guard Balance (formerly Safety Score) (46.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (26.4%)
- **Documentation Coverage:** 87.6712% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assertBytesReadWritten` **(Many-Argument Workhorses)** (Impact: 24.6)
  * `assertSuccessfulEventOrder` **(Stateful Encapsulated Methods)** (Impact: 8.1)
  * `requestBodyMultipleFailuresReportedOnlyOnce` **(Annotated & Test Methods)** (Impact: 5.8)
  * `timeToFirstByte` **(I/O & Config Routines)** (Impact: 5.8)
    * *Intent:* /** * Test to confirm that events are reported at the time they occur and no earlier and no later. *...
  * `aggregateEventListenerIsComplete` **(Annotated & Test Methods)** (Impact: 5.5)
    * *Intent:* /** Reflectively call every event function to confirm it is correctly forwarded. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 628`, Calls & Signatures With Arguments `args: 117`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 48`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 70`
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 89`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 9`, Test Assertions `test: 247`, Resource Cleanup (close/free/dispose) `cleanup: 40`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.596
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 23):` app.cash.burst.Burst, assertk.all, assertk.assertThat, assertk.assertions.contains, assertk.assertions.containsExactly, assertk.assertions.doesNotContain, assertk.assertions.isEmpty, assertk.assertions.isEqualTo...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `okhttp/src/jvmTest/kotlin/okhttp3/internal/http2/HttpOverHttp2Test.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.77)
- **Top Global Matches:** file_cluster_12: 6.77, file_cluster_13: 8.002, file_cluster_15: 8.497
- **Magnitude:** 355.52 | **LOC:** 2169 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **83**; blast radius 0.596; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.3%), Guard Balance (formerly Safety Score) (45.7%), Mutation Surface (formerly State Flux) (35.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (25.0%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `responseHeadersAfterGoaway` **(I/O & Config Routines)** (Impact: 6.8)
  * `waitForConnectionShutdown` **(Stateful Encapsulated Methods)** (Impact: 6.3)
  * `countFrames` **(Stateful Encapsulated Methods)** (Impact: 5.8)
  * `concurrentHttp2ConnectionsDeduplicated` **(I/O & Config Routines)** (Impact: 5.8)
    * *Intent:* /** * We don't know if the connection will support HTTP/2 until after we've connected. When multiple...
  * `firstFrame` **(Stateful Encapsulated Methods)** (Impact: 5.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 84
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 215`, Calls & Signatures With Arguments `args: 115`, Function Declarations `func_start: 97`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 60`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 11`, Unreferenced Definitions `unreferenced_by_name: 64`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 83`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 13`, Test Assertions `test: 294`, Locks & Synchronization `sync_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.596
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 39):` app.cash.burst.Burst, app.cash.burst.burstValues, assertk.assertThat, assertk.assertions.contains, assertk.assertions.hasMessage, assertk.assertions.isCloseTo, assertk.assertions.isEqualTo, assertk.assertions.isFalse...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `okhttp/src/commonJvmAndroid/kotlin/okhttp3/Cookie.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.842)
- **Top Global Matches:** file_cluster_16: 7.842, file_cluster_12: 8.528, file_cluster_4: 8.572
- **Magnitude:** 340.76 | **LOC:** 735 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **16**; blast radius 1.742; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Guard Balance (formerly Safety Score) (56.1%), Complexity Load (formerly Cognitive Load) (41.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (14.1%)
- **Documentation Coverage:** 72.7273% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 57.0)
  * `parseExpires` **(Many-Argument Workhorses)** (Impact: 21.4)
    * *Intent:* /** Parse a date as specified in RFC 6265, section 5.1.1. */
  * `dateCharacterOffset` **(Stateful Encapsulated Methods)** (Impact: 21.1)
    * *Intent:* /** * Returns the index of the next date character in `input`, or if `invert` the index * of the nex...
  * `equals` **(Defensive Guards)** (Impact: 16.2)
  * `toString` **(Stateful Encapsulated Methods)** (Impact: 14.7)
    * *Intent:* /** * necessary for `example.com` to match `www.example.com` under RFC 2965. This extra dot is * ign...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 99
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 65`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 22`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.742
  * `Betweenness (structural):` 0.000267 | `Closeness (structural):` 0.149271
  * `Imports (Out-Degree: 6):` java.util.Calendar, java.util.Date, java.util.GregorianCalendar, java.util.Locale, java.util.regex.Pattern, okhttp3.internal.UTC, okhttp3.internal.canParseAsIpAddress, okhttp3.internal.delimiterOffset...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/http2/Http2Stream.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.344)
- **Top Global Matches:** file_cluster_12: 7.344, file_cluster_4: 8.633, file_cluster_16: 9.135
- **Magnitude:** 306.2 | **LOC:** 743 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **20**; blast radius 1.161; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.0%), Connectivity (formerly Api Exposure) (26.6%)
- **Documentation Coverage:** 59.6774% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read` **(Many-Argument Workhorses)** (Impact: 34.9)
  * `receive` **(Many-Argument Workhorses)** (Impact: 16.9)
    * *Intent:* /** * Accept bytes on the connection's reader thread. This function avoids holding locks while it * ...
  * `receiveHeaders` **(Compute Cores)** (Impact: 13.5)
    * *Intent:* /** Accept headers from the network and store them until the client calls [takeHeaders]. */
  * `takeHeaders` **(Defensive Guards)** (Impact: 12.4)
    * *Intent:* /** * Removes and returns the stream's received response headers, blocking if necessary until header...
  * `emitFrame` **(Stateful Encapsulated Methods)** (Impact: 10.0)
    * *Intent:* /** * Emit a single data frame to the connection. The frame's size be limited by this stream's * wri...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 90
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 34`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 34`, Test Assertions `test: 10`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.161
  * `Betweenness (structural):` 0.000791 | `Closeness (structural):` 0.134914
  * `Imports (Out-Degree: 6):` java.io.EOFException, java.io.IOException, java.io.InterruptedIOException, java.net.SocketTimeoutException, java.util.ArrayDeque, okhttp3.Headers, okhttp3.internal.concurrent.Lockable, okhttp3.internal.concurrent.assertLockNotHeld...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `okhttp-testing-support/src/main/kotlin/okhttp3/testing/PlatformRule.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 8.18)
- **Top Global Matches:** file_cluster_11: 8.18, file_cluster_0: 8.285, file_cluster_15: 8.485
- **Magnitude:** 303.12 | **LOC:** 516 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **58** in-repo importer(s); it depends on **34**; blast radius 4.818; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (88.9%), Guard Balance (formerly Safety Score) (50.1%), Complexity Load (formerly Cognitive Load) (25.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (14.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Many-Argument Workhorses)** (Impact: 102.4)
  * `init` **(I/O & Config Routines)** (Impact: 25.6)
  * `getPlatformSystemProperty` **(Defensive Guards)** (Impact: 8.8)
  * `setupPlatform` **(I/O & Config Routines)** (Impact: 5.8)
  * `interceptTestMethod` **(Generic / Templated Code)** (Impact: 5.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 120`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 3`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 43`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.818
  * `Betweenness (structural):` 0.01448 | `Closeness (structural):` 0.095212
  * `Imports (Out-Degree: 12):` android.os.Build, com.amazon.corretto.crypto.provider.AmazonCorrettoCryptoProvider, com.amazon.corretto.crypto.provider.SelfTestStatus, java.lang.reflect.Method, java.security.Security, okhttp3.TestUtil, okhttp3.internal.platform.ConscryptPlatform, okhttp3.internal.platform.Jdk8WithJettyBootPlatform...
  * `Imported By (In-Degree: 58):` (Excluded from Brief to save tokens)

### `mockwebserver/src/main/kotlin/mockwebserver3/MockResponse.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.817)
- **Top Global Matches:** file_cluster_10: 6.817, file_cluster_15: 8.232, file_cluster_16: 8.287
- **Magnitude:** 292.96 | **LOC:** 576 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **55** in-repo importer(s); it depends on **10**; blast radius 3.298; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (93.5%), Guard Balance (formerly Safety Score) (61.7%), Complexity Load (formerly Cognitive Load) (32.1%)
- **Documentation Coverage:** 37.3494% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `toString` **(Encapsulated Accessors)** (Impact: 6.0)
  * `chunkedBody` **(Type Conversions)** (Impact: 4.4)
    * *Intent:* /** * Sets the response body to [body], chunked every [maxChunkSize] bytes. */
  * `constructor` **(State Mutators)** (Impact: 2.5)
  * `throttleBody` **(Callbacks & Closures)** (Impact: 2.5)
    * *Intent:* /** * Throttles the request reader and response writer to sleep for the given period after each * se...
  * `constructor` **(Stateful Encapsulated Methods)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 115
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 111`
* *Architecture:* Public / Exported Surface `api: 92`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.298
  * `Betweenness (structural):` 0.003241 | `Closeness (structural):` 0.116828
  * `Imports (Out-Degree: 7):` java.util.concurrent.TimeUnit, mockwebserver3.SocketEffect.CloseStream, mockwebserver3.internal.toMockResponseBody, okhttp3.Headers, okhttp3.Headers.Companion.headersOf, okhttp3.WebSocketListener, okhttp3.internal.addHeaderLenient, okhttp3.internal.http2.ErrorCode...
  * `Imported By (In-Degree: 55):` (Excluded from Brief to save tokens)

### `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/connection/RealCall.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.817)
- **Top Global Matches:** file_cluster_12: 7.817, file_cluster_5: 8.985, file_cluster_16: 9.057
- **Magnitude:** 287.64 | **LOC:** 627 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **36**; blast radius 4.542; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.4%), Complexity Load (formerly Cognitive Load) (34.8%)
- **Documentation Coverage:** 70.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `messageDone` **(Many-Argument Workhorses)** (Impact: 55.0)
    * *Intent:* /** * Releases resources held with the request or response of [exchange]. This should be called when...
  * `enterNetworkInterceptorExchange` **(Many-Argument Workhorses)** (Impact: 13.9)
    * *Intent:* /** * Prepare for a potential trip through all of this call's network interceptors. This prepares to...
  * `callDone` **(Stateful Encapsulated Methods)** (Impact: 11.4)
    * *Intent:* /** * Complete this call. This should be called once these properties are all false: * [requestBodyO...
  * `noMoreExchanges` **(Stateful Encapsulated Methods)** (Impact: 9.2)
  * `initExchange` **(Stateful Encapsulated Methods)** (Impact: 8.1)
    * *Intent:* /** Finds a new or pooled connection to carry a forthcoming request and response. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 83
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 37`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 17`, Test Assertions `test: 5`, Locks & Synchronization `sync_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.542
  * `Betweenness (structural):` 0.04437 | `Closeness (structural):` 0.192844
  * `Imports (Out-Degree: 23):` java.io.IOException, java.io.InterruptedIOException, java.lang.ref.WeakReference, java.net.Socket, java.util.concurrent.CopyOnWriteArrayList, java.util.concurrent.ExecutorService, java.util.concurrent.RejectedExecutionException, java.util.concurrent.TimeUnit.MILLISECONDS...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/ws/RealWebSocket.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.903)
- **Top Global Matches:** file_cluster_12: 6.903, file_cluster_4: 9.224, file_cluster_5: 9.47
- **Magnitude:** 286.3 | **LOC:** 703 | **CtrlFlow:** 11.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **36**; blast radius 1.854; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (61.1%), Complexity Load (formerly Cognitive Load) (34.7%), Connectivity (formerly Api Exposure) (11.5%)
- **Documentation Coverage:** 76.4706% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `writeOneFrame` **(I/O & Config Routines)** (Impact: 19.3)
    * *Intent:* /** * Attempts to remove a single frame from a queue and send it. This prefers to write urgent pongs...
  * `failWebSocket` **(Many-Argument Workhorses)** (Impact: 11.8)
  * `checkUpgradeSuccess` **(Stateful Encapsulated Methods)** (Impact: 10.1)
  * `close` **(Many-Argument Workhorses)** (Impact: 9.2)
  * `finishReader` **(I/O & Config Routines)** (Impact: 8.7)
    * *Intent:* /** * Clean up and publish necessary close events when the reader is done. Invoked only by the reade...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 115
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 122`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 47`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 30`, Test Assertions `test: 1`, Locks & Synchronization `sync_locks: 17`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.854
  * `Betweenness (structural):` 0.008807 | `Closeness (structural):` 0.185507
  * `Imports (Out-Degree: 21):` java.io.IOException, java.net.ProtocolException, java.net.SocketTimeoutException, java.util.ArrayDeque, java.util.Random, java.util.concurrent.TimeUnit, java.util.concurrent.TimeUnit.MILLISECONDS, okhttp3.Call...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `okhttp/src/commonJvmAndroid/kotlin/okhttp3/Cache.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.646)
- **Top Global Matches:** file_cluster_16: 7.646, file_cluster_12: 7.73, file_cluster_13: 7.98
- **Magnitude:** 274.02 | **LOC:** 838 | **CtrlFlow:** 8.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **35**; blast radius 2.339; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (83.8%), Guard Balance (formerly Safety Score) (56.9%), Complexity Load (formerly Cognitive Load) (43.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (32.6%)
- **Documentation Coverage:** 72.1519% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Defensive Guards)** (Impact: 18.4)
    * *Intent:* * * The file is newline separated. The first two lines are the URL and the request method. Next * is...
  * `writeTo` **(Type Conversions)** (Impact: 9.2)
  * `put` **(Stateful Encapsulated Methods)** (Impact: 8.7)
  * `varyHeaders` **(Stateful Encapsulated Methods)** (Impact: 7.7)
    * *Intent:* /** * Returns the subset of the headers in [requestHeaders] that impact the content of the * respons...
  * `varyFields` **(Stateful Encapsulated Methods)** (Impact: 6.8)
    * *Intent:* /** * Returns the names of the request headers that need to be checked for equality when caching. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 92
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 153`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 44`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 16`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 16`, Locks & Synchronization `sync_locks: 9`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.339
  * `Betweenness (structural):` 0.004504 | `Closeness (structural):` 0.14095
  * `Imports (Out-Degree: 16):` java.io.Closeable, java.io.File, java.io.Flushable, java.io.IOException, java.security.cert.Certificate, java.security.cert.CertificateEncodingException, java.security.cert.CertificateException, java.security.cert.CertificateFactory...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `okhttp/src/jvmTest/kotlin/okhttp3/HttpUrlTest.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.855)
- **Top Global Matches:** file_cluster_13: 7.855, file_cluster_12: 9.097, file_cluster_2: 9.468
- **Magnitude:** 268.54 | **LOC:** 2169 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 0.596; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (33.5%), Complexity Load (formerly Cognitive Load) (5.1%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 93.4783% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assertInvalid` **(Stateful Encapsulated Methods)** (Impact: 7.8)
  * `usernameCharacters` **(Annotated & Test Methods)** (Impact: 3.3)
  * `passwordCharacters` **(Annotated & Test Methods)** (Impact: 3.3)
  * `pathCharacters` **(Annotated & Test Methods)** (Impact: 2.9)
  * `hostnameInPunycodeNfcAndNfd` **(Annotated & Test Methods)** (Impact: 2.6)
    * *Intent:* /** * UTS 46 Validity Criteria: Decoded punycode must be NFC. * * https://www.unicode.org/reports/tr...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 161`, Calls & Signatures With Arguments `args: 138`, Function Declarations `func_start: 138`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, TODO / Stub Markers `planned_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 131`
* *Architecture:* Imports & Includes `import: 13`
* *Defense:* Documentation Blocks `doc: 9`, Test Assertions `test: 691`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.596
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` assertk.assertThat, assertk.assertions.containsExactly, assertk.assertions.containsExactlyInAnyOrder, assertk.assertions.hasMessage, assertk.assertions.isEqualTo, assertk.assertions.isNull, kotlin.test.Ignore, kotlin.test.Test...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `okhttp/src/jvmTest/kotlin/okhttp3/InterceptorOverridesTest.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.451)
- **Top Global Matches:** file_cluster_0: 7.451, file_cluster_12: 8.38, file_cluster_15: 8.512
- **Magnitude:** 242.88 | **LOC:** 874 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 66.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **46**; blast radius 0.596; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.4%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (51.8%), Guard Balance (formerly Safety Score) (51.1%)
- **Documentation Coverage:** 97.1698% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testOverrideBadImplementation` **(Many-Argument Workhorses)** (Impact: 17.4)
    * *Intent:* /** * Test that if we set a bad implementation on the OkHttpClient directly, that we can avoid the f...
  * `overrideBadImplementation` **(Many-Argument Workhorses)** (Impact: 14.1)
  * `testOverrideInApplicationInterceptor` **(Many-Argument Workhorses)** (Impact: 8.1)
    * *Intent:* /** * Test that we can override in a Application Interceptor, purely by seeing that the chain report...
  * `testApplicationInterceptor` **(Generic / Templated Code)** (Impact: 5.0)
  * `secureConnectEnd` **(Compute Cores)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 194`, Calls & Signatures With Arguments `args: 117`, Function Declarations `func_start: 105`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 14`, TODO / Stub Markers `planned_debt: 11`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* File & Network I/O `io: 3`, Imports & Includes `import: 46`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 3`, Test Assertions `test: 10`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.596
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 16):` app.cash.burst.Burst, app.cash.burst.burstValues, assertk.assertFailure, assertk.assertThat, assertk.assertions.hasMessage, assertk.assertions.isFailure, assertk.assertions.isFalse, assertk.assertions.isNotSameInstanceAs...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/http2/Http2Reader.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.058)
- **Top Global Matches:** file_cluster_15: 7.058, file_cluster_16: 7.416, file_cluster_13: 8.176
- **Magnitude:** 241.04 | **LOC:** 606 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **34**; blast radius 0.738; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (78.6%), Guard Balance (formerly Safety Score) (53.5%), Debt Markers (formerly Tech Debt) (35.7%)
- **Documentation Coverage:** 78.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readSettings` **(Many-Argument Workhorses)** (Impact: 32.2)
  * `nextFrame` **(Many-Argument Workhorses)** (Impact: 16.5)
  * `readHeaders` **(Stateful Encapsulated Methods)** (Impact: 12.3)
  * `readData` **(Stateful Encapsulated Methods)** (Impact: 12.3)
  * `readGoAway` **(Stateful Encapsulated Methods)** (Impact: 12.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 16`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 12`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.738
  * `Betweenness (structural):` 0.000882 | `Closeness (structural):` 0.108131
  * `Imports (Out-Degree: 6):` java.io.Closeable, java.io.EOFException, java.io.IOException, java.util.logging.Level.FINE, java.util.logging.Logger, okhttp3.internal.and, okhttp3.internal.format, okhttp3.internal.http2.Http2.CONNECTION_PREFACE...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `okhttp/src/jvmTest/kotlin/okhttp3/internal/http2/Http2ConnectionTest.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.258)
- **Top Global Matches:** file_cluster_13: 7.258, file_cluster_10: 8.244, file_cluster_0: 8.405
- **Magnitude:** 240.88 | **LOC:** 2079 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **39**; blast radius 0.596; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (80.5%), Guard Balance (formerly Safety Score) (39.7%), Mutation Surface (formerly State Flux) (17.3%), Complexity Load (formerly Cognitive Load) (6.3%)
- **Documentation Coverage:** 86.4198% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readSendsWindowUpdate` **(I/O & Config Routines)** (Impact: 6.5)
  * `readSendsWindowUpdateHttp2` **(I/O & Config Routines)** (Impact: 6.4)
  * `sendGoAway` **(Annotated & Test Methods)** (Impact: 3.5)
  * `blockedStreamDoesntStarveNewStream` **(I/O & Config Routines)** (Impact: 3.5)
  * `discardedDataFramesAreCounted` **(Annotated & Test Methods)** (Impact: 3.3)
    * *Intent:* /** * Confirm that we account for discarded data frames. It's possible that data frames are in-fligh...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 134`, Calls & Signatures With Arguments `args: 92`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 32`, Unreferenced Definitions `unreferenced_by_name: 64`
* *Architecture:* File & Network I/O `io: 6`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 11`, Test Assertions `test: 385`, Locks & Synchronization `sync_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.596
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` assertk.assertThat, assertk.assertions.contains, assertk.assertions.hasSize, assertk.assertions.isCloseTo, assertk.assertions.isEqualTo, assertk.assertions.isFalse, assertk.assertions.isGreaterThan, assertk.assertions.isLessThan...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/url/-Url.kt` (KOTLIN | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.22)
- **Top Global Matches:** file_cluster_6: 6.22, file_cluster_4: 10.865, file_cluster_8: 14.999
- **Magnitude:** 235.64 | **LOC:** 245 | **CtrlFlow:** 30.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 14.836; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.7%), Complexity Load (formerly Cognitive Load) (37.3%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `writeCanonicalized` **(Many-Argument Workhorses)** (Impact: 101.2)
  * `canonicalizeWithCharset` **(Many-Argument Workhorses)** (Impact: 41.3)
    * *Intent:* * * In queries, ' ' is encoded to '+' and '+' is encoded to "%2B". * * * Characters in `encodeSet` a...
  * `writePercentDecoded` **(Stateful Encapsulated Methods)** (Impact: 21.5)
  * `percentDecode` **(Stateful Encapsulated Methods)** (Impact: 10.9)
  * `isPercentEncoded` **(Stateful Encapsulated Methods)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 10`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.836
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.172419
  * `Imports (Out-Degree: 1):` java.nio.charset.Charset, okhttp3.internal.parseHexDigit, okio.Buffer
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `okhttp/src/jvmTest/kotlin/okhttp3/HeadersTest.kt` (KOTLIN) | Magnitude: 76.0 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 250), Test Assertions (test: 57), Calls & Signatures With Arguments (args: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 37)
- `okhttp-hpacktests/src/test/java/okhttp3/internal/http2/hpackjson/Story.kt` (KOTLIN) | Magnitude: 3.64 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Class / Struct Declarations (class_start: 2), Branches & Conditionals (branch: 1)
- `okhttp/src/jvmTest/kotlin/okhttp3/internal/UtilTest.kt` (KOTLIN) | Magnitude: 7.22 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Test Assertions (test: 15), Imports & Includes (import: 15)
- `okhttp-tls/src/main/kotlin/okhttp3/tls/internal/der/BasicDerAdapter.kt` (KOTLIN) | Magnitude: 63.32 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 15), Function Declarations (func_start: 11)
- `okcurl/build.gradle.kts` (KOTLIN) | Magnitude: 28.58 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Closures & Lambdas (closures: 17), Variable Declarations (core_var_decl: 10), camelCase Names (design_camel_case: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `samples/guide/src/main/java/okhttp3/recipes/kt/ConfigureTimeouts.kt` (KOTLIN) | Magnitude: 3.24 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 3), Imports & Includes (import: 3)
- `okhttp-testing-support/src/main/kotlin/okhttp3/OkHttpDebugLogging.kt` (KOTLIN) | Magnitude: 19.38 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Imports & Includes (import: 11), Calls & Signatures With Arguments (args: 6)
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/concurrent/TaskQueue.kt` (KOTLIN) | Magnitude: 86.1 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 143), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Variable Declarations (core_var_decl: 23), Branches & Conditionals (branch: 18)
- `okhttp-testing-support/build.gradle.kts` (KOTLIN) | Magnitude: 16.82 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Closures & Lambdas (closures: 4), Branches & Conditionals (branch: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1)
- `okhttp/src/jvmTest/kotlin/okhttp3/FakeRoutePlanner.kt` (KOTLIN) | Magnitude: 111.74 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 151), Variable Declarations (core_var_decl: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 33), State Mutation (state_mutation: 26)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `samples/guide/src/main/java/okhttp3/recipes/kt/AccessHeaders.kt` (KOTLIN) | Magnitude: 4.52 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 3), Imports & Includes (import: 3)
- `samples/guide/src/main/java/okhttp3/recipes/kt/UploadProgress.kt` (KOTLIN) | Magnitude: 52.8 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Variable Declarations (core_var_decl: 15), Imports & Includes (import: 11)
- `okhttp-testing-support/src/main/kotlin/okhttp3/UppercaseResponseInterceptor.kt` (KOTLIN) | Magnitude: 13.24 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Imports & Includes (import: 6), Calls & Signatures With Arguments (args: 5)
- `samples/guide/src/main/java/okhttp3/recipes/kt/DevServer.kt` (KOTLIN) | Magnitude: 4.62 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Imports & Includes (import: 8), Variable Declarations (core_var_decl: 5)
- `mockwebserver-deprecated/src/main/kotlin/okhttp3/mockwebserver/DeprecationBridge.kt` (KOTLIN) | Magnitude: 32.4 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 106), Variable Declarations (core_var_decl: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 19), snake_case Names (design_snake_case: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `okhttp-tls/src/test/java/okhttp3/tls/internal/der/DerCertificatesTest.kt` (KOTLIN) | Magnitude: 121.52 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 966), Variable Declarations (core_var_decl: 298), snake_case Names (design_snake_case: 181), camelCase Names (design_camel_case: 115)
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/http2/Http2Writer.kt` (KOTLIN) | Magnitude: 133.7 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 273), Structural Keywords (return/def/void/export) (structural_boundaries: 64), Variable Declarations (core_var_decl: 60), snake_case Names (design_snake_case: 41)
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/-HeadersCommon.kt` (KOTLIN) | Magnitude: 120.86 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 117), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Branches & Conditionals (branch: 24), Private Scope (private/static/_name) (encapsulation: 23)
- `okhttp/src/jvmTest/kotlin/okhttp3/SessionReuseTest.kt` (KOTLIN) | Magnitude: 44.96 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 105), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Variable Declarations (core_var_decl: 20), Imports & Includes (import: 19)
- `okhttp/src/jvmTest/kotlin/okhttp3/internal/io/FaultyFileSystem.kt` (KOTLIN) | Magnitude: 69.14 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 81), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Branches & Conditionals (branch: 11), Calls & Signatures With Arguments (args: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `container-tests/src/test/java/okhttp3/containers/BasicMockServerTest.kt` (KOTLIN) | Magnitude: 6.7 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Imports & Includes (import: 18), Variable Declarations (core_var_decl: 9)
- `okhttp/src/jvmTest/kotlin/okhttp3/ConnectionReuseTest.kt` (KOTLIN) | Magnitude: 60.6 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 297), Variable Declarations (core_var_decl: 56), Test Assertions (test: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 45)
- `mockwebserver-deprecated/src/test/java/okhttp3/mockwebserver/KotlinSourceModernTest.kt` (KOTLIN) | Magnitude: 55.38 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 147), Variable Declarations (core_var_decl: 62), State Mutation (state_mutation: 36), PascalCase Names (design_pascal_case: 36)
- `okhttp/src/jvmTest/kotlin/okhttp3/internal/http2/Http2Test.kt` (KOTLIN) | Magnitude: 158.58 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 704), Structural Keywords (return/def/void/export) (structural_boundaries: 115), Test Assertions (test: 114), Variable Declarations (core_var_decl: 75)
- `samples/compare/src/test/kotlin/okhttp3/compare/JavaHttpClientTest.kt` (KOTLIN) | Magnitude: 3.02 | Delta: **0.137** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Imports & Includes (import: 15), Test Assertions (test: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `samples/guide/src/main/java/okhttp3/recipes/CancelCall.java` (JAVA) | Magnitude: 8.52 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Imports & Includes (import: 8), Time & Date Logic (time_date_logic: 6)
- `okhttp/src/jvmTest/kotlin/okhttp3/internal/http2/BaseTestHandler.kt` (KOTLIN) | Magnitude: 27.84 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 76), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Calls & Signatures With Arguments (args: 11), Function Declarations (func_start: 11)
- `samples/guide/src/main/java/okhttp3/recipes/UploadProgress.java` (JAVA) | Magnitude: 65.0 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 85), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Variable Declarations (core_var_decl: 13), Imports & Includes (import: 12)
- `samples/guide/src/main/java/okhttp3/recipes/AsynchronousGet.java` (JAVA) | Magnitude: 22.2 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Imports & Includes (import: 8), Public / Exported Surface (api: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/http1/Http1ExchangeCodec.kt` (KOTLIN) | Magnitude: 199.28 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 398), Structural Keywords (return/def/void/export) (structural_boundaries: 102), Variable Declarations (core_var_decl: 62), Private Scope (private/static/_name) (encapsulation: 51)
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/connection/RealRoutePlanner.kt` (KOTLIN) | Magnitude: 108.82 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 218), Structural Keywords (return/def/void/export) (structural_boundaries: 57), Variable Declarations (core_var_decl: 55), camelCase Names (design_camel_case: 38)
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/-UtilCommon.kt` (KOTLIN) | Magnitude: 187.58 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 205), Structural Keywords (return/def/void/export) (structural_boundaries: 92), Branches & Conditionals (branch: 40), Variable Declarations (core_var_decl: 40)
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/Cache.kt` (KOTLIN) | Magnitude: 274.02 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 502), Structural Keywords (return/def/void/export) (structural_boundaries: 153), Variable Declarations (core_var_decl: 105), Private Scope (private/static/_name) (encapsulation: 57)
- `okhttp-testing-support/src/main/kotlin/okhttp3/OkHttpClientTestRule.kt` (KOTLIN) | Magnitude: 109.3 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 238), Structural Keywords (return/def/void/export) (structural_boundaries: 68), Variable Declarations (core_var_decl: 35), Calls & Signatures With Arguments (args: 29)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `regression-test/build.gradle.kts` (KOTLIN) | Magnitude: 21.78 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), State Mutation (state_mutation: 6), Closures & Lambdas (closures: 5), Variable Declarations (core_var_decl: 5)
- `android-test/src/androidDeviceTest/java/okhttp/android/test/letsencrypt/LetsEncryptClientTest.kt` (KOTLIN) | Magnitude: 5.0 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Imports & Includes (import: 11), Variable Declarations (core_var_decl: 6)
- `mockwebserver-junit4/build.gradle.kts` (KOTLIN) | Magnitude: 15.3 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Closures & Lambdas (closures: 2)
- `okhttp-hpacktests/build.gradle.kts` (KOTLIN) | Magnitude: 15.3 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Closures & Lambdas (closures: 2)
- `okhttp-dnsoverhttps/src/test/java/okhttp3/dnsoverhttps/TestDohMain.kt` (KOTLIN) | Magnitude: 24.12 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Variable Declarations (core_var_decl: 28), camelCase Names (design_camel_case: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/cache/CacheStrategy.kt` (KOTLIN) | Magnitude: 119.5 | Delta: **0.156** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 197), Variable Declarations (core_var_decl: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 47), camelCase Names (design_camel_case: 38)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `okhttp-testing-support/src/test/kotlin/okhttp3/OkHttpClientTestRuleTest.kt` (KOTLIN) | Magnitude: 4.14 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 7), Calls & Signatures With Arguments (args: 4)
- `okhttp-tls/src/main/kotlin/okhttp3/tls/internal/der/Adapters.kt` (KOTLIN) | Magnitude: 203.42 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 390), Variable Declarations (core_var_decl: 115), Structural Keywords (return/def/void/export) (structural_boundaries: 111), snake_case Names (design_snake_case: 62)
- `okhttp/src/jvmTest/kotlin/okhttp3/RecordingExecutor.kt` (KOTLIN) | Magnitude: 24.68 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 9), Calls & Signatures With Arguments (args: 8)
- `okhttp/src/jvmTest/kotlin/okhttp3/MediaTypeJvmTest.kt` (KOTLIN) | Magnitude: 18.1 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Test Assertions (test: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Calls & Signatures With Arguments (args: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `mockwebserver-junit5/src/main/java9/module-info.java` (JAVA) | Magnitude: 12.6 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Space Indentation (indent_spaces: 2), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1), Decorators, Annotations & Attributes (decorators: 1)
- `okhttp-brotli/src/main/java9/module-info.java` (JAVA) | Magnitude: 12.6 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Space Indentation (indent_spaces: 2), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1), Decorators, Annotations & Attributes (decorators: 1)
- `okhttp-coroutines/src/main/java9/module-info.java` (JAVA) | Magnitude: 12.6 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Space Indentation (indent_spaces: 2), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1), Decorators, Annotations & Attributes (decorators: 1)
- `okhttp-dnsoverhttps/src/main/java9/module-info.java` (JAVA) | Magnitude: 12.6 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Space Indentation (indent_spaces: 2), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1), Decorators, Annotations & Attributes (decorators: 1)
- `okhttp-java-net-cookiejar/src/main/java9/module-info.java` (JAVA) | Magnitude: 12.6 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Space Indentation (indent_spaces: 2), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1), Decorators, Annotations & Attributes (decorators: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `samples/tlssurvey/src/main/kotlin/okhttp3/survey/RunSurvey.kt` (KOTLIN) | Magnitude: 22.84 | Delta: **0.144** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Variable Declarations (core_var_decl: 27), snake_case Names (design_snake_case: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 13)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `okhttp/src/jvmTest/kotlin/okhttp3/CacheTest.kt` -> Churn: **65.56%** | Cog Load: 5.6748% | Debt: 97.409%
- `build-logic/src/main/kotlin/okhttp.publish-conventions.gradle.kts` -> Churn: **56.58%** | Cog Load: 62.9346% | Debt: 0.0%
- `gradlew` -> Churn: **51.85%** | Cog Load: 55.7851% | Debt: 26.6031%
- `okhttp/src/jvmTest/kotlin/okhttp3/InterceptorOverridesTest.kt` -> Churn: **51.77%** | Cog Load: 7.931% | Debt: 99.3731%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `okhttp/src/jvmTest/kotlin/okhttp3/URLConnectionTest.kt` -> **renovate[bot]** (100.0% isolated ownership) | Magnitude: 923.74
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/HttpUrl.kt` -> **renovate[bot]** (100.0% isolated ownership) | Magnitude: 679.4
- `mockwebserver/src/main/kotlin/mockwebserver3/MockWebServer.kt` -> **renovate[bot]** (100.0% isolated ownership) | Magnitude: 556.34
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/cache/DiskLruCache.kt` -> **renovate[bot]** (100.0% isolated ownership) | Magnitude: 475.6
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/http2/Http2Connection.kt` -> **renovate[bot]** (100.0% isolated ownership) | Magnitude: 417.76

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/OkHttpClient.kt` -> **Severity: 5.192** (Bridge: 0.0519 * Flux: 99.9844%)
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/connection/RealCall.kt` -> **Severity: 4.413** (Bridge: 0.0444 * Flux: 99.4499%)
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/connection/RealRoutePlanner.kt` -> **Severity: 1.939** (Bridge: 0.0234 * Flux: 82.9686%)
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/connection/RouteSelector.kt` -> **Severity: 1.882** (Bridge: 0.0188 * Flux: 99.9813%)
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/connection/RealConnection.kt` -> **Severity: 1.575** (Bridge: 0.0161 * Flux: 97.788%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/OkHttpClient.kt` -> **Severity: 17.0** (Embedded: 0.2727 * Error Risk: 62.3389%)
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/HttpUrl.kt` -> **Severity: 16.017** (Embedded: 0.2516 * Error Risk: 63.6626%)
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/-UtilJvm.kt` -> **Severity: 13.925** (Embedded: 0.2629 * Error Risk: 52.9675%)
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/-UtilCommon.kt` -> **Severity: 13.855** (Embedded: 0.263 * Error Risk: 52.6835%)
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/Headers.kt` -> **Severity: 13.833** (Embedded: 0.2476 * Error Risk: 55.8584%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/-UtilCommon.kt` -> **Severity: 2468.616** (Blast Radius: 47.058 * Doc Risk: 52.459%)
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/-UtilJvm.kt` -> **Severity: 1854.155** (Blast Radius: 42.198 * Doc Risk: 43.9394%)
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/-HeadersCommon.kt` -> **Severity: 1668.79** (Blast Radius: 18.492 * Doc Risk: 90.2439%)
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/HttpUrl.kt` -> **Severity: 1626.573** (Blast Radius: 25.221 * Doc Risk: 64.4928%)
- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/OkHttpClient.kt` -> **Severity: 1269.42** (Blast Radius: 21.157 * Doc Risk: 60.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 262 literal sites + 31 sites through wrappers = 293
- **`panics_and_aborts`:** 753 literal sites + 42 sites through wrappers = 795

- `printEvent` (function, debug_prints, primitive): 25 call sites in 1 files -- `samples/guide/src/main/java/okhttp3/recipes/PrintEvents.java`
- `get` (function, panics_and_aborts, primitive): 14 call sites in 1 files -- `okhttp/src/jvmTest/kotlin/okhttp3/KotlinSourceModernTest.kt`
- `assumeNetwork` (function, panics_and_aborts, primitive): 11 call sites in 1 files -- `android-test/src/androidDeviceTest/java/okhttp/android/test/OkHttpTest.kt`
- `getByIp` (function, panics_and_aborts, primitive): 8 call sites in 1 files -- `okhttp-dnsoverhttps/src/test/java/okhttp3/dnsoverhttps/DohProviders.kt`
- `log` (function, debug_prints, primitive): 6 call sites in 1 files -- `okhttp-testing-support/src/main/kotlin/okhttp3/okio/LoggingFilesystem.kt`
- `create` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `okhttp/src/jvmTest/kotlin/okhttp3/KotlinSourceModernTest.kt`
- `invalidLengths` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/cache/DiskLruCache.kt`
- `assumeNetwork` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `android-test/src/test/kotlin/okhttp/android/test/BaseOkHttpClientUnitTest.kt`
- `flush` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/connection/Exchange.kt`
- `main` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `okcurl/src/main/kotlin/okhttp3/curl/MainCommandLine.kt`
- `source` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `okhttp/src/jvmTest/kotlin/okhttp3/KotlinSourceModernTest.kt`
- `toUrl` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `okhttp/src/commonJvmAndroid/kotlin/okhttp3/HttpUrl.kt`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 36306 call pairs -- scoped 41.6%, unique 1.3%, ambiguous 23.4%, external 33.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| kotlin | 35192 | 41.6% | 1.3% | 23.3% | 33.8% |
| java | 1040 | 45.4% | 0.9% | 28.4% | 25.4% |
| shell | 74 | 24.3% | 0.0% | 0.0% | 75.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 560 source files by call graph, 0 headers by include count, 160 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `okhttp/src/commonJvmAndroid/kotlin/okhttp3/OkHttpClient.kt` | 146 (+8 possible) | 627 | 340 |
| `okhttp/src/commonJvmAndroid/kotlin/okhttp3/Headers.kt` | 70 (+23 possible) | 257 | 109 |
| `okhttp/src/commonJvmAndroid/kotlin/okhttp3/HttpUrl.kt` | 69 (+14 possible) | 318 | 110 |
| `okhttp-testing-support/src/main/kotlin/okhttp3/testing/PlatformRule.kt` | 46 (+2 possible) | 104 | 113 |
| `okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/http/HttpHeaders.kt` | 45 | 91 | 172 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| org.junit | 7 | 21 | 0 |
| okio.Okio | 4 | 4 | 0 |
| androidx.test | 3 | 3 | 0 |
| jnr.unixsocket | 3 | 7 | 0 |
| okio.Buffer | 3 | 3 | 0 |
| okio.BufferedSink | 3 | 3 | 0 |
| okio.ByteString | 3 | 3 | 0 |
| android.os | 1 | 1 | 0 |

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
