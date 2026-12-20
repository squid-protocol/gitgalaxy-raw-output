# ARCHITECTURAL_BRIEF: swift-nio
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/apple/swift-nio` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 763 analyzed artifact(s), 157928 LOC.
- **Load-bearing artifact:** `Sources/NIOPosix/Bootstrap.swift` -- 48 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `Sources/NIOPosix/BSDSocketAPIWindows.swift` -- pulls in 77 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `Tests/NIOFSIntegrationTests/FileSystemTests.swift` at magnitude 1641.56 (structural weight, not risk).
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
| Total Artifacts | 809 |
| Analyzed Artifacts (Scanned) | 763 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 46 |
| Total LOC | 157928 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 94.3% |
| Dominant Lang | SWIFT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6143 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0368 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.967 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 62 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| SWIFT | 555 | 149312 | 72.7% |
| SHELL | 64 | 3694 | 8.4% |
| PLAINTEXT | 37 | 0 | 4.8% |
| MARKDOWN | 34 | 0 | 4.5% |
| C | 32 | 1828 | 4.2% |
| YAML | 19 | 2398 | 2.5% |
| JSON | 19 | 393 | 2.5% |
| PYTHON | 1 | 99 | 0.1% |
| RUBY | 1 | 151 | 0.1% |
| POWERSHELL | 1 | 53 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 763 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 18%, Data / Markup / Trivial 17%, Callbacks & Closures Files 10%, Declarative / Non-Code 10%, Generic / Templated Code Files 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 692 | 90.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 71 | 9.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 46*

**Composition by Extension & Reason:**
- `no_extension`: 10x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.modulemap`: 9x Excluded (Unsupported Extension: '.modulemap'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 8x Excluded (ignored directory: docs)
- `.c`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.xcprivacy`: 3x Excluded (Unsupported Extension: '.xcprivacy')
- `.yml`: 1x Excluded (Saturation: Line 50 exceeds 500 chars), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.h`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.symlink`: 2x Excluded (Unsupported Extension: '.symlink')
- `.d`: 2x Excluded (Unsupported Extension: '.d')
- `.txt`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.sh`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.template`: 1x Excluded (Unsupported Extension: '.template')
- `.bt`: 1x Excluded (Unsupported Extension: '.bt')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 15.7 | 7.3 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 89.7 | 37.6 | 47.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 28.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 9.5 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 4.1 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 30.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 36.2 | 16.2 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 12.2 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 60.9 | 76.9 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1761 | 262 | 7 | `Tests/NIOCoreTests/ByteBufferTest.swift` |
| cleanup | 854 | 179 | 3 | `Tests/NIOPosixTests/ChannelTests.swift` |
| guards | 8778 | 540 | 35 | `Sources/NIOPosix/Bootstrap.swift` |
| danger | 1943 | 267 | 7 | `Sources/NIOFS/Internal/System Calls/SystemPackage+Windows.swift` |
| concurrency | 6962 | 344 | 14 | `Tests/NIOFSIntegrationTests/FileSystemTests.swift` |
| connectivity | 6083 | 369 | 23 | `Sources/NIOPosix/Bootstrap.swift` |
| io | 313 | 82 | 1 | `IntegrationTests/allocation-counter-tests-framework/run-allocation-counter.sh` |
| crypto | 0 | 0 | 0 | - |
| ipc | 37 | 16 | 0 | `IntegrationTests/allocation-counter-tests-framework/template/HookedFunctionsDoHook/Sources/HookedFunctions/src/hooked-functions-darwin.c` |
| time | 58 | 17 | 0 | `Tests/NIOCoreTests/TimeAmount+DurationTests.swift` |
| serialization | 44 | 11 | 0 | `Tests/NIOFoundationCompatTests/Codable+ByteBufferTest.swift` |
| regex | 103 | 33 | 0 | `dev/thresholds-from-benchmark-output.sh` |
| events | 71 | 19 | 0 | `Tests/NIOCoreTests/AsyncSequences/NIOAsyncWriterTests.swift` |
| tests | 11546 | 214 | 34 | `Tests/NIOCoreTests/ByteBufferTest.swift` |
| docs | 19468 | 335 | 62 | `Sources/NIOCore/EventLoopFuture.swift` |
| debt | 1146 | 199 | 4 | `dev/generate-bytebuffer-multi-int.sh` |
| mutation | 28453 | 627 | 103 | `Sources/NIOCore/ByteBuffer-multi-int.swift` |
| dead_code | 4515 | 480 | 14 | `Tests/NIOCoreTests/ByteBufferTest.swift` |
| credential | 18 | 6 | 0 | `Tests/NIOHTTP1Tests/HTTPHeaderValidationTests.swift` |
| threat | 6 | 2 | 0 | `Tests/NIOCoreTests/ByteBufferTest.swift` |
| ml_ai | 114 | 40 | 0 | `Tests/NIOCoreTests/ChannelOptionStorageTest.swift` |
| ui | 3 | 2 | 0 | `Tests/NIOHTTP1Tests/HTTPDecoderLengthTest.swift` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.75**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `IntegrationTests/allocation-counter-tests-framework/run-allocation-counter.sh` (Hits: 29)
- `dev/make-single-file-spm` (Hits: 20)
- `Sources/NIOFS/FileHandle.swift` (Hits: 10)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Bootstrap.swift** (`Sources/NIOPosix/Bootstrap.swift`) — 48 inbound connections
2. **NIOLockedValueBox.swift** (`Sources/NIOConcurrencyHelpers/NIOLockedValueBox.swift`) — 36 inbound connections
3. **IO.swift** (`Sources/NIOCore/IO.swift`) — 31 inbound connections
4. **EventLoop.swift** (`Sources/NIOCore/EventLoop.swift`) — 28 inbound connections
5. **HTTPTypes.swift** (`Sources/NIOHTTP1/HTTPTypes.swift`) — 27 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **BSDSocketAPIWindows.swift** (`Sources/NIOPosix/BSDSocketAPIWindows.swift`) — 77 outbound dependencies
2. **BSDSocketAPI.swift** (`Sources/NIOCore/BSDSocketAPI.swift`) — 43 outbound dependencies
3. **CNIOLinux.h** (`Sources/CNIOLinux/include/CNIOLinux.h`) — 26 outbound dependencies
4. **SocketAddresses.swift** (`Sources/NIOCore/SocketAddresses.swift`) — 19 outbound dependencies
5. **Interfaces.swift** (`Sources/NIOCore/Interfaces.swift`) — 17 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `processedTick` **(Stateful Encapsulated Methods)** (@ `Sources/NIOPosix/SelectableEventLoop.swift`) -> Impact: **221.0** | LOC: 998
  * *Intent:* /// Called after a tick has run /// This function is called after every tick - avoid long-running tasks here /// - Warning: This function is called af...
- `write` **(Compute Cores)** (@ `Sources/NIOHTTP1/HTTPEncoder.swift`) -> Impact: **186.8** | LOC: 258
- `init` **(Many-Argument Workhorses)** (@ `Sources/NIOHTTP1/HTTPTypes.swift`) -> Impact: **115.4** | LOC: 126
  * *Intent:* /// Initialize a `HTTPResponseStatus` from a given status and reason. /// /// - Parameter statusCode: The integer value of the HTTP response status co...
- `assertExpectedWritability` **(Many-Argument Workhorses)** (@ `Tests/NIOPosixTests/ChannelTests.swift`) -> Impact: **83.5** | LOC: 215
  * *Intent:* /// the following conditions hold: /// - The 'single write operation' is called `exepectedSingleWritabilities.count` number of times with the respecti...
- `assertExpectedWritability` **(Many-Argument Workhorses)** (@ `Tests/NIOPosixTests/PendingDatagramWritesManagerTests.swift`) -> Impact: **83.5** | LOC: 230
  * *Intent:* /// the following conditions hold: /// - The 'single write operation' is called `exepectedSingleWritabilities.count` number of times with the respecti...
- `_process_cqe` **(Many-Argument Workhorses)** (@ `Sources/NIOPosix/LinuxUring.swift`) -> Impact: **82.3** | LOC: 86
  * *Intent:* // We merge results into fdEvents on (fd, registrationID) for the given CQE // this minimizes amount of events propagating up and allows Selector to d...
- `_createDirectory` **(Many-Argument Workhorses)** (@ `Sources/NIOFS/FileSystem.swift`) -> Impact: **74.2** | LOC: 97
  * *Intent:* /// Creates a directory at `fullPath`, potentially creating other directories along the way.
- `from` **(Compute Cores)** (@ `Sources/NIOHTTP1/HTTPDecoder.swift`) -> Impact: **74.2** | LOC: 99
  * *Intent:* /// Create a `HTTPMethod` from a given `http_method` produced by /// `http_parser`. /// /// - Parameter httpParserMethod: The method returned by `http...
- `_createDirectory` **(Many-Argument Workhorses)** (@ `Sources/_NIOFileSystem/FileSystem.swift`) -> Impact: **74.2** | LOC: 97
  * *Intent:* /// Creates a directory at `fullPath`, potentially creating other directories along the way.
- `upgrade` **(Stateful Encapsulated Methods)** (@ `Sources/NIOHTTP1/HTTPServerUpgradeHandler.swift`) -> Impact: **72.3** | LOC: 337
  * *Intent:* /// Called when the upgrade response has been flushed. At this time it is safe to mutate the channel pipeline /// to add whatever channel handlers are...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `Tests/NIOPosixTests` | 56 | 10124.02 | 9.29% | 0.0% |
| `Sources/NIOCore` | 64 | 9637.04 | 11.38% | 46.98% |
| `Sources/NIOPosix` | 57 | 8151.78 | 13.3% | 52.99% |
| `Sources/_NIOFileSystem` | 25 | 4381.9 | 20.54% | 32.51% |
| `Sources/NIOFS` | 25 | 4343.42 | 20.55% | 32.76% |
| `Sources/NIOHTTP1` | 19 | 4131.24 | 18.89% | 32.7% |
| `Tests/NIOHTTP1Tests` | 20 | 3207.54 | 6.76% | 0.0% |
| `Tests/NIOFSIntegrationTests` | 7 | 2684.0 | 40.44% | 0.0% |
| `Tests/NIOCoreTests` | 32 | 2509.16 | 6.67% | 0.0% |
| `Tests/NIOCoreTests/AsyncSequences` | 4 | 1862.46 | 37.08% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `Sources/NIOCore/ChannelOption.swift` -> **100.0%** Exposure
- `Sources/NIOCore/DeadChannel.swift` -> **100.0%** Exposure
- `Sources/NIOCore/IntegerBitPacking.swift` -> **100.0%** Exposure
- `Sources/NIOFS/FileHandle.swift` -> **100.0%** Exposure
- `Sources/_NIOFileSystem/FileHandle.swift` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `Sources/NIOFS/FileSystemError+Syscall.swift` -> **100.0%** Exposure
- `Sources/NIOFS/FileType.swift` -> **100.0%** Exposure
- `Sources/NIOWebSocket/WebSocketErrorCodes.swift` -> **100.0%** Exposure
- `Sources/_NIOFileSystem/FileSystemError+Syscall.swift` -> **100.0%** Exposure
- `Sources/_NIOFileSystem/FileType.swift` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `Tests/NIOCoreTests/ByteBufferTest.swift` -> **279** Orphaned Functions | **0** Duplicates
- `Tests/NIOPosixTests/ChannelPipelineTest.swift` -> **80** Orphaned Functions | **44** Duplicates
- `Tests/NIOFSIntegrationTests/FileSystemTests.swift` -> **118** Orphaned Functions | **0** Duplicates
- `Tests/NIOPosixTests/EventLoopTest.swift` -> **83** Orphaned Functions | **16** Duplicates
- `Tests/NIOPosixTests/DatagramChannelTests.swift` -> **89** Orphaned Functions | **6** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `7` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1719` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `Tests/NIOFSIntegrationTests/FileSystemTests.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.956)
- **Top Global Matches:** file_cluster_10: 6.956, file_cluster_11: 8.446, file_cluster_15: 8.867
- **Magnitude:** 1641.56 | **LOC:** 2679 | **CtrlFlow:** 4.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.617; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (48.7%), Guard Balance (formerly Safety Score) (44.9%)
- **Documentation Coverage:** 98.6014% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generateDirectoryStructure` **(Many-Argument Workhorses)** (Impact: 27.8)
  * `testCopyCancelledPartWayThrough` **(Many-Argument Workhorses)** (Impact: 25.5)
  * `testCopyCancelledPartWayThrough` **(Many-Argument Workhorses)** (Impact: 15.3)
  * `testReplaceFile` **(Compute Cores)** (Impact: 14.7)
  * `generateDeterministicDirectoryStructure` **(Stateful Encapsulated Methods)** (Impact: 11.8)
    * *Intent:* /// This generates a directory structure to cover specific scenarios easily
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 79 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 1096
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 1442`, Calls & Signatures With Arguments `args: 322`, Function Declarations `func_start: 143`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 47`, Unreferenced Definitions `unreferenced_by_name: 118`
* *Architecture:* Async & Concurrency `concurrency: 701`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 5`, Test Assertions `test: 221`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.617
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` NIOConcurrencyHelpers, NIOCore, XCTest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Sources/NIOCore/ByteBuffer-multi-int.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.772)
- **Top Global Matches:** file_cluster_0: 6.772, file_cluster_10: 10.158, file_cluster_13: 10.524
- **Magnitude:** 1575.72 | **LOC:** 3690 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 1.245; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.5%), Complexity Load (formerly Cognitive Load) (58.2%)
- **Documentation Coverage:** 99.4505% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setMultipleIntegers` **(Many-Argument Workhorses)** (Impact: 23.7)
  * `setMultipleIntegers` **(Many-Argument Workhorses)** (Impact: 22.9)
  * `setMultipleIntegers` **(Many-Argument Workhorses)** (Impact: 22.0)
  * `setMultipleIntegers` **(Many-Argument Workhorses)** (Impact: 21.2)
  * `setMultipleIntegers` **(Many-Argument Workhorses)** (Impact: 20.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 162 instances
* *State Mutation (weighted view):* 800
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 519`, Calls & Signatures With Arguments `args: 203`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 476`
* *Architecture:* Public / Exported Surface `api: 70`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 56`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.245
  * `Betweenness (structural):` 2.4e-05 | `Closeness (structural):` 0.0021
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Sources/NIOFS/FileSystemError+Syscall.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.515)
- **Top Global Matches:** file_cluster_9: 6.515, file_cluster_15: 8.085, file_cluster_16: 8.655
- **Magnitude:** 1220.32 | **LOC:** 1172 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 1.273; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.4%), Complexity Load (formerly Cognitive Load) (63.0%)
- **Documentation Coverage:** 95.1613% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `open` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `rename` **(Many-Argument Workhorses)** (Impact: 29.8)
  * `fchmod` **(Many-Argument Workhorses)** (Impact: 29.3)
  * `_copyfile` **(Many-Argument Workhorses)** (Impact: 25.1)
  * `symlink` **(Many-Argument Workhorses)** (Impact: 25.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 238 instances
* *State Mutation (weighted view):* 714
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 146`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 238`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* Public / Exported Surface `api: 32`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.273
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006253
  * `Imports (Out-Degree: 0):` Darwin, SystemPackage
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `Sources/_NIOFileSystem/FileSystemError+Syscall.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.515)
- **Top Global Matches:** file_cluster_9: 6.515, file_cluster_15: 8.085, file_cluster_16: 8.655
- **Magnitude:** 1220.32 | **LOC:** 1172 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 1.029; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.4%), Complexity Load (formerly Cognitive Load) (63.0%)
- **Documentation Coverage:** 95.1613% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `open` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `rename` **(Many-Argument Workhorses)** (Impact: 29.8)
  * `fchmod` **(Many-Argument Workhorses)** (Impact: 29.3)
  * `_copyfile` **(Many-Argument Workhorses)** (Impact: 25.1)
  * `symlink` **(Many-Argument Workhorses)** (Impact: 25.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 238 instances
* *State Mutation (weighted view):* 714
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 146`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 238`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* Public / Exported Surface `api: 32`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004687
  * `Imports (Out-Degree: 0):` Darwin, SystemPackage
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `Sources/NIOCore/ChannelPipeline.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.88)
- **Top Global Matches:** file_cluster_0: 6.88, file_cluster_16: 8.47, file_cluster_15: 8.888
- **Magnitude:** 976.06 | **LOC:** 2679 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 0.801; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (69.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (42.3%), Guard Balance (formerly Safety Score) (41.4%)
- **Documentation Coverage:** 35.9322% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addHandlerSync` **(Stateful Encapsulated Methods)** (Impact: 16.1)
    * *Intent:* /// Synchronously add a `ChannelHandler` to the `ChannelPipeline`. /// /// May only be called from o...
  * `countAllBufferedBytes` **(Stateful Encapsulated Methods)** (Impact: 12.5)
  * `countBufferedBytes` **(Stateful Encapsulated Methods)** (Impact: 11.1)
  * `_addHandlersSync` **(Stateful Encapsulated Methods)** (Impact: 9.6)
    * *Intent:* /// Synchronously adds a sequence of `ChannelHandlers` to the pipeline at the given position. /// //...
  * `_addHandlersSyncNotSendable` **(Stateful Encapsulated Methods)** (Impact: 9.6)
    * *Intent:* /// Synchronously adds a sequence of `ChannelHandlers` to the pipeline at the given position. /// //...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 32 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 34
* *State Mutation (weighted view):* 127
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 219`, Structural Keywords (return/def/void/export) `structural_boundaries: 356`, Calls & Signatures With Arguments `args: 197`, Function Declarations `func_start: 191`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 63`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 129`, Async & Concurrency `concurrency: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 129`, Documentation Blocks `doc: 741`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.801
  * `Betweenness (structural):` 1.8e-05 | `Closeness (structural):` 0.004199
  * `Imports (Out-Degree: 3):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `Tests/NIOFSTests/Internal/Concurrency Primitives/BufferedStreamTests.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.343)
- **Top Global Matches:** file_cluster_10: 7.343, file_cluster_0: 7.836, file_cluster_11: 8.518
- **Magnitude:** 967.94 | **LOC:** 1148 | **CtrlFlow:** 4.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.617; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.4%), Guard Balance (formerly Safety Score) (48.5%)
- **Documentation Coverage:** 97.6744% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testBackPressureSync` **(Callbacks & Closures)** (Impact: 7.3)
  * `testCancelProducer_whenSourceFinished` **(Callbacks & Closures)** (Impact: 5.8)
  * `testEnqueueProducer_whenStreaming_andAndCancelled` **(Callbacks & Closures)** (Impact: 5.7)
    * *Intent:* // MARK: - enqueueProducer
  * `testCancelProducer_whenStreaming` **(Callbacks & Closures)** (Impact: 5.7)
    * *Intent:* // MARK: - cancelProducer
  * `testEnqueueProducer_whenFinished` **(Callbacks & Closures)** (Impact: 5.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Race Conditions:* 99 instances
* *Amplified Cascading Flux:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 729
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 471`, Calls & Signatures With Arguments `args: 86`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 74`, Unreferenced Definitions `unreferenced_by_name: 38`
* *Architecture:* Async & Concurrency `concurrency: 234`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 1`, Test Assertions `test: 47`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.617
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` XCTest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Sources/NIOPosix/Bootstrap.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.17)
- **Top Global Matches:** file_cluster_0: 8.17, file_cluster_10: 10.488, file_cluster_15: 10.496
- **Magnitude:** 906.14 | **LOC:** 2708 | **CtrlFlow:** 3.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **48** in-repo importer(s); it depends on **9**; blast radius 11.717; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Debt Markers (formerly Tech Debt) (70.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.9%)
- **Documentation Coverage:** 27.0531% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_takingOwnershipOfDescriptors` **(Defensive Guards)** (Impact: 32.6)
  * `initializeAndRegisterChannel` **(Many-Argument Workhorses)** (Impact: 17.5)
  * `validateFileDescriptorIsNotAFile` **(Stateful Encapsulated Methods)** (Impact: 14.3)
  * `initializeAndRegisterChannel` **(Stateful Encapsulated Methods)** (Impact: 14.2)
  * `makeConfiguredChannel` **(Defensive Guards)** (Impact: 11.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 10 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 6
* *Async & Concurrency (weighted view):* 232
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 516`, Calls & Signatures With Arguments `args: 204`, Function Declarations `func_start: 130`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 66`, Duplicated Logic `duplicate_logic: 21`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 87`, Async & Concurrency `concurrency: 182`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 173`, Documentation Blocks `doc: 641`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.717
  * `Betweenness (structural):` 0.001605 | `Closeness (structural):` 0.06378
  * `Imports (Out-Degree: 9):` CNIOLinux, CNIOOpenBSD, NIOCore, WinSDK.DWORD, WinSDK.FILE_TYPE_PIPE, WinSDK.GetFileType, WinSDK.HANDLE, WinSDK.INVALID_HANDLE_VALUE...
  * `Imported By (In-Degree: 48):` (Excluded from Brief to save tokens)

### `Tests/NIOCoreTests/ByteBufferTest.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.967)
- **Top Global Matches:** file_cluster_10: 7.967, file_cluster_11: 8.392, file_cluster_15: 9.142
- **Magnitude:** 884.56 | **LOC:** 4731 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.617; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (37.0%), Complexity Load (formerly Cognitive Load) (7.6%), Connectivity (formerly Api Exposure) (1.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testReadUTF8InvalidString` **(Defensive Guards)** (Impact: 6.8)
  * `runTestForRemaining` **(Callbacks & Closures)** (Impact: 6.2)
  * `testWritableBytesTriggersCoW` **(Callbacks & Closures)** (Impact: 6.2)
  * `testWithDataSlices` **(Callbacks & Closures)** (Impact: 6.0)
  * `testAllByteBufferMultiByteVersionsPeek` **(Callbacks & Closures)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 23 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 170
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 840`, Calls & Signatures With Arguments `args: 404`, Function Declarations `func_start: 309`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 124`, Unreferenced Definitions `unreferenced_by_name: 279`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Documentation Blocks `doc: 1`, Test Assertions `test: 1088`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.617
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` Atomics, Foundation.Data, NIOFoundationCompat, XCTest, _NIOBase64
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Tests/NIOPosixTests/ChannelTests.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.006)
- **Top Global Matches:** file_cluster_15: 9.006, file_cluster_10: 9.201, file_cluster_0: 9.47
- **Magnitude:** 856.8 | **LOC:** 3668 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 0.68; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.6%), Concurrency Surface (formerly Concurrency) (16.3%), Complexity Load (formerly Cognitive Load) (5.4%)
- **Documentation Coverage:** 94.1176% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assertExpectedWritability` **(Many-Argument Workhorses)** (Impact: 83.5)
    * *Intent:* /// the following conditions hold: /// - The 'single write operation' is called `exepectedSingleWrit...
  * `userInboundEventTriggered` **(Compute Cores)** (Impact: 16.8)
  * `withChannel` **(Many-Argument Workhorses)** (Impact: 14.7)
  * `testAppropriateAndInappropriateOperationsForUnregisteredSockets` **(Callbacks & Closures)** (Impact: 11.9)
  * `testChannelReadsDoesNotHappenAfterRegistration` **(Stateful Encapsulated Methods)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 20 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 188
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 87`, Structural Keywords (return/def/void/export) `structural_boundaries: 930`, Calls & Signatures With Arguments `args: 271`, Function Declarations `func_start: 153`, Class / Struct Declarations `class_start: 41`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 148`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 9`, Unreferenced Definitions `unreferenced_by_name: 67`
* *Architecture:* Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 59`, Documentation Blocks `doc: 24`, Test Assertions `test: 407`, Resource Cleanup (close/free/dispose) `cleanup: 67`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.68
  * `Betweenness (structural):` 7e-05 | `Closeness (structural):` 0.0021
  * `Imports (Out-Degree: 17):` CNIOLinux, Dispatch, NIOConcurrencyHelpers, NIOEmbedded, NIOTestUtils, XCTest
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Sources/_NIOFileSystem/FileSystem.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.788)
- **Top Global Matches:** file_cluster_4: 6.788, file_cluster_16: 8.136, file_cluster_15: 8.739
- **Magnitude:** 799.86 | **LOC:** 1969 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 1.662; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Mutation Surface (formerly State Flux) (67.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.8%)
- **Documentation Coverage:** 32.7869% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_createDirectory` **(Many-Argument Workhorses)** (Impact: 74.2)
    * *Intent:* /// Creates a directory at `fullPath`, potentially creating other directories along the way.
  * `_copySymbolicLinkReplacing` **(Many-Argument Workhorses)** (Impact: 36.1)
  * `_copyFileContents` **(Many-Argument Workhorses)** (Impact: 33.1)
  * `copyDirectorySequential` **(Many-Argument Workhorses)** (Impact: 28.6)
    * *Intent:* /// This could be achieved through quite complicated special casing of the parallel copy. The /// re...
  * `prepareDirectoryForRecusiveCopy` **(Many-Argument Workhorses)** (Impact: 26.9)
    * *Intent:* /// Creates the directory ``destinationPath`` based on the directory at ``sourcePath`` including ///...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 34 instances
* *Async & Concurrency (weighted view):* 163
* *State Mutation (weighted view):* 108
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 171`, Structural Keywords (return/def/void/export) `structural_boundaries: 362`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 40`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 24`, Async & Concurrency `concurrency: 123`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Documentation Blocks `doc: 359`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.662
  * `Betweenness (structural):` 3e-05 | `Closeness (structural):` 0.002625
  * `Imports (Out-Degree: 7):` Atomics, Darwin, NIOCore, NIOPosix, SystemPackage
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `Sources/NIOFS/FileSystem.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.752)
- **Top Global Matches:** file_cluster_4: 6.752, file_cluster_16: 8.17, file_cluster_15: 8.69
- **Magnitude:** 798.8 | **LOC:** 1975 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 1.715; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Mutation Surface (formerly State Flux) (66.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.9%)
- **Documentation Coverage:** 32.7869% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_createDirectory` **(Many-Argument Workhorses)** (Impact: 74.2)
    * *Intent:* /// Creates a directory at `fullPath`, potentially creating other directories along the way.
  * `_copySymbolicLinkReplacing` **(Many-Argument Workhorses)** (Impact: 36.1)
  * `_copyFileContents` **(Many-Argument Workhorses)** (Impact: 33.1)
  * `copyDirectorySequential` **(Many-Argument Workhorses)** (Impact: 28.5)
    * *Intent:* /// This could be achieved through quite complicated special casing of the parallel copy. The /// re...
  * `prepareDirectoryForRecusiveCopy` **(Many-Argument Workhorses)** (Impact: 26.9)
    * *Intent:* /// Creates the directory ``destinationPath`` based on the directory at ``sourcePath`` including ///...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 34 instances
