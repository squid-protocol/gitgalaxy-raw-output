# ARCHITECTURAL_BRIEF: giraffe
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/giraffe-fsharp/Giraffe.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 74 analyzed artifact(s), 10249 LOC.
- **Load-bearing artifact:** `src/Giraffe/Core.fs` -- 9 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `tests/Giraffe.Tests/Helpers.fs` -- pulls in 17 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `tests/Giraffe.Tests/RoutingTests.fs` at magnitude 452.64 (structural weight, not risk).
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
| Total Artifacts | 93 |
| Analyzed Artifacts (Scanned) | 74 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 19 |
| Total LOC | 10249 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 79.6% |
| Dominant Lang | FSHARP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5609 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1391 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.3214 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 5 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| FSHARP | 49 | 10064 | 66.2% |
| MARKDOWN | 15 | 0 | 20.3% |
| YAML | 4 | 168 | 5.4% |
| JSON | 2 | 8 | 2.7% |
| PLAINTEXT | 2 | 0 | 2.7% |
| XML | 1 | 0 | 1.4% |
| HTML | 1 | 9 | 1.4% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 68 |
| utf-8 | bom | 6 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 34%, Parameter Forwarders Files 22%, Callbacks & Closures Files 12%, Declarative / Non-Code 8%, Large Core Modules (3) 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 57 | 77.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 17 | 23.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 19*

**Composition by Extension & Reason:**
- `.fsproj`: 6x Excluded (Unsupported Extension: '.fsproj'), 1x Unsupported Format (.fsproj)
- `no_extension`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 2x Excluded (ignored directory: .vscode), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.targets`: 2x Excluded (Unsupported Extension: '.targets')
- `.png`: 2x Excluded (Explicitly Denied Extension: '.png')
- `.slnx`: 1x Excluded (Unsupported Extension: '.slnx')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 49.4 | 11.4 | 6.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 63.3 | 21.1 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 26.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 6.5 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 25.9 | 3.1 | 2.3 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 39.4 | 24.4 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 99.9 | 8.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 49.4 | 50.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 94 | 18 | 5 | `tests/Giraffe.Tests/RoutingTests.fs` |
| cleanup | 38 | 10 | 2 | `samples/NewtonsoftJson/Program.fs` |
| guards | 351 | 31 | 18 | `tests/Giraffe.Tests/RoutingTests.fs` |
| danger | 39 | 9 | 2 | `src/Giraffe/FormatExpressions.fs` |
| concurrency | 354 | 35 | 15 | `tests/Giraffe.Tests/RoutingTests.fs` |
| connectivity | 1079 | 48 | 41 | `tests/Giraffe.Tests/RoutingTests.fs` |
| io | 28 | 14 | 2 | `tests/Giraffe.Tests/ModelBindingTests.fs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 91 | 16 | 3 | `tests/Giraffe.Tests/PreconditionalTests.fs` |
| serialization | 19 | 4 | 0 | `src/Giraffe/Json.fs` |
| regex | 13 | 3 | 0 | `src/Giraffe/ModelParser.fs` |
| events | 20 | 9 | 1 | `tests/Giraffe.Tests/SecurityTests.fs` |
| tests | 727 | 19 | 45 | `tests/Giraffe.Tests/RoutingTests.fs` |
| docs | 1367 | 29 | 58 | `src/Giraffe/Core.fs` |
| debt | 93 | 15 | 2 | `tests/Giraffe.Tests/EndpointRoutingTests.fs` |
| mutation | 2473 | 49 | 76 | `tests/Giraffe.Tests/ModelBindingTests.fs` |
| dead_code | 160 | 25 | 5 | `tests/Giraffe.Tests/Helpers.fs` |
| credential | 7 | 2 | 0 | `tests/Giraffe.Tests/ModelBindingTests.fs` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 4 | 4 | 0 | `src/Giraffe/Core.fs` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/Giraffe.Tests/ModelBindingTests.fs` (Hits: 6)
- `samples/RateLimiting/rate-limiting-test.fsx` (Hits: 3)
- `src/Giraffe/HttpContextExtensions.fs` (Hits: 3)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Core.fs** (`src/Giraffe/Core.fs`) — 9 inbound connections
2. **FormatExpressions.fs** (`src/Giraffe/FormatExpressions.fs`) — 2 inbound connections
3. **Helpers.fs** (`src/Giraffe/Helpers.fs`) — 2 inbound connections
4. **Streaming.fs** (`src/Giraffe/Streaming.fs`) — 2 inbound connections
5. **publish.yml** (`.github/workflows/publish.yml`) — 1 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **Helpers.fs** (`tests/Giraffe.Tests/Helpers.fs`) — 17 outbound dependencies
2. **JsonTests.fs** (`tests/Giraffe.Tests/JsonTests.fs`) — 14 outbound dependencies
3. **XmlTests.fs** (`tests/Giraffe.Tests/XmlTests.fs`) — 14 outbound dependencies
4. **Program.fs** (`samples/NewtonsoftJson/Program.fs`) — 12 outbound dependencies
5. **EndpointRouting.fs** (`src/Giraffe/EndpointRouting.fs`) — 12 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `parseValue` **(Many-Argument Workhorses)** (@ `src/Giraffe/ModelParser.fs`) -> Impact: **89.2** | LOC: 105
  * *Intent:* /// Returns either a successfully parsed object `'T` or a `string` error message containing the parsing error.
