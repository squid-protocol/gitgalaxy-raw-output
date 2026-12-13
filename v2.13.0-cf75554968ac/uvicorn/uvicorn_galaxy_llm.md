# ARCHITECTURAL_BRIEF: uvicorn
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
- **Scope:** 80 analyzed artifact(s), 9651 LOC.
- **Load-bearing artifact:** `uvicorn-0.43.0/uvicorn/config.py` -- 34 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `uvicorn-0.43.0/uvicorn/config.py` -- pulls in 25 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `uvicorn-0.43.0/tests/protocols/test_websocket.py` at magnitude 2102.62 (structural weight, not risk).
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
| Total Artifacts | 84 |
| Analyzed Artifacts (Scanned) | 80 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 4 |
| Total LOC | 9651 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 95.2% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3209 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1129 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 12.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.3646 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 5 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 78 | 9651 | 97.5% |
| MARKDOWN | 2 | 0 | 2.5% |

## 4.1 SOURCE ENCODINGS
All 80 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 26%, Large Core Modules (2) 26%, Large Core Modules (3) 18%, Parameter Forwarders Files 12%, Generic / Templated Code Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 78 | 97.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2 | 2.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 4*

**Composition by Extension & Reason:**
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 35.5 | 34.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 81.6 | 46.0 | 51.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 82.5 | 1.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 11.1 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 89.8 | 26.2 | 12.3 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 57.3 | 90.6 | 100.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 33.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 68.5 | 99.2 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 185 | 31 | 6 | `uvicorn-0.43.0/tests/test_config.py` |
| cleanup | 364 | 35 | 10 | `uvicorn-0.43.0/tests/protocols/test_websocket.py` |
| guards | 840 | 55 | 22 | `uvicorn-0.43.0/tests/protocols/test_http.py` |
| danger | 359 | 49 | 15 | `uvicorn-0.43.0/tests/protocols/test_http.py` |
| concurrency | 1313 | 55 | 27 | `uvicorn-0.43.0/tests/protocols/test_websocket.py` |
| connectivity | 852 | 60 | 22 | `uvicorn-0.43.0/tests/protocols/test_websocket.py` |
| io | 127 | 32 | 5 | `uvicorn-0.43.0/tests/middleware/test_wsgi.py` |
| crypto | 6 | 3 | 0 | `uvicorn-0.43.0/tests/conftest.py` |
| ipc | 8 | 3 | 0 | `uvicorn-0.43.0/uvicorn/_subprocess.py` |
| time | 5 | 2 | 0 | `uvicorn-0.43.0/tests/supervisors/test_multiprocess.py` |
| serialization | 6 | 3 | 0 | `uvicorn-0.43.0/tests/test_config.py` |
| regex | 4 | 1 | 0 | `uvicorn-0.43.0/uvicorn/protocols/http/httptools_impl.py` |
| events | 418 | 38 | 13 | `uvicorn-0.43.0/tests/protocols/test_websocket.py` |
| tests | 592 | 24 | 19 | `uvicorn-0.43.0/tests/protocols/test_http.py` |
| docs | 63 | 25 | 3 | `uvicorn-0.43.0/tests/supervisors/test_multiprocess.py` |
| debt | 39 | 5 | 0 | `uvicorn-0.43.0/tests/protocols/test_websocket.py` |
| mutation | 4073 | 64 | 133 | `uvicorn-0.43.0/tests/protocols/test_http.py` |
| dead_code | 225 | 23 | 8 | `uvicorn-0.43.0/tests/protocols/test_websocket.py` |
| credential | 1 | 1 | 0 | `uvicorn-0.43.0/tests/test_config.py` |
| threat | 3 | 2 | 0 | `uvicorn-0.43.0/tests/benchmarks/ws.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 2 | 1 | 0 | `uvicorn-0.43.0/tests/response.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.7084**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `uvicorn-0.43.0/tests/middleware/test_wsgi.py` (Hits: 11)
- `uvicorn-0.43.0/uvicorn/protocols/websockets/websockets_sansio_impl.py` (Hits: 11)
- `uvicorn-0.43.0/uvicorn/protocols/websockets/wsproto_impl.py` (Hits: 11)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **config.py** (`uvicorn-0.43.0/uvicorn/config.py`) — 34 inbound connections
2. **_types.py** (`uvicorn-0.43.0/uvicorn/_types.py`) — 29 inbound connections
3. **server.py** (`uvicorn-0.43.0/uvicorn/server.py`) — 15 inbound connections
4. **__init__.py** (`uvicorn-0.43.0/uvicorn/__init__.py`) — 13 inbound connections
5. **utils.py** (`uvicorn-0.43.0/tests/utils.py`) — 11 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **config.py** (`uvicorn-0.43.0/uvicorn/config.py`) — 25 outbound dependencies
2. **server.py** (`uvicorn-0.43.0/uvicorn/server.py`) — 25 outbound dependencies
3. **test_config.py** (`uvicorn-0.43.0/tests/test_config.py`) — 23 outbound dependencies
4. **websockets_impl.py** (`uvicorn-0.43.0/uvicorn/protocols/websockets/websockets_impl.py`) — 21 outbound dependencies
5. **test_http.py** (`uvicorn-0.43.0/tests/protocols/test_http.py`) — 20 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Many-Argument Workhorses)** (@ `uvicorn-0.43.0/uvicorn/config.py`) -> Impact: **174.2** | LOC: 167
- `run` **(Many-Argument Workhorses)** (@ `uvicorn-0.43.0/uvicorn/main.py`) -> Impact: **98.4** | LOC: 129
- `send` **(Many-Argument Workhorses)** (@ `uvicorn-0.43.0/uvicorn/protocols/http/httptools_impl.py`) -> Impact: **65.6** | LOC: 99
  * *Intent:* # ASGI interface
