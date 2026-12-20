# ARCHITECTURAL_BRIEF: Alamofire
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/Alamofire/Alamofire` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 374 analyzed artifact(s), 201281 LOC.
- **Load-bearing artifact:** `docs/css/highlight.css` -- 106 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `docs/Classes.html` -- pulls in 7 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `Tests/Resources/Certificates/selfSignedAndMalformedCerts/randomGibberish.crt` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 566 |
| Analyzed Artifacts (Scanned) | 374 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 192 |
| Total LOC | 201281 |
| Volatility Index | 0.003 |
| % Scanned of codebase = | 66.1% |
| Dominant Lang | HTML |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5901 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.3182 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.0521 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 11 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| HTML | 212 | 172874 | 56.7% |
| SWIFT | 96 | 25659 | 25.7% |
| JSON | 23 | 1093 | 6.1% |
| XML | 14 | 0 | 3.7% |
| MARKDOWN | 12 | 0 | 3.2% |
| PLAINTEXT | 4 | 1 | 1.1% |
| CSS | 4 | 958 | 1.1% |
| JAVASCRIPT | 4 | 240 | 1.1% |
| YAML | 3 | 433 | 0.8% |
| RUBY | 2 | 23 | 0.5% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 372 |
| unknown | unknown | 1 |
| utf-32-le | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 72%, Large Core Modules (3) 5%, Declarative / Non-Code 5%, Large Core Modules (2) 3%, Parameter Forwarders Files 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 356 | 95.2% |
| Unknown | 1 | 0.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 15 | 4.0% |
| Static: Minified & Vendor Opaque Mass | 2 | 0.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 192*

**Composition by Extension & Reason:**
- `.html`: 120x Excluded (ignored directory: Classes)
- `.cer`: 18x Excluded (Unsupported Extension: '.cer')
- `.png`: 11x Excluded (Explicitly Denied Extension: '.png')
- `no_extension`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (Unsupported Extension: '.xcworkspacedata')
- `.xcscheme`: 7x Excluded (Unsupported Extension: '.xcscheme')
- `.js`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.xctestplan`: 5x Excluded (Unsupported Extension: '.xctestplan')
- `.pbxproj`: 3x Excluded (Unsupported Extension: '.pbxproj')
- `.crt`: 2x Excluded (Unsupported Extension: '.crt')
- `.der`: 2x Excluded (Explicitly Denied Extension: '.der')
- `.gif`: 2x Excluded (Explicitly Denied Extension: '.gif')
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')
- `.xcprivacy`: 1x Excluded (Unsupported Extension: '.xcprivacy')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 70.5 | 4.7 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 75.0 | 41.3 | 50.5 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.9 | 6.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 2.6 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 68.8 | 5.9 | 6.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 10.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 8.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 99.7 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.3 | 0.6 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 20.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 17.7 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 197 | 47 | 1 | `Source/Features/URLEncodedFormEncoder.swift` |
| cleanup | 33 | 16 | 0 | `Source/Features/AuthenticationInterceptor.swift` |
| guards | 1808 | 89 | 17 | `Tests/SessionTests.swift` |
| danger | 807 | 250 | 3 | `Source/Features/ResponseSerialization.swift` |
| concurrency | 2769 | 281 | 9 | `Tests/ConcurrencyTests.swift` |
| connectivity | 4997 | 268 | 38 | `Source/Features/EventMonitor.swift` |
| io | 86776 | 245 | 439 | `docs/Enums/AF.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 147 | 15 | 0 | `Source/Features/EventMonitor.swift` |
| time | 31 | 6 | 0 | `Source/Features/OfflineRetrier.swift` |
| serialization | 31 | 11 | 0 | `Source/Core/ParameterEncoder.swift` |
| regex | 2 | 2 | 0 | `docs/docsets/Alamofire.docset/Contents/Resources/Documents/js/jazzy.js` |
| events | 154 | 8 | 0 | `Tests/CombineTests.swift` |
| tests | 2473 | 33 | 0 | `Tests/ResponseSerializationTests.swift` |
| docs | 4293 | 261 | 9 | `Source/Core/Session.swift` |
| debt | 84 | 23 | 0 | `Source/Features/Concurrency.swift` |
| mutation | 107281 | 308 | 548 | `docs/Protocols/EventMonitor.html` |
| dead_code | 1101 | 77 | 6 | `Tests/ServerTrustEvaluatorTests.swift` |
| credential | 923 | 131 | 6 | `docs/Protocols/EventMonitor.html` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 37 | 10 | 0 | `Source/Features/RetryPolicy.swift` |
| ui | 4365 | 220 | 28 | `docs/Enums/AF.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `docs/Enums/AF.html` (Hits: 871)
- `docs/docsets/Alamofire.docset/Contents/Resources/Documents/Enums/AF.html` (Hits: 871)
- `docs/Protocols/EventMonitor.html` (Hits: 763)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **highlight.css** (`docs/css/highlight.css`) — 106 inbound connections
2. **jazzy.css** (`docs/css/jazzy.css`) — 106 inbound connections
3. **highlight.css** (`docs/docsets/Alamofire.docset/Contents/Resources/Documents/css/highlight.css`) — 106 inbound connections
4. **jazzy.css** (`docs/docsets/Alamofire.docset/Contents/Resources/Documents/css/jazzy.css`) — 106 inbound connections
5. **jazzy.js** (`docs/docsets/Alamofire.docset/Contents/Resources/Documents/js/jazzy.js`) — 106 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **Classes.html** (`docs/Classes.html`) — 7 outbound dependencies
2. **Enums.html** (`docs/Enums.html`) — 7 outbound dependencies
3. **AF.html** (`docs/Enums/AF.html`) — 7 outbound dependencies
4. **AFError.html** (`docs/Enums/AFError.html`) — 7 outbound dependencies
5. **MultipartEncodingFailureReason.html** (`docs/Enums/AFError/MultipartEncodingFailureReason.html`) — 7 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `encode` **(Many-Argument Workhorses)** (@ `Source/Core/ParameterEncoding.swift`) -> Impact: **68.9** | LOC: 200
  * *Intent:* /// Creates a `URLRequest` by encoding parameters and applying them on the passed request. /// /// - Parameters: /// - urlRequest: `URLRequestConverti...
