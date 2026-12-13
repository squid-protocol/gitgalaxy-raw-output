# ARCHITECTURAL_BRIEF: websockets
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
- **Scope:** 74 analyzed artifact(s), 13717 LOC.
- **Load-bearing artifact:** `websockets-16.0/src/websockets/exceptions.py` -- 38 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `websockets-16.0/src/websockets/asyncio/client.py` -- pulls in 27 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `websockets-16.0/src/websockets/legacy/protocol.py` at magnitude 1102.58 (structural weight, not risk).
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
| Total Artifacts | 81 |
| Analyzed Artifacts (Scanned) | 74 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 7 |
| Total LOC | 13717 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 91.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2512 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1939 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 24.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.9324 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 8 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 68 | 13562 | 91.9% |
| PLAINTEXT | 5 | 0 | 6.8% |
| C | 1 | 155 | 1.4% |

## 4.1 SOURCE ENCODINGS
All 74 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 23%, Parameter Forwarders Files 20%, Large Core Modules (2) 18%, Data / Markup / Trivial 14%, Declarative / Non-Code 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 69 | 93.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 5 | 6.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 7*

**Composition by Extension & Reason:**
- `no_extension`: 2x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rst`: 1x Excluded (Unsupported Extension: '.rst')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 29.8 | 31.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 53.0 | 57.5 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 92.2 | 2.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 22.0 | 2.4 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 97.1 | 36.5 | 40.7 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 25.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 58.4 | 99.8 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 11.8 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 57.1 | 64.7 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 289 | 36 | 9 | `websockets-16.0/tests/test_protocol.py` |
| cleanup | 364 | 33 | 12 | `websockets-16.0/tests/test_protocol.py` |
| guards | 638 | 37 | 22 | `websockets-16.0/src/websockets/legacy/protocol.py` |
| danger | 665 | 60 | 27 | `websockets-16.0/src/websockets/legacy/protocol.py` |
| concurrency | 627 | 28 | 27 | `websockets-16.0/src/websockets/legacy/protocol.py` |
| connectivity | 1179 | 61 | 41 | `websockets-16.0/tests/test_protocol.py` |
| io | 38 | 14 | 1 | `websockets-16.0/src/websockets/cli.py` |
| crypto | 10 | 9 | 1 | `websockets-16.0/src/websockets/sync/server.py` |
| ipc | 4 | 1 | 0 | `websockets-16.0/src/websockets/version.py` |
| time | 6 | 3 | 0 | `websockets-16.0/src/websockets/legacy/protocol.py` |
| serialization | 0 | 0 | 0 | - |
| regex | 34 | 8 | 1 | `websockets-16.0/src/websockets/headers.py` |
| events | 100 | 14 | 5 | `websockets-16.0/src/websockets/legacy/protocol.py` |
| tests | 1623 | 18 | 40 | `websockets-16.0/tests/test_protocol.py` |
| docs | 563 | 41 | 25 | `websockets-16.0/tests/test_server.py` |
| debt | 28 | 15 | 1 | `websockets-16.0/src/websockets/legacy/protocol.py` |
| mutation | 4446 | 60 | 161 | `websockets-16.0/tests/test_protocol.py` |
| dead_code | 389 | 19 | 7 | `websockets-16.0/tests/test_protocol.py` |
| credential | 0 | 0 | 0 | - |
| threat | 217 | 5 | 0 | `websockets-16.0/tests/test_protocol.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0625**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `websockets-16.0/src/websockets/cli.py` (Hits: 10)
- `websockets-16.0/src/websockets/sync/client.py` (Hits: 5)
- `websockets-16.0/src/websockets/frames.py` (Hits: 5)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **exceptions.py** (`websockets-16.0/src/websockets/exceptions.py`) — 38 inbound connections
2. **typing.py** (`websockets-16.0/src/websockets/typing.py`) — 25 inbound connections
3. **datastructures.py** (`websockets-16.0/src/websockets/datastructures.py`) — 22 inbound connections
4. **http11.py** (`websockets-16.0/src/websockets/http11.py`) — 21 inbound connections
5. **frames.py** (`websockets-16.0/src/websockets/frames.py`) — 19 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **client.py** (`websockets-16.0/src/websockets/asyncio/client.py`) — 27 outbound dependencies
2. **server.py** (`websockets-16.0/src/websockets/sync/server.py`) — 26 outbound dependencies
3. **client.py** (`websockets-16.0/src/websockets/legacy/client.py`) — 25 outbound dependencies
4. **server.py** (`websockets-16.0/src/websockets/legacy/server.py`) — 25 outbound dependencies
5. **protocol.py** (`websockets-16.0/src/websockets/legacy/protocol.py`) — 23 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `connect` **(Many-Argument Workhorses)** (@ `websockets-16.0/src/websockets/sync/client.py`) -> Impact: **171.4** | LOC: 263
- `serve` **(Many-Argument Workhorses)** (@ `websockets-16.0/src/websockets/sync/server.py`) -> Impact: **101.3** | LOC: 299
- `__init__` **(Many-Argument Workhorses)** (@ `websockets-16.0/src/websockets/legacy/client.py`) -> Impact: **95.7** | LOC: 126
- `send` **(Many-Argument Workhorses)** (@ `websockets-16.0/src/websockets/asyncio/connection.py`) -> Impact: **86.8** | LOC: 215
- `__init__` **(Many-Argument Workhorses)** (@ `websockets-16.0/src/websockets/legacy/server.py`) -> Impact: **79.7** | LOC: 125
- `send` **(Many-Argument Workhorses)** (@ `websockets-16.0/src/websockets/sync/connection.py`) -> Impact: **62.0** | LOC: 159
- `__init__` **(Many-Argument Workhorses)** (@ `websockets-16.0/src/websockets/asyncio/server.py`) -> Impact: **54.3** | LOC: 127
- `process_request_params` **(Many-Argument Workhorses)** (@ `websockets-16.0/src/websockets/extensions/permessage_deflate.py`) -> Impact: **45.6** | LOC: 112
- `process_response_params` **(Many-Argument Workhorses)** (@ `websockets-16.0/src/websockets/extensions/permessage_deflate.py`) -> Impact: **43.2** | LOC: 104
- `__init__` **(Many-Argument Workhorses)** (@ `websockets-16.0/src/websockets/legacy/protocol.py`) -> Impact: **43.1** | LOC: 142

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `websockets-16.0/src/websockets/legacy` | 9 | 2906.72 | 39.33% | 2.28% |
| `websockets-16.0/src/websockets` | 23 | 2780.08 | 33.11% | 6.8% |
| `websockets-16.0/src/websockets/asyncio` | 8 | 2546.34 | 53.86% | 1.2% |
| `websockets-16.0/tests` | 18 | 2494.46 | 9.54% | 0.0% |
| `websockets-16.0/src/websockets/sync` | 7 | 1699.58 | 39.82% | 2.37% |
| `websockets-16.0/src/websockets/extensions` | 3 | 480.54 | 15.38% | 0.0% |
| `websockets-16.0` | 2 | 24.56 | 6.08% | 0.0% |
| `websockets-16.0/src/websockets.egg-info` | 4 | 4.58 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `websockets-16.0/src/websockets/exceptions.py` -> **92.2379%** Exposure
- `websockets-16.0/src/websockets/sync/router.py` -> **16.5889%** Exposure
- `websockets-16.0/src/websockets/datastructures.py` -> **14.2366%** Exposure
- `websockets-16.0/src/websockets/speedups.c` -> **13.5306%** Exposure
- `websockets-16.0/src/websockets/asyncio/connection.py` -> **9.6173%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `websockets-16.0/src/websockets/asyncio/async_timeout.py` -> **100.0%** Exposure
- `websockets-16.0/src/websockets/asyncio/messages.py` -> **100.0%** Exposure
- `websockets-16.0/src/websockets/legacy/client.py` -> **100.0%** Exposure
- `websockets-16.0/src/websockets/legacy/framing.py` -> **100.0%** Exposure
- `websockets-16.0/src/websockets/legacy/http.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `websockets-16.0/tests/test_protocol.py` -> **168** Orphaned Functions | **0** Duplicates
- `websockets-16.0/tests/test_server.py` -> **55** Orphaned Functions | **0** Duplicates
- `websockets-16.0/tests/test_client.py` -> **42** Orphaned Functions | **0** Duplicates
- `websockets-16.0/tests/test_http11.py` -> **28** Orphaned Functions | **3** Duplicates
- `websockets-16.0/tests/test_datastructures.py` -> **25** Orphaned Functions | **4** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `371` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `websockets-16.0/src/websockets/legacy/protocol.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.458)
- **Top Global Matches:** file_cluster_12: 7.458, file_cluster_5: 8.813, file_cluster_7: 10.205
- **Magnitude:** 1102.58 | **LOC:** 1636 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **23**; blast radius 6.313; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.8%)
- **Documentation Coverage:** 46.1538% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 43.1)
  * `broadcast` **(Many-Argument Workhorses)** (Impact: 30.4)
    * *Intent:* # broadcast() is defined in the protocol module even though it's primarily # used by servers and doc...
  * `read_message` **(Defensive Guards)** (Impact: 29.2)
    * *Intent:* """ Read a single message from the connection. Re-assemble data frames if the message is fragmented....
  * `read_data_frame` **(Defensive Guards)** (Impact: 27.3)
    * *Intent:* """ Read a single data frame from the connection. Process control frames received before the next da...
  * `send` **(Stateful Encapsulated Methods)** (Impact: 26.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 47 instances
* *Amplified Cascading Flux:* 77 instances
* *Async & Concurrency (weighted view):* 352
* *State Mutation (weighted view):* 278
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 144`, Structural Keywords (return/def/void/export) `structural_boundaries: 208`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 124`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 46`, Async & Concurrency `concurrency: 117`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 66`, Documentation Blocks `doc: 38`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.313
  * `Betweenness (structural):` 0.00267 | `Closeness (structural):` 0.031133
  * `Imports (Out-Degree: 8):` ..asyncio.compatibility, ..datastructures, ..exceptions, ..extensions, ..frames, ..protocol, ..typing, .framing...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `websockets-16.0/tests/test_protocol.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.82)
- **Top Global Matches:** file_cluster_15: 9.82, file_cluster_13: 10.711, file_cluster_11: 10.919
- **Magnitude:** 836.38 | **LOC:** 1909 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 5.446; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (36.4%), Connectivity (formerly Api Exposure) (14.1%), Complexity Load (formerly Cognitive Load) (10.1%)
- **Documentation Coverage:** 97.9167% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assertFrameSent` **(Many-Argument Workhorses)** (Impact: 12.4)
    * *Intent:* """ Outgoing data for ``connection`` contains the given frame. ``frame`` may be ``None`` if no frame...
  * `assertConnectionClosing` **(Many-Argument Workhorses)** (Impact: 5.1)
    * *Intent:* """ Incoming data caused the "Start the WebSocket Closing Handshake" process. """
  * `assertConnectionFailing` **(Many-Argument Workhorses)** (Impact: 5.1)
    * *Intent:* """ Incoming data caused the "Fail the WebSocket Connection" process. """
  * `assertFrameReceived` **(Parameter Forwarders)** (Impact: 4.5)
    * *Intent:* """ Incoming data for ``connection`` contains the given frame. ``frame`` may be ``None`` if no frame...
  * `test_client_receive_ping_pong_in_fragmented_message` **(I/O & Config Routines)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 227
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 313`, Calls & Signatures With Arguments `args: 192`, Function Declarations `func_start: 192`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 213`, Unreferenced Definitions `unreferenced_by_name: 168`
* *Architecture:* Public / Exported Surface `api: 208`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 18`, Test Assertions `test: 670`, Resource Cleanup (close/free/dispose) `cleanup: 59`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.446
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .extensions.utils, .test_frames, logging, unittest, unittest.mock, websockets.exceptions, websockets.frames, websockets.protocol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `websockets-16.0/src/websockets/asyncio/connection.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.343)
- **Top Global Matches:** file_cluster_12: 8.343, file_cluster_5: 8.539, file_cluster_7: 10.806
- **Magnitude:** 807.66 | **LOC:** 1248 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **20**; blast radius 8.905; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (69.3%)
- **Documentation Coverage:** 51.8987% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(Many-Argument Workhorses)** (Impact: 86.8)
  * `broadcast` **(Many-Argument Workhorses)** (Impact: 34.9)
    * *Intent:* # The WebSocket protocol has its own closing handshake: endpoints close # the TCP or TLS connection ...
  * `send_context` **(Many-Argument Workhorses)** (Impact: 24.1)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 21.3)
  * `ping` **(Many-Argument Workhorses)** (Impact: 14.8)
    * *Intent:* """ Send a Ping_. .. _Ping: https://datatracker.ietf.org/doc/html/rfc6455#section-5.5.2 A ping may s...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 23 instances
* *Amplified Cascading Flux:* 68 instances
* *Async & Concurrency (weighted view):* 194
* *State Mutation (weighted view):* 217
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 156`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 81`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 41`, Async & Concurrency `concurrency: 79`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 62`, Documentation Blocks `doc: 29`, Resource Cleanup (close/free/dispose) `cleanup: 33`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.905
  * `Betweenness (structural):` 0.011818 | `Closeness (structural):` 0.175885
  * `Imports (Out-Degree: 7):` ..exceptions, ..frames, ..http11, ..protocol, ..typing, .compatibility, .messages, __future__...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `websockets-16.0/src/websockets/legacy/server.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.611)
- **Top Global Matches:** file_cluster_5: 6.611, file_cluster_12: 8.662, file_cluster_7: 10.198
- **Magnitude:** 716.18 | **LOC:** 1192 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **25**; blast radius 8.423; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.9%)
- **Documentation Coverage:** 52.6316% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 79.7)
  * `handshake` **(Many-Argument Workhorses)** (Impact: 31.6)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 24.6)
  * `handler` **(Defensive Guards)** (Impact: 22.7)
    * *Intent:* """ Handle the lifecycle of a WebSocket connection. Since this method doesn't have a caller able to ...
  * `process_extensions` **(Many-Argument Workhorses)** (Impact: 17.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 18 instances
* *Amplified Cascading Flux:* 68 instances
* *Async & Concurrency (weighted view):* 144
* *State Mutation (weighted view):* 230
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 74`, Structural Keywords (return/def/void/export) `structural_boundaries: 136`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 94`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 26`, Async & Concurrency `concurrency: 54`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 25`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.423
  * `Betweenness (structural):` 0.010274 | `Closeness (structural):` 0.020548
  * `Imports (Out-Degree: 14):` ..asyncio.compatibility, ..datastructures, ..exceptions, ..extensions, ..extensions.permessage_deflate, ..headers, ..http11, ..protocol...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `websockets-16.0/src/websockets/asyncio/server.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.021)
- **Top Global Matches:** file_cluster_5: 7.021, file_cluster_12: 8.164, file_cluster_0: 10.193
- **Magnitude:** 561.74 | **LOC:** 998 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **22**; blast radius 10.634; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (66.1%)
- **Documentation Coverage:** 51.8519% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 54.3)
  * `handshake` **(Many-Argument Workhorses)** (Impact: 33.8)
  * `basic_auth` **(Many-Argument Workhorses)** (Impact: 25.6)
  * `_close` **(Many-Argument Workhorses)** (Impact: 15.9)
  * `wrap` **(Compute Cores)** (Impact: 11.7)
    * *Intent:* """ Attach to a given :class:`asyncio.Server`. Since :meth:`~asyncio.loop.create_server` doesn't sup...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 20 instances
* *Amplified Cascading Flux:* 40 instances
* *Async & Concurrency (weighted view):* 154
* *State Mutation (weighted view):* 141
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 129`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 61`
* *Architecture:* Public / Exported Surface `api: 26`, Async & Concurrency `concurrency: 54`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 22`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.634
  * `Betweenness (structural):` 0.022094 | `Closeness (structural):` 0.200551
  * `Imports (Out-Degree: 11):` ..exceptions, ..extensions.base, ..extensions.permessage_deflate, ..frames, ..headers, ..http11, ..protocol, ..server...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `websockets-16.0/src/websockets/legacy/client.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.244)
- **Top Global Matches:** file_cluster_4: 8.244, file_cluster_12: 10.36, file_cluster_5: 10.586
- **Magnitude:** 540.98 | **LOC:** 704 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **25**; blast radius 5.446; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.0%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 95.7)
  * `handshake` **(Many-Argument Workhorses)** (Impact: 33.0)
  * `process_extensions` **(Many-Argument Workhorses)** (Impact: 17.4)
  * `handle_redirect` **(Stateful Encapsulated Methods)** (Impact: 16.0)
    * *Intent:* # Update the state of this instance to connect to a new URI. old_uri = self._uri old_wsuri = self._w...
  * `process_subprotocol` **(Compute Cores)** (Impact: 12.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 62 instances
* *Async & Concurrency (weighted view):* 90
* *State Mutation (weighted view):* 212
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 88`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 88`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 25`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.446
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` ..asyncio.compatibility, ..datastructures, ..exceptions, ..extensions, ..extensions.permessage_deflate, ..headers, ..http11, ..typing...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `websockets-16.0/src/websockets/asyncio/client.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.84)
- **Top Global Matches:** file_cluster_12: 7.84, file_cluster_5: 8.742, file_cluster_4: 9.271
- **Magnitude:** 530.38 | **LOC:** 805 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **27**; blast radius 8.514; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 81.3953% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_connection` **(Compute Cores)** (Impact: 41.6)
    * *Intent:* """Create TCP or Unix connection."""
  * `__init__` **(Many-Argument Workhorses)** (Impact: 31.2)
  * `process_redirect` **(Many-Argument Workhorses)** (Impact: 25.5)
    * *Intent:* """ Determine whether a connection error is a redirect that can be followed. Return the new URI if i...
  * `__await_impl__` **(Defensive Guards)** (Impact: 12.0)
  * `process_exception` **(Defensive Guards)** (Impact: 10.6)
    * *Intent:* """ Determine whether a connection error is retryable or fatal. When reconnecting automatically with...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 22 instances
* *Amplified Cascading Flux:* 39 instances
* *Async & Concurrency (weighted view):* 153
* *State Mutation (weighted view):* 150
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 72`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 43`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.514
  * `Betweenness (structural):` 0.034429 | `Closeness (structural):` 0.194618
  * `Imports (Out-Degree: 14):` ..client, ..datastructures, ..exceptions, ..extensions.base, ..extensions.permessage_deflate, ..headers, ..http11, ..protocol...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `websockets-16.0/src/websockets/sync/connection.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.901)
