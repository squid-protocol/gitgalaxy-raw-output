# ARCHITECTURAL_BRIEF: websocket-client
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
- **Scope:** 46 analyzed artifact(s), 5446 LOC.
- **Load-bearing artifact:** `websocket_client-1.9.0/websocket/_exceptions.py` -- 18 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `websocket_client-1.9.0/websocket/_core.py` -- pulls in 14 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `websocket_client-1.9.0/websocket/_app.py` at magnitude 571.74 (structural weight, not risk).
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
| Total Artifacts | 51 |
| Analyzed Artifacts (Scanned) | 46 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 5 |
| Total LOC | 5446 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 90.2% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2203 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1325 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 6.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.7155 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 4 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 35 | 5446 | 76.1% |
| PLAINTEXT | 10 | 0 | 21.7% |
| MARKDOWN | 1 | 0 | 2.2% |

## 4.1 SOURCE ENCODINGS
All 46 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 26%, Large Core Modules (3) 20%, Parameter Forwarders Files 20%, Declarative / Non-Code 11%, Large Core Modules (2) 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 35 | 76.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 11 | 23.9% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 5*

**Composition by Extension & Reason:**
- `no_extension`: 2x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 91.1 | 27.7 | 20.2 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 85.4 | 56.8 | 54.6 | 80.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 12.3 | 1.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.9 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 79.6 | 22.7 | 10.7 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 13.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 37.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 5.9 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 57.7 | 71.4 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 59 | 14 | 5 | `websocket_client-1.9.0/websocket/tests/test_cookiejar.py` |
| cleanup | 165 | 21 | 9 | `websocket_client-1.9.0/websocket/tests/test_ssl_edge_cases.py` |
| guards | 177 | 17 | 15 | `websocket_client-1.9.0/websocket/_http.py` |
| danger | 188 | 25 | 11 | `websocket_client-1.9.0/websocket/_http.py` |
| concurrency | 37 | 9 | 3 | `websocket_client-1.9.0/websocket/tests/echo-server.py` |
| connectivity | 420 | 30 | 23 | `websocket_client-1.9.0/websocket/tests/test_websocket.py` |
| io | 50 | 12 | 3 | `websocket_client-1.9.0/websocket/_wsdump.py` |
| crypto | 12 | 7 | 1 | `websocket_client-1.9.0/websocket/_ssl_compat.py` |
| ipc | 55 | 18 | 3 | `websocket_client-1.9.0/websocket/tests/test_ssl_edge_cases.py` |
| time | 9 | 4 | 0 | `websocket_client-1.9.0/websocket/_app.py` |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 84 | 19 | 4 | `websocket_client-1.9.0/websocket/tests/test_socket.py` |
| tests | 946 | 14 | 61 | `websocket_client-1.9.0/websocket/tests/test_ssl_edge_cases.py` |
| docs | 207 | 30 | 10 | `websocket_client-1.9.0/websocket/tests/test_ssl_edge_cases.py` |
| debt | 42 | 13 | 2 | `websocket_client-1.9.0/websocket/tests/test_app.py` |
| mutation | 2387 | 34 | 153 | `websocket_client-1.9.0/websocket/tests/test_ssl_edge_cases.py` |
| dead_code | 173 | 15 | 9 | `websocket_client-1.9.0/websocket/tests/test_websocket.py` |
| credential | 0 | 0 | 0 | - |
| threat | 27 | 3 | 0 | `websocket_client-1.9.0/websocket/tests/test_websocket.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `websocket_client-1.9.0/websocket/_wsdump.py` (Hits: 17)
- `websocket_client-1.9.0/websocket/tests/test_socket.py` (Hits: 7)
- `websocket_client-1.9.0/websocket/_http.py` (Hits: 5)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **_exceptions.py** (`websocket_client-1.9.0/websocket/_exceptions.py`) — 18 inbound connections
2. **_logging.py** (`websocket_client-1.9.0/websocket/_logging.py`) — 11 inbound connections
3. **_ssl_compat.py** (`websocket_client-1.9.0/websocket/_ssl_compat.py`) — 10 inbound connections
4. **_core.py** (`websocket_client-1.9.0/websocket/_core.py`) — 9 inbound connections
5. **_socket.py** (`websocket_client-1.9.0/websocket/_socket.py`) — 9 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **_core.py** (`websocket_client-1.9.0/websocket/_core.py`) — 14 outbound dependencies
2. **_app.py** (`websocket_client-1.9.0/websocket/_app.py`) — 12 outbound dependencies
3. **_http.py** (`websocket_client-1.9.0/websocket/_http.py`) — 12 outbound dependencies
4. **test_ssl_edge_cases.py** (`websocket_client-1.9.0/websocket/tests/test_ssl_edge_cases.py`) — 12 outbound dependencies
5. **_wsdump.py** (`websocket_client-1.9.0/websocket/_wsdump.py`) — 11 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `run_forever` **(Many-Argument Workhorses)** (@ `websocket_client-1.9.0/websocket/_app.py`) -> Impact: **229.4** | LOC: 316
- `_get_handshake_headers` **(Many-Argument Workhorses)** (@ `websocket_client-1.9.0/websocket/_handshake.py`) -> Impact: **59.1** | LOC: 56
- `_wrap_sni_socket` **(Many-Argument Workhorses)** (@ `websocket_client-1.9.0/websocket/_http.py`) -> Impact: **39.9** | LOC: 83
- `main` **(Defensive Guards)** (@ `websocket_client-1.9.0/websocket/_wsdump.py`) -> Impact: **33.9** | LOC: 98
- `close` **(Many-Argument Workhorses)** (@ `websocket_client-1.9.0/websocket/_core.py`) -> Impact: **31.7** | LOC: 52
  * *Intent:* """ Close Websocket object Parameters ---------- status: int Status code to send. See VALID_CLOSE_STATUS in ABNF. reason: bytes The reason to close in...
- `validate` **(Compute Cores)** (@ `websocket_client-1.9.0/websocket/_abnf.py`) -> Impact: **29.6** | LOC: 38
  * *Intent:* """ Validate the ABNF frame. Parameters ---------- skip_utf8_validation: skip utf8 validation. """
- `get_proxy_info` **(Many-Argument Workhorses)** (@ `websocket_client-1.9.0/websocket/_url.py`) -> Impact: **28.4** | LOC: 59
- `_validate` **(Stateful Encapsulated Methods)** (@ `websocket_client-1.9.0/websocket/_handshake.py`) -> Impact: **27.6** | LOC: 32
- `connect` **(Many-Argument Workhorses)** (@ `websocket_client-1.9.0/websocket/_http.py`) -> Impact: **26.3** | LOC: 35
  * *Intent:* # Use _start_proxied_socket() only for socks4 or socks5 proxy # Use _tunnel() for http proxy # TODO: Use python-socks for http protocol also, to stand...
- `recv_data_frame` **(Compute Cores)** (@ `websocket_client-1.9.0/websocket/_core.py`) -> Impact: **25.0** | LOC: 50
  * *Intent:* """ Receive data with operation code. If a valid ping message is received, a pong response is sent. Parameters ---------- control_frame: bool a boolea...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `websocket_client-1.9.0/websocket` | 15 | 2952.76 | 44.52% | 2.82% |
| `websocket_client-1.9.0/websocket/tests` | 16 | 1923.96 | 15.16% | 0.0% |
| `websocket_client-1.9.0/examples` | 3 | 71.12 | 19.93% | 0.0% |
| `websocket_client-1.9.0` | 4 | 32.24 | 0.0% | 0.0% |
| `websocket_client-1.9.0/websocket_client.egg-info` | 5 | 5.0 | 0.0% | 0.0% |
| `websocket_client-1.9.0/websocket/tests/data` | 3 | 0.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `websocket_client-1.9.0/websocket/_wsdump.py` -> **12.2595%** Exposure
- `websocket_client-1.9.0/websocket/_app.py` -> **10.9411%** Exposure
- `websocket_client-1.9.0/websocket/_http.py` -> **10.1238%** Exposure
- `websocket_client-1.9.0/websocket/_core.py` -> **8.9737%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `websocket_client-1.9.0/websocket/_abnf.py` -> **100.0%** Exposure
- `websocket_client-1.9.0/websocket/_cookiejar.py` -> **100.0%** Exposure
- `websocket_client-1.9.0/websocket/_core.py` -> **100.0%** Exposure
- `websocket_client-1.9.0/websocket/_handshake.py` -> **100.0%** Exposure
- `websocket_client-1.9.0/websocket/_http.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `websocket_client-1.9.0/websocket/tests/test_websocket.py` -> **31** Orphaned Functions | **0** Duplicates
- `websocket_client-1.9.0/websocket/tests/test_ssl_edge_cases.py` -> **29** Orphaned Functions | **0** Duplicates
- `websocket_client-1.9.0/websocket/tests/test_app.py` -> **20** Orphaned Functions | **6** Duplicates
- `websocket_client-1.9.0/websocket/tests/test_dispatcher.py` -> **20** Orphaned Functions | **2** Duplicates
- `websocket_client-1.9.0/websocket/tests/test_socket.py` -> **21** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `165` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `websocket_client-1.9.0/websocket/_app.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.109)
- **Top Global Matches:** file_cluster_5: 9.109, file_cluster_4: 9.545, file_cluster_12: 9.721
- **Magnitude:** 571.74 | **LOC:** 621 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **12**; blast radius 37.248; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.1%), Complexity Load (formerly Cognitive Load) (63.3%)
- **Documentation Coverage:** 71.0526% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_forever` **(Many-Argument Workhorses)** (Impact: 229.4)
  * `read` **(Defensive Guards)** (Impact: 14.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 14.4)
  * `initialize_socket` **(I/O & Config Routines)** (Impact: 14.0)
  * `_get_close_args` **(Stateful Encapsulated Methods)** (Impact: 13.2)
    * *Intent:* """ _get_close_args extracts the close code and reason from the close body if it exists (RFC6455 say...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 33 instances
* *Async & Concurrency (weighted view):* 31
* *State Mutation (weighted view):* 135
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 69`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 10`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 37.248
  * `Betweenness (structural):` 0.013906 | `Closeness (structural):` 0.178836
  * `Imports (Out-Degree: 7):` ._abnf, ._core, ._dispatcher, ._exceptions, ._logging, ._ssl_compat, ._url, inspect...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `websocket_client-1.9.0/websocket/_http.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.658)
- **Top Global Matches:** file_cluster_4: 8.658, file_cluster_6: 9.336, file_cluster_9: 13.642
- **Magnitude:** 431.92 | **LOC:** 412 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **12**; blast radius 24.334; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (77.2%), Complexity Load (formerly Cognitive Load) (69.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_wrap_sni_socket` **(Many-Argument Workhorses)** (Impact: 39.9)
  * `connect` **(Many-Argument Workhorses)** (Impact: 26.3)
    * *Intent:* # Use _start_proxied_socket() only for socks4 or socks5 proxy # Use _tunnel() for http proxy # TODO:...
  * `_start_proxied_socket` **(Many-Argument Workhorses)** (Impact: 24.1)
  * `_open_socket` **(Stateful Encapsulated Methods)** (Impact: 22.1)
  * `read_headers` **(Compute Cores)** (Impact: 18.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 76 instances
* *State Mutation (weighted view):* 236
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 84`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 8`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 24.334
  * `Betweenness (structural):` 0.004924 | `Closeness (structural):` 0.183513
  * `Imports (Out-Degree: 5):` ._exceptions, ._logging, ._socket, ._ssl_compat, ._url, base64, errno, os...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `websocket_client-1.9.0/websocket/_abnf.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.826)
- **Top Global Matches:** file_cluster_4: 7.826, file_cluster_12: 7.993, file_cluster_15: 9.027
- **Magnitude:** 419.46 | **LOC:** 483 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **9**; blast radius 38.04; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (76.1%), Connectivity (formerly Api Exposure) (60.8%), Complexity Load (formerly Cognitive Load) (55.6%)
- **Documentation Coverage:** 82.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validate` **(Compute Cores)** (Impact: 29.6)
    * *Intent:* """ Validate the ABNF frame. Parameters ---------- skip_utf8_validation: skip utf8 validation. """
  * `format` **(Compute Cores)** (Impact: 15.8)
    * *Intent:* """ Format this object to string(byte array) to send data to server. """
  * `recv_strict` **(Defensive Guards)** (Impact: 15.2)
  * `extract` **(Compute Cores)** (Impact: 14.7)
  * `recv_frame` **(Compute Cores)** (Impact: 13.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 54 instances
* *State Mutation (weighted view):* 216
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 108`
* *Architecture:* Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 7`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 38.04
  * `Betweenness (structural):` 0.002256 | `Closeness (structural):` 0.227273
  * `Imports (Out-Degree: 2):` ._exceptions, ._utils, array, os, struct, sys, threading, typing...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `websocket_client-1.9.0/websocket/tests/test_ssl_edge_cases.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.57)
- **Top Global Matches:** file_cluster_12: 7.57, file_cluster_15: 7.807, file_cluster_13: 9.392
- **Magnitude:** 370.36 | **LOC:** 639 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 12.228; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (19.7%), Connectivity (formerly Api Exposure) (11.0%)
- **Documentation Coverage:** 15.1515% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_ssl_hostname_verification_edge_cases` **(Compute Cores)** (Impact: 9.2)
    * *Intent:* """Test SSL hostname verification edge cases"""
  * `test_ssl_want_read_write_retry_edge_cases` **(Compute Cores)** (Impact: 7.2)
    * *Intent:* """Test SSL want read/write retry edge cases"""
  * `test_ssl_want_write_retry_edge_cases` **(Compute Cores)** (Impact: 7.1)
    * *Intent:* """Test SSL want write retry edge cases"""
  * `mock_recv` **(Compute Cores)** (Impact: 6.1)
  * `mock_send` **(Compute Cores)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 218
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 136`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 166`, Unreferenced Definitions `unreferenced_by_name: 29`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 34`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 29`, Test Assertions `test: 159`, Resource Cleanup (close/free/dispose) `cleanup: 45`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.228
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` socket, ssl, unittest, unittest.mock, websocket._abnf, websocket._app, websocket._core, websocket._dispatcher...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `websocket_client-1.9.0/websocket/_core.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.779)
- **Top Global Matches:** file_cluster_12: 6.779, file_cluster_5: 7.602, file_cluster_15: 9.079
- **Magnitude:** 361.06 | **LOC:** 666 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **14**; blast radius 37.923; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (69.8%), Guard Balance (formerly Safety Score) (69.1%)
- **Documentation Coverage:** 18.6441% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `close` **(Many-Argument Workhorses)** (Impact: 31.7)
    * *Intent:* """ Close Websocket object Parameters ---------- status: int Status code to send. See VALID_CLOSE_ST...
  * `recv_data_frame` **(Compute Cores)** (Impact: 25.0)
    * *Intent:* """ Receive data with operation code. If a valid ping message is received, a pong response is sent. ...
  * `connect` **(Many-Argument Workhorses)** (Impact: 11.7)
    * *Intent:* """ Connect to url. url is websocket url scheme. ie. ws://host:port/resource You can customize using...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 11.3)
  * `recv` **(Defensive Guards)** (Impact: 9.5)
    * *Intent:* """ Receive string data(byte array) from the server. Returns ---------- data: string (byte array) va...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 35 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 61`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 30`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 27`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 37.923
  * `Betweenness (structural):` 0.030429 | `Closeness (structural):` 0.220915
  * `Imports (Out-Degree: 9):` ._abnf, ._dispatcher, ._exceptions, ._handshake, ._http, ._logging, ._socket, ._ssl_compat...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `websocket_client-1.9.0/websocket/_handshake.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.946)
- **Top Global Matches:** file_cluster_6: 6.946, file_cluster_4: 8.603, file_cluster_16: 15.316
- **Magnitude:** 269.0 | **LOC:** 211 | **CtrlFlow:** 28.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 20.428; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_handshake_headers` **(Many-Argument Workhorses)** (Impact: 59.1)
  * `_validate` **(Stateful Encapsulated Methods)** (Impact: 27.6)
  * `_get_resp_headers` **(Stateful Encapsulated Methods)** (Impact: 9.9)
  * `handshake` **(Many-Argument Workhorses)** (Impact: 8.8)
  * `_pack_hostname` **(Encapsulated Accessors)** (Impact: 3.1)
    * *Intent:* # IPv6 address if ":" in hostname: return f"[{hostname}]" return hostname def _get_handshake_headers...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *State Mutation (weighted view):* 150
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 58`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 20.428
  * `Betweenness (structural):` 0.010101 | `Closeness (structural):` 0.16129
  * `Imports (Out-Degree: 5):` ._cookiejar, ._exceptions, ._http, ._logging, ._socket, base64, hashlib, hmac...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `websocket_client-1.9.0/websocket/tests/test_websocket.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.615)
- **Top Global Matches:** file_cluster_13: 7.615, file_cluster_15: 7.677, file_cluster_12: 8.306
- **Magnitude:** 231.96 | **LOC:** 502 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 12.228; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.4%), Complexity Load (formerly Cognitive Load) (24.7%), Connectivity (formerly Api Exposure) (12.2%)
- **Documentation Coverage:** 97.3684% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `recv` **(Defensive Guards)** (Impact: 7.3)
  * `test_iter` **(Annotated & Test Methods)** (Impact: 4.6)
  * `test_ws_utils` **(I/O & Config Routines)** (Impact: 3.6)
  * `test_recv_with_fire_event_of_fragmentation` **(I/O & Config Routines)** (Impact: 2.7)
  * `test_manual_headers` **(Annotated & Test Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 97
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 87`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 44`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`, Test Assertions `test: 124`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.228
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` base64, os, os.path, socket, ssl, unittest, websocket, websocket._exceptions...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `websocket_client-1.9.0/websocket/tests/test_dispatcher.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.239)
- **Top Global Matches:** file_cluster_12: 7.239, file_cluster_7: 8.476, file_cluster_5: 9.926
- **Magnitude:** 222.58 | **LOC:** 386 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 12.228; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (59.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (20.6%), Concurrency Surface (formerly Concurrency) (16.3%)
- **Documentation Coverage:** 41.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_dispatcher_read_with_data` **(Compute Cores)** (Impact: 5.7)
    * *Intent:* """Test Dispatcher read method when data is available"""
  * `select_side_effect` **(Compute Cores)** (Impact: 4.6)
  * `test_dispatcher_read` **(Parameter Forwarders)** (Impact: 2.9)
    * *Intent:* """Test Dispatcher read method"""
  * `test_ssl_dispatcher_read` **(Parameter Forwarders)** (Impact: 2.7)
    * *Intent:* """Test SSLDispatcher read method"""
  * `buffwrite` **(Parameter Forwarders)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 121
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 113`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 30`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 20`, Test Assertions `test: 95`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.228
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` socket, threading, time, unittest, unittest.mock, websocket, websocket._dispatcher
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `websocket_client-1.9.0/websocket/_wsdump.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.204)
- **Top Global Matches:** file_cluster_4: 9.204, file_cluster_12: 11.034, file_cluster_6: 12.367
- **Magnitude:** 215.06 | **LOC:** 245 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 12.228; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.1%), Guard Balance (formerly Safety Score) (70.5%), Concurrency Surface (formerly Concurrency) (68.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Defensive Guards)** (Impact: 33.9)
  * `recv_ws` **(Defensive Guards)** (Impact: 16.9)
  * `raw_input` **(Defensive Guards)** (Impact: 9.1)
  * `recv` **(Defensive Guards)** (Impact: 5.8)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 5.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 35 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 106
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 36`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.228
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` argparse, code, gzip, readline, ssl, sys, threading, time...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `websocket_client-1.9.0/websocket/tests/test_app.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.993)
- **Top Global Matches:** file_cluster_13: 6.993, file_cluster_15: 7.0, file_cluster_11: 7.766
- **Magnitude:** 213.36 | **LOC:** 396 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 12.228; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (85.1%), Guard Balance (formerly Safety Score) (50.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (18.2%)
- **Documentation Coverage:** 49.3671% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_reconnect` **(Annotated & Test Methods)** (Impact: 5.6)
    * *Intent:* """Test reconnect"""
  * `on_pong` **(Compute Cores)** (Impact: 5.6)
  * `test_callback_function_exception` **(Annotated & Test Methods)** (Impact: 2.9)
    * *Intent:* """Test callback function exception handling"""
  * `test_callback_method_exception` **(Annotated & Test Methods)** (Impact: 2.9)
    * *Intent:* """Test callback method exception handling"""
  * `test_keep_running` **(Annotated & Test Methods)** (Impact: 2.8)
    * *Intent:* """A WebSocketApp should keep running as long as its self.keep_running is not False (in the boolean ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 60`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 42`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 23`, Test Assertions `test: 61`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.228
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` os, os.path, ssl, threading, unittest, unittest.mock, websocket
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `websocket_client-1.9.0/websocket/tests/test_socket.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.534)
- **Top Global Matches:** file_cluster_12: 8.534, file_cluster_15: 8.696, file_cluster_13: 9.525
- **Magnitude:** 186.14 | **LOC:** 358 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 12.228; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (20.4%), Connectivity (formerly Api Exposure) (10.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_recv_socket_timeout` **(Type Conversions)** (Impact: 5.3)
    * *Intent:* """Test recv with socket.timeout"""
  * `test_default_socket_option` **(Annotated & Test Methods)** (Impact: 3.3)
    * *Intent:* """Test DEFAULT_SOCKET_OPTION contains expected options"""
  * `test_send_partial_send_retry` **(I/O & Config Routines)** (Impact: 2.7)
    * *Intent:* """Test send retry mechanism"""
  * `test_send_socket_eagain_error` **(I/O & Config Routines)** (Impact: 2.5)
    * *Intent:* """Test send with EAGAIN error (should retry)"""
  * `test_send_socket_ewouldblock_error` **(I/O & Config Routines)** (Impact: 2.5)
    * *Intent:* """Test send with EWOULDBLOCK error (should retry)"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 111
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 109`, Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 22`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 22`, Test Assertions `test: 90`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.228
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` errno, socket, sys, time, unittest, unittest.mock, websocket._exceptions, websocket._socket...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `websocket_client-1.9.0/websocket/tests/test_large_payloads.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.814)
- **Top Global Matches:** file_cluster_12: 6.814, file_cluster_15: 8.735, file_cluster_7: 9.129
- **Magnitude:** 168.28 | **LOC:** 274 | **CtrlFlow:** 9.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 12.228; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (73.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (14.7%), Connectivity (formerly Api Exposure) (9.4%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_frame_format_large_payloads` **(I/O & Config Routines)** (Impact: 9.0)
    * *Intent:* """Test frame formatting with various large payload sizes"""
  * `test_recv_large_payload_chunked` **(Compute Cores)** (Impact: 5.9)
    * *Intent:* """Test receiving large payloads in chunks (simulating the 16KB recv issue)"""
  * `test_ssl_large_payload_simulation` **(Compute Cores)** (Impact: 5.6)
    * *Intent:* """Simulate SSL BAD_LENGTH error scenario"""
  * `test_frame_buffer_edge_cases` **(Compute Cores)** (Impact: 5.6)
    * *Intent:* """Test frame buffer with edge cases that could trigger bugs"""
  * `test_frame_length_encoding_boundaries` **(I/O & Config Routines)** (Impact: 4.5)
    * *Intent:* """Test WebSocket frame length encoding at various boundaries"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 103
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 55`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 9`, Test Assertions `test: 32`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.228
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` struct, unittest, unittest.mock, websocket._abnf, websocket._core, websocket._exceptions, websocket._ssl_compat
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `websocket_client-1.9.0/websocket/_socket.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.343)
- **Top Global Matches:** file_cluster_5: 7.343, file_cluster_12: 8.36, file_cluster_7: 9.505
- **Magnitude:** 161.36 | **LOC:** 203 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **7**; blast radius 45.783; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.5%), Complexity Load (formerly Cognitive Load) (54.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `recv` **(Defensive Guards)** (Impact: 23.4)
  * `send` **(Defensive Guards)** (Impact: 21.3)
  * `__init__` **(Generic / Templated Code)** (Impact: 6.5)
  * `_recv` **(Stateful Encapsulated Methods)** (Impact: 5.2)
  * `_send` **(Stateful Encapsulated Methods)** (Impact: 5.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 45.783
  * `Betweenness (structural):` 0.005118 | `Closeness (structural):` 0.276628
  * `Imports (Out-Degree: 3):` ._exceptions, ._ssl_compat, ._utils, errno, selectors, socket, typing
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `websocket_client-1.9.0/websocket/_url.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.059)
- **Top Global Matches:** file_cluster_9: 8.059, file_cluster_16: 8.348, file_cluster_12: 9.093
- **Magnitude:** 157.02 | **LOC:** 190 | **CtrlFlow:** 31.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 26.084; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (70.6%), Complexity Load (formerly Cognitive Load) (56.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_proxy_info` **(Many-Argument Workhorses)** (Impact: 28.4)
  * `_is_no_proxy_host` **(Stateful Encapsulated Methods)** (Impact: 23.9)
  * `parse_url` **(Compute Cores)** (Impact: 20.6)
    * *Intent:* """ parse url and the result is tuple of (hostname, port, resource path and the flag of secure mode)...
  * `_is_ip_address` **(Stateful Encapsulated Methods)** (Impact: 4.7)
  * `_is_subnet_address` **(Encapsulated Accessors)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 23`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 26.084
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.189474
  * `Imports (Out-Degree: 1):` ._exceptions, ipaddress, os, typing, urllib.parse
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `websocket_client-1.9.0/websocket/tests/test_url.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.439)
- **Top Global Matches:** file_cluster_15: 7.439, file_cluster_13: 8.25, file_cluster_2: 8.305
- **Magnitude:** 156.56 | **LOC:** 472 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 12.228; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.7%), Complexity Load (formerly Cognitive Load) (19.5%), Connectivity (formerly Api Exposure) (9.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tearDown` **(Compute Cores)** (Impact: 10.6)
  * `setUp` **(Compute Cores)** (Impact: 6.2)
  * `tearDown` **(Compute Cores)** (Impact: 4.5)
  * `setUp` **(Parameter Forwarders)** (Impact: 3.0)
  * `test_parse_url` **(I/O & Config Routines)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 87
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 73`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 149`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.228
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` os, unittest, websocket._exceptions, websocket._url
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `websocket_client-1.9.0/websocket/_dispatcher.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.884)
- **Top Global Matches:** file_cluster_0: 6.884, file_cluster_15: 7.025, file_cluster_16: 8.872
- **Magnitude:** 100.02 | **LOC:** 165 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 26.828; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Connectivity (formerly Api Exposure) (70.0%), Guard Balance (formerly Safety Score) (54.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read` **(Many-Argument Workhorses)** (Impact: 14.4)
  * `read` **(Many-Argument Workhorses)** (Impact: 14.3)
  * `select` **(Compute Cores)** (Impact: 8.7)
  * `read` **(Parameter Forwarders)** (Impact: 4.9)
  * `timeout` **(Generic / Templated Code)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 11`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 14`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 26.828
  * `Betweenness (structural):` 0.002727 | `Closeness (structural):` 0.170707
  * `Imports (Out-Degree: 3):` ._app, ._logging, ._socket, inspect, selectors, socket, time, typing
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `websocket_client-1.9.0/websocket/tests/test_http.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.582)
- **Top Global Matches:** file_cluster_12: 6.582, file_cluster_15: 7.517, file_cluster_13: 7.974
- **Magnitude:** 84.88 | **LOC:** 371 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 12.228; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.5%), Connectivity (formerly Api Exposure) (9.4%), Complexity Load (formerly Cognitive Load) (6.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `recv` **(Defensive Guards)** (Impact: 7.3)
  * `test_connect` **(I/O & Config Routines)** (Impact: 4.8)
    * *Intent:* # Not currently testing an actual proxy connection, so just check whether proxy errors are raised. T...
  * `test_proxy_connect` **(Annotated & Test Methods)** (Impact: 2.9)
  * `test_proxy_info` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_sslopt` **(Annotated & Test Methods)** (Impact: 2.7)
    * *Intent:* # TODO: Test SOCKS4 and SOCK5 proxies with unit tests
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 21`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 15`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Test Assertions `test: 38`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.228
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` os, os.path, python_socks._errors, socket, ssl, unittest, websocket, websocket._exceptions...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `websocket_client-1.9.0/websocket/_cookiejar.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.541)
- **Top Global Matches:** file_cluster_12: 8.541, file_cluster_5: 9.645, file_cluster_7: 9.649
- **Magnitude:** 82.7 | **LOC:** 74 | **CtrlFlow:** 33.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 26.094; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (79.7%), Complexity Load (formerly Cognitive Load) (61.5%), Connectivity (formerly Api Exposure) (50.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get` **(Compute Cores)** (Impact: 13.2)
  * `add` **(Compute Cores)** (Impact: 11.0)
  * `set` **(Type Conversions)** (Impact: 9.1)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 14`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 26.094
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.133796
  * `Imports (Out-Degree: 0):` http.cookies, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `websocket_client-1.9.0/websocket/tests/test_handshake_large_response.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.684)
- **Top Global Matches:** file_cluster_12: 7.684, file_cluster_15: 7.886, file_cluster_11: 9.468
- **Magnitude:** 67.72 | **LOC:** 159 | **CtrlFlow:** 5.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 12.228; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (13.2%), Connectivity (formerly Api Exposure) (8.7%)
- **Documentation Coverage:** 42.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_large_error_response_chunked_reading` **(Compute Cores)** (Impact: 8.0)
    * *Intent:* """Test that large HTTP error responses during handshake are read in chunks"""
  * `test_handshake_ssl_large_response_protection` **(Type Conversions)** (Impact: 4.6)
    * *Intent:* """Test that the fix prevents SSL BAD_LENGTH errors during handshake"""
  * `mock_recv_chunked` **(Parameter Forwarders)** (Impact: 3.9)
  * `mock_recv` **(Parameter Forwarders)** (Impact: 3.8)
  * `test_handshake_normal_small_response` **(Type Conversions)** (Impact: 2.5)
    * *Intent:* """Test that normal small responses still work correctly"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 21`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 5`, Test Assertions `test: 30`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.228
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` unittest, unittest.mock, websocket._exceptions, websocket._handshake, websocket._ssl_compat
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `websocket_client-1.9.0/websocket/_utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.751)
- **Top Global Matches:** file_cluster_16: 6.751, file_cluster_15: 6.841, file_cluster_2: 7.436
- **Magnitude:** 63.96 | **LOC:** 461 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **2**; blast radius 56.495; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (44.0%), Connectivity (formerly Api Exposure) (32.2%)
- **Documentation Coverage:** 84.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `extract_error_code` **(Defensive Guards)** (Impact: 5.9)
  * `_validate_utf8` **(Stateful Encapsulated Methods)** (Impact: 4.7)
  * `_decode` **(Stateful Encapsulated Methods)** (Impact: 4.5)
  * `extract_err_message` **(Generic / Templated Code)** (Impact: 4.5)
  * `__exit__` **(Parameter Forwarders)** (Impact: 2.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 56.495
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.261235
  * `Imports (Out-Degree: 0):` typing, wsaccel.utf8validator
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `websocket_client-1.9.0/websocket/tests/test_socket_bugs.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.533)
- **Top Global Matches:** file_cluster_12: 8.533, file_cluster_7: 8.622, file_cluster_5: 10.319
- **Magnitude:** 51.9 | **LOC:** 161 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 12.228; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (20.2%), Connectivity (formerly Api Exposure) (7.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_socket_timeout_exception_handling` **(Type Conversions)** (Impact: 5.4)
    * *Intent:* # This proves the fix works: # 1. selector.select() returns [] (timeout) # 2. _recv() now raises Web...
  * `test_bug_implicit_none_return_from_socket_error_fixed` **(Type Conversions)** (Impact: 2.7)
    * *Intent:* """ BUG #5 FIX VERIFICATION: Test that socket.error with EAGAIN now handles timeout correctly Bug wa...
  * `test_bug_implicit_none_return_from_ssl_want_read_fixed` **(Type Conversions)** (Impact: 2.5)
    * *Intent:* """ BUG #5 FIX VERIFICATION: Test SSLWantReadError timeout now raises correct exception Bug was in _...
  * `test_bug_wrong_exception_for_selector_timeout_fixed` **(Type Conversions)** (Impact: 2.5)
    * *Intent:* """ BUG #6 FIX VERIFICATION: Test that selector timeout now raises correct exception type Bug was in...
  * `test_correct_ssl_want_read_retry_behavior` **(I/O & Config Routines)** (Impact: 2.4)
    * *Intent:* """Test the correct behavior when SSLWantReadError is properly handled"""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 29`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 6`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 7`, Test Assertions `test: 32`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.228
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` errno, socket, sys, unittest, unittest.mock, websocket._exceptions, websocket._socket, websocket._ssl_compat
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `websocket_client-1.9.0/websocket/_logging.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.363)
- **Top Global Matches:** file_cluster_12: 6.363, file_cluster_11: 8.033, file_cluster_15: 8.074
- **Magnitude:** 45.76 | **LOC:** 107 | **CtrlFlow:** 5.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **1**; blast radius 53.684; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.8%), Connectivity (formerly Api Exposure) (67.9%), Guard Balance (formerly Safety Score) (55.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `enableTrace` **(Many-Argument Workhorses)** (Impact: 4.9)
  * `dump` **(Parameter Forwarders)** (Impact: 3.7)
  * `trace` **(Parameter Forwarders)** (Impact: 3.0)
  * `emit` **(Parameter Forwarders)** (Impact: 1.8)
  * `error` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 53.684
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.279227
  * `Imports (Out-Degree: 0):` logging
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `websocket_client-1.9.0/websocket/tests/test_utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.129)
- **Top Global Matches:** file_cluster_15: 7.129, file_cluster_13: 8.468, file_cluster_11: 8.632
- **Magnitude:** 42.34 | **LOC:** 139 | **CtrlFlow:** 6.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 12.228; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (35.5%), Connectivity (formerly Api Exposure) (8.9%), Complexity Load (formerly Cognitive Load) (6.7%)
- **Documentation Coverage:** 13.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_utf8_validation_fallback` **(Compute Cores)** (Impact: 6.0)
    * *Intent:* """Test UTF-8 validation fallback when wsaccel is not available"""
  * `mock_import` **(Parameter Forwarders)** (Impact: 4.2)
  * `tearDown` **(Parameter Forwarders)** (Impact: 3.1)
    * *Intent:* """Clean up after tests"""
  * `test_extract_error_code` **(Parameter Forwarders)** (Impact: 2.4)
    * *Intent:* """Test extract_error_code function"""
  * `test_extract_err_message` **(Parameter Forwarders)** (Impact: 2.2)
    * *Intent:* # Note: The fallback implementation may have different validation behavior # than wsaccel, so we foc...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 9`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 7`, Test Assertions `test: 34`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.228
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` builtins, sys, unittest, unittest.mock, websocket._utils
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `websocket_client-1.9.0/websocket/_ssl_compat.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 5.619)
- **Top Global Matches:** file_cluster_7: 5.619, file_cluster_14: 6.75, file_cluster_5: 10.094
- **Magnitude:** 41.76 | **LOC:** 67 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **2**; blast radius 62.125; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Connectivity (formerly Api Exposure) (62.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 62.125
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.29697
  * `Imports (Out-Degree: 0):` ssl, typing
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `websocket_client-1.9.0/websocket/tests/test_abnf.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.141)
- **Top Global Matches:** file_cluster_13: 7.141, file_cluster_15: 7.16, file_cluster_2: 7.261
- **Magnitude:** 35.9 | **LOC:** 126 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 12.228; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.9%), Connectivity (formerly Api Exposure) (8.0%), Complexity Load (formerly Cognitive Load) (8.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_validate` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_format` **(I/O & Config Routines)** (Impact: 2.3)
  * `test_init` **(Annotated & Test Methods)** (Impact: 2.0)
  * `test_mask` **(Parameter Forwarders)** (Impact: 1.9)
  * `test_frame_buffer` **(Annotated & Test Methods)** (Impact: 1.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 17`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 38`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.228
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` unittest, websocket._abnf, websocket._exceptions
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `websocket_client-1.9.0/websocket/tests/test_socket_bugs.py` (PYTHON) | Magnitude: 51.9 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Test Assertions (test: 32), State Mutation (state_mutation: 29)
- `websocket_client-1.9.0/websocket/tests/test_socket.py` (PYTHON) | Magnitude: 186.14 | Delta: **0.162** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 200), State Mutation (state_mutation: 109), Test Assertions (test: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 65)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `websocket_client-1.9.0/websocket/tests/test_app.py` (PYTHON) | Magnitude: 213.36 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 241), Variable Declarations (core_var_decl: 68), snake_case Names (design_snake_case: 63), Test Assertions (test: 61)
- `websocket_client-1.9.0/websocket/tests/test_abnf.py` (PYTHON) | Magnitude: 35.9 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Test Assertions (test: 38), Variable Declarations (core_var_decl: 29), snake_case Names (design_snake_case: 29)
- `websocket_client-1.9.0/websocket/tests/test_websocket.py` (PYTHON) | Magnitude: 231.96 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 357), Test Assertions (test: 124), Structural Keywords (return/def/void/export) (structural_boundaries: 91), State Mutation (state_mutation: 87)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `websocket_client-1.9.0/websocket/_utils.py` (PYTHON) | Magnitude: 63.96 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 400), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Variable Declarations (core_var_decl: 12), State Mutation (state_mutation: 10)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `websocket_client-1.9.0/websocket/_core.py` -> **Severity: 3.043** (Bridge: 0.0304 * Flux: 100.0%)
- `websocket_client-1.9.0/websocket/_app.py` -> **Severity: 1.391** (Bridge: 0.0139 * Flux: 99.9995%)
- `websocket_client-1.9.0/websocket/_handshake.py` -> **Severity: 1.01** (Bridge: 0.0101 * Flux: 100.0%)
- `websocket_client-1.9.0/websocket/_socket.py` -> **Severity: 0.512** (Bridge: 0.0051 * Flux: 100.0%)
- `websocket_client-1.9.0/websocket/_http.py` -> **Severity: 0.492** (Bridge: 0.0049 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `websocket_client-1.9.0/websocket/_ssl_compat.py` -> **Severity: 23.758** (Embedded: 0.297 * Error Risk: 80.0%)
- `websocket_client-1.9.0/websocket/_exceptions.py` -> **Severity: 21.699** (Embedded: 0.4267 * Error Risk: 50.8571%)
- `websocket_client-1.9.0/websocket/_socket.py` -> **Severity: 18.947** (Embedded: 0.2766 * Error Risk: 68.4919%)
- `websocket_client-1.9.0/websocket/_abnf.py` -> **Severity: 17.3** (Embedded: 0.2273 * Error Risk: 76.1189%)
- `websocket_client-1.9.0/websocket/_logging.py` -> **Severity: 15.41** (Embedded: 0.2792 * Error Risk: 55.1868%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `websocket_client-1.9.0/websocket/_exceptions.py` -> **Severity: 11566.7** (Blast Radius: 115.667 * Doc Risk: 100.0%)
- `websocket_client-1.9.0/websocket/_logging.py` -> **Severity: 5368.4** (Blast Radius: 53.684 * Doc Risk: 100.0%)
- `websocket_client-1.9.0/websocket/_utils.py` -> **Severity: 4780.347** (Blast Radius: 56.495 * Doc Risk: 84.6154%)
- `websocket_client-1.9.0/websocket/_socket.py` -> **Severity: 3270.216** (Blast Radius: 45.783 * Doc Risk: 71.4286%)
- `websocket_client-1.9.0/websocket/_abnf.py` -> **Severity: 3127.732** (Blast Radius: 38.04 * Doc Risk: 82.2222%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1417 call pairs -- scoped 36.7%, unique 0.0%, ambiguous 6.8%, external 56.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 1417 | 36.7% | 0.0% | 6.8% | 56.5% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 29 source files by call graph, 0 headers by include count, 17 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `websocket_client-1.9.0/websocket/_cookiejar.py` | 12 | 19 | 51 |
| `websocket_client-1.9.0/websocket/_logging.py` | 10 | 17 | 25 |
| `websocket_client-1.9.0/websocket/_core.py` | 9 (+2 possible) | 34 | 15 |
| `websocket_client-1.9.0/websocket/_abnf.py` | 7 (+1 possible) | 20 | 41 |
| `websocket_client-1.9.0/websocket/_http.py` | 5 | 27 | 27 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| python_socks | 2 | 4 | 0 |
| wsaccel | 2 | 2 | 0 |
| rel | 1 | 1 | 0 |
| setuptools | 1 | 1 | 0 |
| websockets | 1 | 1 | 0 |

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