- `send` **(Many-Argument Workhorses)** (@ `uvicorn-0.43.0/uvicorn/protocols/websockets/websockets_sansio_impl.py`) -> Impact: **52.0** | LOC: 105
- `main` **(Many-Argument Workhorses)** (@ `uvicorn-0.43.0/uvicorn/main.py`) -> Impact: **47.5** | LOC: 102
- `send` **(Many-Argument Workhorses)** (@ `uvicorn-0.43.0/uvicorn/protocols/websockets/wsproto_impl.py`) -> Impact: **45.3** | LOC: 110
- `asgi_send` **(Many-Argument Workhorses)** (@ `uvicorn-0.43.0/uvicorn/protocols/websockets/websockets_impl.py`) -> Impact: **40.7** | LOC: 87
- `load` **(Defensive Guards)** (@ `uvicorn-0.43.0/uvicorn/config.py`) -> Impact: **35.0** | LOC: 78
- `send` **(Many-Argument Workhorses)** (@ `uvicorn-0.43.0/uvicorn/protocols/http/h11_impl.py`) -> Impact: **32.7** | LOC: 66
  * *Intent:* # ASGI interface
- `handle_events` **(Compute Cores)** (@ `uvicorn-0.43.0/uvicorn/protocols/http/h11_impl.py`) -> Impact: **32.0** | LOC: 103

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `uvicorn-0.43.0/tests/protocols` | 4 | 3624.28 | 33.0% | 0.0% |
| `uvicorn-0.43.0/tests` | 15 | 2162.82 | 22.22% | 0.0% |
| `uvicorn-0.43.0/uvicorn` | 11 | 1729.76 | 48.6% | 7.5% |
| `uvicorn-0.43.0/uvicorn/protocols/http` | 5 | 1339.14 | 63.78% | 0.0% |
| `uvicorn-0.43.0/uvicorn/protocols/websockets` | 5 | 1247.62 | 65.51% | 2.06% |
| `uvicorn-0.43.0/tests/middleware` | 5 | 834.76 | 39.53% | 0.0% |
| `uvicorn-0.43.0/uvicorn/middleware` | 5 | 521.5 | 47.1% | 0.0% |
| `uvicorn-0.43.0/tests/supervisors` | 4 | 511.54 | 14.48% | 0.0% |
| `uvicorn-0.43.0/uvicorn/supervisors` | 5 | 417.7 | 52.58% | 0.0% |
| `uvicorn-0.43.0/tests/benchmarks` | 5 | 408.58 | 31.47% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `uvicorn-0.43.0/uvicorn/workers.py` -> **82.5498%** Exposure
- `uvicorn-0.43.0/uvicorn/protocols/websockets/wsproto_impl.py` -> **10.2991%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `uvicorn-0.43.0/uvicorn/config.py` -> **100.0%** Exposure
- `uvicorn-0.43.0/uvicorn/logging.py` -> **100.0%** Exposure
- `uvicorn-0.43.0/uvicorn/middleware/message_logger.py` -> **100.0%** Exposure
- `uvicorn-0.43.0/uvicorn/middleware/proxy_headers.py` -> **100.0%** Exposure
- `uvicorn-0.43.0/uvicorn/middleware/wsgi.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `uvicorn-0.43.0/tests/protocols/test_websocket.py` -> **44** Orphaned Functions | **31** Duplicates
- `uvicorn-0.43.0/tests/test_config.py` -> **37** Orphaned Functions | **0** Duplicates
- `uvicorn-0.43.0/tests/supervisors/test_reload.py` -> **20** Orphaned Functions | **0** Duplicates
- `uvicorn-0.43.0/tests/conftest.py` -> **14** Orphaned Functions | **0** Duplicates
- `uvicorn-0.43.0/tests/test_cli.py` -> **12** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `614` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `uvicorn-0.43.0/tests/protocols/test_websocket.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.778)
- **Top Global Matches:** file_cluster_12: 7.778, file_cluster_15: 9.801, file_cluster_7: 10.46
- **Magnitude:** 2102.62 | **LOC:** 1205 | **CtrlFlow:** 4.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 5.143; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.8%), Complexity Load (formerly Cognitive Load) (47.9%)
- **Documentation Coverage:** 98.419% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_app_close` **(Many-Argument Workhorses)** (Impact: 23.7)
  * `app` **(Compute Cores)** (Impact: 14.8)
  * `test_client_close` **(Defensive Guards)** (Impact: 11.3)
  * `app` **(Compute Cores)** (Impact: 10.6)
  * `test_send_close_on_server_shutdown` **(Defensive Guards)** (Impact: 9.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 179 instances
* *Amplified Cascading Flux:* 31 instances
* *Async & Concurrency (weighted view):* 1272
* *State Mutation (weighted view):* 219
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 626`, Calls & Signatures With Arguments `args: 127`, Function Declarations `func_start: 127`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 157`, Duplicated Logic `duplicate_logic: 31`, Unreferenced Definitions `unreferenced_by_name: 44`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 149`, Async & Concurrency `concurrency: 377`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 110`, Documentation Blocks `doc: 4`, Test Assertions `test: 65`, Resource Cleanup (close/free/dispose) `cleanup: 93`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.143
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` __future__, asyncio, copy, httpx, pytest, tests.response, tests.utils, typing...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `uvicorn-0.43.0/tests/protocols/test_http.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.609)
- **Top Global Matches:** file_cluster_5: 7.609, file_cluster_12: 8.168, file_cluster_0: 9.725
- **Magnitude:** 1461.58 | **LOC:** 1227 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **20**; blast radius 5.628; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Connectivity (formerly Api Exposure) (72.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (48.9%)
- **Documentation Coverage:** 98.01% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_later` **(Stateful Encapsulated Methods)** (Impact: 7.3)
  * `__init__` **(Generic / Templated Code)** (Impact: 7.2)
  * `app` **(Compute Cores)** (Impact: 6.5)
  * `test_fragmentation` **(Defensive Guards)** (Impact: 6.4)
  * `get_connected_protocol` **(Generic / Templated Code)** (Impact: 5.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 122 instances
* *Amplified Cascading Flux:* 37 instances
* *Async & Concurrency (weighted view):* 788
* *State Mutation (weighted view):* 293
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 463`, Calls & Signatures With Arguments `args: 103`, Function Declarations `func_start: 102`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 219`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 104`, Async & Concurrency `concurrency: 178`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 155`, Documentation Blocks `doc: 2`, Test Assertions `test: 100`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.628
  * `Betweenness (structural):` 0.000649 | `Closeness (structural):` 0.012658
  * `Imports (Out-Degree: 11):` __future__, asyncio, collections.abc, logging, pytest, socket, tests.response, threading...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `uvicorn-0.43.0/uvicorn/protocols/http/httptools_impl.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.623)
- **Top Global Matches:** file_cluster_12: 7.623, file_cluster_5: 9.068, file_cluster_4: 9.608
- **Magnitude:** 679.68 | **LOC:** 577 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **19**; blast radius 14.578; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (88.4%), Guard Balance (formerly Safety Score) (80.8%)
- **Documentation Coverage:** 84.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(Many-Argument Workhorses)** (Impact: 65.6)
    * *Intent:* # ASGI interface
  * `on_headers_complete` **(Compute Cores)** (Impact: 24.1)
  * `run_asgi` **(Defensive Guards)** (Impact: 18.7)
    * *Intent:* # ASGI exception wrapper
  * `connection_lost` **(Compute Cores)** (Impact: 14.8)
  * `receive` **(Compute Cores)** (Impact: 13.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 85 instances
* *Async & Concurrency (weighted view):* 94
* *State Mutation (weighted view):* 306
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 81`, Structural Keywords (return/def/void/export) `structural_boundaries: 88`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 136`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 24`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.578
  * `Betweenness (structural):` 0.005092 | `Closeness (structural):` 0.184599
  * `Imports (Out-Degree: 6):` __future__, asyncio, asyncio.events, collections, collections.abc, contextvars, http, httptools...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `uvicorn-0.43.0/uvicorn/config.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.994)
- **Top Global Matches:** file_cluster_6: 9.994, file_cluster_4: 11.501, file_cluster_5: 16.067
- **Magnitude:** 600.76 | **LOC:** 552 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **34** in-repo importer(s); it depends on **25**; blast radius 94.452; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.3%), Connectivity (formerly Api Exposure) (67.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 174.2)
  * `load` **(Defensive Guards)** (Impact: 35.0)
  * `resolve_reload_patterns` **(Type Conversions)** (Impact: 24.2)
  * `configure_logging` **(Defensive Guards)** (Impact: 20.2)
  * `create_ssl_context` **(Many-Argument Workhorses)** (Impact: 12.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 65 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 16
* *State Mutation (weighted view):* 257
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 127`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 94.452
  * `Betweenness (structural):` 0.046628 | `Closeness (structural):` 0.44557
  * `Imports (Out-Degree: 8):` __future__, asyncio, click, collections.abc, configparser, dotenv, inspect, json...
  * `Imported By (In-Degree: 34):` (Excluded from Brief to save tokens)

### `uvicorn-0.43.0/uvicorn/protocols/http/h11_impl.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.263)
- **Top Global Matches:** file_cluster_4: 8.263, file_cluster_12: 10.658, file_cluster_5: 11.334
- **Magnitude:** 549.78 | **LOC:** 546 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **17**; blast radius 15.202; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(Many-Argument Workhorses)** (Impact: 32.7)
    * *Intent:* # ASGI interface
  * `handle_events` **(Compute Cores)** (Impact: 32.0)
  * `run_asgi` **(Defensive Guards)** (Impact: 18.7)
    * *Intent:* # ASGI exception wrapper
  * `connection_lost` **(Defensive Guards)** (Impact: 16.8)
  * `receive` **(Compute Cores)** (Impact: 13.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 61 instances
* *Async & Concurrency (weighted view):* 93
* *State Mutation (weighted view):* 230
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 108`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 23`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.202
  * `Betweenness (structural):` 0.005903 | `Closeness (structural):` 0.189102
  * `Imports (Out-Degree: 6):` __future__, asyncio, collections.abc, contextvars, h11, h11._connection, http, logging...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `uvicorn-0.43.0/tests/test_lifespan.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.835)
- **Top Global Matches:** file_cluster_11: 7.835, file_cluster_15: 7.95, file_cluster_13: 8.902
- **Magnitude:** 542.6 | **LOC:** 265 | **CtrlFlow:** 4.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 5.143; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_lifespan_with_failed_shutdown` **(Defensive Guards)** (Impact: 11.6)
  * `test_lifespan_with_failed_startup` **(Defensive Guards)** (Impact: 11.3)
  * `app` **(Defensive Guards)** (Impact: 4.5)
  * `app` **(Defensive Guards)** (Impact: 4.3)
  * `app` **(Parameter Forwarders)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 57 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 354
* *State Mutation (weighted view):* 68
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`
* *Risk/State:* State Mutation `state_mutation: 56`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 31`, Async & Concurrency `concurrency: 69`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Test Assertions `test: 15`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.143
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` asyncio, pytest, uvicorn.config, uvicorn.lifespan.off, uvicorn.lifespan.on
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `uvicorn-0.43.0/uvicorn/server.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.614)
- **Top Global Matches:** file_cluster_5: 7.614, file_cluster_12: 8.012, file_cluster_7: 10.71
- **Magnitude:** 490.74 | **LOC:** 347 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **25**; blast radius 33.273; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `startup` **(Many-Argument Workhorses)** (Impact: 25.4)
  * `on_tick` **(Compute Cores)** (Impact: 17.0)
    * *Intent:* # Update the default headers, once per second. if counter % 10 == 0: current_time = time.time() curr...
  * `_log_started_message` **(Stateful Encapsulated Methods)** (Impact: 15.6)
  * `_wait_tasks_to_complete` **(Stateful Encapsulated Methods)** (Impact: 15.0)
    * *Intent:* # Wait for existing connections to finish sending responses. if self.server_state.connections and no...
  * `shutdown` **(Defensive Guards)** (Impact: 13.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 24 instances
* *Amplified Cascading Flux:* 58 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 162
* *State Mutation (weighted view):* 183
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 93`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 67`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 42`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 33.273
  * `Betweenness (structural):` 0.030202 | `Closeness (structural):` 0.254202
  * `Imports (Out-Degree: 7):` __future__, asyncio, click, collections.abc, contextlib, email.utils, functools, logging...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `uvicorn-0.43.0/tests/test_server.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.094)
- **Top Global Matches:** file_cluster_12: 8.094, file_cluster_5: 8.171, file_cluster_0: 9.96
- **Magnitude:** 466.08 | **LOC:** 235 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 5.143; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (63.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (35.6%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_no_contextvars_pollution_asyncio` **(Defensive Guards)** (Impact: 12.7)
  * `app` **(Defensive Guards)** (Impact: 11.1)
  * `app` **(Compute Cores)** (Impact: 10.7)
  * `server` **(Defensive Guards)** (Impact: 9.3)
  * `test_shutdown_on_early_exit_during_startup` **(Defensive Guards)** (Impact: 8.7)
    * *Intent:* """Test that lifespan.shutdown is called even when should_exit is set during startup."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 43 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 276
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 40`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 61`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 5`, Test Assertions `test: 11`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.143
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` __future__, asyncio, collections.abc, contextlib, contextvars, httpx, json, logging...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `uvicorn-0.43.0/uvicorn/protocols/websockets/websockets_sansio_impl.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.056)
- **Top Global Matches:** file_cluster_12: 8.056, file_cluster_4: 8.317, file_cluster_5: 9.885
- **Magnitude:** 434.0 | **LOC:** 402 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **19**; blast radius 10.91; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 95.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(Many-Argument Workhorses)** (Impact: 52.0)
  * `handle_events` **(Defensive Guards)** (Impact: 16.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 12.6)
  * `connection_lost` **(Compute Cores)** (Impact: 9.3)
  * `connection_made` **(Type Conversions)** (Impact: 7.5)
    * *Intent:* """Called when a connection is made."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 47 instances
* *Async & Concurrency (weighted view):* 72
* *State Mutation (weighted view):* 175
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 81`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 17`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.91
  * `Betweenness (structural):` 0.001373 | `Closeness (structural):` 0.168547
  * `Imports (Out-Degree: 5):` __future__, asyncio, asyncio.transports, http, logging, sys, typing, typing_extensions...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `uvicorn-0.43.0/uvicorn/protocols/websockets/wsproto_impl.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.826)
- **Top Global Matches:** file_cluster_12: 8.826, file_cluster_5: 9.587, file_cluster_4: 10.032
- **Magnitude:** 397.56 | **LOC:** 361 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **14**; blast radius 16.702; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.3%), Connectivity (formerly Api Exposure) (75.5%)
- **Documentation Coverage:** 89.4737% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(Many-Argument Workhorses)** (Impact: 45.3)
  * `handle_events` **(Defensive Guards)** (Impact: 10.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 9.6)
  * `connection_lost` **(Compute Cores)** (Impact: 9.3)
  * `connection_made` **(Compute Cores)** (Impact: 7.5)
    * *Intent:* # Protocol interface
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 44 instances
* *Async & Concurrency (weighted view):* 77
* *State Mutation (weighted view):* 160
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 72`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 17`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.702
  * `Betweenness (structural):` 0.003861 | `Closeness (structural):` 0.196283
  * `Imports (Out-Degree: 5):` __future__, asyncio, logging, typing, urllib.parse, uvicorn._types, uvicorn.config, uvicorn.logging...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `uvicorn-0.43.0/tests/middleware/test_logging.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.148)
- **Top Global Matches:** file_cluster_12: 8.148, file_cluster_5: 8.913, file_cluster_7: 10.122
- **Magnitude:** 383.48 | **LOC:** 210 | **CtrlFlow:** 15.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **16**; blast radius 6.236; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Connectivity (formerly Api Exposure) (57.6%), Guard Balance (formerly Safety Score) (51.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_trace_logging_on_ws_protocol` **(Defensive Guards)** (Impact: 21.8)
  * `test_trace_logging_on_http_protocol` **(Defensive Guards)** (Impact: 12.0)
  * `websocket_app` **(Defensive Guards)** (Impact: 8.4)
  * `test_default_logging` **(Defensive Guards)** (Impact: 7.6)
  * `test_access_logging` **(Defensive Guards)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 28 instances
* *Amplified Cascading Flux:* 21 instances
* *Async & Concurrency (weighted view):* 180
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 49`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 40`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Test Assertions `test: 25`, Resource Cleanup (close/free/dispose) `cleanup: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.236
  * `Betweenness (structural):` 0.003733 | `Closeness (structural):` 0.012658
  * `Imports (Out-Degree: 6):` __future__, collections.abc, contextlib, httpx, logging, pytest, socket, sys...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `uvicorn-0.43.0/uvicorn/protocols/websockets/websockets_impl.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 10.218)
- **Top Global Matches:** file_cluster_5: 10.218, file_cluster_12: 10.295, file_cluster_4: 10.71
- **Magnitude:** 374.2 | **LOC:** 373 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **21**; blast radius 14.976; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `asgi_send` **(Many-Argument Workhorses)** (Impact: 40.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 15.0)
  * `asgi_receive` **(Defensive Guards)** (Impact: 11.2)
  * `process_request` **(Many-Argument Workhorses)** (Impact: 10.3)
    * *Intent:* """ This hook is called to determine if the websocket should return an HTTP response and close. Our ...
  * `run_asgi` **(Type Conversions)** (Impact: 9.7)
    * *Intent:* """ Wrapper around the ASGI callable, handling exceptions and unexpected termination states. """
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 18 instances
* *Amplified Cascading Flux:* 32 instances
* *Async & Concurrency (weighted view):* 115
* *State Mutation (weighted view):* 116
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 82`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 52`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 25`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.976
  * `Betweenness (structural):` 0.003198 | `Closeness (structural):` 0.191436
  * `Imports (Out-Degree: 5):` __future__, asyncio, collections.abc, http, logging, typing, urllib.parse, uvicorn._types...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `uvicorn-0.43.0/uvicorn/middleware/wsgi.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.07)
- **Top Global Matches:** file_cluster_12: 6.07, file_cluster_15: 8.474, file_cluster_7: 9.016
- **Magnitude:** 273.04 | **LOC:** 200 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 17.989; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_environ` **(Many-Argument Workhorses)** (Impact: 20.6)
    * *Intent:* """ Builds a scope and request message into a WSGI environ object. """
  * `__call__` **(Many-Argument Workhorses)** (Impact: 9.2)
  * `sender` **(Compute Cores)** (Impact: 9.2)
  * `start_response` **(Many-Argument Workhorses)** (Impact: 7.7)
  * `wsgi` **(Many-Argument Workhorses)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 18 instances
* *Amplified Cascading Flux:* 25 instances
* *Async & Concurrency (weighted view):* 110
* *State Mutation (weighted view):* 95
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 45`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 20`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.989
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.267848
  * `Imports (Out-Degree: 1):` __future__, a2wsgi, asyncio, collections, collections.abc, concurrent.futures, io, sys...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `uvicorn-0.43.0/tests/test_config.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.388)