- **Top Global Matches:** file_cluster_5: 7.901, file_cluster_12: 8.082, file_cluster_7: 10.192
- **Magnitude:** 497.02 | **LOC:** 1079 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **19**; blast radius 6.376; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (68.3%), Guard Balance (formerly Safety Score) (57.5%)
- **Documentation Coverage:** 44.1176% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(Many-Argument Workhorses)** (Impact: 62.0)
  * `send_context` **(Many-Argument Workhorses)** (Impact: 22.7)
  * `recv_events` **(Compute Cores)** (Impact: 19.4)
    * *Intent:* """ Read incoming data from the socket and process events. Run this method in a thread as long as th...
  * `ping` **(Many-Argument Workhorses)** (Impact: 17.0)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 15.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 42 instances
* *Async & Concurrency (weighted view):* 49
* *State Mutation (weighted view):* 144
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 80`, Structural Keywords (return/def/void/export) `structural_boundaries: 141`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 60`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 36`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Documentation Blocks `doc: 29`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 31`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.376
  * `Betweenness (structural):` 0.000951 | `Closeness (structural):` 0.030822
  * `Imports (Out-Degree: 7):` ..exceptions, ..frames, ..http11, ..protocol, ..typing, .messages, .utils, __future__...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `websockets-16.0/src/websockets/extensions/permessage_deflate.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.538)
- **Top Global Matches:** file_cluster_8: 7.538, file_cluster_6: 15.534, file_cluster_3: 22.844
- **Magnitude:** 443.82 | **LOC:** 700 | **CtrlFlow:** 28.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **8**; blast radius 8.582; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 80.9524% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_request_params` **(Many-Argument Workhorses)** (Impact: 45.6)
  * `process_response_params` **(Many-Argument Workhorses)** (Impact: 43.2)
  * `decode` **(Many-Argument Workhorses)** (Impact: 39.6)
  * `_extract_parameters` **(Many-Argument Workhorses)** (Impact: 39.3)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 27.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 144
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 60`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.582
  * `Betweenness (structural):` 0.001639 | `Closeness (structural):` 0.180717
  * `Imports (Out-Degree: 4):` ..exceptions, ..frames, ..typing, .base, __future__, collections.abc, typing, zlib
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `websockets-16.0/src/websockets/sync/client.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.134)
- **Top Global Matches:** file_cluster_12: 9.134, file_cluster_4: 9.414, file_cluster_5: 10.11
- **Magnitude:** 440.4 | **LOC:** 634 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **23**; blast radius 5.446; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.6%), Guard Balance (formerly Safety Score) (67.1%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `connect` **(Many-Argument Workhorses)** (Impact: 171.4)
  * `run_io` **(Defensive Guards)** (Impact: 15.4)
  * `connect_http_proxy` **(Many-Argument Workhorses)** (Impact: 13.1)
  * `handshake` **(Many-Argument Workhorses)** (Impact: 12.5)
  * `read_connect_response` **(Defensive Guards)** (Impact: 12.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 42 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 143
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 59`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.446
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` ..client, ..datastructures, ..exceptions, ..extensions.base, ..extensions.permessage_deflate, ..headers, ..http11, ..protocol...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `websockets-16.0/tests/test_server.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.174)
- **Top Global Matches:** file_cluster_15: 7.174, file_cluster_13: 7.961, file_cluster_11: 8.149
- **Magnitude:** 427.56 | **LOC:** 965 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 5.446; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.9%), Complexity Load (formerly Cognitive Load) (13.8%), Connectivity (formerly Api Exposure) (12.3%)
- **Documentation Coverage:** 1.6393% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_invalid_key` **(Compute Cores)** (Impact: 5.2)
    * *Intent:* """Handshake fails when the Sec-WebSocket-Key header is invalid."""
  * `assertHandshakeError` **(Type Conversions)** (Impact: 5.0)
    * *Intent:* """Assert that the opening handshake failed with the given exception."""
  * `optional_chat` **(Annotated & Test Methods)** (Impact: 3.6)
  * `test_send_response_without_accept_or_reject` **(State Mutators)** (Impact: 3.3)
    * *Intent:* """Server doesn't accept or reject and sends a failed response."""
  * `test_send_response_after_failed_accept` **(Parameter Forwarders)** (Impact: 2.9)
    * *Intent:* """Server accepts a handshake request but sends a failed response."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 206
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 109`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 192`, Unreferenced Definitions `unreferenced_by_name: 55`
* *Architecture:* Public / Exported Surface `api: 67`, Imports & Includes `import: 16`
* *Defense:* Documentation Blocks `doc: 64`, Test Assertions `test: 229`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.446
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` .extensions.utils, .test_utils, .utils, http, logging, re, sys, unittest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `websockets-16.0/src/websockets/sync/server.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.374)
- **Top Global Matches:** file_cluster_5: 8.374, file_cluster_12: 9.035, file_cluster_7: 10.689
- **Magnitude:** 377.52 | **LOC:** 766 | **CtrlFlow:** 11.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **26**; blast radius 7.76; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (65.9%), Concurrency Surface (formerly Concurrency) (63.9%), Guard Balance (formerly Safety Score) (61.1%)
- **Documentation Coverage:** 69.2308% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `serve` **(Many-Argument Workhorses)** (Impact: 101.3)
  * `handshake` **(Many-Argument Workhorses)** (Impact: 28.5)
  * `basic_auth` **(Many-Argument Workhorses)** (Impact: 23.4)
  * `conn_handler` **(Defensive Guards)** (Impact: 13.6)
    * *Intent:* # Define request handler # Calculate timeouts on the TLS and WebSocket handshakes. # The TLS timeout...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 7.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 31 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 111
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 49`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 13`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.76
  * `Betweenness (structural):` 0.004788 | `Closeness (structural):` 0.013699
  * `Imports (Out-Degree: 11):` ..exceptions, ..extensions.base, ..extensions.permessage_deflate, ..frames, ..headers, ..http11, ..protocol, ..server...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `websockets-16.0/src/websockets/protocol.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.462)
- **Top Global Matches:** file_cluster_4: 7.462, file_cluster_12: 8.034, file_cluster_15: 9.152
- **Magnitude:** 375.64 | **LOC:** 769 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **11**; blast radius 24.555; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (76.8%), Guard Balance (formerly Safety Score) (68.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 17.3913% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `recv_frame` **(Many-Argument Workhorses)** (Impact: 33.4)
    * *Intent:* """ Process an incoming frame. """
  * `parse` **(Defensive Guards)** (Impact: 19.5)
    * *Intent:* # Private methods for receiving data. """ Parse incoming data into frames. :meth:`receive_data` and ...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 15.7)
  * `fail` **(Many-Argument Workhorses)** (Impact: 14.3)
    * *Intent:* """ `Fail the WebSocket connection`_. .. _Fail the WebSocket connection: https://datatracker.ietf.or...
  * `send_close` **(Many-Argument Workhorses)** (Impact: 11.8)
    * *Intent:* """ Send a `Close frame`_. .. _Close frame: https://datatracker.ietf.org/doc/html/rfc6455#section-5....
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 150
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 68`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 27`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 24.555
  * `Betweenness (structural):` 0.018493 | `Closeness (structural):` 0.263123
  * `Imports (Out-Degree: 6):` .exceptions, .extensions, .frames, .http11, .streams, .typing, __future__, collections.abc...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `websockets-16.0/src/websockets/frames.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.706)
- **Top Global Matches:** file_cluster_9: 7.706, file_cluster_12: 7.77, file_cluster_15: 9.034
- **Magnitude:** 337.12 | **LOC:** 432 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **14**; blast radius 67.644; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (79.8%), Connectivity (formerly Api Exposure) (65.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 28.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 40.3)
  * `serialize` **(Many-Argument Workhorses)** (Impact: 30.9)
  * `__str__` **(Compute Cores)** (Impact: 20.8)
    * *Intent:* """ Return a human-readable representation of a frame. """
  * `check` **(Compute Cores)** (Impact: 10.7)
    * *Intent:* """ Check that reserved bits and opcode have acceptable values. Raises: ProtocolError: If a reserved...
  * `parse` **(Defensive Guards)** (Impact: 9.9)
    * *Intent:* """ Parse the payload of a close frame. Args: data: Payload of the close frame. Raises: ProtocolErro...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 194
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 84`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 11`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 67.644
  * `Betweenness (structural):` 0.120256 | `Closeness (structural):` 0.386946
  * `Imports (Out-Degree: 5):` .exceptions, .extensions, .speedups, .typing, .utils, __future__, collections.abc, dataclasses...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `websockets-16.0/src/websockets/headers.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.157)
