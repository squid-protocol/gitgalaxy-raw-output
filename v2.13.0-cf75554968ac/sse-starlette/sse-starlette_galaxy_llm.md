# ARCHITECTURAL_BRIEF: sse-starlette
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
- **Scope:** 19 analyzed artifact(s), 1338 LOC.
- **Load-bearing artifact:** `sse_starlette-3.3.4/sse_starlette/sse.py` -- 7 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `sse_starlette-3.3.4/sse_starlette/sse.py` -- pulls in 15 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `sse_starlette-3.3.4/tests/test_multi_loop.py` at magnitude 481.1 (structural weight, not risk).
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
| Total Artifacts | 25 |
| Analyzed Artifacts (Scanned) | 19 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 6 |
| Total LOC | 1338 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 76.0% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2633 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1839 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.3158 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 12 | 1338 | 63.2% |
| PLAINTEXT | 6 | 0 | 31.6% |
| MARKDOWN | 1 | 0 | 5.3% |

## 4.1 SOURCE ENCODINGS
All 19 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 47%, Large Core Modules (2) 37%, Large Core Modules (3) 11%, Type Conversions Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 12 | 63.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 7 | 36.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 6*

**Composition by Extension & Reason:**
- `no_extension`: 2x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 49.8 | 23.1 | 25.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 70.8 | 50.1 | 54.1 | 51.4 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 7.1 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 35.9 | 15.5 | 11.1 | 20.1 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 58.3 | 100.0 | 100.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 19.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 58.3 | 62.2 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 31 | 6 | 5 | `sse_starlette-3.3.4/tests/test_event.py` |
| cleanup | 69 | 8 | 13 | `sse_starlette-3.3.4/tests/test_issue167.py` |
| guards | 135 | 10 | 21 | `sse_starlette-3.3.4/sse_starlette/sse.py` |
| danger | 37 | 9 | 5 | `sse_starlette-3.3.4/sse_starlette/sse.py` |
| concurrency | 339 | 8 | 52 | `sse_starlette-3.3.4/tests/test_issue167.py` |
| connectivity | 134 | 11 | 18 | `sse_starlette-3.3.4/tests/test_sse.py` |
| io | 7 | 2 | 0 | `sse_starlette-3.3.4/sse_starlette/event.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 1 | 1 | 0 | `sse_starlette-3.3.4/sse_starlette/sse.py` |
| serialization | 1 | 1 | 0 | `sse_starlette-3.3.4/sse_starlette/event.py` |
| regex | 1 | 1 | 0 | `sse_starlette-3.3.4/sse_starlette/event.py` |
| events | 28 | 4 | 6 | `sse_starlette-3.3.4/sse_starlette/sse.py` |
| tests | 119 | 7 | 19 | `sse_starlette-3.3.4/tests/test_sse.py` |
| docs | 60 | 8 | 12 | `sse_starlette-3.3.4/sse_starlette/sse.py` |
| debt | 31 | 6 | 4 | `sse_starlette-3.3.4/tests/test_issue167.py` |
| mutation | 478 | 11 | 78 | `sse_starlette-3.3.4/sse_starlette/sse.py` |
| dead_code | 50 | 7 | 7 | `sse_starlette-3.3.4/tests/test_sse.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.8333**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `sse_starlette-3.3.4/sse_starlette/event.py` (Hits: 6)
- `sse_starlette-3.3.4/tests/conftest.py` (Hits: 1)
- `sse_starlette-3.3.4/AUTHORS` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **sse.py** (`sse_starlette-3.3.4/sse_starlette/sse.py`) — 7 inbound connections
2. **event.py** (`sse_starlette-3.3.4/sse_starlette/event.py`) — 3 inbound connections
3. **anyio_compat.py** (`sse_starlette-3.3.4/tests/anyio_compat.py`) — 2 inbound connections
4. **__init__.py** (`sse_starlette-3.3.4/sse_starlette/__init__.py`) — 1 inbound connections
5. **AUTHORS** (`sse_starlette-3.3.4/AUTHORS`) — 0 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **sse.py** (`sse_starlette-3.3.4/sse_starlette/sse.py`) — 15 outbound dependencies
2. **conftest.py** (`sse_starlette-3.3.4/tests/conftest.py`) — 13 outbound dependencies
3. **test_sse.py** (`sse_starlette-3.3.4/tests/test_sse.py`) — 11 outbound dependencies
4. **test_multi_loop.py** (`sse_starlette-3.3.4/tests/test_multi_loop.py`) — 6 outbound dependencies
5. **test_issue132.py** (`sse_starlette-3.3.4/tests/test_issue132.py`) — 5 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Many-Argument Workhorses)** (@ `sse_starlette-3.3.4/sse_starlette/sse.py`) -> Impact: **38.5** | LOC: 72
- `encode` **(Compute Cores)** (@ `sse_starlette-3.3.4/sse_starlette/event.py`) -> Impact: **14.1** | LOC: 28
- `test_response_send_whenValidInput_thenGeneratesExpectedOutput` **(Many-Argument Workhorses)** (@ `sse_starlette-3.3.4/tests/test_sse.py`) -> Impact: **13.8** | LOC: 32
- `test_eventSourceResponse_whenUsingMemoryChannel_thenHandlesAsyncQueueCorrectly` **(Many-Argument Workhorses)** (@ `sse_starlette-3.3.4/tests/test_sse.py`) -> Impact: **12.8** | LOC: 56
- `test_shutdownGracePeriod_whenGeneratorExitsInTime_thenCleanShutdown` **(Defensive Guards)** (@ `sse_starlette-3.3.4/tests/test_issue167.py`) -> Impact: **11.6** | LOC: 63
  * *Intent:* """Generator that sees shutdown_event and exits within grace period should complete without CancelledError."""