* *Async & Concurrency (weighted view):* 163
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 171`, Structural Keywords (return/def/void/export) `structural_boundaries: 362`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 39`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 123`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Documentation Blocks `doc: 353`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.715
  * `Betweenness (structural):` 2.3e-05 | `Closeness (structural):` 0.002625
  * `Imports (Out-Degree: 6):` Atomics, Darwin, NIOCore, NIOPosix, SystemPackage
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `Tests/NIOPosixTests/AsyncChannelBootstrapTests.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.422)
- **Top Global Matches:** file_cluster_10: 8.422, file_cluster_0: 8.642, file_cluster_16: 9.252
- **Magnitude:** 781.64 | **LOC:** 1849 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 1.142; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (44.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testAsyncChannelNestedProtocolNegotiation` **(Callbacks & Closures)** (Impact: 24.8)
  * `configureNestedProtocolNegotiationHandlers` **(Stateful Encapsulated Methods)** (Impact: 18.1)
  * `testAsyncChannelProtocolNegotiation` **(Callbacks & Closures)** (Impact: 17.1)
  * `testAsyncChannelProtocolNegotiation_whenFails` **(Callbacks & Closures)** (Impact: 15.4)
  * `addTypedApplicationProtocolNegotiationHandler` **(Stateful Encapsulated Methods)** (Impact: 13.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 23 instances
* *Amplified Cascading Flux:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 9
* *Async & Concurrency (weighted view):* 430
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 99`, Structural Keywords (return/def/void/export) `structural_boundaries: 879`, Calls & Signatures With Arguments `args: 193`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 10`, State Mutation `state_mutation: 29`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* Async & Concurrency `concurrency: 315`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Test Assertions `test: 23`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.142
  * `Betweenness (structural):` 9.3e-05 | `Closeness (structural):` 0.001312
  * `Imports (Out-Degree: 10):` NIOConcurrencyHelpers, NIOTLS, XCTest, ucrt
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Sources/NIOCore/EventLoopFuture.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.396)
- **Top Global Matches:** file_cluster_0: 7.396, file_cluster_13: 10.198, file_cluster_16: 10.291
- **Magnitude:** 751.9 | **LOC:** 2193 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **2**; blast radius 3.897; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.3%), Mutation Surface (formerly State Flux) (56.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (43.6%)
- **Documentation Coverage:** 18.3824% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_reduceSuccesses0` **(Many-Argument Workhorses)** (Impact: 31.0)
    * *Intent:* /// Loops through the futures array and attaches callbacks to execute `onValue` on the provided `Eve...
  * `_reduceSuccesses0` **(Many-Argument Workhorses)** (Impact: 24.8)
    * *Intent:* /// Loops through the futures array and attaches callbacks to execute `onValue` on the provided `Eve...
  * `_reduceCompletions0` **(Many-Argument Workhorses)** (Impact: 24.7)
    * *Intent:* /// Loops through the futures array and attaches callbacks to execute `onResult` on the provided `Ev...
  * `and` **(Defensive Guards)** (Impact: 17.6)
    * *Intent:* /// Return a new `EventLoopFuture` that succeeds when this "and" another /// provided `EventLoopFutu...
  * `_reduceCompletions0` **(Stateful Encapsulated Methods)** (Impact: 15.5)
    * *Intent:* /// Loops through the futures array and attaches callbacks to execute `onResult` on the provided `Ev...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 19 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 5
* *Async & Concurrency (weighted view):* 115
* *State Mutation (weighted view):* 78
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 157`, Structural Keywords (return/def/void/export) `structural_boundaries: 259`, Calls & Signatures With Arguments `args: 115`, Function Declarations `func_start: 88`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 40`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 72`, Async & Concurrency `concurrency: 85`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 116`, Documentation Blocks `doc: 785`, Locks & Synchronization `sync_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.897
  * `Betweenness (structural):` 2.8e-05 | `Closeness (structural):` 0.020489
  * `Imports (Out-Degree: 1):` Dispatch, NIOConcurrencyHelpers
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `Sources/NIOFS/Internal/BufferedStream.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 8.383)
- **Top Global Matches:** file_cluster_16: 8.383, file_cluster_15: 8.753, file_cluster_0: 8.875
- **Magnitude:** 750.12 | **LOC:** 1733 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 1.142; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.3%), Guard Balance (formerly Safety Score) (56.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `suspendNext` **(Compute Cores)** (Impact: 23.6)
  * `enqueueProducer` **(Defensive Guards)** (Impact: 19.3)
  * `write` **(Compute Cores)** (Impact: 19.0)
  * `next` **(I/O & Config Routines)** (Impact: 17.9)
  * `suspendNext` **(I/O & Config Routines)** (Impact: 17.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Race Conditions:* 17 instances
* *Amplified Cascading Flux:* 57 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 20
* *Async & Concurrency (weighted view):* 169
* *State Mutation (weighted view):* 198
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 210`, Structural Keywords (return/def/void/export) `structural_boundaries: 279`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 37`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 26`, State Mutation `state_mutation: 84`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Async & Concurrency `concurrency: 84`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 70`, Documentation Blocks `doc: 324`, Locks & Synchronization `sync_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.142
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001312
  * `Imports (Out-Degree: 0):` DequeModule, NIOConcurrencyHelpers
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Sources/_NIOFileSystem/Internal/BufferedStream.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 8.383)
- **Top Global Matches:** file_cluster_16: 8.383, file_cluster_15: 8.753, file_cluster_0: 8.875
- **Magnitude:** 750.12 | **LOC:** 1733 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.617; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.3%), Guard Balance (formerly Safety Score) (56.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `suspendNext` **(Compute Cores)** (Impact: 23.6)
  * `enqueueProducer` **(Defensive Guards)** (Impact: 19.3)
  * `write` **(Compute Cores)** (Impact: 19.0)
  * `next` **(I/O & Config Routines)** (Impact: 17.9)
  * `suspendNext` **(I/O & Config Routines)** (Impact: 17.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Race Conditions:* 17 instances
* *Amplified Cascading Flux:* 57 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 20
* *Async & Concurrency (weighted view):* 169
* *State Mutation (weighted view):* 198
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 210`, Structural Keywords (return/def/void/export) `structural_boundaries: 279`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 37`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 26`, State Mutation `state_mutation: 84`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Async & Concurrency `concurrency: 84`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 70`, Documentation Blocks `doc: 324`, Locks & Synchronization `sync_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.617
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` DequeModule, NIOConcurrencyHelpers
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Tests/NIOCoreTests/AsyncSequences/NIOThrowingAsyncSequenceTests.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.633)
- **Top Global Matches:** file_cluster_10: 6.633, file_cluster_11: 8.416, file_cluster_0: 8.948
- **Magnitude:** 748.04 | **LOC:** 920 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.617; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.2%), Guard Balance (formerly Safety Score) (45.2%)
- **Documentation Coverage:** 97.9167% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testIteratorThrows_whenCancelled` **(Defensive Guards)** (Impact: 4.5)
  * `testSourceDeinited_whenStreaming_andSuspended` **(Callbacks & Closures)** (Impact: 3.9)
  * `testSourceDeinited_whenStreaming_andNotSuspended_andBufferNotEmpty` **(Callbacks & Closures)** (Impact: 3.7)
  * `testSourceDeinited_whenStreaming_andNotSuspended_andBufferEmpty` **(Callbacks & Closures)** (Impact: 3.6)
  * `testYield_whenStreaming_andSuspended_andStopProducing` **(Callbacks & Closures)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 71 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 552
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 375`, Calls & Signatures With Arguments `args: 109`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 69`, Unreferenced Definitions `unreferenced_by_name: 46`
* *Architecture:* Async & Concurrency `concurrency: 197`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 1`, Test Assertions `test: 110`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.617
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` XCTest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Sources/NIOHTTP1/HTTPTypes.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.286)
- **Top Global Matches:** file_cluster_4: 6.286, file_cluster_15: 10.449, file_cluster_16: 10.903
- **Magnitude:** 747.82 | **LOC:** 1536 | **CtrlFlow:** 28.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **1**; blast radius 7.464; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (45.3%)
- **Documentation Coverage:** 38.7097% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init` **(Many-Argument Workhorses)** (Impact: 115.4)
    * *Intent:* /// Initialize a `HTTPResponseStatus` from a given status and reason. /// /// - Parameter statusCode...
  * `init` **(Compute Cores)** (Impact: 56.0)
  * `isKeepAlive` **(Compute Cores)** (Impact: 24.1)
  * `==` **(Callbacks & Closures)** (Impact: 5.9)
  * `subscript` **(Callbacks & Closures)** (Impact: 4.9)
    * *Intent:* /// Retrieves the header values for the given header field in "canonical form": that is, /// splitti...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 108 instances
* *Async & Concurrency (weighted view):* 25
* *State Mutation (weighted view):* 344
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 328`, Structural Keywords (return/def/void/export) `structural_boundaries: 363`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 44`
* *Risk/State:* State Mutation `state_mutation: 128`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 71`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 177`, Locks & Synchronization `sync_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.464
  * `Betweenness (structural):` 0.00051 | `Closeness (structural):` 0.037001
  * `Imports (Out-Degree: 2):` NIOCore
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `Sources/NIOPosix/SelectableEventLoop.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.846)
- **Top Global Matches:** file_cluster_4: 7.846, file_cluster_16: 10.255, file_cluster_0: 10.414
- **Magnitude:** 703.48 | **LOC:** 1289 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 0.84; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (84.4%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (57.6%), Concurrency Surface (formerly Concurrency) (57.1%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processedTick` **(Stateful Encapsulated Methods)** (Impact: 221.0)
    * *Intent:* /// Called after a tick has run /// This function is called after every tick - avoid long-running ta...
  * `_popTasksLocked` **(Many-Argument Workhorses)** (Impact: 36.7)
  * `handleEvent` **(Stateful Encapsulated Methods)** (Impact: 33.3)
    * *Intent:* /// Handle the given `SelectorEventSet` for the `SelectableChannel`.
  * `run` **(I/O & Config Routines)** (Impact: 27.8)
    * *Intent:* /// Start processing I/O and tasks for this `SelectableEventLoop`. This method will continue running...
  * `_popTasksLockedAssertInvariants` **(Many-Argument Workhorses)** (Impact: 21.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 24 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Async & Concurrency (weighted view):* 29
* *State Mutation (weighted view):* 101
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 124`, Structural Keywords (return/def/void/export) `structural_boundaries: 232`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 53`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 37`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 38`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.84
  * `Betweenness (structural):` 8.1e-05 | `Closeness (structural):` 0.004295
  * `Imports (Out-Degree: 8):` Atomics, CNIOPosix, DequeModule, Dispatch, NIOConcurrencyHelpers, NIOCore, ObjectiveC, _NIODataStructures
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Sources/NIOCore/AsyncSequences/NIOAsyncWriter.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.92)
- **Top Global Matches:** file_cluster_4: 6.92, file_cluster_6: 10.87, file_cluster_16: 11.752
- **Magnitude:** 703.38 | **LOC:** 1672 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 1.142; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Mutation Surface (formerly State Flux) (95.3%), Guard Balance (formerly Safety Score) (54.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 47.3684% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_yield` **(Many-Argument Workhorses)** (Impact: 39.5)
  * `_yield` **(Many-Argument Workhorses)** (Impact: 39.4)
  * `setWritability` **(Compute Cores)** (Impact: 32.7)
  * `yield` **(Compute Cores)** (Impact: 32.4)
  * `cancel` **(Compute Cores)** (Impact: 20.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 41 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 7
* *Async & Concurrency (weighted view):* 129
* *State Mutation (weighted view):* 155
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 158`, Structural Keywords (return/def/void/export) `structural_boundaries: 244`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 13`, State Mutation `state_mutation: 73`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 60`, Async & Concurrency `concurrency: 69`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 195`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.142
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.001312
  * `Imports (Out-Degree: 2):` Atomics, DequeModule, NIOConcurrencyHelpers, _NIODataStructures
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Tests/NIOFSIntegrationTests/FileHandleTests.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.448)
- **Top Global Matches:** file_cluster_10: 6.448, file_cluster_11: 8.507, file_cluster_16: 8.705
- **Magnitude:** 703.26 | **LOC:** 1381 | **CtrlFlow:** 2.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.617; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.6%), Guard Balance (formerly Safety Score) (45.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testReadEndOffsetExceedsEOF` **(Compute Cores)** (Impact: 11.5)
  * `testCloseOrDetachMidRead` **(Stateful Encapsulated Methods)** (Impact: 10.5)
  * `testCloseWhileReadingFromFile` **(Defensive Guards)** (Impact: 7.9)
  * `withHandle` **(Many-Argument Workhorses)** (Impact: 7.0)
  * `verifyContentsOfTestData` **(Stateful Encapsulated Methods)** (Impact: 6.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 23 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 452
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 728`, Calls & Signatures With Arguments `args: 154`, Function Declarations `func_start: 71`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 34`, Unreferenced Definitions `unreferenced_by_name: 58`
* *Architecture:* File & Network I/O `io: 2`, Async & Concurrency `concurrency: 337`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Test Assertions `test: 126`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.617
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` NIOCore, NIOFoundationCompat, NIOPosix, XCTest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Tests/NIOCoreTests/AsyncSequences/NIOAsyncSequenceTests.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.874)
- **Top Global Matches:** file_cluster_10: 6.874, file_cluster_11: 8.428, file_cluster_0: 8.535
- **Magnitude:** 673.0 | **LOC:** 771 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 0.88; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.1%), Guard Balance (formerly Safety Score) (46.1%)
- **Documentation Coverage:** 97.8723% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testSourceDeinited_whenStreaming_andSuspended` **(Callbacks & Closures)** (Impact: 3.8)
  * `testSourceDeinited_whenStreaming_andNotSuspended_andBufferNotEmpty` **(Callbacks & Closures)** (Impact: 3.6)
  * `testSourceDeinited_whenStreaming_andNotSuspended_andBufferEmpty` **(Callbacks & Closures)** (Impact: 3.5)
  * `didYield` **(Defensive Guards)** (Impact: 3.2)
  * `didConsume` **(Defensive Guards)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 69 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 496
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 275`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 70`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 40`
* *Architecture:* Async & Concurrency `concurrency: 151`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 1`, Test Assertions `test: 103`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.88
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.001312
  * `Imports (Out-Degree: 1):` XCTest
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Tests/NIOPosixTests/ChannelPipelineTest.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.064)
- **Top Global Matches:** file_cluster_15: 8.064, file_cluster_11: 8.095, file_cluster_10: 8.168
- **Magnitude:** 670.4 | **LOC:** 2863 | **CtrlFlow:** 3.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.617; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.3%), Concurrency Surface (formerly Concurrency) (14.8%), Complexity Load (formerly Cognitive Load) (5.4%)
- **Documentation Coverage:** 99.3902% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testWeDontCallHandlerRemovedTwiceIfAHandlerCompletesRemovalOnlyAfterChannelTeardown` **(I/O & Config Routines)** (Impact: 14.9)
  * `testOutboundNextForInboundOnlyIsCorrect` **(I/O & Config Routines)** (Impact: 12.3)
  * `testRetrieveBufferedBytesFromChannelWithMixedHandlers` **(I/O & Config Routines)** (Impact: 8.9)
  * `testSynchronouslyRetrieveBufferedBytesFromChannelWithMixedHandlers` **(I/O & Config Routines)** (Impact: 8.7)
  * `channelRead` **(Compute Cores)** (Impact: 7.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 134
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 80`, Structural Keywords (return/def/void/export) `structural_boundaries: 952`, Calls & Signatures With Arguments `args: 204`, Function Declarations `func_start: 158`, Class / Struct Declarations `class_start: 74`
* *Risk/State:* State Mutation `state_mutation: 92`, Duplicated Logic `duplicate_logic: 44`, Unreferenced Definitions `unreferenced_by_name: 80`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 56`, Documentation Blocks `doc: 4`, Test Assertions `test: 420`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.617
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` Atomics, CNIOLinux, NIOConcurrencyHelpers, NIOEmbedded, NIOPosix, NIOTestUtils, WinSDK, XCTest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Sources/NIOHTTP1/HTTPDecoder.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.661)
- **Top Global Matches:** file_cluster_4: 5.661, file_cluster_16: 9.397, file_cluster_15: 10.004
- **Magnitude:** 641.88 | **LOC:** 1126 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **1**; blast radius 1.147; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (59.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (35.6%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from` **(Compute Cores)** (Impact: 74.2)
    * *Intent:* /// Create a `HTTPMethod` from a given `http_method` produced by /// `http_parser`. /// /// - Parame...
  * `didReceiveHeadersCompleteNotification` **(Many-Argument Workhorses)** (Impact: 57.2)
  * `didFinishHead` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `httpError` **(Compute Cores)** (Impact: 26.6)
    * *Intent:* /// Create a `HTTPParserError` from an error returned by `http_parser`. /// /// - Parameter fromCHTT...
  * `decodeLast` **(Compute Cores)** (Impact: 23.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 51 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 5
* *Async & Concurrency (weighted view):* 16
* *State Mutation (weighted view):* 196
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 158`, Structural Keywords (return/def/void/export) `structural_boundaries: 263`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 94`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 28`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 80`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.147
  * `Betweenness (structural):` 7e-06 | `Closeness (structural):` 0.005249
  * `Imports (Out-Degree: 2):` NIOCore
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `Tests/NIOPosixTests/CodecTest.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.896)
- **Top Global Matches:** file_cluster_15: 6.896, file_cluster_10: 7.668, file_cluster_11: 7.771
- **Magnitude:** 635.76 | **LOC:** 2102 | **CtrlFlow:** 4.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.617; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (37.3%), Complexity Load (formerly Cognitive Load) (4.4%), Connectivity (formerly Api Exposure) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testWriteObservingByteToMessageDecoderWhereWriteIsReentrantlyCalled` **(Annotated & Test Methods)** (Impact: 11.9)
  * `testDecoderReentranceChannelRead` **(I/O & Config Routines)** (Impact: 11.4)
  * `testDecodeLoopStopsOnChannelInactive` **(I/O & Config Routines)** (Impact: 9.7)
  * `testDecodeLoopStopsOnInboundHalfClosure` **(I/O & Config Routines)** (Impact: 9.7)
  * `decode` **(Type Conversions)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 71
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 75`, Structural Keywords (return/def/void/export) `structural_boundaries: 810`, Calls & Signatures With Arguments `args: 158`, Function Declarations `func_start: 142`, Class / Struct Declarations `class_start: 52`
* *Risk/State:* State Mutation `state_mutation: 49`, Duplicated Logic `duplicate_logic: 20`, Unreferenced Definitions `unreferenced_by_name: 43`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 7`, Test Assertions `test: 478`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.617
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` NIOConcurrencyHelpers, NIOEmbedded, XCTest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Sources/NIOFS/Internal/SystemFileHandle.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.978)
- **Top Global Matches:** file_cluster_10: 7.978, file_cluster_16: 8.274, file_cluster_15: 8.447
- **Magnitude:** 585.9 | **LOC:** 1555 | **CtrlFlow:** 8.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 1.325; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (82.8%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (72.9%), Guard Balance (formerly Safety Score) (51.7%)
- **Documentation Coverage:** 89.6907% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_materialize` **(Many-Argument Workhorses)** (Impact: 55.5)
  * `syncOpenWithMaterialization` **(Many-Argument Workhorses)** (Impact: 36.2)
  * `_materializeLink` **(Many-Argument Workhorses)** (Impact: 27.2)
  * `syncOpen` **(Many-Argument Workhorses)** (Impact: 20.7)
  * `_open` **(Many-Argument Workhorses)** (Impact: 15.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 125
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 286`, Calls & Signatures With Arguments `args: 123`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 51`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 43`, Async & Concurrency `concurrency: 48`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Documentation Blocks `doc: 33`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.325
  * `Betweenness (structural):` 1.9e-05 | `Closeness (structural):` 0.005846
  * `Imports (Out-Degree: 4):` CNIOLinux, Darwin, NIOConcurrencyHelpers, NIOCore, NIOPosix, SystemPackage
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `Sources/NIOPosix/BaseSocketChannel.swift` (SWIFT) | Magnitude: 521.36 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1047), Structural Keywords (return/def/void/export) (structural_boundaries: 285), Branches & Conditionals (branch: 154), Calls & Signatures With Arguments (args: 89)
- `Tests/NIOPosixTests/ControlMessageTests.swift` (SWIFT) | Magnitude: 33.04 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 93), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Test Assertions (test: 16), Variable Declarations (core_var_decl: 13)
- `Tests/NIOHTTP1Tests/HTTPServerUpgraderStateMachineTests.swift` (SWIFT) | Magnitude: 49.32 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 206), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Variable Declarations (core_var_decl: 34), camelCase Names (design_camel_case: 28)
- `Sources/NIOFoundationEssentialsCompat/ByteBuffer-foundation.swift` (SWIFT) | Magnitude: 133.52 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 202), Documentation Blocks (doc: 140), Structural Keywords (return/def/void/export) (structural_boundaries: 82), Bitwise Operations (bitwise_ops: 28)
- `IntegrationTests/tests_04_performance/test_01_resources/shared.swift` (SWIFT) | Magnitude: 74.74 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 171), Structural Keywords (return/def/void/export) (structural_boundaries: 71), Variable Declarations (core_var_decl: 27), Calls & Signatures With Arguments (args: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `Sources/NIOPosix/BaseSocket.swift` (SWIFT) | Magnitude: 95.48 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 234), Structural Keywords (return/def/void/export) (structural_boundaries: 136), Documentation Blocks (doc: 85), Calls & Signatures With Arguments (args: 31)
- `Benchmarks/Benchmarks/NIOPosixBenchmarks/Benchmarks.swift` (SWIFT) | Magnitude: 39.94 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 206), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Calls & Signatures With Arguments (args: 25), Variable Declarations (core_var_decl: 15)
- `Tests/NIOCoreTests/NIOCloseOnErrorHandlerTest.swift` (SWIFT) | Magnitude: 14.2 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Test Assertions (test: 14), Calls & Signatures With Arguments (args: 5)
- `Tests/NIOPosixTests/EventLoopTest.swift` (SWIFT) | Magnitude: 513.02 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2086), Structural Keywords (return/def/void/export) (structural_boundaries: 632), Variable Declarations (core_var_decl: 386), Test Assertions (test: 330)
- `Sources/NIOConcurrencyHelpers/NIOAtomic.swift` (SWIFT) | Magnitude: 138.54 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 179), Public / Exported Surface (api: 114), Variable Declarations (core_var_decl: 106), Global State (globals: 98)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `Sources/NIOConcurrencyHelpers/lock.swift` (SWIFT) | Magnitude: 74.64 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 207), Documentation Blocks (doc: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Locks & Synchronization (sync_locks: 38)
- `Tests/NIOFSFoundationCompatTests/FileSystemFoundationCompatTests.swift` (SWIFT) | Magnitude: 46.38 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Variable Declarations (core_var_decl: 13), Async & Concurrency (concurrency: 8)
- `Tests/NIOEmbeddedTests/AsyncTestingChannelTests.swift` (SWIFT) | Magnitude: 584.94 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 650), Structural Keywords (return/def/void/export) (structural_boundaries: 578), Async & Concurrency (concurrency: 290), Variable Declarations (core_var_decl: 147)
- `Tests/NIOEmbeddedTests/EmbeddedEventLoopTest.swift` (SWIFT) | Magnitude: 160.48 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 389), Variable Declarations (core_var_decl: 92), Structural Keywords (return/def/void/export) (structural_boundaries: 82), Test Assertions (test: 81)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `Sources/NIOPosix/VsockAddress.swift` (SWIFT) | Magnitude: 103.24 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 164), Structural Keywords (return/def/void/export) (structural_boundaries: 121), Documentation Blocks (doc: 79), Public / Exported Surface (api: 40)
- `Sources/NIOFoundationCompat/JSONSerialization+ByteBuffer.swift` (SWIFT) | Magnitude: 3.32 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Documentation Blocks (doc: 6), Imports & Includes (import: 2)
- `Sources/NIOCore/MarkedCircularBuffer.swift` (SWIFT) | Magnitude: 77.64 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 125), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Public / Exported Surface (api: 27), Decorators, Annotations & Attributes (decorators: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `Sources/NIOHTTP1/HTTPHeaderValidator.swift` (SWIFT) | Magnitude: 65.82 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 208), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Branches & Conditionals (branch: 24), Documentation Blocks (doc: 21)
- `Tests/NIOTestUtilsTests/ByteToMessageDecoderVerifierTest.swift` (SWIFT) | Magnitude: 111.12 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 239), Structural Keywords (return/def/void/export) (structural_boundaries: 151), Test Assertions (test: 35), Branches & Conditionals (branch: 33)
- `Tests/NIOPosixTests/ChannelPipelineTest.swift` (SWIFT) | Magnitude: 670.4 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2225), Structural Keywords (return/def/void/export) (structural_boundaries: 952), Variable Declarations (core_var_decl: 521), Test Assertions (test: 420)
- `IntegrationTests/tests_04_performance/test_01_resources/test_udp_1_reqs_1000_conn.swift` (SWIFT) | Magnitude: 6.64 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Variable Declarations (core_var_decl: 2), camelCase Names (design_camel_case: 2)
- `Sources/CNIOWindows/shim.c` (C) | Magnitude: 30.96 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Pointers & Addressing (pointers: 14), Calls & Signatures With Arguments (args: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `Sources/NIOFS/IOStrategy.swift` (SWIFT) | Magnitude: 57.78 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Documentation Blocks (doc: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Branches & Conditionals (branch: 14)
- `Sources/_NIOFileSystem/IOStrategy.swift` (SWIFT) | Magnitude: 57.78 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Documentation Blocks (doc: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Branches & Conditionals (branch: 14)
- `Sources/_NIODataStructures/Heap.swift` (SWIFT) | Magnitude: 147.18 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 202), Structural Keywords (return/def/void/export) (structural_boundaries: 67), Decorators, Annotations & Attributes (decorators: 35), Variable Declarations (core_var_decl: 28)
- `dev/stackdiff/Sources/stackdiff/Stackdiff+Merge.swift` (SWIFT) | Magnitude: 238.1 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 365), Structural Keywords (return/def/void/export) (structural_boundaries: 72), Branches & Conditionals (branch: 49), Print / Console Output (debug_prints: 42)
- `Sources/_NIOFileSystem/BufferedReader.swift` (SWIFT) | Magnitude: 94.5 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 112), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Documentation Blocks (doc: 48), Variable Declarations (core_var_decl: 28)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `IntegrationTests/tests_04_performance/test_01_resources/test_1_reqs_1000_conn.swift` (SWIFT) | Magnitude: 6.62 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Variable Declarations (core_var_decl: 2), camelCase Names (design_camel_case: 2)
- `.github/workflows/cmake_tests.yml` (YAML) | Magnitude: 23.62 | Delta: **0.142** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Calls & Signatures With Arguments (args: 8), File & Network I/O (io: 8), Documentation Blocks (doc: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `scripts/generate_matrix.sh` (SHELL) | Magnitude: 23.59 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 170), Space Indentation (indent_spaces: 146), Variable Declarations (core_var_decl: 104), snake_case Names (design_snake_case: 98)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `dev/stackdiff/Sources/Stacks/Similarity.swift` (SWIFT) | Magnitude: 35.78 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Branches & Conditionals (branch: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Documentation Blocks (doc: 6)
- `Sources/NIOPosix/PosixSingletons+ConcurrencyTakeOver.swift` (SWIFT) | Magnitude: 14.98 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Documentation Blocks (doc: 14), Variable Declarations (core_var_decl: 7)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `Sources/NIOCore/ByteBuffer-multi-int.swift` -> **Ishaan Samantray** (100.0% isolated ownership) | Magnitude: 1575.72
- `Sources/NIOFS/FileSystemError+Syscall.swift` -> **Ishaan Samantray** (100.0% isolated ownership) | Magnitude: 1220.32
- `Sources/NIOCore/ChannelPipeline.swift` -> **Ishaan Samantray** (100.0% isolated ownership) | Magnitude: 976.06
- `Sources/NIOFS/FileSystem.swift` -> **Ishaan Samantray** (100.0% isolated ownership) | Magnitude: 798.8
- `Sources/NIOCore/EventLoopFuture.swift` -> **Ishaan Samantray** (100.0% isolated ownership) | Magnitude: 751.9

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `Sources/NIOPosix/DatagramVectorReadManager.swift` -> **Severity: 0.126** (Bridge: 0.0013 * Flux: 99.8885%)
- `Sources/NIOPosix/ControlMessage.swift` -> **Severity: 0.106** (Bridge: 0.0011 * Flux: 99.3179%)
- `Sources/NIOCore/Utilities.swift` -> **Severity: 0.093** (Bridge: 0.0009 * Flux: 98.3629%)
- `Sources/NIOCore/ByteBuffer-core.swift` -> **Severity: 0.08** (Bridge: 0.0013 * Flux: 59.7232%)
- `Sources/NIOPosix/Bootstrap.swift` -> **Severity: 0.06** (Bridge: 0.0016 * Flux: 37.1128%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `Sources/NIOCore/IO.swift` -> **Severity: 4.705** (Embedded: 0.0868 * Error Risk: 54.2097%)
- `Sources/NIOPosix/ControlMessage.swift` -> **Severity: 4.386** (Embedded: 0.0817 * Error Risk: 53.7011%)
- `Sources/NIOCore/SocketAddresses.swift` -> **Severity: 3.855** (Embedded: 0.072 * Error Risk: 53.5361%)
- `Sources/NIOCore/AddressedEnvelope.swift` -> **Severity: 3.83** (Embedded: 0.0751 * Error Risk: 50.9999%)
- `Sources/NIOPosix/BSDSocketAPIPosix.swift` -> **Severity: 3.696** (Embedded: 0.0739 * Error Risk: 50.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `Sources/NIOCore/Utilities.swift` -> **Severity: 3205.912** (Blast Radius: 58.775 * Doc Risk: 54.5455%)
- `Sources/NIOCore/IO.swift` -> **Severity: 3072.998** (Blast Radius: 52.68 * Doc Risk: 58.3333%)
- `Sources/NIOCore/SystemCallHelpers.swift` -> **Severity: 2792.7** (Blast Radius: 27.927 * Doc Risk: 100.0%)
- `Sources/NIOPosix/ControlMessage.swift` -> **Severity: 2066.185** (Blast Radius: 38.741 * Doc Risk: 53.3333%)
- `Sources/NIOPosix/BSDSocketAPIPosix.swift` -> **Severity: 1660.5** (Blast Radius: 16.605 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 595 literal sites + 44 sites through wrappers = 639
- **`panics_and_aborts`:** 1189 literal sites + 16 sites through wrappers = 1205

- `_debugPrint` (function, debug_prints, primitive): 23 call sites in 1 files -- `Sources/NIOPosix/LinuxUring.swift`
- `_debugPrint` (function, debug_prints, primitive): 18 call sites in 1 files -- `Sources/NIOPosix/SelectorUring.swift`
- `XCTSkipIfUserHasNotEnoughRightsForRawSocketAPI` (function, panics_and_aborts, primitive): 5 call sites in 2 files -- `Tests/NIOPosixTests/RawSocketBootstrapTests.swift`
- `doAThrow` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `Tests/NIOCoreTests/ByteBufferTest.swift`
- `_debugPrintCQE` (function, debug_prints, primitive): 3 call sites in 1 files -- `Sources/NIOPosix/LinuxUring.swift`
- `make` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `Tests/NIOEmbeddedTests/AsyncTestingEventLoopTests.swift`
- `make` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `Tests/NIOEmbeddedTests/EmbeddedEventLoopTest.swift`
- `CNIOWindows_recvmmsg` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `Sources/CNIOWindows/shim.c`
- `bufferPendingWrite` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `Sources/NIOPosix/BaseSocketChannel.swift`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 41324 call pairs -- scoped 18.3%, unique 4.9%, ambiguous 52.1%, external 24.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| swift | 40190 | 18.1% | 4.6% | 53.5% | 23.8% |
| shell | 796 | 31.7% | 21.1% | 0.8% | 46.5% |
| c | 238 | 11.3% | 7.6% | 4.6% | 76.5% |
| ruby | 60 | 20.0% | 0.0% | 0.0% | 80.0% |
| python | 37 | 29.7% | 0.0% | 0.0% | 70.3% |
| powershell | 3 | 33.3% | 0.0% | 0.0% | 66.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 590 source files by call graph, 14 headers by include count, 159 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `Sources/NIOCore/ChannelPipeline.swift` | 81 (+2 possible) | 333 | 436 |
| `Sources/NIOCore/EventLoop.swift` | 67 (+20 possible) | 279 | 301 |
| `Sources/NIOCore/TypeAssistedChannelHandler.swift` | 67 | 186 | 31 |
| `Sources/NIOCore/ByteBuffer-aux.swift` | 63 (+11 possible) | 290 | 308 |
| `Sources/NIOCore/EventLoopFuture.swift` | 60 (+8 possible) | 175 | 278 |

| Header | Files that include it |
|---|---|
| `IntegrationTests/allocation-counter-tests-framework/template/AtomicCounter/Sources/AtomicCounter/include/atomic-counter.h` | 4 |
| `IntegrationTests/allocation-counter-tests-framework/template/HookedFunctionsDoHook/Sources/HookedFunctions/include/hooked-functions.h` | 3 |
| `Sources/CNIOAtomics/include/CNIOAtomics.h` | 2 |
| `Sources/CNIOAtomics/src/cpp_magic.h` | 2 |
| `Sources/CNIOLinux/include/CNIOLinux.h` | 2 |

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