- `validateFormat` **(Compute Cores)** (@ `src/Giraffe/FormatExpressions.fs`) -> Impact: **49.7** | LOC: 118
  * *Intent:* /// Validates if a given format string can be matched with a given tuple. /// /// **Parameters** /// /// `format`: The format string which shall be us...
- `parseModel` **(Defensive Guards)** (@ `src/Giraffe/ModelParser.fs`) -> Impact: **34.3** | LOC: 64
- `ValidateIfNoneMatch` **(Stateful Encapsulated Methods)** (@ `src/Giraffe/Preconditional.fs`) -> Impact: **23.3** | LOC: 15
- `ValidatePreconditions` **(Compute Cores)** (@ `src/Giraffe/Preconditional.fs`) -> Impact: **23.3** | LOC: 41
  * *Intent:* /// <param name="eTag">Optional ETag. You can use the static EntityTagHeaderValue.FromString helper method to generate a valid <see cref="EntityTagHea...
- `getConstraint` **(Stateful Encapsulated Methods)** (@ `src/Giraffe/EndpointRouting.fs`) -> Impact: **22.6** | LOC: 13
- `convert` **(Compute Cores)** (@ `src/Giraffe/EndpointRouting.fs`) -> Impact: **22.4** | LOC: 33
- `convertToRegexPatternAndFormatChars` **(Stateful Encapsulated Methods)** (@ `src/Giraffe/FormatExpressions.fs`) -> Impact: **22.1** | LOC: 26
- `tryGetParser` **(Stateful Encapsulated Methods)** (@ `src/Giraffe/EndpointRouting.fs`) -> Impact: **20.7** | LOC: 19
- `applyHttpVerbsToEndpoints` **(Stateful Encapsulated Methods)** (@ `src/Giraffe/EndpointRouting.fs`) -> Impact: **20.3** | LOC: 24

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `tests/Giraffe.Tests` | 20 | 2129.96 | 15.51% | 0.0% |
| `src/Giraffe` | 22 | 1679.94 | 11.0% | 57.34% |
| `__monolith__` | 10 | 159.68 | 0.0% | 0.0% |
| `samples/NewtonsoftJson` | 1 | 36.7 | 9.97% | 96.71% |
| `.github/workflows` | 3 | 36.56 | 8.87% | 0.0% |
| `samples/RateLimiting` | 3 | 35.1 | 10.62% | 12.58% |
| `samples/GlobalRateLimiting` | 3 | 30.42 | 3.57% | 12.58% |
| `samples/ResponseCachingApp` | 3 | 30.3 | 5.37% | 10.96% |
| `tests/Giraffe.Tests/TestFiles` | 3 | 16.68 | 0.0% | 0.0% |
| `.github` | 2 | 16.2 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/Giraffe/HttpStatusCodeHandlers.fs` -> **100.0%** Exposure
- `src/Giraffe/Helpers.fs` -> **99.9999%** Exposure
- `src/Giraffe/Auth.fs` -> **99.9818%** Exposure
- `src/Giraffe/Core.fs` -> **99.947%** Exposure
- `src/Giraffe/ShortGuid.fs` -> **99.593%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/Giraffe/ResponseCaching.fs` -> **99.9254%** Exposure
- `src/Giraffe/Negotiation.fs` -> **92.6321%** Exposure
- `src/Giraffe/FormatExpressions.fs` -> **84.7826%** Exposure
- `samples/RateLimiting/Program.fs` -> **83.2018%** Exposure
- `samples/GlobalRateLimiting/Program.fs` -> **31.0026%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/Giraffe.Tests/Helpers.fs` -> **32** Orphaned Functions | **0** Duplicates
- `tests/Giraffe.Tests/EndpointRoutingTests.fs` -> **0** Orphaned Functions | **26** Duplicates
- `src/Giraffe/Core.fs` -> **24** Orphaned Functions | **0** Duplicates
- `src/Giraffe/HttpStatusCodeHandlers.fs` -> **21** Orphaned Functions | **0** Duplicates
- `src/Giraffe/HttpContextExtensions.fs` -> **20** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `340` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `tests/Giraffe.Tests/RoutingTests.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.166)
- **Top Global Matches:** file_cluster_10: 6.166, file_cluster_13: 6.56, file_cluster_2: 6.59
- **Magnitude:** 452.64 | **LOC:** 1449 | **CtrlFlow:** 12.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 10.85; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.4%), Complexity Load (formerly Cognitive Load) (40.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 46 instances
* *Amplified Cascading Flux:* 44 instances
* *Async & Concurrency (weighted view):* 278
* *State Mutation (weighted view):* 136
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 145`, Structural Keywords (return/def/void/export) `structural_boundaries: 313`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 48`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 48`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Test Assertions `test: 101`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 10.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Giraffe, Microsoft.AspNetCore.Http, NSubstitute, System, System.Collections.Generic, System.IO, Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/Giraffe/EndpointRouting.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 9.548)
- **Top Global Matches:** file_cluster_0: 9.548, file_cluster_16: 9.557, file_cluster_9: 9.747
- **Magnitude:** 291.06 | **LOC:** 434 | **CtrlFlow:** 33.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 10.85; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.6%), Connectivity (formerly Api Exposure) (25.9%), Complexity Load (formerly Cognitive Load) (17.5%)
- **Documentation Coverage:** 93.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getConstraint` **(Stateful Encapsulated Methods)** (Impact: 22.6)
  * `convert` **(Compute Cores)** (Impact: 22.4)
  * `tryGetParser` **(Stateful Encapsulated Methods)** (Impact: 20.7)
  * `applyHttpVerbsToEndpoints` **(Stateful Encapsulated Methods)** (Impact: 20.3)
  * `convertToRouteTemplate` **(Compute Cores)** (Impact: 18.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 113`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`
* *Architecture:* Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 10.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` FSharp.Core, Giraffe, Microsoft.AspNetCore.Builder, Microsoft.AspNetCore.Http, Microsoft.AspNetCore.Routing, Microsoft.Extensions.Primitives, Microsoft.FSharp.Reflection, System...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/Giraffe.Tests/SecurityTests.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.392)
- **Top Global Matches:** file_cluster_10: 6.392, file_cluster_13: 6.609, file_cluster_2: 6.776
- **Magnitude:** 278.98 | **LOC:** 656 | **CtrlFlow:** 12.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 10.85; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (48.9%), Guard Balance (formerly Safety Score) (45.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 33 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 201
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 181`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 46`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 36`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Test Assertions `test: 66`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 10.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Giraffe, Microsoft.AspNetCore.Antiforgery, Microsoft.AspNetCore.Http, Microsoft.Extensions.Logging, NSubstitute, System, System.Collections.Generic, System.IO...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/Giraffe.Tests/ModelBindingTests.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.817)
- **Top Global Matches:** file_cluster_15: 6.817, file_cluster_10: 7.685, file_cluster_12: 7.733
- **Magnitude:** 229.8 | **LOC:** 1543 | **CtrlFlow:** 7.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 10.85; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.9%), Complexity Load (formerly Cognitive Load) (17.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ToString` **(Callbacks & Closures)** (Impact: 6.0)
  * `formatNicknames` **(Defensive Guards)** (Impact: 5.7)
  * `testRoute` **(Type Conversions)** (Impact: 2.8)
  * `testRoute` **(Type Conversions)** (Impact: 2.8)
  * `queryHandlerWithSome` **(Parameter Forwarders)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 115
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 89`, Structural Keywords (return/def/void/export) `structural_boundaries: 381`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 32`, Duplicated Logic `duplicate_logic: 16`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 45`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Test Assertions `test: 92`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 10.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Giraffe, Microsoft.AspNetCore.Http, Microsoft.Extensions.Primitives, NSubstitute, System, System.Collections.Generic, System.Globalization, System.IO...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/Giraffe.Tests/HttpHandlerTests.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.014)
- **Top Global Matches:** file_cluster_15: 7.014, file_cluster_13: 7.42, file_cluster_11: 7.553
- **Magnitude:** 227.4 | **LOC:** 1215 | **CtrlFlow:** 8.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 10.85; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.6%), Complexity Load (formerly Cognitive Load) (14.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runNegotiationTest` **(Defensive Guards)** (Impact: 8.4)
  * `testChecks` **(Parameter Forwarders)** (Impact: 3.3)
  * `testChecks` **(Parameter Forwarders)** (Impact: 3.3)
  * `testChecks` **(Parameter Forwarders)** (Impact: 3.3)
  * `getNegotiationTestHttpContext` **(I/O & Config Routines)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 17 instances
* *Amplified Cascading Flux:* 10 instances
* *Async & Concurrency (weighted view):* 110
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 81`, Structural Keywords (return/def/void/export) `structural_boundaries: 298`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 30`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 25`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 2`, Test Assertions `test: 93`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 10.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Giraffe, Giraffe.ViewEngine, Microsoft.AspNetCore.Http, Microsoft.Extensions.Primitives, NSubstitute, System, System.Collections.Generic, System.IO...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/Giraffe.Tests/HttpContextExtensionsTests.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.245)
- **Top Global Matches:** file_cluster_10: 7.245, file_cluster_13: 7.791, file_cluster_2: 8.527
- **Magnitude:** 208.72 | **LOC:** 449 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 10.85; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.4%), Guard Balance (formerly Safety Score) (43.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Dispose` **(State Mutators)** (Impact: 1.6)
  * `Dispose` **(State Mutators)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 26 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 162
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 138`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 20`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 32`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Test Assertions `test: 46`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 10.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Giraffe, Giraffe.ViewEngine, Microsoft.AspNetCore.Http, Microsoft.Extensions.Primitives, NSubstitute, System, System.IO, System.Text...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/Giraffe/ModelParser.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.822)
- **Top Global Matches:** file_cluster_6: 8.822, file_cluster_4: 10.099, file_cluster_15: 17.0
- **Magnitude:** 192.12 | **LOC:** 359 | **CtrlFlow:** 36.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 10.85; role: Isolated/Orphan
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.0%), Complexity Load (formerly Cognitive Load) (39.7%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseValue` **(Many-Argument Workhorses)** (Impact: 89.2)
    * *Intent:* /// Returns either a successfully parsed object `'T` or a `string` error message containing the pars...
  * `parseModel` **(Defensive Guards)** (Impact: 34.3)
  * `getValueForComplexType` **(Callbacks & Closures)** (Impact: 16.4)
  * `getValueForArrayOfGenericType` **(Callbacks & Closures)** (Impact: 14.8)
  * `parse` **(Generic / Templated Code)** (Impact: 7.3)
    * *Intent:* /// <summary> /// Create an instance of type 'T from a given set of data. /// </summary> /// <param ...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 98`, Structural Keywords (return/def/void/export) `structural_boundaries: 107`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 20`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 10.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Microsoft.Extensions.Primitives, Microsoft.FSharp.Reflection, System, System.Collections.Generic, System.ComponentModel, System.Globalization, System.Reflection, System.Text.RegularExpressions
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/Giraffe/FormatExpressions.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.934)
- **Top Global Matches:** file_cluster_4: 6.934, file_cluster_6: 11.08, file_cluster_9: 11.345
- **Magnitude:** 190.18 | **LOC:** 297 | **CtrlFlow:** 26.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 24.683; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (84.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 32.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validateFormat` **(Compute Cores)** (Impact: 49.7)
    * *Intent:* /// Validates if a given format string can be matched with a given tuple. /// /// **Parameters** ///...
  * `convertToRegexPatternAndFormatChars` **(Stateful Encapsulated Methods)** (Impact: 22.1)
  * `tryMatchInput` **(Many-Argument Workhorses)** (Impact: 17.9)
    * *Intent:* /// <summary> /// Tries to parse an input string based on a given format string and return a tuple o...
  * `formatRegex` **(Compute Cores)** (Impact: 10.7)
  * `check` **(Compute Cores)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 30`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 24.683
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.027397
  * `Imports (Out-Degree: 0):` FSharp.Core, Microsoft.FSharp.Reflection, System, System.Text.RegularExpressions
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/Giraffe/HttpContextExtensions.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.395)
- **Top Global Matches:** file_cluster_0: 7.395, file_cluster_13: 9.834, file_cluster_15: 9.886
- **Magnitude:** 175.74 | **LOC:** 541 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 10.85; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.5%), Concurrency Surface (formerly Concurrency) (75.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BindModelAsync` **(Generic / Templated Code)** (Impact: 18.6)
    * *Intent:* /// <summary> /// Parses the request body into an object of type 'T based on the request's Content-T...
  * `WriteBytesAsync` **(Compute Cores)** (Impact: 14.8)
    * *Intent:* /// <summary> /// Writes a byte array to the body of the HTTP response and sets the HTTP Content-Len...
  * `GetFormValue` **(Defensive Guards)** (Impact: 12.5)
    * *Intent:* /// <summary> /// Retrieves the <see cref="System.String"/> value of a form parameter from the reque...
  * `WriteHtmlFileAsync` **(Compute Cores)** (Impact: 7.6)
    * *Intent:* /// <summary> /// Reads a HTML file from disk and writes its contents to the body of the HTTP respon...
  * `TryGetRequestHeader` **(Defensive Guards)** (Impact: 7.1)
    * *Intent:* /// <summary> /// Tries to get the <see cref="System.String"/> value of a HTTP header from the reque...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 225`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 10.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Giraffe.ViewEngine, Microsoft.AspNetCore.Hosting, Microsoft.AspNetCore.Http, Microsoft.AspNetCore.Http.Extensions, Microsoft.Extensions.Logging, Microsoft.Extensions.Primitives, Microsoft.Net.Http.Headers, System...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/Giraffe/Core.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.18)