- `app` **(Many-Argument Workhorses)** (@ `sse_starlette-3.3.4/tests/test_sse.py`) -> Impact: **11.6** | LOC: 32
  * *Intent:* # Arrange # Create bounded memory channel for producer-consumer communication send_chan, recv_chan = anyio.create_memory_object_stream( max_buffer_siz...
- `app` **(Type Conversions)** (@ `sse_starlette-3.3.4/tests/test_sse.py`) -> Impact: **10.8** | LOC: 16
  * *Intent:* # Arrange
- `stream_numbers` **(Type Conversions)** (@ `sse_starlette-3.3.4/tests/test_sse.py`) -> Impact: **10.8** | LOC: 15
  * *Intent:* # Producer function that writes to the channel
- `_stream_response` **(Stateful Encapsulated Methods)** (@ `sse_starlette-3.3.4/sse_starlette/sse.py`) -> Impact: **10.0** | LOC: 27
  * *Intent:* """Send out SSE data to the client as it becomes available in the iterator."""
- `mock_send` **(Defensive Guards)** (@ `sse_starlette-3.3.4/tests/test_issue167.py`) -> Impact: **9.0** | LOC: 6

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a
  * **Type Conversions**: cast- and conversion-heavy function

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `sse_starlette-3.3.4/tests` | 9 | 1733.06 | 20.49% | 0.0% |
| `sse_starlette-3.3.4/sse_starlette` | 3 | 452.22 | 30.95% | 0.0% |
| `sse_starlette-3.3.4` | 3 | 10.88 | 0.0% | 0.0% |
| `sse_starlette-3.3.4/sse_starlette.egg-info` | 4 | 4.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `sse_starlette-3.3.4/sse_starlette/sse.py` -> **100.0%** Exposure
- `sse_starlette-3.3.4/sse_starlette/event.py` -> **99.9982%** Exposure
- `sse_starlette-3.3.4/sse_starlette/__init__.py` -> **31.0026%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `sse_starlette-3.3.4/tests/test_issue167.py` -> **6** Orphaned Functions | **17** Duplicates
- `sse_starlette-3.3.4/tests/test_sse.py` -> **14** Orphaned Functions | **0** Duplicates
- `sse_starlette-3.3.4/tests/test_multi_loop.py` -> **7** Orphaned Functions | **5** Duplicates
- `sse_starlette-3.3.4/tests/test_issue132.py` -> **9** Orphaned Functions | **2** Duplicates
- `sse_starlette-3.3.4/tests/test_issue152.py` -> **5** Orphaned Functions | **2** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `71` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `sse_starlette-3.3.4/tests/test_multi_loop.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.485)
- **Top Global Matches:** file_cluster_12: 8.485, file_cluster_7: 8.828, file_cluster_5: 10.312
- **Magnitude:** 481.1 | **LOC:** 280 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 32.491; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (56.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (25.0%)
- **Documentation Coverage:** 46.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_thread_isolation` **(Defensive Guards)** (Impact: 7.4)
    * *Intent:* """Test that shutdown state is isolated between different threads."""
  * `test_handle_exit_wakes_multiple_waiting_tasks` **(Defensive Guards)** (Impact: 5.8)
    * *Intent:* """Test that handle_exit() wakes ALL waiting tasks."""
  * `test_all_tasks_share_same_shutdown_state` **(Type Conversions)** (Impact: 5.3)
    * *Intent:* """ Verify that all tasks created with asyncio.create_task() in the same thread share the same _Shut...
  * `test_uvicorn_should_exit_ignored_when_disabled` **(Defensive Guards)** (Impact: 4.1)
    * *Intent:* """ Test that uvicorn's should_exit flag is ignored when automatic draining is disabled. The _shutdo...
  * `test_handle_exit_wakes_waiting_task` **(Defensive Guards)** (Impact: 3.1)
    * *Intent:* """ Test that handle_exit() wakes a task waiting on _listen_for_exit_signal. The watcher polls shoul...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 56 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 354
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 42`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 74`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 12`, Test Assertions `test: 17`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 32.491
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` asyncio, pytest, sse_starlette.sse, threading, typing, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sse_starlette-3.3.4/tests/test_issue167.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.878)
- **Top Global Matches:** file_cluster_11: 7.878, file_cluster_15: 8.356, file_cluster_12: 8.597
- **Magnitude:** 380.0 | **LOC:** 286 | **CtrlFlow:** 4.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 32.491; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (53.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (29.5%)
- **Documentation Coverage:** 84.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_shutdownGracePeriod_whenGeneratorExitsInTime_thenCleanShutdown` **(Defensive Guards)** (Impact: 11.6)
    * *Intent:* """Generator that sees shutdown_event and exits within grace period should complete without Cancelle...
  * `mock_send` **(Defensive Guards)** (Impact: 9.0)
  * `test_shutdownGracePeriod_whenGeneratorIgnoresEvent_thenForceCancelAfterTimeout` **(Defensive Guards)** (Impact: 5.5)
  * `test_shutdownEvent_whenGracePeriodZero_thenEventSetButImmediateCancel` **(Defensive Guards)** (Impact: 5.2)
  * `test_noShutdownEvent_whenShutdownDetected_thenImmediateCancel` **(Defensive Guards)** (Impact: 4.9)
    * *Intent:* """Without shutdown_event, behavior is identical to pre-#167: immediate cancel."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 30 instances
* *Amplified Cascading Flux:* 15 instances
* *Async & Concurrency (weighted view):* 210
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 36`, Duplicated Logic `duplicate_logic: 17`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 27`, Async & Concurrency `concurrency: 60`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 8`, Test Assertions `test: 13`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 32.491
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` anyio, pytest, sse_starlette.sse, tests.anyio_compat
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sse_starlette-3.3.4/sse_starlette/sse.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.917)
- **Top Global Matches:** file_cluster_5: 7.917, file_cluster_12: 8.357, file_cluster_0: 8.722
- **Magnitude:** 374.3 | **LOC:** 438 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **15**; blast radius 176.448; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.8%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 38.5)
  * `_stream_response` **(Stateful Encapsulated Methods)** (Impact: 10.0)
    * *Intent:* """Send out SSE data to the client as it becomes available in the iterator."""
  * `_shutdown_watcher` **(I/O & Config Routines)** (Impact: 8.7)
    * *Intent:* """ Poll for shutdown and broadcast to all events in this context. One watcher runs per thread (even...
  * `_ping` **(Stateful Encapsulated Methods)** (Impact: 8.2)
    * *Intent:* """Periodically send ping messages to keep the connection alive on proxies. - frequenccy ca every 15...
  * `__call__` **(Generic / Templated Code)** (Impact: 8.2)
    * *Intent:* """Entrypoint for Starlette's ASGI contract. We spin up tasks: - _stream_response to push events - _...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 40 instances
* *Async & Concurrency (weighted view):* 101
* *State Mutation (weighted view):* 137
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 57`
* *Architecture:* Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 31`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 15`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 176.448
  * `Betweenness (structural):` 0.017974 | `Closeness (structural):` 0.388889
  * `Imports (Out-Degree: 1):` anyio, asyncio, dataclasses, datetime, logging, signal, sse_starlette.event, starlette.background...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `sse_starlette-3.3.4/tests/test_sse.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.908)
