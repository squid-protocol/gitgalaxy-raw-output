# ARCHITECTURAL_BRIEF: @grpc_grpc-js
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `N/A` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 174 analyzed artifact(s), 19853 LOC.
- **Load-bearing artifact:** `package/src/constants.ts` -- 38 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `package/src/generated/orca.ts` -- pulls in 53 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `package/src/server.ts` at magnitude 1191.9 (structural weight, not risk).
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
| Total Artifacts | 177 |
| Analyzed Artifacts (Scanned) | 174 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 3 |
| Total LOC | 19853 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 98.3% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5119 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3456 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 28.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.6923 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 5 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 168 | 19309 | 96.6% |
| PROTO | 4 | 544 | 2.3% |
| MARKDOWN | 1 | 0 | 0.6% |
| PLAINTEXT | 1 | 0 | 0.6% |

## 4.1 SOURCE ENCODINGS
All 174 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 49%, Large Core Modules (3) 24%, Data / Markup / Trivial 15%, Compute Cores Files 4%, State Mutators Files 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 172 | 98.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2 | 1.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 3*

**Composition by Extension & Reason:**
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 14.6 | 5.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 19.9 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 3.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 17.3 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 96.6 | 36.9 | 34.1 | 35.7 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 9.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 26.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 11.4 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 27.9 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 61 | 21 | 1 | `package/src/server.ts` |
| cleanup | 90 | 24 | 1 | `package/src/server.ts` |
| guards | 1300 | 61 | 27 | `package/src/server.ts` |
| danger | 387 | 42 | 7 | `package/src/server.ts` |
| concurrency | 252 | 25 | 4 | `package/src/server.ts` |
| connectivity | 1011 | 168 | 15 | `package/src/call-interface.ts` |
| io | 4 | 3 | 0 | `package/src/tls-helpers.ts` |
| crypto | 6 | 6 | 0 | `package/src/auth-context.ts` |
| ipc | 0 | 0 | 0 | - |
| time | 48 | 14 | 0 | `package/src/internal-channel.ts` |
| serialization | 11 | 9 | 0 | `package/src/server.ts` |
| regex | 36 | 15 | 0 | `package/src/service-config.ts` |
| events | 103 | 12 | 0 | `package/src/server.ts` |
| tests | 0 | 0 | 0 | - |
| docs | 1000 | 113 | 16 | `package/src/generated/validate/StringRules.ts` |
| debt | 104 | 14 | 0 | `package/src/server-call.ts` |
| mutation | 3052 | 77 | 59 | `package/src/server.ts` |
| dead_code | 3 | 2 | 0 | `package/src/metadata.ts` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 43 | 14 | 0 | `package/src/load-balancer-outlier-detection.ts` |
| ui | 23 | 3 | 0 | `package/src/retrying-call.ts` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `package/src/tls-helpers.ts` (Hits: 2)
- `package/src/certificate-provider.ts` (Hits: 1)
- `package/src/http_proxy.ts` (Hits: 1)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **constants.ts** (`package/src/constants.ts`) — 38 inbound connections
2. **call-interface.ts** (`package/src/call-interface.ts`) — 32 inbound connections
3. **metadata.ts** (`package/src/metadata.ts`) — 26 inbound connections
4. **channel-options.ts** (`package/src/channel-options.ts`) — 25 inbound connections
5. **logging.ts** (`package/src/logging.ts`) — 25 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **orca.ts** (`package/src/generated/orca.ts`) — 53 outbound dependencies
2. **channelz.ts** (`package/src/generated/channelz.ts`) — 49 outbound dependencies
3. **channelz.ts** (`package/src/channelz.ts`) — 38 outbound dependencies
4. **index.ts** (`package/src/index.ts`) — 32 outbound dependencies
5. **internal-channel.ts** (`package/src/internal-channel.ts`) — 27 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `constructor` **(Many-Argument Workhorses)** (@ `package/src/subchannel-call.ts`) -> Impact: **88.3** | LOC: 199
- `constructor` **(Many-Argument Workhorses)** (@ `package/src/internal-channel.ts`) -> Impact: **83.0** | LOC: 221
- `updateAddressList` **(Many-Argument Workhorses)** (@ `package/src/load-balancer-weighted-round-robin.ts`) -> Impact: **53.9** | LOC: 95
- `constructor` **(Many-Argument Workhorses)** (@ `package/src/transport.ts`) -> Impact: **51.0** | LOC: 125
- `createSession` **(Defensive Guards)** (@ `package/src/transport.ts`) -> Impact: **48.9** | LOC: 97
- `_equals` **(Compute Cores)** (@ `package/src/server-credentials.ts`) -> Impact: **47.4** | LOC: 71
  * *Intent:* /** * Checks equality by checking the options that are actually set by * createSsl. * @param other * @returns */