- `set` **(Defensive Guards)** (@ `Source/Features/URLEncodedFormEncoder.swift`) -> Impact: **46.5** | LOC: 51
  * *Intent:* /// Recursive backing method to `set(to:at:)`.
- `cURLDescription` **(Defensive Guards)** (@ `Source/Core/Request.swift`) -> Impact: **20.4** | LOC: 69
  * *Intent:* /// cURL representation of the instance. /// /// - Returns: The cURL equivalent of the instance.
- `queryComponents` **(Compute Cores)** (@ `Source/Core/ParameterEncoding.swift`) -> Impact: **20.3** | LOC: 24
  * *Intent:* /// Creates a percent-escaped, URL encoded query string components from the given key-value pair recursively. /// /// - Parameters: /// - key: Key of ...
- `adapt` **(Defensive Guards)** (@ `Source/Features/AuthenticationInterceptor.swift`) -> Impact: **20.0** | LOC: 40
  * *Intent:* // MARK: Adapt
- `adapt` **(Defensive Guards)** (@ `Source/Features/RequestCompression.swift`) -> Impact: **19.8** | LOC: 36
- `retry` **(Many-Argument Workhorses)** (@ `Tests/SessionTests.swift`) -> Impact: **19.4** | LOC: 30
- `encode` **(Defensive Guards)** (@ `Source/Core/ParameterEncoder.swift`) -> Impact: **19.2** | LOC: 38
- `append` **(Many-Argument Workhorses)** (@ `Source/Features/MultipartFormData.swift`) -> Impact: **19.2** | LOC: 70
  * *Intent:* /// Creates a body part from the file and appends it to the instance. /// /// The body part data will be encoded using the following format: /// /// -...