- **Top Global Matches:** file_cluster_0: 8.18, file_cluster_10: 9.47, file_cluster_15: 10.902
- **Magnitude:** 149.38 | **LOC:** 611 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **8**; blast radius 80.019; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.9%), Concurrency Surface (formerly Concurrency) (95.9%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `isValidRedirectUrl` **(Compute Cores)** (Impact: 12.8)
    * *Intent:* /// <summary> /// Validates if a redirect URL is safe (prevents open redirect vulnerabilities). /// ...
  * `chooseHttpFunc` **(Stateful Encapsulated Methods)** (Impact: 10.5)
    * *Intent:* /// <summary> /// Iterates through a list of `HttpFunc` functions and returns the result of the firs...
  * `handleContext` **(Defensive Guards)** (Impact: 10.4)
    * *Intent:* // --------------------------- // Convenience Handlers // --------------------------- /// <summary> ...
  * `tryBindForm` **(Generic / Templated Code)** (Impact: 8.0)
    * *Intent:* /// <summary> /// Tries to parse a HTTP form payload into an instance of type 'T. /// </summary> ///...
  * `tryBindQuery` **(Generic / Templated Code)** (Impact: 7.8)
    * *Intent:* /// <summary> /// Tries to parse a query string into an instance of type `'T`. /// </summary> /// <p...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Async & Concurrency (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 287`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 80.019
  * `Betweenness (structural):` 0.001712 | `Closeness (structural):` 0.123288
  * `Imports (Out-Degree: 1):` Giraffe.ViewEngine, Microsoft.AspNetCore.Http, Microsoft.Extensions.Logging, Microsoft.Net.Http.Headers, System, System.Globalization, System.Text, System.Threading.Tasks
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/Giraffe/Preconditional.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 9.273)
- **Top Global Matches:** file_cluster_9: 9.273, file_cluster_16: 9.445, file_cluster_15: 10.088
- **Magnitude:** 135.48 | **LOC:** 218 | **CtrlFlow:** 44.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 10.85; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (27.9%), Concurrency Surface (formerly Concurrency) (18.5%), Complexity Load (formerly Cognitive Load) (12.1%)
- **Documentation Coverage:** 58.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ValidateIfNoneMatch` **(Stateful Encapsulated Methods)** (Impact: 23.3)
  * `ValidatePreconditions` **(Compute Cores)** (Impact: 23.3)
    * *Intent:* /// <param name="eTag">Optional ETag. You can use the static EntityTagHeaderValue.FromString helper ...
  * `ValidateIfModifiedSince` **(Stateful Encapsulated Methods)** (Impact: 18.1)
  * `ValidateIfMatch` **(Stateful Encapsulated Methods)** (Impact: 17.9)
  * `bind` **(Compute Cores)** (Impact: 14.7)
    * *Intent:* // Helper bind functions to chain validation functions
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 58`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 10.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Microsoft.AspNetCore.Http, Microsoft.AspNetCore.Http.Headers, Microsoft.Extensions.Primitives, Microsoft.Net.Http.Headers, System, System.Linq, System.Runtime.CompilerServices
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/Giraffe.Tests/RequestLimitationTests.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.815)
- **Top Global Matches:** file_cluster_13: 7.815, file_cluster_15: 7.949, file_cluster_16: 8.025
- **Magnitude:** 130.56 | **LOC:** 524 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 10.85; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.8%), Complexity Load (formerly Cognitive Load) (31.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `customInvalidHeaderValueHandler` **(Encapsulated Accessors)** (Impact: 1.8)
  * `customHeaderNotFoundHandler` **(Encapsulated Accessors)** (Impact: 1.8)
  * `getCustomOptionalErrorHandler` **(Parameter Forwarders)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 85
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 123`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 15`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Test Assertions `test: 45`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 10.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Giraffe, Microsoft.AspNetCore.Http, NSubstitute, System.IO, System.Text, Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/Giraffe.Tests/RoutingTests.Props.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.549)
- **Top Global Matches:** file_cluster_10: 6.549, file_cluster_13: 8.197, file_cluster_2: 8.994
- **Magnitude:** 125.82 | **LOC:** 323 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 10.85; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.9%), Complexity Load (formerly Cognitive Load) (43.6%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `toggleCase` **(Callbacks & Closures)** (Impact: 5.8)
    * *Intent:* /// Re-cases every character of `s` according to `flags`, cycling through /// `flags` when it is sho...
  * `Float` **(Callbacks & Closures)** (Impact: 2.2)
  * `String` **(Callbacks & Closures)** (Impact: 1.4)
  * `ShortGuid` **(State Mutators)** (Impact: 1.2)
  * `ShortId` **(State Mutators)** (Impact: 1.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 10 instances
* *Async & Concurrency (weighted view):* 72
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* State Mutation `state_mutation: 12`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 3`, Test Assertions `test: 24`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 10.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` FsCheck.FSharp, FsCheck.Xunit, Giraffe, Giraffe.Tests, Microsoft.AspNetCore.Http, NSubstitute, System, System.IO...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/Giraffe/Routing.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.379)
- **Top Global Matches:** file_cluster_0: 8.379, file_cluster_10: 8.792, file_cluster_15: 10.015
- **Magnitude:** 124.14 | **LOC:** 399 | **CtrlFlow:** 26.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 10.85; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (16.5%), Complexity Load (formerly Cognitive Load) (6.6%)
- **Documentation Coverage:** 15.7895% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `routeBind` **(Defensive Guards)** (Impact: 15.0)
    * *Intent:* /// <summary> /// Filters an incoming HTTP request based on the request path (case insensitive). ///...
  * `routeWithPartialPath` **(Defensive Guards)** (Impact: 12.9)
  * `subRoutef` **(Callbacks & Closures)** (Impact: 10.0)
    * *Intent:* /// /// %b: bool /// %c: char /// %s: string /// %i: int /// %d: int64 /// %f: float/double /// %O: ...
  * `routexp` **(Callbacks & Closures)** (Impact: 7.5)
    * *Intent:* /// <summary> /// Filters an incoming HTTP request based on the request path using Regex (case sensi...
  * `routex` **(Callbacks & Closures)** (Impact: 6.2)
    * *Intent:* /// <summary> /// Filters an incoming HTTP request based on the request path using Regex (case sensi...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 165`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 10.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Giraffe.FormatExpressions, Microsoft.AspNetCore.Http, Microsoft.Extensions.Primitives, System, System.Collections.Generic, System.Text.RegularExpressions
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/Giraffe.Tests/Helpers.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.025)
- **Top Global Matches:** file_cluster_15: 7.025, file_cluster_10: 7.199, file_cluster_11: 8.159
- **Magnitude:** 95.76 | **LOC:** 240 | **CtrlFlow:** 8.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **17**; blast radius 20.072; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.1%), Concurrency Surface (formerly Concurrency) (23.3%), Complexity Load (formerly Cognitive Load) (7.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `containsHeader` **(Compute Cores)** (Impact: 8.3)
  * `containsContentHeader` **(Compute Cores)** (Impact: 8.3)
  * `printBytes` **(Callbacks & Closures)** (Impact: 6.1)
  * `makeRequest` **(Many-Argument Workhorses)** (Impact: 5.2)
  * `normalize` **(Callbacks & Closures)** (Impact: 4.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 17`
* *Defense:* Test Assertions `test: 17`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 20.072
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.013699
  * `Imports (Out-Degree: 0):` Giraffe, Microsoft.AspNetCore.Builder, Microsoft.AspNetCore.Hosting, Microsoft.AspNetCore.Http, Microsoft.AspNetCore.TestHost, Microsoft.Extensions.DependencyInjection, Microsoft.Extensions.Hosting, NSubstitute...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `DOCUMENTATION.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 85.48 | **LOC:** 4274 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 10.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/Giraffe/Streaming.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.937)
- **Top Global Matches:** file_cluster_4: 7.937, file_cluster_6: 9.523, file_cluster_9: 13.641
- **Magnitude:** 81.14 | **LOC:** 323 | **CtrlFlow:** 22.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 20.072; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (29.0%), Debt Markers (formerly Tech Debt) (18.9%), Complexity Load (formerly Cognitive Load) (6.5%)
- **Documentation Coverage:** 22.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `WriteStreamAsync` **(I/O & Config Routines)** (Impact: 18.1)
    * *Intent:* /// <summary> /// Streams data to the client. /// /// The handler will respect any valid HTTP pre-co...
  * `validateRanges` **(Compute Cores)** (Impact: 17.5)
    * *Intent:* /// <summary> /// Validates if the provided set of ranges can be satisfied with the given contentLen...
  * `isIfRangeValid` **(Defensive Guards)** (Impact: 10.9)
    * *Intent:* /// <summary> /// Parses and validates the If-Range HTTP header /// </summary> /// <param name="requ...
  * `WriteStreamToBodyAsync` **(I/O & Config Routines)** (Impact: 8.6)
  * `parseRange` **(Compute Cores)** (Impact: 7.9)
    * *Intent:* /// **Description** /// /// Parses the Range HTTP header of a request. /// /// Original code taken f...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 68`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 20.072
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.027397
  * `Imports (Out-Degree: 0):` Microsoft.AspNetCore.Http, Microsoft.AspNetCore.Http.Extensions, Microsoft.Extensions.Primitives, Microsoft.Net.Http.Headers, System, System.Collections.Generic, System.IO, System.Linq...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tests/Giraffe.Tests/JsonTests.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.05)