- **Top Global Matches:** file_cluster_12: 7.388, file_cluster_5: 9.017, file_cluster_13: 9.525
- **Magnitude:** 254.44 | **LOC:** 596 | **CtrlFlow:** 2.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **23**; blast radius 5.143; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (36.1%), Concurrency Surface (formerly Concurrency) (15.9%), Complexity Load (formerly Cognitive Load) (15.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_custom_loop__not_importable_custom_loop_setup_function` **(Annotated & Test Methods)** (Impact: 6.3)
  * `test_app_unimportable_other` **(Defensive Guards)** (Impact: 6.2)
  * `test_config_log_effective_level` **(Defensive Guards)** (Impact: 6.0)
  * `test_get_loop_factory` **(Defensive Guards)** (Impact: 5.7)
  * `test_log_config_yaml` **(Generic / Templated Code)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 85
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 183`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 47`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 75`, Unreferenced Definitions `unreferenced_by_name: 37`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 47`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 79`, Documentation Blocks `doc: 5`, Test Assertions `test: 86`, Immutability (const/readonly/final) `immutability_locks: 14`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.143
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` __future__, collections.abc, configparser, contextlib, io, json, logging, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `uvicorn-0.43.0/tests/middleware/test_proxy_headers.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.511)
- **Top Global Matches:** file_cluster_12: 7.511, file_cluster_13: 8.019, file_cluster_0: 8.224
- **Magnitude:** 226.12 | **LOC:** 496 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 5.143; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (51.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `default_app` **(Compute Cores)** (Impact: 6.5)
  * `test_proxy_headers_trusted_hosts_malformed` **(Defensive Guards)** (Impact: 4.6)
  * `test_proxy_headers_websocket_x_forwarded_proto` **(Defensive Guards)** (Impact: 4.0)
  * `make_httpx_client` **(Generic / Templated Code)** (Impact: 2.4)
  * `websocket_app` **(Defensive Guards)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 20 instances
* *Amplified Cascading Flux:* 9 instances
* *Async & Concurrency (weighted view):* 125
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 36`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 25`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 1`, Test Assertions `test: 19`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.143
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` __future__, httpx, httpx._transports.asgi, pytest, tests.response, tests.utils, typing, uvicorn._types...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `uvicorn-0.43.0/tests/supervisors/test_reload.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.255)
- **Top Global Matches:** file_cluster_5: 7.255, file_cluster_12: 8.004, file_cluster_7: 10.246
- **Magnitude:** 217.1 | **LOC:** 402 | **CtrlFlow:** 4.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 5.143; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (50.0%), Complexity Load (formerly Cognitive Load) (32.9%), Concurrency Surface (formerly Concurrency) (14.8%)
- **Documentation Coverage:** 96.5517% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_reload_tester` **(Stateful Encapsulated Methods)** (Impact: 11.8)
  * `test_base_reloader_run` **(Defensive Guards)** (Impact: 7.1)
  * `should_restart` **(Compute Cores)** (Impact: 6.1)
  * `test_base_reloader_should_exit` **(Defensive Guards)** (Impact: 4.9)
  * `setup` **(Generic / Templated Code)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 92
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 78`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 30`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Documentation Blocks `doc: 1`, Test Assertions `test: 49`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.143
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` __future__, collections.abc, pathlib, pytest, pytest_mock, signal, socket, sys...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `uvicorn-0.43.0/uvicorn/main.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.042)
- **Top Global Matches:** file_cluster_12: 8.042, file_cluster_15: 9.284, file_cluster_9: 9.404
- **Magnitude:** 211.22 | **LOC:** 631 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **17**; blast radius 23.249; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (42.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Many-Argument Workhorses)** (Impact: 98.4)
  * `main` **(Many-Argument Workhorses)** (Impact: 47.5)
  * `print_version` **(Compute Cores)** (Impact: 6.6)
  * `_metavar_from_type` **(Encapsulated Accessors)** (Impact: 4.3)
  * `__getattr__` **(Parameter Forwarders)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 10 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 12`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 23.249
  * `Betweenness (structural):` 0.030794 | `Closeness (structural):` 0.131857
  * `Imports (Out-Degree: 6):` __future__, asyncio, click, collections.abc, configparser, logging, os, platform...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `uvicorn-0.43.0/tests/benchmarks/test_http.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.668)