- **Top Global Matches:** file_cluster_5: 7.157, file_cluster_12: 8.066, file_cluster_0: 9.914
- **Magnitude:** 280.28 | **LOC:** 587 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **9**; blast radius 17.577; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.0%), Connectivity (formerly Api Exposure) (59.8%)
- **Documentation Coverage:** 32.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_list` **(Many-Argument Workhorses)** (Impact: 21.1)
  * `build_host` **(Many-Argument Workhorses)** (Impact: 14.8)
  * `parse_extension_item_param` **(Many-Argument Workhorses)** (Impact: 11.7)
  * `validate_subprotocols` **(Defensive Guards)** (Impact: 7.7)
    * *Intent:* """ Validate that ``subprotocols`` is suitable for :func:`build_subprotocol`. """
  * `parse_authorization_basic` **(Defensive Guards)** (Impact: 6.5)
    * *Intent:* """ Parse an ``Authorization`` header for HTTP Basic Auth. Return a ``(username, password)`` tuple. ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 54`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 17.577
  * `Betweenness (structural):` 0.000761 | `Closeness (structural):` 0.217817
  * `Imports (Out-Degree: 2):` .exceptions, .typing, __future__, base64, binascii, collections.abc, ipaddress, re...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `websockets-16.0/src/websockets/asyncio/messages.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.602)
- **Top Global Matches:** file_cluster_5: 7.602, file_cluster_12: 8.001, file_cluster_0: 8.944
- **Magnitude:** 271.28 | **LOC:** 317 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 7.938; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (67.5%)
- **Documentation Coverage:** 44.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 23.7)
  * `get_iter` **(Many-Argument Workhorses)** (Impact: 19.0)
    * *Intent:* """ Stream the next message. Iterating the return value of :meth:`get_iter` asynchronously yields a ...
  * `get` **(Defensive Guards)** (Impact: 16.9)
    * *Intent:* """ Read the next message. :meth:`get` returns a single :class:`str` or :class:`bytes`. If the messa...
  * `maybe_pause` **(Compute Cores)** (Impact: 6.2)
    * *Intent:* """Pause the writer if queue is above the high water mark."""
  * `maybe_resume` **(Compute Cores)** (Impact: 6.2)
    * *Intent:* """Resume the writer if queue is below the low water mark."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 21 instances
* *Async & Concurrency (weighted view):* 61
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 34`
* *Architecture:* Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 12`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.938
  * `Betweenness (structural):` 0.000133 | `Closeness (structural):` 0.143626
  * `Imports (Out-Degree: 3):` ..exceptions, ..frames, ..typing, __future__, asyncio, codecs, collections, collections.abc...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `websockets-16.0/src/websockets/server.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.962)