- `prepare` **(Defensive Guards)** (@ `Example/Source/MasterViewController.swift`) -> Impact: **19.0** | LOC: 33
  * *Intent:* // MARK: - UIStoryboardSegue

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `docs/Structs` | 27 | 10995.04 | 0.0% | 0.0% |
| `docs/docsets/Alamofire.docset/Contents/Resources/Documents/Structs` | 27 | 10995.04 | 0.0% | 0.0% |
| `docs/Protocols` | 25 | 9213.65 | 0.0% | 0.34% |
| `docs/docsets/Alamofire.docset/Contents/Resources/Documents/Protocols` | 25 | 9213.65 | 0.0% | 0.34% |
| `Tests` | 44 | 6057.3 | 10.17% | 0.0% |
| `Tests/Resources/Certificates/selfSignedAndMalformedCerts` | 1 | 5000.0 | 0.0% | 0.0% |
| `docs` | 12 | 4807.29 | 0.0% | 0.88% |
| `docs/docsets/Alamofire.docset/Contents/Resources/Documents` | 12 | 4807.29 | 0.0% | 0.88% |
| `docs/Extensions` | 19 | 4618.44 | 0.0% | 0.0% |
| `docs/docsets/Alamofire.docset/Contents/Resources/Documents/Extensions` | 19 | 4618.44 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `Source/Core/UploadRequest.swift` -> **99.9295%** Exposure
- `Source/Features/Concurrency.swift` -> **99.925%** Exposure
- `Source/Features/Validation.swift` -> **99.548%** Exposure
- `Source/Core/Notifications.swift` -> **99.1614%** Exposure
- `Source/Features/Combine.swift` -> **98.0708%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `Source/Extensions/StringEncoding+Alamofire.swift` -> **100.0%** Exposure
- `docs/docsets/Alamofire.docset/Contents/Resources/Documents/js/jazzy.js` -> **99.9996%** Exposure
- `docs/js/jazzy.js` -> **99.9996%** Exposure
- `Alamofire.podspec` -> **99.9994%** Exposure
- `Source/Core/Request.swift` -> **99.8868%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `Tests/ParameterEncoderTests.swift` -> **86** Orphaned Functions | **0** Duplicates
- `Tests/ResponseSerializationTests.swift` -> **68** Orphaned Functions | **0** Duplicates
- `Tests/RequestTests.swift` -> **65** Orphaned Functions | **0** Duplicates
- `Tests/CombineTests.swift` -> **52** Orphaned Functions | **0** Duplicates
- `Tests/SessionTests.swift` -> **52** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `294` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `Tests/Resources/Certificates/selfSignedAndMalformedCerts/randomGibberish.crt` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/Protocols/EventMonitor.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.203)
- **Top Global Matches:** file_cluster_13: 6.203, file_cluster_2: 8.035, file_cluster_10: 8.734
- **Magnitude:** 1268.6 | **LOC:** 2367 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.1%), Connectivity (formerly Api Exposure) (12.1%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1694`, Calls & Signatures With Arguments `args: 193`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* File & Network I/O `io: 763`, Public / Exported Surface `api: 110`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/docsets/Alamofire.docset/Contents/Resources/Documents/Protocols/EventMonitor.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.203)
- **Top Global Matches:** file_cluster_13: 6.203, file_cluster_2: 8.035, file_cluster_10: 8.734
- **Magnitude:** 1268.6 | **LOC:** 2367 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.1%), Connectivity (formerly Api Exposure) (12.1%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1694`, Calls & Signatures With Arguments `args: 193`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* File & Network I/O `io: 763`, Public / Exported Surface `api: 110`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/Enums/AFError.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.139)
- **Top Global Matches:** file_cluster_13: 6.139, file_cluster_2: 7.891, file_cluster_17: 8.629
- **Magnitude:** 1093.28 | **LOC:** 2070 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.1%), Connectivity (formerly Api Exposure) (12.4%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1254`, Calls & Signatures With Arguments `args: 161`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* File & Network I/O `io: 687`, Public / Exported Surface `api: 112`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/docsets/Alamofire.docset/Contents/Resources/Documents/Enums/AFError.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.139)
- **Top Global Matches:** file_cluster_13: 6.139, file_cluster_2: 7.891, file_cluster_17: 8.629
- **Magnitude:** 1093.28 | **LOC:** 2070 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.1%), Connectivity (formerly Api Exposure) (12.4%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1254`, Calls & Signatures With Arguments `args: 161`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* File & Network I/O `io: 687`, Public / Exported Surface `api: 112`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/Enums/AF.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.984)
- **Top Global Matches:** file_cluster_13: 5.984, file_cluster_2: 7.538, file_cluster_17: 8.315
- **Magnitude:** 1079.18 | **LOC:** 2420 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.2%), Connectivity (formerly Api Exposure) (10.2%), Debt Markers (formerly Tech Debt) (8.5%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1384`, Calls & Signatures With Arguments `args: 168`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 871`, Public / Exported Surface `api: 52`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/docsets/Alamofire.docset/Contents/Resources/Documents/Enums/AF.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.984)
- **Top Global Matches:** file_cluster_13: 5.984, file_cluster_2: 7.538, file_cluster_17: 8.315
- **Magnitude:** 1079.18 | **LOC:** 2420 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.2%), Connectivity (formerly Api Exposure) (10.2%), Debt Markers (formerly Tech Debt) (8.5%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1384`, Calls & Signatures With Arguments `args: 168`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 871`, Public / Exported Surface `api: 52`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/Classes.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.231)
- **Top Global Matches:** file_cluster_13: 6.231, file_cluster_2: 8.003, file_cluster_10: 8.699
- **Magnitude:** 1052.66 | **LOC:** 1714 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.1%), Connectivity (formerly Api Exposure) (11.7%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1025`, Calls & Signatures With Arguments `args: 169`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* File & Network I/O `io: 719`, Public / Exported Surface `api: 78`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/docsets/Alamofire.docset/Contents/Resources/Documents/Classes.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.231)
- **Top Global Matches:** file_cluster_13: 6.231, file_cluster_2: 8.003, file_cluster_10: 8.699
- **Magnitude:** 1052.66 | **LOC:** 1714 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.1%), Connectivity (formerly Api Exposure) (11.7%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1025`, Calls & Signatures With Arguments `args: 169`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* File & Network I/O `io: 719`, Public / Exported Surface `api: 78`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/Structs/AlamofireExtension.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.024)
- **Top Global Matches:** file_cluster_13: 6.024, file_cluster_2: 7.847, file_cluster_17: 8.558
- **Magnitude:** 990.97 | **LOC:** 1712 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.1%), Connectivity (formerly Api Exposure) (11.4%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1087`, Calls & Signatures With Arguments `args: 151`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* File & Network I/O `io: 505`, Public / Exported Surface `api: 70`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/docsets/Alamofire.docset/Contents/Resources/Documents/Structs/AlamofireExtension.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.024)
- **Top Global Matches:** file_cluster_13: 6.024, file_cluster_2: 7.847, file_cluster_17: 8.558
- **Magnitude:** 990.97 | **LOC:** 1712 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.1%), Connectivity (formerly Api Exposure) (11.4%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1087`, Calls & Signatures With Arguments `args: 151`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* File & Network I/O `io: 505`, Public / Exported Surface `api: 70`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/Structs.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.274)
- **Top Global Matches:** file_cluster_13: 6.274, file_cluster_2: 8.101, file_cluster_10: 8.761
- **Magnitude:** 959.63 | **LOC:** 1518 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.1%), Connectivity (formerly Api Exposure) (11.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 963`, Calls & Signatures With Arguments `args: 166`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* File & Network I/O `io: 625`, Public / Exported Surface `api: 74`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/docsets/Alamofire.docset/Contents/Resources/Documents/Structs.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.274)
- **Top Global Matches:** file_cluster_13: 6.274, file_cluster_2: 8.101, file_cluster_10: 8.761
- **Magnitude:** 959.63 | **LOC:** 1518 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.1%), Connectivity (formerly Api Exposure) (11.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 963`, Calls & Signatures With Arguments `args: 166`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* File & Network I/O `io: 625`, Public / Exported Surface `api: 74`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/Structs/HTTPHeader.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.817)
- **Top Global Matches:** file_cluster_13: 5.817, file_cluster_2: 7.502, file_cluster_17: 8.252
- **Magnitude:** 906.6 | **LOC:** 1484 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.1%), Connectivity (formerly Api Exposure) (10.4%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 742`, Calls & Signatures With Arguments `args: 141`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* File & Network I/O `io: 469`, Public / Exported Surface `api: 44`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/docsets/Alamofire.docset/Contents/Resources/Documents/Structs/HTTPHeader.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.817)
- **Top Global Matches:** file_cluster_13: 5.817, file_cluster_2: 7.502, file_cluster_17: 8.252
- **Magnitude:** 906.6 | **LOC:** 1484 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.3%), Connectivity (formerly Api Exposure) (10.4%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 742`, Calls & Signatures With Arguments `args: 141`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* File & Network I/O `io: 469`, Public / Exported Surface `api: 44`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/Structs/HTTPHeaders.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.98)
- **Top Global Matches:** file_cluster_13: 5.98, file_cluster_2: 7.73, file_cluster_17: 8.468
- **Magnitude:** 821.57 | **LOC:** 1377 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.1%), Connectivity (formerly Api Exposure) (10.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 741`, Calls & Signatures With Arguments `args: 125`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* File & Network I/O `io: 493`, Public / Exported Surface `api: 48`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/docsets/Alamofire.docset/Contents/Resources/Documents/Structs/HTTPHeaders.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.98)
- **Top Global Matches:** file_cluster_13: 5.98, file_cluster_2: 7.73, file_cluster_17: 8.468
- **Magnitude:** 821.57 | **LOC:** 1377 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.3%), Connectivity (formerly Api Exposure) (10.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 741`, Calls & Signatures With Arguments `args: 125`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* File & Network I/O `io: 493`, Public / Exported Surface `api: 48`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/Protocols/RequestInterceptor.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.052)
- **Top Global Matches:** file_cluster_13: 6.052, file_cluster_2: 7.779, file_cluster_17: 8.529
- **Magnitude:** 746.56 | **LOC:** 1557 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.1%), Connectivity (formerly Api Exposure) (10.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 947`, Calls & Signatures With Arguments `args: 112`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* File & Network I/O `io: 603`, Public / Exported Surface `api: 40`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/docsets/Alamofire.docset/Contents/Resources/Documents/Protocols/RequestInterceptor.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.052)
- **Top Global Matches:** file_cluster_13: 6.052, file_cluster_2: 7.779, file_cluster_17: 8.529
- **Magnitude:** 746.56 | **LOC:** 1557 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.1%), Connectivity (formerly Api Exposure) (10.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 947`, Calls & Signatures With Arguments `args: 112`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* File & Network I/O `io: 603`, Public / Exported Surface `api: 40`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/Enums/Result.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.968)
- **Top Global Matches:** file_cluster_13: 5.968, file_cluster_2: 7.913, file_cluster_10: 8.592
- **Magnitude:** 727.42 | **LOC:** 1243 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.4%), Connectivity (formerly Api Exposure) (10.7%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 918`, Calls & Signatures With Arguments `args: 109`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* File & Network I/O `io: 337`, Public / Exported Surface `api: 44`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/docsets/Alamofire.docset/Contents/Resources/Documents/Enums/Result.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.968)
- **Top Global Matches:** file_cluster_13: 5.968, file_cluster_2: 7.913, file_cluster_10: 8.592
- **Magnitude:** 727.42 | **LOC:** 1243 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.4%), Connectivity (formerly Api Exposure) (10.7%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 918`, Calls & Signatures With Arguments `args: 109`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* File & Network I/O `io: 337`, Public / Exported Surface `api: 44`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/Protocols.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.091)
- **Top Global Matches:** file_cluster_13: 6.091, file_cluster_2: 7.762, file_cluster_17: 8.535
- **Magnitude:** 707.25 | **LOC:** 1353 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.1%), Connectivity (formerly Api Exposure) (11.4%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 665`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* File & Network I/O `io: 555`, Public / Exported Surface `api: 60`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/docsets/Alamofire.docset/Contents/Resources/Documents/Protocols.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.091)
- **Top Global Matches:** file_cluster_13: 6.091, file_cluster_2: 7.762, file_cluster_17: 8.535
- **Magnitude:** 707.25 | **LOC:** 1353 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.1%), Connectivity (formerly Api Exposure) (11.4%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 665`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* File & Network I/O `io: 555`, Public / Exported Surface `api: 60`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Tests/DataStreamTests.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.219)
- **Top Global Matches:** file_cluster_9: 8.219, file_cluster_10: 9.24, file_cluster_13: 9.67
- **Magnitude:** 694.1 | **LOC:** 1320 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (57.9%), Complexity Load (formerly Cognitive Load) (34.8%), Concurrency Surface (formerly Concurrency) (16.3%), Dead Code Surface (formerly Dead Code) (5.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testThatDataStreamWorksCorrectlyWithMultipleSerialQueues` **(I/O & Config Routines)** (Impact: 16.9)
  * `testThatDataStreamWorksCorrectlyWithMultipleConcurrentQueues` **(I/O & Config Routines)** (Impact: 16.6)
  * `testThatDataCanBeStreamedAndDecodedAtTheSameTime` **(I/O & Config Routines)** (Impact: 15.7)
  * `testThatDataCanBeStreamedManyTimes` **(I/O & Config Routines)** (Impact: 14.6)
  * `testThatDataStreamsCanBeRetried` **(Annotated & Test Methods)** (Impact: 10.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 114 instances
* *Async & Concurrency (weighted view):* 47
* *State Mutation (weighted view):* 365
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 158`, Structural Keywords (return/def/void/export) `structural_boundaries: 170`, Calls & Signatures With Arguments `args: 86`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 137`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* Async & Concurrency `concurrency: 37`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Test Assertions `test: 127`, Locks & Synchronization `sync_locks: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` Alamofire, XCTest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/Protocols/ResponseSerializer.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.027)
- **Top Global Matches:** file_cluster_13: 6.027, file_cluster_2: 7.732, file_cluster_17: 8.494
- **Magnitude:** 644.88 | **LOC:** 1342 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.651; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.1%), Connectivity (formerly Api Exposure) (10.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 752`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* File & Network I/O `io: 543`, Public / Exported Surface `api: 36`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.651
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` highlight.css, jazzy.css, jazzy.js, jazzy.search.js, jquery.min.js, lunr.min.js, typeahead.jquery.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `Source/Features/AuthenticationInterceptor.swift` (SWIFT) | Magnitude: 129.08 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 155), Documentation Blocks (doc: 131), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Variable Declarations (core_var_decl: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `Tests/OfflineRetrierTests.swift` (SWIFT) | Magnitude: 64.3 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 147), Variable Declarations (core_var_decl: 52), Async & Concurrency (concurrency: 43), snake_case Names (design_snake_case: 43)
- `Tests/ConcurrencyTests.swift` (SWIFT) | Magnitude: 467.94 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 522), Structural Keywords (return/def/void/export) (structural_boundaries: 180), Async & Concurrency (concurrency: 156), Variable Declarations (core_var_decl: 144)
- `watchOS Example/watchOS Example WatchKit Extension/Networking.swift` (SWIFT) | Magnitude: 8.36 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Event Channels (emit/subscribe/poll) (events: 6), Calls & Signatures With Arguments (args: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `Source/Core/Notifications.swift` (SWIFT) | Magnitude: 39.2 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Documentation Blocks (doc: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Public / Exported Surface (api: 19)
- `docs/docsets/Alamofire.docset/Contents/Resources/Documents/js/jazzy.js` (JAVASCRIPT) | Magnitude: 29.24 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Branches & Conditionals (branch: 9), Global State (globals: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8)
- `docs/js/jazzy.js` (JAVASCRIPT) | Magnitude: 29.24 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Branches & Conditionals (branch: 9), Global State (globals: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `Tests/RequestModifierTests.swift` (SWIFT) | Magnitude: 44.28 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 110), Variable Declarations (core_var_decl: 38), snake_case Names (design_snake_case: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 21)
- `Source/Alamofire.swift` (SWIFT) | Magnitude: 19.24 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Public / Exported Surface (api: 4), Documentation Blocks (doc: 3), Imports & Includes (import: 3)
- `Example/Source/AppDelegate.swift` (SWIFT) | Magnitude: 8.28 | Delta: **0.138** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Explicit Casts & Conversions (explicit_casts: 4), Variable Declarations (core_var_decl: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `Tests/BaseTestCase.swift` (SWIFT) | Magnitude: 26.48 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Branches & Conditionals (branch: 10), Calls & Signatures With Arguments (args: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `Source/Extensions/DispatchQueue+Alamofire.swift` (SWIFT) | Magnitude: 4.04 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Documentation Blocks (doc: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Async & Concurrency (concurrency: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `Source/Features/Concurrency.swift` (SWIFT) | Magnitude: 351.24 | Delta: **0.159** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 520), Documentation Blocks (doc: 278), Structural Keywords (return/def/void/export) (structural_boundaries: 147), Generics & Type Parameters (generics: 128)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `docs/Protocols/EventMonitor.html` -> **Jon Shier** (100.0% isolated ownership) | Magnitude: 1268.6
- `docs/docsets/Alamofire.docset/Contents/Resources/Documents/Protocols/EventMonitor.html` -> **Jon Shier** (100.0% isolated ownership) | Magnitude: 1268.6
- `docs/Enums/AFError.html` -> **Jon Shier** (100.0% isolated ownership) | Magnitude: 1093.28
- `docs/docsets/Alamofire.docset/Contents/Resources/Documents/Enums/AFError.html` -> **Jon Shier** (100.0% isolated ownership) | Magnitude: 1093.28
- `docs/Classes.html` -> **Jon Shier** (100.0% isolated ownership) | Magnitude: 1052.66

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `Source/Core/DataStreamRequest.swift` -> **Severity: 0.003** (Bridge: 0.0 * Flux: 62.8077%)
- `Source/Core/Request.swift` -> **Severity: 0.002** (Bridge: 0.0 * Flux: 99.8868%)
- `Source/Features/MultipartFormData.swift` -> **Severity: 0.002** (Bridge: 0.0 * Flux: 98.7546%)
- `Source/Core/WebSocketRequest.swift` -> **Severity: 0.001** (Bridge: 0.0 * Flux: 92.9335%)
- `Source/Features/URLEncodedFormEncoder.swift` -> **Severity: 0.001** (Bridge: 0.0 * Flux: 98.4645%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `docs/docsets/Alamofire.docset/Contents/Resources/Documents/js/jazzy.js` -> **Severity: 17.991** (Embedded: 0.2842 * Error Risk: 63.308%)
- `docs/js/jazzy.js` -> **Severity: 17.991** (Embedded: 0.2842 * Error Risk: 63.308%)
- `docs/docsets/Alamofire.docset/Contents/Resources/Documents/js/jazzy.search.js` -> **Severity: 16.583** (Embedded: 0.2842 * Error Risk: 58.3547%)
- `docs/js/jazzy.search.js` -> **Severity: 16.583** (Embedded: 0.2842 * Error Risk: 58.3547%)
- `Tests/TestHelpers.swift` -> **Severity: 3.116** (Embedded: 0.0594 * Error Risk: 52.4699%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `docs/docsets/Alamofire.docset/Contents/Resources/Documents/js/jazzy.js` -> **Severity: 3882.6** (Blast Radius: 38.826 * Doc Risk: 100.0%)
- `docs/docsets/Alamofire.docset/Contents/Resources/Documents/js/jazzy.search.js` -> **Severity: 3882.6** (Blast Radius: 38.826 * Doc Risk: 100.0%)
- `docs/js/jazzy.js` -> **Severity: 3882.6** (Blast Radius: 38.826 * Doc Risk: 100.0%)
- `docs/js/jazzy.search.js` -> **Severity: 3882.6** (Blast Radius: 38.826 * Doc Risk: 100.0%)
- `Tests/TestHelpers.swift` -> **Severity: 1857.1** (Blast Radius: 18.571 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 8 literal sites + 1 sites through wrappers = 9

- `monitorReachability` (function, debug_prints, primitive): 1 call sites in 1 files -- `Example/Source/MasterViewController.swift`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 8220 call pairs -- scoped 11.7%, unique 8.2%, ambiguous 35.6%, external 44.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| swift | 8110 | 11.7% | 8.3% | 36.1% | 43.9% |
| javascript | 88 | 11.4% | 0.0% | 0.0% | 88.6% |
| ruby | 22 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 92 source files by call graph, 0 headers by include count, 282 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `Source/Core/HTTPHeaders.swift` | 24 | 43 | 67 |
| `Tests/ConcurrencyTests.swift` | 24 | 367 | 10 |
| `Source/Core/Response.swift` | 21 | 41 | 94 |
| `Tests/TestHelpers.swift` | 19 (+7 possible) | 164 | 15 |
| `Source/Core/Request.swift` | 13 | 49 | 27 |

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