- **Top Global Matches:** file_cluster_0: 7.668, file_cluster_5: 8.572, file_cluster_12: 9.666
- **Magnitude:** 207.98 | **LOC:** 116 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 5.143; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (61.8%), Complexity Load (formerly Cognitive Load) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_body_echo_app` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `test_bench_fragmented_body` **(Generic / Templated Code)** (Impact: 3.1)
  * `test_bench_pipelined_requests` **(Generic / Templated Code)** (Impact: 1.7)
  * `test_bench_keepalive_reuse` **(Generic / Templated Code)** (Impact: 1.7)
  * `test_bench_post_body_receive` **(Generic / Templated Code)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 22 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 137
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 21`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 27`, Imports & Includes `import: 7`
* *Defense:* Test Assertions `test: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.143
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, pytest, tests.benchmarks.http, tests.response, typing, uvicorn._types
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `uvicorn-0.43.0/tests/test_default_headers.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.986)
- **Top Global Matches:** file_cluster_0: 8.986, file_cluster_15: 10.786, file_cluster_13: 10.891
- **Magnitude:** 180.04 | **LOC:** 70 | **CtrlFlow:** 5.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 5.143; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_override_server_header` **(Generic / Templated Code)** (Impact: 3.2)
  * `test_override_server_header_multiple_times` **(Generic / Templated Code)** (Impact: 3.2)
  * `test_default_default_headers` **(Defensive Guards)** (Impact: 3.1)
  * `app` **(Defensive Guards)** (Impact: 2.2)
  * `test_add_additional_header` **(Defensive Guards)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 23 instances