- **Top Global Matches:** file_cluster_12: 7.962, file_cluster_5: 8.538, file_cluster_9: 9.822
- **Magnitude:** 269.72 | **LOC:** 590 | **CtrlFlow:** 13.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **18**; blast radius 9.186; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.1%), Connectivity (formerly Api Exposure) (57.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 52.381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_request` **(Defensive Guards)** (Impact: 22.6)
  * `process_extensions` **(Many-Argument Workhorses)** (Impact: 17.9)
  * `process_origin` **(Defensive Guards)** (Impact: 17.3)
    * *Intent:* """ Handle the Origin HTTP request header. Args: headers: WebSocket handshake request headers. Retur...
  * `accept` **(Many-Argument Workhorses)** (Impact: 16.7)
    * *Intent:* """ Create a handshake response to accept the connection. If the handshake request is valid and the ...
  * `send_response` **(Compute Cores)** (Impact: 12.0)
    * *Intent:* """ Send a handshake response to the client. Args: response: WebSocket handshake response event to s...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 128
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 54`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.186
  * `Betweenness (structural):` 0.01026 | `Closeness (structural):` 0.205565
  * `Imports (Out-Degree: 11):` .datastructures, .exceptions, .extensions, .headers, .http11, .imports, .protocol, .typing...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `websockets-16.0/tests/test_client.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.01)
- **Top Global Matches:** file_cluster_15: 6.01, file_cluster_13: 7.715, file_cluster_11: 7.884
- **Magnitude:** 257.3 | **LOC:** 686 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 5.446; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.7%), Connectivity (formerly Api Exposure) (12.4%), Complexity Load (formerly Cognitive Load) (6.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_port` **(Compute Cores)** (Impact: 3.6)
    * *Intent:* """connect() uses the port from the URI or the default port."""
  * `test_receive_failed_response` **(Many-Argument Workhorses)** (Impact: 3.5)
    * *Intent:* """Client receives a failed handshake response."""
  * `test_backoff` **(Type Conversions)** (Impact: 3.4)
    * *Intent:* """backoff() yields a random delay, then exponentially increasing delays."""
  * `test_receive_successful_response` **(State Mutators)** (Impact: 3.2)
    * *Intent:* """Client receives a successful handshake response."""
  * `test_send_request` **(Parameter Forwarders)** (Impact: 2.7)
    * *Intent:* """Client sends a handshake request."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 151`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 84`, Unreferenced Definitions `unreferenced_by_name: 42`
* *Architecture:* Public / Exported Surface `api: 56`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 53`, Test Assertions `test: 153`, Resource Cleanup (close/free/dispose) `cleanup: 34`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.446
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` .extensions.utils, .test_utils, .utils, contextlib, dataclasses, logging, types, unittest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `websockets-16.0/src/websockets/sync/messages.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.87)
- **Top Global Matches:** file_cluster_5: 6.87, file_cluster_12: 8.071, file_cluster_0: 9.874
- **Magnitude:** 236.62 | **LOC:** 349 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 6.22; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.2%), Connectivity (formerly Api Exposure) (62.4%)
- **Documentation Coverage:** 64.7059% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 23.9)
  * `get` **(Many-Argument Workhorses)** (Impact: 19.6)
    * *Intent:* """ Read the next message. :meth:`get` returns a single :class:`str` or :class:`bytes`. If the messa...
  * `get_iter` **(Many-Argument Workhorses)** (Impact: 18.7)
    * *Intent:* """ Stream the next message. Iterating the return value of :meth:`get_iter` yields a :class:`str` or...
  * `get_next_frame` **(Defensive Guards)** (Impact: 13.2)
    * *Intent:* # Helper to factor out the logic for getting the next frame from the # queue, while handling timeout...
  * `reset_queue` **(Defensive Guards)** (Impact: 7.8)
    * *Intent:* # Helper to put frames back into the queue after they were fetched. # This happens only when the que...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 25 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 85
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 35`
* *Architecture:* Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 7`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.22
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.027397
  * `Imports (Out-Degree: 4):` ..exceptions, ..frames, ..typing, .utils, __future__, codecs, queue, threading...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `websockets-16.0/src/websockets/http11.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.852)
- **Top Global Matches:** file_cluster_0: 8.852, file_cluster_15: 9.482, file_cluster_9: 9.839
- **Magnitude:** 207.78 | **LOC:** 439 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **11**; blast radius 54.898; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (60.1%), Connectivity (formerly Api Exposure) (58.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 73.6842% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read_body` **(Many-Argument Workhorses)** (Impact: 39.7)
  * `parse` **(Many-Argument Workhorses)** (Impact: 25.9)
  * `parse` **(Defensive Guards)** (Impact: 13.6)
  * `parse_headers` **(Defensive Guards)** (Impact: 10.9)
  * `parse_line` **(Defensive Guards)** (Impact: 4.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 88
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 42`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 54.898
  * `Betweenness (structural):` 0.010559 | `Closeness (structural):` 0.378051
  * `Imports (Out-Degree: 3):` .datastructures, .exceptions, .version, __future__, collections.abc, dataclasses, os, re...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `websockets-16.0/src/websockets/asyncio/async_timeout.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.33)
- **Top Global Matches:** file_cluster_0: 7.33, file_cluster_16: 8.965, file_cluster_12: 8.985
- **Magnitude:** 199.84 | **LOC:** 283 | **CtrlFlow:** 15.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 13.439; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.9%)
- **Documentation Coverage:** 57.5758% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(Stateful Encapsulated Methods)** (Impact: 9.7)
    * *Intent:* """Set deadline to absolute value. deadline argument points on the time in the same clock system as ...
  * `_reschedule` **(Encapsulated Accessors)** (Impact: 7.8)
  * `__init__` **(Encapsulated Accessors)** (Impact: 6.6)
  * `_do_exit` **(Encapsulated Accessors)** (Impact: 5.7)
  * `timeout` **(Compute Cores)** (Impact: 5.2)
    * *Intent:* """timeout context manager. Useful in cases when you want to apply timeout logic around block of cod...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 20 instances
* *Async & Concurrency (weighted view):* 39
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 33`
* *Architecture:* Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 13.439
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.151618
  * `Imports (Out-Degree: 0):` asyncio, enum, sys, types, typing, warnings
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `websockets-16.0/tests/test_frames.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.219)
- **Top Global Matches:** file_cluster_15: 7.219, file_cluster_13: 8.135, file_cluster_11: 8.476
- **Magnitude:** 199.82 | **LOC:** 437 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 6.603; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (77.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (36.2%), Complexity Load (formerly Cognitive Load) (4.2%)
- **Documentation Coverage:** 94.8276% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assertFrameData` **(Many-Argument Workhorses)** (Impact: 5.7)
    * *Intent:* """ Serializing frame yields data. Parsing data yields frame. """
  * `test_bad_reserved_bits` **(Parameter Forwarders)** (Impact: 3.1)
  * `test_good_opcode` **(Type Conversions)** (Impact: 3.1)
  * `test_bad_opcode` **(Type Conversions)** (Impact: 3.1)
  * `parse` **(Parameter Forwarders)** (Impact: 3.0)
    * *Intent:* """ Parse a frame from a bytestring. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 63`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 3`, Test Assertions `test: 123`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.603
  * `Betweenness (structural):` 9.5e-05 | `Closeness (structural):` 0.013699
  * `Imports (Out-Degree: 3):` .utils, codecs, dataclasses, unittest, unittest.mock, websockets.exceptions, websockets.frames, websockets.streams
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `websockets-16.0/src/websockets/client.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.897)
- **Top Global Matches:** file_cluster_12: 7.897, file_cluster_9: 9.261, file_cluster_5: 9.333
- **Magnitude:** 196.08 | **LOC:** 392 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **16**; blast radius 8.465; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.4%), Connectivity (formerly Api Exposure) (54.5%)
- **Documentation Coverage:** 37.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_response` **(Defensive Guards)** (Impact: 21.3)
    * *Intent:* """ Check a handshake response. Args: request: WebSocket handshake response received from the server...
  * `process_extensions` **(Many-Argument Workhorses)** (Impact: 17.5)
    * *Intent:* """ Handle the Sec-WebSocket-Extensions HTTP response header. Check that each extension is supported...
  * `process_subprotocol` **(Compute Cores)** (Impact: 12.1)
    * *Intent:* """ Handle the Sec-WebSocket-Protocol HTTP response header. If provided, check that it contains exac...
  * `connect` **(Compute Cores)** (Impact: 10.2)
    * *Intent:* """ Create a handshake request to open a connection. You must send the handshake request with :meth:...
  * `parse` **(Defensive Guards)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 43`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.465
  * `Betweenness (structural):` 0.006661 | `Closeness (structural):` 0.200551
  * `Imports (Out-Degree: 11):` .datastructures, .exceptions, .extensions, .headers, .http11, .imports, .protocol, .typing...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `websockets-16.0/src/websockets/cli.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.486)