- `_channelzSessionHandler` **(Defensive Guards)** (@ `package/src/server.ts`) -> Impact: **47.0** | LOC: 204
- `_sessionHandler` **(Defensive Guards)** (@ `package/src/server.ts`) -> Impact: **44.9** | LOC: 162
- `transitionToState` **(Many-Argument Workhorses)** (@ `package/src/subchannel.ts`) -> Impact: **43.5** | LOC: 70
  * *Intent:* /** * Initiate a state transition from any element of oldStates to the new * state. If the current connectivityState is not in oldStates, do nothing. ...
- `handleProcessedStatus` **(Many-Argument Workhorses)** (@ `package/src/retrying-call.ts`) -> Impact: **43.3** | LOC: 66

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `package/src` | 67 | 11093.9 | 29.79% | 8.92% |
| `package/src/generated/google/protobuf` | 37 | 706.14 | 6.86% | 0.0% |
| `package/src/generated/grpc/channelz/v1` | 35 | 697.06 | 4.06% | 0.0% |
| `package/src/generated/validate` | 24 | 416.16 | 4.62% | 0.0% |
| `package/src/generated` | 2 | 36.86 | 0.0% | 0.0% |
| `package/src/generated/xds/service/orca/v3` | 2 | 35.0 | 3.64% | 0.0% |
| `package/proto` | 1 | 20.14 | 0.0% | 0.0% |
| `package/proto/protoc-gen-validate/validate` | 1 | 20.06 | 0.0% | 0.0% |
| `package/src/generated/xds/data/orca/v3` | 1 | 17.46 | 5.1% | 0.0% |
| `package/proto/xds/xds/data/orca/v3` | 1 | 15.38 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `package/src/call.ts` -> **100.0%** Exposure
- `package/src/object-stream.ts` -> **100.0%** Exposure
- `package/src/server-call.ts` -> **100.0%** Exposure
- `package/src/channel-credentials.ts` -> **85.554%** Exposure
- `package/src/client.ts` -> **64.2543%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `package/src/filter-stack.ts` -> **100.0%** Exposure
- `package/src/stream-decoder.ts` -> **100.0%** Exposure
- `package/src/subchannel-call.ts` -> **99.9993%** Exposure
- `package/src/backoff-timeout.ts` -> **99.9975%** Exposure
- `package/src/logging.ts` -> **99.9965%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `package/src/server-call.ts` -> **0** Orphaned Functions | **36** Duplicates
- `package/src/call.ts` -> **0** Orphaned Functions | **18** Duplicates
- `package/src/server.ts` -> **0** Orphaned Functions | **15** Duplicates
- `package/src/client.ts` -> **0** Orphaned Functions | **8** Duplicates
- `package/src/channel-credentials.ts` -> **0** Orphaned Functions | **7** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `78` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `package/src/server.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.039)
- **Top Global Matches:** file_cluster_12: 7.039, file_cluster_4: 8.811, file_cluster_5: 9.16
- **Magnitude:** 1191.9 | **LOC:** 2213 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **20**; blast radius 6.541; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.1%), Concurrency Surface (formerly Concurrency) (82.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.5%)
- **Documentation Coverage:** 90.5172% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_channelzSessionHandler` **(Defensive Guards)** (Impact: 47.0)
  * `_sessionHandler` **(Defensive Guards)** (Impact: 44.9)
  * `addService` **(Many-Argument Workhorses)** (Impact: 32.6)
  * `_channelzHandler` **(Many-Argument Workhorses)** (Impact: 32.1)
  * `bindAsync` **(Many-Argument Workhorses)** (Impact: 30.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 89 instances
* *Async & Concurrency (weighted view):* 84
* *State Mutation (weighted view):* 300
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 233`, Structural Keywords (return/def/void/export) `structural_boundaries: 245`, Calls & Signatures With Arguments `args: 161`, Function Declarations `func_start: 99`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 122`, Duplicated Logic `duplicate_logic: 15`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 34`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 66`, Documentation Blocks `doc: 20`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 29`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.541
  * `Betweenness (structural):` 0.018024 | `Closeness (structural):` 0.087994
  * `Imports (Out-Degree: 15):` call, call-interface, channel-options, channelz, constants, logging, make-client, metadata...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/src/server-interceptors.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.539)
- **Top Global Matches:** file_cluster_12: 5.539, file_cluster_5: 8.459, file_cluster_7: 8.877
- **Magnitude:** 546.64 | **LOC:** 1072 | **CtrlFlow:** 13.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **16**; blast radius 4.332; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 82.0225% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Many-Argument Workhorses)** (Impact: 41.5)
  * `sendStatus` **(Defensive Guards)** (Impact: 22.7)
  * `decompressMessage` **(Stateful Encapsulated Methods)** (Impact: 19.4)
  * `constructor` **(Stateful Encapsulated Methods)** (Impact: 17.9)
  * `start` **(Defensive Guards)** (Impact: 13.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 46 instances
* *Async & Concurrency (weighted view):* 21
* *State Mutation (weighted view):* 158
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 108`, Structural Keywords (return/def/void/export) `structural_boundaries: 213`, Calls & Signatures With Arguments `args: 107`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 66`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 30`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Documentation Blocks `doc: 17`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.332
  * `Betweenness (structural):` 0.009308 | `Closeness (structural):` 0.100256
  * `Imports (Out-Degree: 13):` auth-context, call-interface, channel-options, constants, deadline, error, logging, make-client...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/src/retrying-call.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.528)
- **Top Global Matches:** file_cluster_12: 6.528, file_cluster_16: 7.992, file_cluster_4: 8.507
- **Magnitude:** 536.04 | **LOC:** 924 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 3.228; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleProcessedStatus` **(Many-Argument Workhorses)** (Impact: 43.3)
  * `constructor` **(Stateful Encapsulated Methods)** (Impact: 30.4)
  * `handleChildStatus` **(Many-Argument Workhorses)** (Impact: 25.4)
  * `maybeRetryCall` **(Stateful Encapsulated Methods)** (Impact: 22.7)
  * `sendMessageWithContext` **(Compute Cores)** (Impact: 20.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 50 instances
* *Async & Concurrency (weighted view):* 18
* *State Mutation (weighted view):* 167
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 131`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 67`
* *Architecture:* Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.228
  * `Betweenness (structural):` 7e-06 | `Closeness (structural):` 0.063047
  * `Imports (Out-Degree: 10):` auth-context, call-credentials, call-interface, constants, deadline, internal-channel, load-balancing-call, logging...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/src/transport.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.964)
- **Top Global Matches:** file_cluster_12: 7.964, file_cluster_4: 8.114, file_cluster_16: 8.541
- **Magnitude:** 490.56 | **LOC:** 826 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **18**; blast radius 4.947; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Concurrency Surface (formerly Concurrency) (96.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (66.3%)
- **Documentation Coverage:** 92.5926% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Many-Argument Workhorses)** (Impact: 51.0)
  * `createSession` **(Defensive Guards)** (Impact: 48.9)
  * `createCall` **(Many-Argument Workhorses)** (Impact: 36.8)
  * `getChannelzInfo` **(I/O & Config Routines)** (Impact: 16.8)
  * `maybeSendPing` **(I/O & Config Routines)** (Impact: 13.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 41 instances
* *Async & Concurrency (weighted view):* 47
* *State Mutation (weighted view):* 139
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 72`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 57`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 17`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 10`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.947
  * `Betweenness (structural):` 0.013044 | `Closeness (structural):` 0.091278
  * `Imports (Out-Degree: 15):` package.json, auth-context, call-interface, call-number, channel-credentials, channel-options, channelz, constants...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `package/src/internal-channel.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.898)
- **Top Global Matches:** file_cluster_16: 6.898, file_cluster_15: 7.539, file_cluster_4: 8.032
- **Magnitude:** 439.2 | **LOC:** 879 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **27**; blast radius 4.642; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 90.7407% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Many-Argument Workhorses)** (Impact: 83.0)
  * `watchConnectivityState` **(Many-Argument Workhorses)** (Impact: 15.7)
  * `createCall` **(Many-Argument Workhorses)** (Impact: 13.5)
  * `getConfig` **(Compute Cores)** (Impact: 11.5)
  * `updateState` **(Stateful Encapsulated Methods)** (Impact: 10.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 40 instances
* *Async & Concurrency (weighted view):* 18
* *State Mutation (weighted view):* 131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 89`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 51`
* *Architecture:* Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 17`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.642
  * `Betweenness (structural):` 0.025944 | `Closeness (structural):` 0.082089
  * `Imports (Out-Degree: 27):` call-credentials, call-interface, call-number, channel-credentials, channel-options, channelz, compression-filter, connectivity-state...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `package/src/client.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.66)
- **Top Global Matches:** file_cluster_5: 6.66, file_cluster_12: 8.243, file_cluster_0: 9.851
- **Magnitude:** 417.46 | **LOC:** 717 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **13**; blast radius 5.215; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (94.8%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (64.3%), Guard Balance (formerly Safety Score) (58.7%)
- **Documentation Coverage:** 90.4762% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `makeUnaryRequest` **(Many-Argument Workhorses)** (Impact: 39.2)
  * `makeClientStreamRequest` **(Many-Argument Workhorses)** (Impact: 36.9)
  * `checkOptionalUnaryResponseArguments` **(Stateful Encapsulated Methods)** (Impact: 25.5)
  * `makeServerStreamRequest` **(Many-Argument Workhorses)** (Impact: 25.2)
  * `makeBidiStreamRequest` **(Many-Argument Workhorses)** (Impact: 23.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 88
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 36`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.215
  * `Betweenness (structural):` 0.003297 | `Closeness (structural):` 0.086135
  * `Imports (Out-Degree: 13):` call, call-credentials, call-interface, channel, channel-credentials, channel-options, client-interceptors, connectivity-state...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/src/load-balancer-outlier-detection.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.772)
- **Top Global Matches:** file_cluster_16: 6.772, file_cluster_12: 6.902, file_cluster_15: 6.944
- **Magnitude:** 416.56 | **LOC:** 841 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 3.372; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `updateAddressList` **(Many-Argument Workhorses)** (Impact: 27.4)
  * `createFromJson` **(I/O & Config Routines)** (Impact: 24.3)
  * `constructor` **(Many-Argument Workhorses)** (Impact: 24.0)
  * `runSuccessRateCheck` **(Compute Cores)** (Impact: 21.8)
  * `validatePositiveDuration` **(Many-Argument Workhorses)** (Impact: 21.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 27 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 87
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 97`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 33`
* *Architecture:* Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Immutability (const/readonly/final) `immutability_locks: 15`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.372
  * `Betweenness (structural):` 0.000641 | `Closeness (structural):` 0.061156
  * `Imports (Out-Degree: 13):` call-interface, channel-options, connectivity-state, constants, duration, experimental, load-balancer, load-balancer-child-handler...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/src/subchannel-call.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.692)
- **Top Global Matches:** file_cluster_12: 6.692, file_cluster_4: 7.979, file_cluster_16: 8.944
- **Magnitude:** 397.0 | **LOC:** 623 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **9**; blast radius 4.001; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.0%)
- **Documentation Coverage:** 94.1176% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Many-Argument Workhorses)** (Impact: 88.3)
  * `mapHttpStatusCode` **(Compute Cores)** (Impact: 17.2)
  * `handleTrailers` **(Stateful Encapsulated Methods)** (Impact: 12.4)
  * `sendMessageWithContext` **(Defensive Guards)** (Impact: 12.0)
  * `cb` **(Defensive Guards)** (Impact: 9.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 54 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 168
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 73`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 60`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.001
  * `Betweenness (structural):` 0.000512 | `Closeness (structural):` 0.077906
  * `Imports (Out-Degree: 7):` auth-context, call-interface, constants, logging, metadata, stream-decoder, transport, http2...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/src/load-balancer-weighted-round-robin.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.086)
- **Top Global Matches:** file_cluster_4: 6.086, file_cluster_12: 8.442, file_cluster_16: 10.296
- **Magnitude:** 350.5 | **LOC:** 495 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 3.226; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.7%), Guard Balance (formerly Safety Score) (61.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `updateAddressList` **(Many-Argument Workhorses)** (Impact: 53.9)
  * `parseDurationField` **(Compute Cores)** (Impact: 20.1)
  * `constructor` **(Defensive Guards)** (Impact: 19.3)
  * `calculateAndUpdateState` **(I/O & Config Routines)** (Impact: 19.1)
  * `updateWeight` **(Defensive Guards)** (Impact: 14.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 35 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 37`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.226
  * `Betweenness (structural):` 0.001777 | `Closeness (structural):` 0.060551
  * `Imports (Out-Degree: 13):` call-interface, channel-options, connectivity-state, constants, duration, OrcaLoadReport, load-balancer, load-balancer-pick-first...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/src/client-interceptors.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.98)
- **Top Global Matches:** file_cluster_12: 6.98, file_cluster_5: 7.301, file_cluster_7: 8.758
- **Magnitude:** 324.0 | **LOC:** 586 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 4.076; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.5%), Guard Balance (formerly Safety Score) (55.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (36.9%)
- **Documentation Coverage:** 61.7647% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `start` **(Defensive Guards)** (Impact: 29.7)
  * `start` **(Defensive Guards)** (Impact: 22.5)
  * `start` **(Defensive Guards)** (Impact: 21.8)
  * `getInterceptingCall` **(Many-Argument Workhorses)** (Impact: 21.4)
  * `constructor` **(Stateful Encapsulated Methods)** (Impact: 14.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 127`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 27`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 27`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.076
  * `Betweenness (structural):` 0.00319 | `Closeness (structural):` 0.070294
  * `Imports (Out-Degree: 8):` auth-context, call-interface, channel, client, constants, error, make-client, metadata
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/src/service-config.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.023)
- **Top Global Matches:** file_cluster_3: 7.023, file_cluster_8: 20.885, file_cluster_6: 33.688
- **Magnitude:** 319.24 | **LOC:** 565 | **CtrlFlow:** 30.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **3**; blast radius 5.173; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (94.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.8%), Connectivity (formerly Api Exposure) (54.5%)
- **Documentation Coverage:** 76.9231% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validateMethodConfig` **(Compute Cores)** (Impact: 40.3)
  * `validateRetryPolicy` **(Compute Cores)** (Impact: 36.3)
  * `validateCanaryConfig` **(Compute Cores)** (Impact: 33.0)
  * `validateHedgingPolicy` **(Compute Cores)** (Impact: 28.0)
  * `validateServiceConfig` **(Compute Cores)** (Impact: 26.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 119`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 22`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.173
  * `Betweenness (structural):` 0.00073 | `Closeness (structural):` 0.10215
  * `Imports (Out-Degree: 2):` constants, duration, os
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `package/src/channel-credentials.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.986)
- **Top Global Matches:** file_cluster_12: 6.986, file_cluster_16: 7.691, file_cluster_15: 7.824
- **Magnitude:** 313.18 | **LOC:** 524 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **10**; blast radius 7.324; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (94.2%), Debt Markers (formerly Tech Debt) (85.6%), Mutation Surface (formerly State Flux) (83.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 81.9672% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createSsl` **(Defensive Guards)** (Impact: 32.7)
    * *Intent:* /** * Return a new ChannelCredentials instance with a given set of credentials. * The resulting inst...
  * `getConnectionOptions` **(Many-Argument Workhorses)** (Impact: 26.7)
  * `_equals` **(Defensive Guards)** (Impact: 11.9)
  * `connect` **(Callbacks & Closures)** (Impact: 10.3)
  * `_equals` **(Compute Cores)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 13 instances
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 15`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.324
  * `Betweenness (structural):` 0.003987 | `Closeness (structural):` 0.112213
  * `Imports (Out-Degree: 8):` call-credentials, certificate-provider, channel-options, constants, logging, resolver, tls-helpers, uri-parser...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `package/src/channelz.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.698)
- **Top Global Matches:** file_cluster_15: 6.698, file_cluster_0: 7.154, file_cluster_11: 7.728
- **Magnitude:** 299.58 | **LOC:** 910 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **38**; blast radius 7.096; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (70.1%), Connectivity (formerly Api Exposure) (66.6%), Guard Balance (formerly Safety Score) (53.4%)
- **Documentation Coverage:** 92.4528% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetSocket` **(Many-Argument Workhorses)** (Impact: 26.0)
  * `addTrace` **(Defensive Guards)** (Impact: 14.9)
  * `ipAddressStringToBuffer` **(Compute Cores)** (Impact: 14.1)
    * *Intent:* /** * Converts an IPv4 or IPv6 address from string representation to binary * representation * @para...
  * `connectivityStateToMessage` **(Compute Cores)** (Impact: 12.8)
  * `GetServerSockets` **(Many-Argument Workhorses)** (Impact: 10.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 65
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 185`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 33`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.096
  * `Betweenness (structural):` 0.088461 | `Closeness (structural):` 0.106358
  * `Imports (Out-Degree: 35):` admin, connectivity-state, constants, channelz, Timestamp, Address, Channel, ChannelConnectivityState...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `package/src/load-balancer-pick-first.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.081)
- **Top Global Matches:** file_cluster_16: 6.081, file_cluster_15: 6.835, file_cluster_11: 7.303
- **Magnitude:** 286.4 | **LOC:** 663 | **CtrlFlow:** 12.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **10**; blast radius 3.888; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 70.5882% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onSubchannelStateUpdate` **(Stateful Encapsulated Methods)** (Impact: 26.2)
  * `updateAddressList` **(Many-Argument Workhorses)** (Impact: 20.0)
  * `interleaveAddressFamilies` **(Compute Cores)** (Impact: 18.5)
    * *Intent:* /** * Interleave addresses in addressList by family in accordance with RFC-8304 section 4 * @param a...
  * `calculateAndReportNewState` **(I/O & Config Routines)** (Impact: 15.2)
  * `connectToAddressList` **(Stateful Encapsulated Methods)** (Impact: 13.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 21 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 34`
* *Architecture:* Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 18`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.888
  * `Betweenness (structural):` 0.000438 | `Closeness (structural):` 0.064375
  * `Imports (Out-Degree: 9):` call-interface, channel-options, connectivity-state, constants, load-balancer, logging, picker, subchannel-address...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/src/compression-filter.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.013)
- **Top Global Matches:** file_cluster_0: 7.013, file_cluster_16: 8.732, file_cluster_10: 8.95
- **Magnitude:** 253.74 | **LOC:** 359 | **CtrlFlow:** 13.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 3.387; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.6%), Complexity Load (formerly Cognitive Load) (82.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 93.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Stateful Encapsulated Methods)** (Impact: 17.7)
  * `getCompressionHandler` **(Compute Cores)** (Impact: 11.0)
  * `sendMessage` **(Defensive Guards)** (Impact: 9.8)
  * `receiveMetadata` **(Compute Cores)** (Impact: 8.6)
  * `writeMessage` **(Generic / Templated Code)** (Impact: 5.7)
    * *Intent:* /** * @param message Raw uncompressed message bytes * @param compress Indicates whether the message ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 19 instances
* *Async & Concurrency (weighted view):* 78
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 19`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 33`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.387
  * `Betweenness (structural):` 0.000237 | `Closeness (structural):` 0.064715
  * `Imports (Out-Degree: 8):` call-interface, channel, channel-options, compression-algorithms, constants, filter, logging, metadata...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/src/subchannel.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.34)
- **Top Global Matches:** file_cluster_16: 7.34, file_cluster_15: 7.591, file_cluster_11: 7.846
- **Magnitude:** 247.38 | **LOC:** 560 | **CtrlFlow:** 10.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **16**; blast radius 5.041; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 72.7273% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `transitionToState` **(Many-Argument Workhorses)** (Impact: 43.5)
    * *Intent:* /** * Initiate a state transition from any element of oldStates to the new * state. If the current c...
  * `createCall` **(Many-Argument Workhorses)** (Impact: 15.1)
  * `constructor` **(Stateful Encapsulated Methods)** (Impact: 12.0)
    * *Intent:* /** * A class representing a connection to a single backend. * @param channelTarget The target strin...
  * `startConnectingInternal` **(I/O & Config Routines)** (Impact: 9.8)
  * `onCallEnd` **(Callbacks & Closures)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 78
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 32`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 14`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.041
  * `Betweenness (structural):` 0.011545 | `Closeness (structural):` 0.089279
  * `Imports (Out-Degree: 16):` backoff-timeout, call-credentials, channel, channel-credentials, channel-options, channelz, connectivity-state, constants...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/src/single-subchannel-channel.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.018)
- **Top Global Matches:** file_cluster_15: 7.018, file_cluster_11: 7.546, file_cluster_16: 8.036
- **Magnitude:** 230.2 | **LOC:** 249 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **18**; blast radius 3.35; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.4%), Complexity Load (formerly Cognitive Load) (96.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `start` **(Compute Cores)** (Impact: 22.4)
  * `constructor` **(Stateful Encapsulated Methods)** (Impact: 18.4)
  * `sendMessageWithContext` **(Compute Cores)** (Impact: 7.6)
  * `cancelWithStatus` **(Compute Cores)** (Impact: 5.8)
  * `constructor` **(Stateful Encapsulated Methods)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 76
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 17`
* *Architecture:* Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.35
  * `Betweenness (structural):` 0.001632 | `Closeness (structural):` 0.067204
  * `Imports (Out-Degree: 18):` auth-context, call-credentials, call-interface, call-number, channel, channel-options, channelz, compression-filter...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/src/resolving-call.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.705)
- **Top Global Matches:** file_cluster_12: 7.705, file_cluster_4: 7.823, file_cluster_16: 9.414
- **Magnitude:** 223.9 | **LOC:** 380 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 3.228; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Concurrency Surface (formerly Concurrency) (89.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.1%)
- **Documentation Coverage:** 93.1034% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getConfig` **(I/O & Config Routines)** (Impact: 23.6)
  * `runDeadlineTimer` **(I/O & Config Routines)** (Impact: 14.1)
  * `constructor` **(Stateful Encapsulated Methods)** (Impact: 11.2)
  * `handleDeadline` **(I/O & Config Routines)** (Impact: 10.3)
  * `outputStatus` **(Stateful Encapsulated Methods)** (Impact: 6.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 19 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 31`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.228
  * `Betweenness (structural):` 7e-06 | `Closeness (structural):` 0.063047
  * `Imports (Out-Degree: 10):` auth-context, call-credentials, call-interface, constants, control-plane-status, deadline, filter-stack, internal-channel...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/src/resolver-dns.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.942)
- **Top Global Matches:** file_cluster_16: 6.942, file_cluster_12: 7.602, file_cluster_15: 8.085
- **Magnitude:** 219.02 | **LOC:** 450 | **CtrlFlow:** 11.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 3.723; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (95.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.3%)
- **Documentation Coverage:** 55.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Stateful Encapsulated Methods)** (Impact: 27.2)
  * `startResolution` **(I/O & Config Routines)** (Impact: 21.8)
    * *Intent:* /** * If the target is an IP address, just provide that address as a result. * Otherwise, initiate A...
  * `updateResolution` **(I/O & Config Routines)** (Impact: 8.2)
  * `lookup` **(Callbacks & Closures)** (Impact: 7.3)
  * `handleHealthStatus` **(Stateful Encapsulated Methods)** (Impact: 4.6)
    * *Intent:* /** * The ResolverListener returns a boolean indicating whether the LB policy * accepted the resolut...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 29 instances
* *Async & Concurrency (weighted view):* 23
* *State Mutation (weighted view):* 97
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 39`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 8`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.723
  * `Betweenness (structural):` 0.007094 | `Closeness (structural):` 0.070701
  * `Imports (Out-Degree: 11):` backoff-timeout, call-interface, channel-options, constants, environment, logging, metadata, resolver...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/src/resolving-load-balancer.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.762)
- **Top Global Matches:** file_cluster_12: 6.762, file_cluster_15: 7.623, file_cluster_16: 7.788
- **Magnitude:** 215.52 | **LOC:** 408 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 3.228; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 79.3103% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleResolverResult` **(Many-Argument Workhorses)** (Impact: 34.1)
  * `hasMatchingName` **(Many-Argument Workhorses)** (Impact: 28.1)
  * `constructor` **(Stateful Encapsulated Methods)** (Impact: 20.6)
    * *Intent:* /** * Wrapper class that behaves like a `LoadBalancer` and also handles name * resolution internally...
  * `invoke` **(Many-Argument Workhorses)** (Impact: 14.0)
  * `getDefaultConfigSelector` **(Defensive Guards)** (Impact: 12.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.228
  * `Betweenness (structural):` 0.000869 | `Closeness (structural):` 0.064038
  * `Imports (Out-Degree: 14):` backoff-timeout, call-interface, channel-options, connectivity-state, constants, load-balancer, load-balancer-child-handler, logging...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/src/server-credentials.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.766)
- **Top Global Matches:** file_cluster_16: 6.766, file_cluster_15: 6.818, file_cluster_11: 7.427
- **Magnitude:** 195.78 | **LOC:** 353 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 3.743; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (82.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 97.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_equals` **(Compute Cores)** (Impact: 47.4)
    * *Intent:* /** * Checks equality by checking the options that are actually set by * createSsl. * @param other *...
  * `createSsl` **(Many-Argument Workhorses)** (Impact: 26.4)
  * `_equals` **(Compute Cores)** (Impact: 9.3)
  * `_equals` **(Compute Cores)** (Impact: 7.7)
  * `calculateSecureContextOptions` **(Stateful Encapsulated Methods)** (Impact: 5.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 14`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.743
  * `Betweenness (structural):` 0.003198 | `Closeness (structural):` 0.070294
  * `Imports (Out-Degree: 3):` , certificate-provider, tls-helpers, http2, tls
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/src/orca.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.207)
- **Top Global Matches:** file_cluster_15: 7.207, file_cluster_10: 7.524, file_cluster_12: 7.631
- **Magnitude:** 187.26 | **LOC:** 350 | **CtrlFlow:** 9.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **16**; blast radius 4.455; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.0%), Connectivity (formerly Api Exposure) (53.7%)
- **Documentation Coverage:** 69.2308% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `updateMetricsSubscription` **(Callbacks & Closures)** (Impact: 10.4)
  * `createMetricsReader` **(Compute Cores)** (Impact: 9.6)
    * *Intent:* /** * Create an onCallEnded callback for use in a picker. * @param listener The listener to handle m...
  * `removeDataWatcher` **(Defensive Guards)** (Impact: 6.3)
  * `recordRequestCostMetric` **(State Mutators)** (Impact: 3.8)
    * *Intent:* /** * Records a request cost metric measurement for the call. * @param name * @param value */
  * `recordUtilizationMetric` **(State Mutators)** (Impact: 3.8)
    * *Intent:* /** * Records a request cost metric measurement for the call. * @param name * @param value */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 56
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 28`
* *Architecture:* Public / Exported Surface `api: 32`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.455
  * `Betweenness (structural):` 0.112024 | `Closeness (structural):` 0.100256
  * `Imports (Out-Degree: 15):` backoff-timeout, call, channel, channel-credentials, connectivity-state, constants, duration, orca...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/src/load-balancing-call.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.974)
- **Top Global Matches:** file_cluster_12: 7.974, file_cluster_4: 9.159, file_cluster_7: 10.148
- **Magnitude:** 170.68 | **LOC:** 388 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **15**; blast radius 3.503; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (93.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `doPick` **(I/O & Config Routines)** (Impact: 33.5)
  * `constructor` **(Stateful Encapsulated Methods)** (Impact: 12.5)
  * `getDeadlineInfo` **(Defensive Guards)** (Impact: 8.9)
  * `outputStatus` **(Stateful Encapsulated Methods)** (Impact: 7.7)
  * `sendMessageWithContext` **(Compute Cores)** (Impact: 5.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.503
  * `Betweenness (structural):` 0.000371 | `Closeness (structural):` 0.063374
  * `Imports (Out-Degree: 14):` auth-context, call-credentials, call-interface, connectivity-state, constants, control-plane-status, deadline, internal-channel...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/src/http_proxy.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.609)
- **Top Global Matches:** file_cluster_9: 6.609, file_cluster_15: 7.783, file_cluster_16: 9.168
- **Magnitude:** 157.88 | **LOC:** 316 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 3.509; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getProxiedConnection` **(Many-Argument Workhorses)** (Impact: 23.8)
  * `getProxyInfo` **(I/O & Config Routines)** (Impact: 16.1)
  * `mapProxyName` **(Compute Cores)** (Impact: 15.9)
  * `hostMatchesNoProxyList` **(Compute Cores)** (Impact: 10.5)
  * `parseCIDR` **(Compute Cores)** (Impact: 9.2)
    * *Intent:* /* * The groups correspond to CIDR parts as follows: * 1. ip * 2. prefixLength */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 20`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.509
  * `Betweenness (structural):` 0.00148 | `Closeness (structural):` 0.077413
  * `Imports (Out-Degree: 6):` channel-options, constants, logging, resolver-dns, subchannel-address, uri-parser, http, net...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/src/subchannel-address.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.076)
- **Top Global Matches:** file_cluster_15: 6.076, file_cluster_0: 7.034, file_cluster_11: 7.537
- **Magnitude:** 157.58 | **LOC:** 253 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **1**; blast radius 9.529; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (93.2%), Connectivity (formerly Api Exposure) (85.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.7%)
- **Documentation Coverage:** 88.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `subchannelAddressEqual` **(Compute Cores)** (Impact: 21.8)
  * `endpointEqualUnordered` **(Compute Cores)** (Impact: 11.4)
  * `stringToSubchannelAddress` **(Defensive Guards)** (Impact: 9.4)
  * `deleteMissing` **(Compute Cores)** (Impact: 7.9)
    * *Intent:* /** * Delete any entries in this map with keys that are not in endpoints * @param endpoints */
  * `subchannelAddressToString` **(Compute Cores)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.529
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.131637
  * `Imports (Out-Degree: 0):` net
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `package/src/call-credentials.ts` (TYPESCRIPT) | Magnitude: 94.78 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 133), Structural Keywords (return/def/void/export) (structural_boundaries: 57), Calls & Signatures With Arguments (args: 30), Function Declarations (func_start: 18)
- `package/src/generated/google/protobuf/MethodOptions.ts` (TYPESCRIPT) | Magnitude: 20.54 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Public / Exported Surface (api: 5), Branches & Conditionals (branch: 4)
- `package/src/picker.ts` (TYPESCRIPT) | Magnitude: 35.9 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Public / Exported Surface (api: 11), Class / Struct Declarations (class_start: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `package/src/generated/channelz.ts` (TYPESCRIPT) | Magnitude: 18.22 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 103), Space Indentation (indent_spaces: 58), Imports & Includes (import: 49), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 2)
- `package/src/resolving-call.ts` (TYPESCRIPT) | Magnitude: 223.9 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 325), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Branches & Conditionals (branch: 49), Calls & Signatures With Arguments (args: 32)
- `package/src/transport.ts` (TYPESCRIPT) | Magnitude: 490.56 | Delta: **0.15** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 637), Structural Keywords (return/def/void/export) (structural_boundaries: 100), Branches & Conditionals (branch: 86), Calls & Signatures With Arguments (args: 72)
- `package/src/generated/orca.ts` (TYPESCRIPT) | Magnitude: 18.64 | Delta: **0.287** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 111), Space Indentation (indent_spaces: 75), Imports & Includes (import: 53), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `package/src/channel.ts` (TYPESCRIPT) | Magnitude: 51.1 | Delta: **0.095** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Calls & Signatures With Arguments (args: 13), Function Declarations (func_start: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `package/src/priority-queue.ts` (TYPESCRIPT) | Magnitude: 48.28 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Calls & Signatures With Arguments (args: 15), Function Declarations (func_start: 14)
- `package/src/server-credentials.ts` (TYPESCRIPT) | Magnitude: 195.78 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 270), Structural Keywords (return/def/void/export) (structural_boundaries: 66), Branches & Conditionals (branch: 51), Calls & Signatures With Arguments (args: 35)
- `package/src/load-balancer-outlier-detection.ts` (TYPESCRIPT) | Magnitude: 416.56 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 698), Branches & Conditionals (branch: 97), Structural Keywords (return/def/void/export) (structural_boundaries: 80), Variable Declarations (core_var_decl: 68)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `package/src/generated/validate/FieldRules.ts` (TYPESCRIPT) | Magnitude: 18.44 | Delta: **0.198** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 48), Space Indentation (indent_spaces: 46), Branches & Conditionals (branch: 45), Imports & Includes (import: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `package/src/generated/grpc/channelz/v1/ChannelTraceEvent.ts` (TYPESCRIPT) | Magnitude: 20.7 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Documentation Blocks (doc: 13), Branches & Conditionals (branch: 9)
- `package/src/generated/google/protobuf/FileDescriptorProto.ts` (TYPESCRIPT) | Magnitude: 17.78 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Branches & Conditionals (branch: 14), Imports & Includes (import: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `package/src/index.ts` (TYPESCRIPT) | Magnitude: 54.36 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 146), Structural Keywords (return/def/void/export) (structural_boundaries: 77), Imports & Includes (import: 35), Public / Exported Surface (api: 31)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `package/src/stream-decoder.ts` (TYPESCRIPT) | Magnitude: 90.26 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), State Mutation (state_mutation: 22), Variable Declarations (core_var_decl: 12), Branches & Conditionals (branch: 11)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `package/src/orca.ts` -> **Severity: 11.188** (Bridge: 0.112 * Flux: 99.8685%)
- `package/src/call-interface.ts` -> **Severity: 7.165** (Bridge: 0.0739 * Flux: 96.9524%)
- `package/src/channelz.ts` -> **Severity: 6.199** (Bridge: 0.0885 * Flux: 70.0772%)
- `package/src/server-call.ts` -> **Severity: 5.202** (Bridge: 0.1044 * Flux: 49.816%)
- `package/src/internal-channel.ts` -> **Severity: 2.552** (Bridge: 0.0259 * Flux: 98.3537%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `package/src/logging.ts` -> **Severity: 12.886** (Embedded: 0.1903 * Error Risk: 67.7104%)
- `package/src/constants.ts` -> **Severity: 12.177** (Embedded: 0.2408 * Error Risk: 50.5714%)
- `package/src/call-interface.ts` -> **Severity: 12.082** (Embedded: 0.2039 * Error Risk: 59.2701%)
- `package/src/metadata.ts` -> **Severity: 11.241** (Embedded: 0.1903 * Error Risk: 59.0846%)
- `package/src/channel-options.ts` -> **Severity: 9.14** (Embedded: 0.1658 * Error Risk: 55.1196%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `package/src/logging.ts` -> **Severity: 1731.113** (Blast Radius: 21.306 * Doc Risk: 81.25%)
- `package/src/call-interface.ts` -> **Severity: 1525.666** (Blast Radius: 18.308 * Doc Risk: 83.3333%)
- `package/src/channel-options.ts` -> **Severity: 1348.1** (Blast Radius: 13.481 * Doc Risk: 100.0%)
- `package/src/error.ts` -> **Severity: 1110.1** (Blast Radius: 11.101 * Doc Risk: 100.0%)
- `package/src/metadata.ts` -> **Severity: 985.477** (Blast Radius: 25.774 * Doc Risk: 38.2353%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2661 call pairs -- scoped 46.7%, unique 0.0%, ambiguous 18.8%, external 34.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 2661 | 46.7% | 0.0% | 18.8% | 34.5% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 63 source files by call graph, 0 headers by include count, 111 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `package/src/metadata.ts` | 27 | 52 | 65 |
| `package/src/subchannel-address.ts` | 18 | 54 | 81 |
| `package/src/uri-parser.ts` | 13 | 26 | 18 |
| `package/src/logging.ts` | 11 (+13 possible) | 13 | 16 |
| `package/src/server.ts` | 8 | 7 | 32 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @grpc/proto-loader | 37 | 37 | 0 |
| @js-sdsl/ordered-map | 1 | 1 | 0 |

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