* *Async & Concurrency (weighted view):* 142
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 13`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 27`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Test Assertions `test: 8`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.143
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, httpx, pytest, tests.utils, uvicorn, uvicorn._types
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `uvicorn-0.43.0/tests/test_main.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.327)
- **Top Global Matches:** file_cluster_12: 8.327, file_cluster_13: 9.263, file_cluster_15: 9.512
- **Magnitude:** 173.44 | **LOC:** 127 | **CtrlFlow:** 6.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 5.143; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_run_match_config_params` **(Defensive Guards)** (Impact: 5.5)
  * `_has_ipv6` **(Stateful Encapsulated Methods)** (Impact: 4.9)
  * `app` **(Defensive Guards)** (Impact: 4.2)
  * `test_run_startup_failure` **(Defensive Guards)** (Impact: 3.3)
  * `test_run` **(Annotated & Test Methods)** (Impact: 2.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 99
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 18`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 19`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Test Assertions `test: 21`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.143
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` httpx, importlib, inspect, logging, pytest, socket, tests.utils, uvicorn...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `uvicorn-0.43.0/uvicorn/supervisors/multiprocess.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.907)
- **Top Global Matches:** file_cluster_5: 6.907, file_cluster_12: 7.241, file_cluster_7: 8.858
- **Magnitude:** 167.68 | **LOC:** 224 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 11.475; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (84.7%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (73.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `keep_subprocess_alive` **(Compute Cores)** (Impact: 8.0)
  * `terminate` **(Defensive Guards)** (Impact: 6.3)
  * `handle_signals` **(Type Conversions)** (Impact: 6.1)
  * `__init__` **(Generic / Templated Code)** (Impact: 5.4)
  * `target` **(Generic / Templated Code)** (Impact: 4.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 9
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 30`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 25`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.475
  * `Betweenness (structural):` 0.004449 | `Closeness (structural):` 0.108563
  * `Imports (Out-Degree: 2):` __future__, click, collections.abc, logging, multiprocessing, os, signal, socket...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `uvicorn-0.43.0/uvicorn/lifespan/on.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.051)
- **Top Global Matches:** file_cluster_12: 8.051, file_cluster_5: 9.179, file_cluster_7: 9.473
- **Magnitude:** 156.0 | **LOC:** 138 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 7.035; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.9%), Guard Balance (formerly Safety Score) (64.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(Defensive Guards)** (Impact: 13.8)
  * `shutdown` **(Compute Cores)** (Impact: 9.1)
  * `main` **(Type Conversions)** (Impact: 8.2)
  * `startup` **(Compute Cores)** (Impact: 7.9)
  * `__init__` **(Generic / Templated Code)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 58
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 22`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 18`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.035
  * `Betweenness (structural):` 0.001379 | `Closeness (structural):` 0.028481
  * `Imports (Out-Degree: 3):` __future__, asyncio, logging, typing, uvicorn, uvicorn._types
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `uvicorn-0.43.0/tests/supervisors/test_multiprocess.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.265)
- **Top Global Matches:** file_cluster_5: 8.265, file_cluster_7: 9.073, file_cluster_12: 10.43
- **Magnitude:** 141.96 | **LOC:** 176 | **CtrlFlow:** 7.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 5.143; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (25.0%)
- **Documentation Coverage:** 44.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multiprocess_sighup` **(Annotated & Test Methods)** (Impact: 7.0)
    * *Intent:* """ Ensure that the SIGHUP signal is handled as expected. """
  * `test_multiprocess_health_check` **(Annotated & Test Methods)** (Impact: 3.9)
    * *Intent:* """ Ensure that the health check works as expected. """
  * `new_console_in_windows` **(Generic / Templated Code)** (Impact: 3.7)
  * `run` **(Generic / Templated Code)** (Impact: 3.0)
  * `app` **(Parameter Forwarders)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 50
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 33`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 7`, Test Assertions `test: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.143
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` __future__, collections.abc, functools, os, pytest, signal, socket, subprocess...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `uvicorn-0.43.0/tests/supervisors/test_signal.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.774)
- **Top Global Matches:** file_cluster_13: 8.774, file_cluster_15: 9.442, file_cluster_11: 10.057
- **Magnitude:** 141.96 | **LOC:** 105 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 5.143; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.8%), Connectivity (formerly Api Exposure) (8.3%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_sigint_abort_req` **(Annotated & Test Methods)** (Impact: 3.3)
    * *Intent:* """ 1. Request is sent 2. Sigint is sent to uvicorn 3. Shutdown sequence start 4. Request is _NOT_ f...
  * `test_sigint_finish_req` **(Annotated & Test Methods)** (Impact: 2.9)
    * *Intent:* """ 1. Request is sent 2. Sigint is sent to uvicorn 3. Shutdown sequence start 4. Request is finishe...
  * `test_sigint_deny_request_after_triggered` **(Annotated & Test Methods)** (Impact: 2.9)
    * *Intent:* """ 1. Server is started 2. Shutdown sequence start 3. Request is sent, but not accepted Result: Req...
  * `forever_app` **(Parameter Forwarders)** (Impact: 2.4)
  * `wait_app` **(Parameter Forwarders)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Async & Concurrency (weighted view):* 112
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 37`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`, Test Assertions `test: 9`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.143
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` asyncio, httpx, pytest, signal, tests.utils, uvicorn, uvicorn.config
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `uvicorn-0.43.0/tests/middleware/test_wsgi.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.696)
- **Top Global Matches:** file_cluster_0: 8.696, file_cluster_13: 9.151, file_cluster_12: 9.267
- **Magnitude:** 141.9 | **LOC:** 139 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 5.143; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (50.0%), Guard Balance (formerly Safety Score) (42.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_wsgi_put_more_body` **(Annotated & Test Methods)** (Impact: 3.3)
  * `return_exc_info` **(Defensive Guards)** (Impact: 2.3)
  * `hello_world` **(Type Conversions)** (Impact: 2.2)
  * `echo_body` **(Type Conversions)** (Impact: 2.2)
  * `test_build_environ_encoding` **(I/O & Config Routines)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 81
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 20`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Test Assertions `test: 15`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.143
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, a2wsgi, collections.abc, httpx, io, pytest, sys, uvicorn._types...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `uvicorn-0.43.0/tests/test_subprocess.py` (PYTHON) | Magnitude: 19.28 | Delta: **0.141** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 20), Space Indentation (indent_spaces: 19), State Mutation (state_mutation: 7), Variable Declarations (core_var_decl: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `uvicorn-0.43.0/tests/test_cli.py` (PYTHON) | Magnitude: 83.98 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 112), Structural Keywords (return/def/void/export) (structural_boundaries: 94), Variable Declarations (core_var_decl: 37), State Mutation (state_mutation: 36)
- `uvicorn-0.43.0/tests/test_lifespan.py` (PYTHON) | Magnitude: 542.6 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 186), Structural Keywords (return/def/void/export) (structural_boundaries: 125), Async & Concurrency (concurrency: 69), State Mutation (state_mutation: 56)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `uvicorn-0.43.0/tests/test_server.py` (PYTHON) | Magnitude: 466.08 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 132), Structural Keywords (return/def/void/export) (structural_boundaries: 105), Async & Concurrency (concurrency: 61), State Mutation (state_mutation: 40)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `uvicorn-0.43.0/uvicorn/protocols/websockets/websockets_impl.py` (PYTHON) | Magnitude: 374.2 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 265), Structural Keywords (return/def/void/export) (structural_boundaries: 82), State Mutation (state_mutation: 52), Branches & Conditionals (branch: 42)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `uvicorn-0.43.0/uvicorn/config.py` -> **Severity: 4.663** (Bridge: 0.0466 * Flux: 100.0%)
- `uvicorn-0.43.0/uvicorn/server.py` -> **Severity: 3.02** (Bridge: 0.0302 * Flux: 100.0%)
- `uvicorn-0.43.0/uvicorn/main.py` -> **Severity: 1.32** (Bridge: 0.0308 * Flux: 42.8545%)
- `uvicorn-0.43.0/uvicorn/__init__.py` -> **Severity: 0.949** (Bridge: 0.0306 * Flux: 31.0026%)
- `uvicorn-0.43.0/uvicorn/protocols/http/h11_impl.py` -> **Severity: 0.59** (Bridge: 0.0059 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `uvicorn-0.43.0/uvicorn/config.py` -> **Severity: 32.679** (Embedded: 0.4456 * Error Risk: 73.3421%)
- `uvicorn-0.43.0/uvicorn/_types.py` -> **Severity: 25.691** (Embedded: 0.4336 * Error Risk: 59.2472%)
- `uvicorn-0.43.0/uvicorn/middleware/message_logger.py` -> **Severity: 21.35** (Embedded: 0.2616 * Error Risk: 81.6245%)
- `uvicorn-0.43.0/uvicorn/logging.py` -> **Severity: 21.339** (Embedded: 0.2943 * Error Risk: 72.4994%)
- `uvicorn-0.43.0/uvicorn/server.py` -> **Severity: 20.301** (Embedded: 0.2542 * Error Risk: 79.8608%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `uvicorn-0.43.0/uvicorn/_types.py` -> **Severity: 12118.7** (Blast Radius: 121.187 * Doc Risk: 100.0%)
- `uvicorn-0.43.0/uvicorn/config.py` -> **Severity: 9445.2** (Blast Radius: 94.452 * Doc Risk: 100.0%)
- `uvicorn-0.43.0/uvicorn/logging.py` -> **Severity: 3464.6** (Blast Radius: 34.646 * Doc Risk: 100.0%)
- `uvicorn-0.43.0/uvicorn/server.py` -> **Severity: 3327.3** (Blast Radius: 33.273 * Doc Risk: 100.0%)
- `uvicorn-0.43.0/uvicorn/main.py` -> **Severity: 2324.9** (Blast Radius: 23.249 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2791 call pairs -- scoped 35.3%, unique 0.0%, ambiguous 11.0%, external 53.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 2791 | 35.3% | 0.0% | 11.0% | 53.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 57 source files by call graph, 0 headers by include count, 23 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `uvicorn-0.43.0/uvicorn/config.py` | 26 | 167 | 180 |
| `uvicorn-0.43.0/uvicorn/supervisors/multiprocess.py` | 13 | 38 | 20 |
| `uvicorn-0.43.0/uvicorn/server.py` | 9 (+3 possible) | 15 | 82 |
| `uvicorn-0.43.0/uvicorn/protocols/utils.py` | 6 | 15 | 0 |
| `uvicorn-0.43.0/uvicorn/lifespan/off.py` | 4 | 4 | 3 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 23 | 23 | 0 |
| httpx | 10 | 11 | 0 |
| click | 7 | 7 | 0 |
| httptools | 3 | 3 | 0 |
| a2wsgi | 2 | 2 | 0 |
| pytest_mock | 2 | 2 | 0 |
| typing_extensions | 2 | 2 | 0 |
| watchfiles | 2 | 2 | 0 |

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