- **Top Global Matches:** file_cluster_12: 7.486, file_cluster_5: 8.203, file_cluster_7: 8.801
- **Magnitude:** 186.36 | **LOC:** 179 | **CtrlFlow:** 7.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 11.618; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (99.7%), Connectivity (formerly Api Exposure) (63.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Defensive Guards)** (Impact: 7.4)
  * `interactive_client` **(Defensive Guards)** (Impact: 6.2)
  * `print_incoming_messages` **(Defensive Guards)** (Impact: 6.0)
  * `send_outgoing_messages` **(Defensive Guards)** (Impact: 4.1)
  * `parse` **(Generic / Templated Code)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 6 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 104
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 14`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 24`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.618
  * `Betweenness (structural):` 0.008333 | `Closeness (structural):` 0.027397
  * `Imports (Out-Degree: 7):` .asyncio.client, .asyncio.messages, .exceptions, .frames, .streams, .version, __future__, argparse...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `websockets-16.0/src/websockets/legacy/http.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.737)
- **Top Global Matches:** file_cluster_15: 7.737, file_cluster_0: 9.333, file_cluster_16: 9.383
- **Magnitude:** 174.54 | **LOC:** 202 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 9.611; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (58.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read_headers` **(Defensive Guards)** (Impact: 10.4)
    * *Intent:* """ Read HTTP headers from ``stream``. Non-ASCII characters are represented with surrogate escapes. ...
  * `read_response` **(Defensive Guards)** (Impact: 8.2)
    * *Intent:* """ Read an HTTP/1.1 response and return ``(status_code, reason, headers)``. ``reason`` and ``header...
  * `read_request` **(Defensive Guards)** (Impact: 6.6)
    * *Intent:* """ Read an HTTP/1.1 GET request and return ``(path, headers)``. ``path`` isn't URL-decoded or valid...
  * `read_line` **(Compute Cores)** (Impact: 5.0)
    * *Intent:* """ Read a single line from ``stream``. CRLF is stripped from the return value. """
  * `d` **(Parameter Forwarders)** (Impact: 1.7)
    * *Intent:* """ Decode a bytestring for interpolating into an error message. """
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 90
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 22`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 15`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.611
  * `Betweenness (structural):` 0.009513 | `Closeness (structural):` 0.047945
  * `Imports (Out-Degree: 2):` ..datastructures, ..exceptions, __future__, asyncio, os, re
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `websockets-16.0/tests/test_uri.py` (PYTHON) | Magnitude: 22.8 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Test Assertions (test: 10), Public / Exported Surface (api: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `websockets-16.0/tests/test_exports.py` (PYTHON) | Magnitude: 26.2 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Imports & Includes (import: 11), Test Assertions (test: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `websockets-16.0/src/websockets/frames.py` (PYTHON) | Magnitude: 337.12 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 220), Variable Declarations (core_var_decl: 88), State Mutation (state_mutation: 84), snake_case Names (design_snake_case: 57)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `websockets-16.0/src/websockets/frames.py` -> **Severity: 12.026** (Bridge: 0.1203 * Flux: 100.0%)
- `websockets-16.0/src/websockets/exceptions.py` -> **Severity: 7.045** (Bridge: 0.0709 * Flux: 99.3058%)
- `websockets-16.0/src/websockets/asyncio/client.py` -> **Severity: 3.443** (Bridge: 0.0344 * Flux: 99.9969%)
- `websockets-16.0/src/websockets/asyncio/server.py` -> **Severity: 2.209** (Bridge: 0.0221 * Flux: 99.9919%)
- `websockets-16.0/src/websockets/protocol.py` -> **Severity: 1.849** (Bridge: 0.0185 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `websockets-16.0/src/websockets/frames.py` -> **Severity: 30.879** (Embedded: 0.3869 * Error Risk: 79.8012%)
- `websockets-16.0/src/websockets/exceptions.py` -> **Severity: 28.764** (Embedded: 0.5221 * Error Risk: 55.0954%)
- `websockets-16.0/src/websockets/typing.py` -> **Severity: 28.64** (Embedded: 0.3967 * Error Risk: 72.1976%)
- `websockets-16.0/src/websockets/datastructures.py` -> **Severity: 26.54** (Embedded: 0.3673 * Error Risk: 72.2535%)
- `websockets-16.0/src/websockets/imports.py` -> **Severity: 25.679** (Embedded: 0.321 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `websockets-16.0/src/websockets/exceptions.py` -> **Severity: 9591.0** (Blast Radius: 95.91 * Doc Risk: 100.0%)
- `websockets-16.0/src/websockets/http11.py` -> **Severity: 4045.115** (Blast Radius: 54.898 * Doc Risk: 73.6842%)
- `websockets-16.0/src/websockets/datastructures.py` -> **Severity: 3925.236** (Blast Radius: 51.33 * Doc Risk: 76.4706%)
- `websockets-16.0/src/websockets/imports.py` -> **Severity: 2843.501** (Blast Radius: 39.809 * Doc Risk: 71.4286%)
- `websockets-16.0/src/websockets/version.py` -> **Severity: 2514.9** (Blast Radius: 25.149 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 4414 call pairs -- scoped 49.5%, unique 0.0%, ambiguous 4.9%, external 45.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 4387 | 49.8% | 0.0% | 4.9% | 45.3% |
| c | 27 | 3.7% | 0.0% | 0.0% | 96.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 58 source files by call graph, 0 headers by include count, 16 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `websockets-16.0/src/websockets/datastructures.py` | 17 (+2 possible) | 72 | 92 |
| `websockets-16.0/src/websockets/exceptions.py` | 15 | 29 | 48 |
| `websockets-16.0/src/websockets/headers.py` | 12 | 42 | 41 |
| `websockets-16.0/src/websockets/legacy/protocol.py` | 12 | 27 | 95 |
| `websockets-16.0/src/websockets/legacy/framing.py` | 10 | 17 | 34 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| python_socks | 2 | 4 | 0 |
| werkzeug | 2 | 4 | 0 |
| setuptools | 1 | 1 | 0 |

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