- **Top Global Matches:** file_cluster_10: 7.05, file_cluster_15: 7.86, file_cluster_13: 7.936
- **Magnitude:** 76.36 | **LOC:** 556 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 10.85; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (88.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.1%), Complexity Load (formerly Cognitive Load) (9.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `jsonParserHandler` **(Stateful Encapsulated Methods)** (Impact: 6.7)
  * `configureServices` **(Callbacks & Closures)** (Impact: 1.7)
  * `configureServices` **(Callbacks & Closures)** (Impact: 1.7)
  * `configureApp` **(Parameter Forwarders)** (Impact: 1.5)
  * `configureServices` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 22
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 14`, Duplicated Logic `duplicate_logic: 14`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 17`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 39`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 10.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Giraffe, Giraffe.EndpointRouting, Microsoft.AspNetCore.Builder, Microsoft.AspNetCore.Http, Microsoft.Extensions.DependencyInjection, Microsoft.Extensions.Primitives, NSubstitute, System...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/Giraffe/HttpStatusCodeHandlers.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.048)
- **Top Global Matches:** file_cluster_15: 6.048, file_cluster_13: 6.944, file_cluster_11: 7.041
- **Magnitude:** 68.76 | **LOC:** 104 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (7.7%)
- **Documentation Coverage:** 78.0488% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unauthorized` **(Parameter Forwarders)** (Impact: 2.2)
    * *Intent:* /// <summary> /// Sends a 401 Unauthorized HTTP status code response back to the client. /// /// Use...
  * `UNAUTHORIZED` **(Parameter Forwarders)** (Impact: 2.0)
  * `ok` **(Parameter Forwarders)** (Impact: 1.5)
  * `OK` **(Parameter Forwarders)** (Impact: 1.5)
  * `created` **(Parameter Forwarders)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* Public / Exported Surface `api: 5`
* *Defense:* Documentation Blocks `doc: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 10.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/Giraffe.Tests/EndpointRoutingTests.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.544)
- **Top Global Matches:** file_cluster_10: 7.544, file_cluster_13: 8.035, file_cluster_15: 8.566
- **Magnitude:** 59.58 | **LOC:** 437 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 10.85; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (71.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (1.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `configureApp` **(Parameter Forwarders)** (Impact: 1.5)
  * `configureServices` **(Parameter Forwarders)** (Impact: 1.5)
  * `configureApp` **(Parameter Forwarders)** (Impact: 1.5)
  * `configureServices` **(Parameter Forwarders)** (Impact: 1.5)
  * `configureApp` **(Parameter Forwarders)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 109`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Duplicated Logic `duplicate_logic: 26`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 9`
* *Defense:* Test Assertions `test: 13`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 10.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Giraffe, Giraffe.EndpointRouting, Microsoft.AspNetCore.Builder, Microsoft.AspNetCore.Http, Microsoft.Extensions.DependencyInjection, System, System.Net, System.Net.Http...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/Giraffe.Tests/PreconditionalTests.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.404)
- **Top Global Matches:** file_cluster_15: 7.404, file_cluster_13: 7.5, file_cluster_2: 8.004
- **Magnitude:** 44.36 | **LOC:** 475 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 10.85; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (95.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (5.2%), Connectivity (formerly Api Exposure) (4.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `errorHandler` **(Parameter Forwarders)** (Impact: 1.9)
  * `streamHandler` **(Parameter Forwarders)** (Impact: 1.8)
  * `configureApp` **(Parameter Forwarders)** (Impact: 1.8)
  * `webApp` **(Parameter Forwarders)** (Impact: 1.7)
  * `configureServices` **(Parameter Forwarders)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 148`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 24`, Imports & Includes `import: 9`
* *Defense:* Test Assertions `test: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 10.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Giraffe, Microsoft.AspNetCore.Builder, Microsoft.AspNetCore.Http, Microsoft.Extensions.DependencyInjection, Microsoft.Extensions.Logging, System, System.Net, System.Net.Http...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/Giraffe.Tests/AuthTests.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.367)
- **Top Global Matches:** file_cluster_13: 8.367, file_cluster_15: 8.469, file_cluster_16: 8.524
- **Magnitude:** 40.5 | **LOC:** 324 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 10.85; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (45.3%), Guard Balance (formerly Safety Score) (40.5%), Complexity Load (formerly Cognitive Load) (5.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testAuthentication` **(Many-Argument Workhorses)** (Impact: 15.2)
  * `ok` **(Encapsulated Accessors)** (Impact: 1.5)
  * `isJohn` **(Encapsulated Accessors)** (Impact: 1.5)
  * `mkName` **(Parameter Forwarders)** (Impact: 1.5)
  * `mkAdmin` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 52`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 10.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Giraffe, Microsoft.AspNetCore.Http, NSubstitute, System.IO, System.Security.Claims, Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/Giraffe/RequestLimitation.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.103)