- **Top Global Matches:** file_cluster_15: 7.908, file_cluster_11: 7.949, file_cluster_13: 8.427
- **Magnitude:** 338.64 | **LOC:** 335 | **CtrlFlow:** 6.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 32.491; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.1%), Complexity Load (formerly Cognitive Load) (47.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_response_send_whenValidInput_thenGeneratesExpectedOutput` **(Many-Argument Workhorses)** (Impact: 13.8)
  * `test_eventSourceResponse_whenUsingMemoryChannel_thenHandlesAsyncQueueCorrectly` **(Many-Argument Workhorses)** (Impact: 12.8)
  * `app` **(Many-Argument Workhorses)** (Impact: 11.6)
    * *Intent:* # Arrange # Create bounded memory channel for producer-consumer communication send_chan, recv_chan =...
  * `app` **(Type Conversions)** (Impact: 10.8)
    * *Intent:* # Arrange
  * `stream_numbers` **(Type Conversions)** (Impact: 10.8)
    * *Intent:* # Producer function that writes to the channel
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 116
* *State Mutation (weighted view):* 65
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 41`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 32`, Async & Concurrency `concurrency: 41`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 1`, Test Assertions `test: 29`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 32.491
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` anyio, anyio.lowlevel, asyncio, functools, logging, math, pytest, sse_starlette.sse...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sse_starlette-3.3.4/tests/test_issue152.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.374)
- **Top Global Matches:** file_cluster_12: 7.374, file_cluster_7: 9.03, file_cluster_11: 9.952
- **Magnitude:** 219.38 | **LOC:** 212 | **CtrlFlow:** 7.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 32.491; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (58.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (25.0%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_watcher_broadcasts_to_all_events` **(Defensive Guards)** (Impact: 8.7)
    * *Intent:* """Verify that one watcher can signal multiple events. This test also serves as coverage for test_is...
  * `test_event_removal_during_broadcast_is_safe` **(Defensive Guards)** (Impact: 5.6)
    * *Intent:* """Removing an event from the set during broadcast doesn't crash. The watcher iterates over list(sta...
  * `test_watcher_cleanup_allows_restart` **(Defensive Guards)** (Impact: 5.2)
    * *Intent:* """After watcher exits, a new connection can start a new watcher. The watcher's finally block resets...
  * `test_single_watcher_per_thread` **(Defensive Guards)** (Impact: 4.9)
    * *Intent:* """ Issue #152 regression: Only one watcher should be started per thread. In real ASGI apps: - Each ...
  * `test_rapid_ensure_calls_spawn_single_watcher` **(Defensive Guards)** (Impact: 4.1)
    * *Intent:* """Multiple rapid calls to _ensure_watcher_started don't spawn multiple watchers."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 125
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 28`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 30`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 8`, Test Assertions `test: 11`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 32.491
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` anyio, asyncio, pytest, sse_starlette.sse
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sse_starlette-3.3.4/tests/test_issue132.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.753)
- **Top Global Matches:** file_cluster_12: 8.753, file_cluster_11: 9.081, file_cluster_13: 9.131
- **Magnitude:** 154.92 | **LOC:** 171 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 32.491; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.5%), Connectivity (formerly Api Exposure) (10.5%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_detects_uvicorn_server_should_exit` **(Annotated & Test Methods)** (Impact: 2.7)
    * *Intent:* """Should detect when uvicorn Server.should_exit is set (Issue #132)."""
  * `test_detects_appstatus_should_exit` **(Annotated & Test Methods)** (Impact: 2.4)
    * *Intent:* """Should detect when AppStatus.should_exit is set (monkey-patch worked)."""
  * `test_fallback_when_no_uvicorn_server` **(Annotated & Test Methods)** (Impact: 2.4)
    * *Intent:* """Should work when _get_uvicorn_server returns None."""
  * `test_returns_server_when_handler_is_bound_method` **(Defensive Guards)** (Impact: 2.0)
    * *Intent:* """Should extract Server from bound method handler."""
  * `test_returns_none_when_self_lacks_should_exit` **(Defensive Guards)** (Impact: 2.0)
    * *Intent:* """Should return None when __self__ doesn't have should_exit attribute."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Async & Concurrency (weighted view):* 88
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 29`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 18`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 12`, Test Assertions `test: 22`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 32.491
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` anyio, pytest, signal, sse_starlette.sse, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sse_starlette-3.3.4/tests/conftest.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.401)
- **Top Global Matches:** file_cluster_13: 7.401, file_cluster_11: 7.789, file_cluster_15: 8.803
- **Magnitude:** 101.98 | **LOC:** 114 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 32.491; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (54.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (37.3%)
- **Documentation Coverage:** 77.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `reset_shutdown_state` **(Defensive Guards)** (Impact: 4.0)
    * *Intent:* """Reset shutdown state before/after each test. It ensures clean state for tests involving AppStatus...
  * `app` **(Interface Declarations)** (Impact: 3.9)
  * `endless` **(Defensive Guards)** (Impact: 3.6)
  * `event_publisher` **(Defensive Guards)** (Impact: 2.6)
  * `httpx_client` **(Annotated & Test Methods)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 47
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 11`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`, Test Assertions `test: 6`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 32.491
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` asgi_lifespan, asyncio, contextlib, httpx, logging, pytest, sse_starlette, sse_starlette.sse...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sse_starlette-3.3.4/sse_starlette/event.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.172)
- **Top Global Matches:** file_cluster_5: 8.172, file_cluster_12: 9.276, file_cluster_7: 10.257
- **Magnitude:** 62.84 | **LOC:** 97 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 229.77; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (43.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `encode` **(Compute Cores)** (Impact: 14.1)
  * `ensure_bytes` **(Defensive Guards)** (Impact: 7.4)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 5.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 10`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 4`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 229.77
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.3
  * `Imports (Out-Degree: 0):` io, json, re, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `sse_starlette-3.3.4/tests/test_event.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.414)
- **Top Global Matches:** file_cluster_13: 7.414, file_cluster_12: 7.754, file_cluster_15: 8.599
- **Magnitude:** 27.64 | **LOC:** 132 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 32.491; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.7%), Connectivity (formerly Api Exposure) (8.0%), Complexity Load (formerly Cognitive Load) (4.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_server_sent_event` **(Defensive Guards)** (Impact: 5.5)
  * `test_multiline_data` **(Annotated & Test Methods)** (Impact: 2.2)
  * `test_json_server_sent_event` **(Annotated & Test Methods)** (Impact: 1.8)
  * `test_ensure_bytes` **(Annotated & Test Methods)** (Impact: 1.8)
  * `test_custom_sep` **(Annotated & Test Methods)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Test Assertions `test: 13`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 32.491
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` pytest, sse_starlette.event
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sse_starlette-3.3.4/tests/anyio_compat.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.809)
- **Top Global Matches:** file_cluster_5: 7.809, file_cluster_7: 8.297, file_cluster_12: 8.547
- **Magnitude:** 18.88 | **LOC:** 33 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 60.109; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (34.1%), Complexity Load (formerly Cognitive Load) (15.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `collapse_excgroups` **(Defensive Guards)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 60.109
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.111111
  * `Imports (Out-Degree: 0):` contextlib, exceptiongroup, sys, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `sse_starlette-3.3.4/sse_starlette/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.414)
- **Top Global Matches:** file_cluster_2: 4.414, file_cluster_17: 5.302, file_cluster_13: 5.69
- **Magnitude:** 15.08 | **LOC:** 6 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 46.3; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (31.0%), Connectivity (formerly Api Exposure) (20.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 46.3
  * `Betweenness (structural):` 0.001634 | `Closeness (structural):` 0.055556
  * `Imports (Out-Degree: 2):` sse_starlette.event, sse_starlette.sse
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `sse_starlette-3.3.4/tests/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 2 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 32.491
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sse_starlette-3.3.4/README.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 8.88 | **LOC:** 444 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 32.491; role: Isolated/Orphan
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 32.491
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` ARCHITECTURE.md
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sse_starlette-3.3.4/AUTHORS` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 11 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 32.491
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sse_starlette-3.3.4/MANIFEST.in` (PLAINTEXT | Tier 2)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 14 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 32.491
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sse_starlette-3.3.4/sse_starlette.egg-info/SOURCES.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 28 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 32.491
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sse_starlette-3.3.4/sse_starlette.egg-info/dependency_links.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 2 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 32.491
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sse_starlette-3.3.4/sse_starlette.egg-info/requires.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 18 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 32.491
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sse_starlette-3.3.4/sse_starlette.egg-info/top_level.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 2 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 32.491
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `sse_starlette-3.3.4/tests/test_sse.py` (PYTHON) | Magnitude: 338.64 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 194), Structural Keywords (return/def/void/export) (structural_boundaries: 108), State Mutation (state_mutation: 41), Async & Concurrency (concurrency: 41)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `sse_starlette-3.3.4/sse_starlette/sse.py` -> **Severity: 1.797** (Bridge: 0.018 * Flux: 100.0%)
- `sse_starlette-3.3.4/sse_starlette/__init__.py` -> **Severity: 0.051** (Bridge: 0.0016 * Flux: 31.0026%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `sse_starlette-3.3.4/sse_starlette/sse.py` -> **Severity: 27.534** (Embedded: 0.3889 * Error Risk: 70.8005%)
- `sse_starlette-3.3.4/sse_starlette/event.py` -> **Severity: 19.37** (Embedded: 0.3 * Error Risk: 64.5656%)
- `sse_starlette-3.3.4/tests/anyio_compat.py` -> **Severity: 6.109** (Embedded: 0.1111 * Error Risk: 54.9834%)
- `sse_starlette-3.3.4/sse_starlette/__init__.py` -> **Severity: 2.857** (Embedded: 0.0556 * Error Risk: 51.4282%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `sse_starlette-3.3.4/sse_starlette/event.py` -> **Severity: 22977.0** (Blast Radius: 229.77 * Doc Risk: 100.0%)
- `sse_starlette-3.3.4/sse_starlette/sse.py` -> **Severity: 7057.92** (Blast Radius: 176.448 * Doc Risk: 40.0%)
- `sse_starlette-3.3.4/tests/anyio_compat.py` -> **Severity: 6010.9** (Blast Radius: 60.109 * Doc Risk: 100.0%)
- `sse_starlette-3.3.4/tests/test_event.py` -> **Severity: 3249.1** (Blast Radius: 32.491 * Doc Risk: 100.0%)
- `sse_starlette-3.3.4/tests/test_sse.py` -> **Severity: 3249.1** (Blast Radius: 32.491 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 423 call pairs -- scoped 24.1%, unique 0.0%, ambiguous 1.4%, external 74.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 423 | 24.1% | 0.0% | 1.4% | 74.5% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 10 source files by call graph, 0 headers by include count, 9 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `sse_starlette-3.3.4/sse_starlette/sse.py` | 6 | 45 | 19 |
| `sse_starlette-3.3.4/sse_starlette/event.py` | 2 | 8 | 4 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 7 | 7 | 0 |
| anyio | 5 | 6 | 0 |
| starlette | 3 | 12 | 0 |
| asgi_lifespan | 1 | 1 | 0 |
| exceptiongroup | 1 | 1 | 0 |
| httpx | 1 | 1 | 0 |
| uvicorn | 1 | 1 | 0 |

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