- **Top Global Matches:** file_cluster_9: 8.103, file_cluster_15: 8.451, file_cluster_10: 9.207
- **Magnitude:** 37.28 | **LOC:** 133 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 10.85; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (82.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (4.8%), Connectivity (formerly Api Exposure) (2.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mustAcceptAny` **(Defensive Guards)** (Impact: 11.9)
    * *Intent:* /// <summary> /// Filters an incoming HTTP request based on the accepted mime types of the client (A...
  * `hasAnyContentTypes` **(Defensive Guards)** (Impact: 11.4)
    * *Intent:* /// <summary> /// Limits to only requests with one of the specified `Content-Type` headers, /// retu...
  * `maxContentLength` **(Defensive Guards)** (Impact: 9.7)
    * *Intent:* /// <summary> /// Limits request `Content-Length` header to a specified length, /// returning `406 N...
  * `hasContentType` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* /// <summary> /// Limits to only requests with a specific `Content-Type` header, /// returning `406 ...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 42`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 10.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Microsoft.AspNetCore.Http, System
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `samples/NewtonsoftJson/Program.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.992)
- **Top Global Matches:** file_cluster_0: 6.992, file_cluster_10: 10.002, file_cluster_13: 10.821
- **Magnitude:** 36.7 | **LOC:** 107 | **CtrlFlow:** 12.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 10.85; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (96.7%), Guard Balance (formerly Safety Score) (61.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (36.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DeserializeAsync` **(Generic / Templated Code)** (Impact: 6.3)
  * `Deserialize` **(Generic / Templated Code)** (Impact: 6.0)
  * `Deserialize` **(Generic / Templated Code)** (Impact: 5.9)
  * `configureServices` **(Callbacks & Closures)** (Impact: 5.0)
  * `SerializeToStreamAsync` **(Generic / Templated Code)** (Impact: 2.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 12`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 10.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Giraffe, Giraffe.EndpointRouting, Microsoft.AspNetCore.Builder, Microsoft.AspNetCore.Http, Microsoft.Extensions.DependencyInjection, Microsoft.Extensions.Hosting, Microsoft.IO, Newtonsoft.Json...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/Giraffe.Tests/ModelValidationTests.fs` (FSHARP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.634)
- **Top Global Matches:** file_cluster_15: 5.634, file_cluster_11: 6.734, file_cluster_13: 7.619
- **Magnitude:** 32.32 | **LOC:** 104 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 10.85; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (38.0%), Complexity Load (formerly Cognitive Load) (6.5%), Connectivity (formerly Api Exposure) (6.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `HasErrors` **(Compute Cores)** (Impact: 7.8)
  * `Validate` **(Defensive Guards)** (Impact: 4.2)
  * `ToString` **(Interface Declarations)** (Impact: 2.5)
  * `errorHandler` **(Parameter Forwarders)** (Impact: 1.9)
  * `configureApp` **(Parameter Forwarders)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 10.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Giraffe, Microsoft.AspNetCore.Builder, Microsoft.Extensions.DependencyInjection, Microsoft.Extensions.Logging, System, System.Net, System.Net.Http, Xunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `src/Giraffe/EndpointRouting.fs` (FSHARP) | Magnitude: 291.06 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 329), Branches & Conditionals (branch: 117), Structural Keywords (return/def/void/export) (structural_boundaries: 113), Variable Declarations (core_var_decl: 67)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `src/Giraffe/ComputationExpressions.fs` (FSHARP) | Magnitude: 10.42 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Documentation Blocks (doc: 12), Calls & Signatures With Arguments (args: 6), Function Declarations (func_start: 6), Space Indentation (indent_spaces: 6)
- `tests/Giraffe.Tests/AuthTests.fs` (FSHARP) | Magnitude: 40.5 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 128), Structural Keywords (return/def/void/export) (structural_boundaries: 96), Decorators, Annotations & Attributes (decorators: 63), Server Response Boundaries (ssr_boundaries: 58)
- `tests/Giraffe.Tests/RequestLimitationTests.fs` (FSHARP) | Magnitude: 130.56 | Delta: **0.134** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 375), Structural Keywords (return/def/void/export) (structural_boundaries: 123), Variable Declarations (core_var_decl: 83), snake_case Names (design_snake_case: 60)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `tests/Giraffe.Tests/PreconditionalTests.fs` (FSHARP) | Magnitude: 44.36 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 295), Comprehensions & Collection Pipelines (comprehensions: 154), Structural Keywords (return/def/void/export) (structural_boundaries: 148), Variable Declarations (core_var_decl: 66)
- `src/Giraffe/ResponseCaching.fs` (FSHARP) | Magnitude: 29.78 | Delta: **0.127** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Documentation Blocks (doc: 41), Space Indentation (indent_spaces: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `src/Giraffe/Preconditional.fs` (FSHARP) | Magnitude: 135.48 | Delta: **0.172** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 114), Documentation Blocks (doc: 58), Branches & Conditionals (branch: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 28)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `tests/Giraffe.Tests/RoutingTests.fs` -> **Vinícius Gajo** (100.0% isolated ownership) | Magnitude: 452.64
- `src/Giraffe/EndpointRouting.fs` -> **Vinícius Gajo** (100.0% isolated ownership) | Magnitude: 291.06
- `tests/Giraffe.Tests/SecurityTests.fs` -> **Vinícius Gajo** (100.0% isolated ownership) | Magnitude: 278.98
- `tests/Giraffe.Tests/ModelBindingTests.fs` -> **Vinícius Gajo** (100.0% isolated ownership) | Magnitude: 229.8
- `tests/Giraffe.Tests/HttpHandlerTests.fs` -> **Vinícius Gajo** (100.0% isolated ownership) | Magnitude: 227.4

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/Giraffe/Core.fs` -> **Severity: 0.017** (Bridge: 0.0017 * Flux: 9.6858%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/Giraffe/Core.fs` -> **Severity: 4.485** (Embedded: 0.1233 * Error Risk: 36.3762%)
- `src/Giraffe/FormatExpressions.fs` -> **Severity: 1.734** (Embedded: 0.0274 * Error Risk: 63.2892%)
- `tests/Giraffe.Tests/Helpers.fs` -> **Severity: 0.632** (Embedded: 0.0137 * Error Risk: 46.1218%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `samples/EndpointRoutingApp/Program.fs` -> **Severity: 7886.1** (Blast Radius: 78.861 * Doc Risk: 100.0%)
- `tests/Giraffe.Tests/Helpers.fs` -> **Severity: 2007.2** (Blast Radius: 20.072 * Doc Risk: 100.0%)
- `samples/NewtonsoftJson/Program.fs` -> **Severity: 1085.0** (Blast Radius: 10.85 * Doc Risk: 100.0%)
- `src/Giraffe/Json.fs` -> **Severity: 1085.0** (Blast Radius: 10.85 * Doc Risk: 100.0%)
- `src/Giraffe/Xml.fs` -> **Severity: 1085.0** (Blast Radius: 10.85 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1292 call pairs -- scoped 6.8%, unique 6.5%, ambiguous 0.9%, external 85.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| fsharp | 1292 | 6.8% | 6.5% | 0.9% | 85.8% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 46 source files by call graph, 0 headers by include count, 28 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/Giraffe/Core.fs` | 9 | 53 | 21 |
| `src/Giraffe/Xml.fs` | 3 | 3 | 0 |
| `src/Giraffe/Helpers.fs` | 2 | 3 | 1 |
| `src/Giraffe/Streaming.fs` | 2 | 2 | 0 |
| `samples/EndpointRoutingApp/Program.fs` | 1 | 1 | 0 |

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
