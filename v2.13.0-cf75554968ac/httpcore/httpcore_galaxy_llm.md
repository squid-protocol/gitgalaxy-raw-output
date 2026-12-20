# ARCHITECTURAL_BRIEF: httpcore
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
- **Scope:** 57 analyzed artifact(s), 9392 LOC.
- **Load-bearing artifact:** `httpcore-1.0.9/httpcore/_models.py` -- 32 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `httpcore-1.0.9/httpcore/_async/http2.py` -- pulls in 17 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `httpcore-1.0.9/httpcore/_async/http2.py` at magnitude 665.02 (structural weight, not risk).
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
| Total Artifacts | 61 |
| Analyzed Artifacts (Scanned) | 57 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 4 |
| Total LOC | 9392 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 93.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2806 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2746 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 10.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.134 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 54 | 9392 | 94.7% |
| MARKDOWN | 3 | 0 | 5.3% |

## 4.1 SOURCE ENCODINGS
All 57 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 25%, Parameter Forwarders Files 23%, Large Core Modules (2) 21%, Data / Markup / Trivial 14%, Generic / Templated Code Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 54 | 94.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 3 | 5.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 4*

**Composition by Extension & Reason:**
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 35.9 | 30.8 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 50.6 | 53.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 10.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 25.7 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 26.9 | 22.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 48.6 | 20.2 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 44.9 | 16.8 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 71.9 | 92.6 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 78 | 24 | 4 | `httpcore-1.0.9/tests/test_models.py` |
| cleanup | 470 | 38 | 19 | `httpcore-1.0.9/tests/_sync/test_connection_pool.py` |
| guards | 1065 | 45 | 39 | `httpcore-1.0.9/httpcore/_async/http2.py` |
| danger | 307 | 34 | 13 | `httpcore-1.0.9/httpcore/_async/http2.py` |
| concurrency | 739 | 36 | 38 | `httpcore-1.0.9/tests/_async/test_connection_pool.py` |
| connectivity | 636 | 50 | 22 | `httpcore-1.0.9/tests/_async/test_connection_pool.py` |
| io | 71 | 20 | 4 | `httpcore-1.0.9/tests/_sync/test_connection_pool.py` |
| crypto | 23 | 23 | 1 | `httpcore-1.0.9/httpcore/_async/connection.py` |
| ipc | 0 | 0 | 0 | - |
| time | 17 | 5 | 0 | `httpcore-1.0.9/tests/benchmark/client.py` |
| serialization | 1 | 1 | 0 | `httpcore-1.0.9/tests/test_api.py` |
| regex | 0 | 0 | 0 | - |
| events | 15 | 8 | 1 | `httpcore-1.0.9/httpcore/_async/socks_proxy.py` |
| tests | 315 | 17 | 19 | `httpcore-1.0.9/tests/_async/test_connection_pool.py` |
| docs | 182 | 32 | 10 | `httpcore-1.0.9/tests/_async/test_connection_pool.py` |
| debt | 82 | 13 | 6 | `httpcore-1.0.9/httpcore/_async/http_proxy.py` |
| mutation | 3453 | 50 | 148 | `httpcore-1.0.9/httpcore/_async/http_proxy.py` |
| dead_code | 172 | 18 | 12 | `httpcore-1.0.9/tests/_async/test_connection_pool.py` |
| credential | 0 | 0 | 0 | - |
| threat | 6 | 2 | 0 | `httpcore-1.0.9/tests/_async/test_socks_proxy.py` |
| ml_ai | 2 | 1 | 0 | `httpcore-1.0.9/tests/benchmark/client.py` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **3.0909**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **2.5**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `httpcore-1.0.9/tests/_sync/test_connection_pool.py` (Hits: 12)
- `httpcore-1.0.9/httpcore/_async/socks_proxy.py` (Hits: 6)
- `httpcore-1.0.9/httpcore/_sync/socks_proxy.py` (Hits: 6)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **_models.py** (`httpcore-1.0.9/httpcore/_models.py`) — 32 inbound connections
2. **_exceptions.py** (`httpcore-1.0.9/httpcore/_exceptions.py`) — 22 inbound connections
3. **__init__.py** (`httpcore-1.0.9/httpcore/__init__.py`) — 18 inbound connections
4. **base.py** (`httpcore-1.0.9/httpcore/_backends/base.py`) — 18 inbound connections
5. **interfaces.py** (`httpcore-1.0.9/httpcore/_async/interfaces.py`) — 13 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **http2.py** (`httpcore-1.0.9/httpcore/_async/http2.py`) — 17 outbound dependencies
2. **http2.py** (`httpcore-1.0.9/httpcore/_sync/http2.py`) — 17 outbound dependencies
3. **connection.py** (`httpcore-1.0.9/httpcore/_async/connection.py`) — 16 outbound dependencies
4. **http_proxy.py** (`httpcore-1.0.9/httpcore/_async/http_proxy.py`) — 16 outbound dependencies
5. **connection.py** (`httpcore-1.0.9/httpcore/_sync/connection.py`) — 16 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_assign_requests_to_connections` **(Compute Cores)** (@ `httpcore-1.0.9/httpcore/_async/connection_pool.py`) -> Impact: **29.0** | LOC: 70
  * *Intent:* """ Manage the state of the connection pool, assigning incoming requests to connections as available. Called whenever a new request is added or remove...
- `_assign_requests_to_connections` **(Compute Cores)** (@ `httpcore-1.0.9/httpcore/_sync/connection_pool.py`) -> Impact: **29.0** | LOC: 70
  * *Intent:* """ Manage the state of the connection pool, assigning incoming requests to connections as available. Called whenever a new request is added or remove...
- `_receive_events` **(Stateful Encapsulated Methods)** (@ `httpcore-1.0.9/httpcore/_async/http2.py`) -> Impact: **26.4** | LOC: 47
- `_receive_events` **(Stateful Encapsulated Methods)** (@ `httpcore-1.0.9/httpcore/_sync/http2.py`) -> Impact: **26.4** | LOC: 47
- `handle_async_request` **(Stateful Encapsulated Methods)** (@ `httpcore-1.0.9/httpcore/_async/socks_proxy.py`) -> Impact: **25.0** | LOC: 84
- `handle_request` **(Stateful Encapsulated Methods)** (@ `httpcore-1.0.9/httpcore/_sync/socks_proxy.py`) -> Impact: **25.0** | LOC: 84
- `include_request_headers` **(Many-Argument Workhorses)** (@ `httpcore-1.0.9/httpcore/_models.py`) -> Impact: **23.4** | LOC: 28
- `handle_async_request` **(Stateful Encapsulated Methods)** (@ `httpcore-1.0.9/httpcore/_async/http_proxy.py`) -> Impact: **23.0** | LOC: 79
- `handle_request` **(Stateful Encapsulated Methods)** (@ `httpcore-1.0.9/httpcore/_sync/http_proxy.py`) -> Impact: **23.0** | LOC: 79
- `__init__` **(Many-Argument Workhorses)** (@ `httpcore-1.0.9/httpcore/_async/http_proxy.py`) -> Impact: **20.8** | LOC: 86

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `httpcore-1.0.9/httpcore/_async` | 8 | 2320.28 | 66.28% | 12.5% |
| `httpcore-1.0.9/tests/_async` | 8 | 1840.92 | 23.46% | 0.0% |
| `httpcore-1.0.9/httpcore/_sync` | 8 | 1556.28 | 48.82% | 12.5% |
| `httpcore-1.0.9/httpcore` | 8 | 841.24 | 30.75% | 12.49% |
| `httpcore-1.0.9/tests/_sync` | 8 | 709.36 | 4.18% | 0.0% |
| `httpcore-1.0.9/httpcore/_backends` | 7 | 644.64 | 54.09% | 40.28% |
| `httpcore-1.0.9/tests` | 5 | 359.72 | 18.76% | 0.0% |
| `httpcore-1.0.9/tests/benchmark` | 2 | 275.98 | 40.21% | 0.0% |
| `httpcore-1.0.9` | 3 | 12.78 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `httpcore-1.0.9/httpcore/_async/http_proxy.py` -> **99.9993%** Exposure
- `httpcore-1.0.9/httpcore/_sync/http_proxy.py` -> **99.9993%** Exposure
- `httpcore-1.0.9/httpcore/_backends/mock.py` -> **99.9981%** Exposure
- `httpcore-1.0.9/httpcore/_synchronization.py` -> **99.9474%** Exposure
- `httpcore-1.0.9/httpcore/_backends/base.py` -> **97.8733%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `httpcore-1.0.9/httpcore/_async/connection_pool.py` -> **100.0%** Exposure
- `httpcore-1.0.9/httpcore/_async/http2.py` -> **100.0%** Exposure
- `httpcore-1.0.9/httpcore/_sync/connection.py` -> **100.0%** Exposure
- `httpcore-1.0.9/httpcore/_sync/connection_pool.py` -> **100.0%** Exposure
- `httpcore-1.0.9/httpcore/_sync/http2.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `httpcore-1.0.9/tests/_async/test_connection_pool.py` -> **18** Orphaned Functions | **6** Duplicates
- `httpcore-1.0.9/tests/_sync/test_connection_pool.py` -> **18** Orphaned Functions | **6** Duplicates
- `httpcore-1.0.9/tests/_async/test_connection.py` -> **13** Orphaned Functions | **6** Duplicates
- `httpcore-1.0.9/tests/test_models.py` -> **17** Orphaned Functions | **2** Duplicates
- `httpcore-1.0.9/tests/_sync/test_connection.py` -> **12** Orphaned Functions | **6** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `224` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `httpcore-1.0.9/httpcore/_async/http2.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.969)
- **Top Global Matches:** file_cluster_12: 6.969, file_cluster_5: 8.511, file_cluster_16: 8.883
- **Magnitude:** 665.02 | **LOC:** 593 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **17**; blast radius 15.819; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.4%)
- **Documentation Coverage:** 88.6364% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_receive_events` **(Stateful Encapsulated Methods)** (Impact: 26.4)
  * `handle_async_request` **(Stateful Encapsulated Methods)** (Impact: 19.0)
  * `_receive_response` **(Stateful Encapsulated Methods)** (Impact: 13.1)
    * *Intent:* # Receiving the response...
  * `_response_closed` **(Stateful Encapsulated Methods)** (Impact: 12.8)
  * `_send_request_headers` **(Stateful Encapsulated Methods)** (Impact: 11.5)
    * *Intent:* # Sending the request... """ Send the request headers to a given stream ID. """
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 42 instances
* *Amplified Cascading Flux:* 44 instances
* *Async & Concurrency (weighted view):* 279
* *State Mutation (weighted view):* 177
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 138`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 89`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 69`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 10`, Locks & Synchronization `sync_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.819
  * `Betweenness (structural):` 0.002277 | `Closeness (structural):` 0.180451
  * `Imports (Out-Degree: 6):` .._backends.base, .._exceptions, .._models, .._synchronization, .._trace, .interfaces, __future__, enum...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `httpcore-1.0.9/tests/_async/test_connection_pool.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.246)
- **Top Global Matches:** file_cluster_12: 7.246, file_cluster_5: 9.299, file_cluster_15: 9.47
- **Magnitude:** 661.6 | **LOC:** 833 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 8.45; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.5%), Complexity Load (formerly Cognitive Load) (36.3%)
- **Documentation Coverage:** 34.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_connection_pool_with_keepalive` **(Defensive Guards)** (Impact: 11.6)
    * *Intent:* """ By default HTTP/1.1 requests should be returned to the connection pool. """
  * `test_connection_pool_concurrency_same_domain_keepalive` **(I/O & Config Routines)** (Impact: 6.3)
    * *Intent:* """ HTTP/1.1 requests made in concurrency must not ever exceed the maximum number of allowable conne...
  * `test_connection_pool_concurrency` **(Annotated & Test Methods)** (Impact: 6.1)
    * *Intent:* """ HTTP/1.1 requests made in concurrency must not ever exceed the maximum number of allowable conne...
  * `test_connection_pool_with_http2` **(I/O & Config Routines)** (Impact: 6.0)
    * *Intent:* """ Test a connection pool with HTTP/2 requests. """
  * `test_connection_pool_concurrency_same_domain_closing` **(Annotated & Test Methods)** (Impact: 6.0)
    * *Intent:* """ HTTP/1.1 requests made in concurrency must not ever exceed the maximum number of allowable conne...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 64 instances
* *Amplified Cascading Flux:* 24 instances
* *Async & Concurrency (weighted view):* 408
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 202`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 59`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 27`, Async & Concurrency `concurrency: 88`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 64`, Documentation Blocks `doc: 17`, Test Assertions `test: 44`, Resource Cleanup (close/free/dispose) `cleanup: 42`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.45
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` hpack, httpcore, hyperframe.frame, logging, pytest, trio, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `httpcore-1.0.9/httpcore/_async/http11.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.003)
- **Top Global Matches:** file_cluster_12: 7.003, file_cluster_16: 8.104, file_cluster_15: 8.694
- **Magnitude:** 422.02 | **LOC:** 380 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **14**; blast radius 15.819; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (100.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_async_request` **(Stateful Encapsulated Methods)** (Impact: 15.7)
  * `_receive_event` **(Stateful Encapsulated Methods)** (Impact: 11.8)
  * `_receive_response_headers` **(Stateful Encapsulated Methods)** (Impact: 9.9)
    * *Intent:* # Receiving the response...
  * `_response_closed` **(Encapsulated Accessors)** (Impact: 7.7)
  * `_receive_response_body` **(Stateful Encapsulated Methods)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 25 instances
* *Amplified Cascading Flux:* 25 instances
* *Async & Concurrency (weighted view):* 172
* *State Mutation (weighted view):* 109
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 113`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 59`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 47`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.819
  * `Betweenness (structural):` 0.002277 | `Closeness (structural):` 0.180451
  * `Imports (Out-Degree: 6):` .._backends.base, .._exceptions, .._models, .._synchronization, .._trace, .interfaces, __future__, enum...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `httpcore-1.0.9/httpcore/_sync/http2.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.607)
- **Top Global Matches:** file_cluster_12: 6.607, file_cluster_5: 8.292, file_cluster_16: 8.521
- **Magnitude:** 388.02 | **LOC:** 593 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **17**; blast radius 14.728; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 88.6364% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_receive_events` **(Stateful Encapsulated Methods)** (Impact: 26.4)
  * `handle_request` **(Stateful Encapsulated Methods)** (Impact: 19.0)
  * `_receive_response` **(Stateful Encapsulated Methods)** (Impact: 13.1)
    * *Intent:* # Receiving the response...
  * `_response_closed` **(Stateful Encapsulated Methods)** (Impact: 12.8)
  * `_send_request_headers` **(Stateful Encapsulated Methods)** (Impact: 11.5)
    * *Intent:* # Sending the request... """ Send the request headers to a given stream ID. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 179
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 104`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 89`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 17`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 10`, Locks & Synchronization `sync_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.728
  * `Betweenness (structural):` 0.00179 | `Closeness (structural):` 0.180012
  * `Imports (Out-Degree: 6):` .._backends.base, .._exceptions, .._models, .._synchronization, .._trace, .interfaces, __future__, enum...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `httpcore-1.0.9/httpcore/_models.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.915)
- **Top Global Matches:** file_cluster_5: 7.915, file_cluster_12: 7.936, file_cluster_0: 8.525
- **Magnitude:** 342.92 | **LOC:** 517 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **32** in-repo importer(s); it depends on **5**; blast radius 139.122; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (86.7%), Connectivity (formerly Api Exposure) (63.6%), Guard Balance (formerly Safety Score) (62.4%)
- **Documentation Coverage:** 91.3043% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `include_request_headers` **(Many-Argument Workhorses)** (Impact: 23.4)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 17.4)
  * `enforce_headers` **(Defensive Guards)** (Impact: 11.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 9.9)
  * `__eq__` **(Defensive Guards)** (Impact: 9.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 36 instances
* *Async & Concurrency (weighted view):* 17
* *State Mutation (weighted view):* 123
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 51`
* *Architecture:* Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 139.122
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.582058
  * `Imports (Out-Degree: 0):` __future__, base64, ssl, typing, urllib.parse
  * `Imported By (In-Degree: 32):` (Excluded from Brief to save tokens)

### `httpcore-1.0.9/httpcore/_async/connection_pool.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.885)
- **Top Global Matches:** file_cluster_12: 8.885, file_cluster_4: 8.92, file_cluster_5: 9.493
- **Magnitude:** 332.58 | **LOC:** 421 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **14**; blast radius 13.472; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 83.871% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_assign_requests_to_connections` **(Compute Cores)** (Impact: 29.0)
    * *Intent:* """ Manage the state of the connection pool, assigning incoming requests to connections as available...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 18.9)
  * `handle_async_request` **(Defensive Guards)** (Impact: 12.2)
    * *Intent:* """ Send an HTTP request, and return an HTTP response. This is the core implementation that is calle...
  * `create_connection` **(Compute Cores)** (Impact: 9.5)
  * `__repr__` **(Compute Cores)** (Impact: 5.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 34 instances
* *Async & Concurrency (weighted view):* 70
* *State Mutation (weighted view):* 133
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 65`
* *Architecture:* Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 20`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.472
  * `Betweenness (structural):` 0.007306 | `Closeness (structural):` 0.151629
  * `Imports (Out-Degree: 9):` .._backends.auto, .._backends.base, .._exceptions, .._models, .._synchronization, .connection, .http_proxy, .interfaces...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `httpcore-1.0.9/tests/_async/test_connection.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.0)
- **Top Global Matches:** file_cluster_0: 7.0, file_cluster_13: 8.422, file_cluster_15: 9.364
- **Magnitude:** 327.58 | **LOC:** 382 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 8.45; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.6%), Complexity Load (formerly Cognitive Load) (43.4%)
- **Documentation Coverage:** 80.9524% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `connect_tcp` **(Generic / Templated Code)** (Impact: 6.1)
  * `start_tls` **(Generic / Templated Code)** (Impact: 5.1)
  * `test_write_error_with_response_sent` **(Annotated & Test Methods)** (Impact: 4.6)
    * *Intent:* """ If a server half-closes the connection while the client is sending the request, it may still sen...
  * `write` **(Generic / Templated Code)** (Impact: 4.3)
  * `write` **(Generic / Templated Code)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 26 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 177
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 41`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 24`, Async & Concurrency `concurrency: 47`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 4`, Test Assertions `test: 27`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.45
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` hpack, httpcore, hyperframe.frame, pytest, ssl, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `httpcore-1.0.9/httpcore/_async/socks_proxy.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.403)
- **Top Global Matches:** file_cluster_15: 6.403, file_cluster_16: 7.324, file_cluster_12: 7.824
- **Magnitude:** 295.4 | **LOC:** 342 | **CtrlFlow:** 11.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **15**; blast radius 11.216; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_async_request` **(Stateful Encapsulated Methods)** (Impact: 25.0)
  * `_init_socks5_connection` **(Many-Argument Workhorses)** (Impact: 16.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 13.6)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 7.6)
  * `is_available` **(Compute Cores)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 26 instances
* *Async & Concurrency (weighted view):* 83
* *State Mutation (weighted view):* 103
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 51`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 18`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.216
  * `Betweenness (structural):` 0.0039 | `Closeness (structural):` 0.146489
  * `Imports (Out-Degree: 11):` .._backends.auto, .._backends.base, .._exceptions, .._models, .._ssl, .._synchronization, .._trace, .connection_pool...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `httpcore-1.0.9/tests/_async/test_http11.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.859)
- **Top Global Matches:** file_cluster_13: 6.859, file_cluster_2: 8.335, file_cluster_10: 8.662
- **Magnitude:** 277.76 | **LOC:** 381 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 8.45; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (36.3%), Connectivity (formerly Api Exposure) (8.9%)
- **Documentation Coverage:** 7.6923% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_http11_upgrade_with_trailing_data` **(I/O & Config Routines)** (Impact: 3.4)
    * *Intent:* """ HTTP "101 Switching Protocols" indicates an upgraded connection. In `CONNECT` and `Upgrade:` req...
  * `test_http11_early_hints` **(Annotated & Test Methods)** (Impact: 2.7)
    * *Intent:* """ HTTP "103 Early Hints" is an interim response. We simply ignore it and return the final response...
  * `test_http11_upgrade_connection` **(Annotated & Test Methods)** (Impact: 2.6)
    * *Intent:* """ HTTP "101 Switching Protocols" indicates an upgraded connection. We should return the response, ...
  * `test_http11_connection_with_local_protocol_error` **(Annotated & Test Methods)** (Impact: 2.5)
    * *Intent:* """ If a local protocol error occurs, then no response will be returned, and the connection will not...
  * `test_http11_expect_continue` **(Annotated & Test Methods)** (Impact: 2.5)
    * *Intent:* """ HTTP "100 Continue" is an interim response. We simply ignore it and return the final response. h...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 29 instances
* *Async & Concurrency (weighted view):* 192
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 116`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 37`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 47`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 12`, Test Assertions `test: 32`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.45
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` httpcore, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `httpcore-1.0.9/httpcore/_async/http_proxy.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.308)
- **Top Global Matches:** file_cluster_15: 7.308, file_cluster_12: 7.608, file_cluster_16: 8.164
- **Magnitude:** 266.14 | **LOC:** 368 | **CtrlFlow:** 6.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **16**; blast radius 11.216; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_async_request` **(Stateful Encapsulated Methods)** (Impact: 23.0)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 20.8)
  * `merge_headers` **(Type Conversions)** (Impact: 11.2)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 5.0)
  * `create_connection` **(Compute Cores)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 18 instances
* *Async & Concurrency (weighted view):* 53
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 55`, Duplicated Logic `duplicate_logic: 16`
* *Architecture:* Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 16`
* *Defense:* Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.216
  * `Betweenness (structural):` 0.001627 | `Closeness (structural):` 0.146489
  * `Imports (Out-Degree: 11):` .._backends.base, .._exceptions, .._models, .._ssl, .._synchronization, .._trace, .connection, .connection_pool...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `httpcore-1.0.9/httpcore/_sync/connection_pool.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.746)
- **Top Global Matches:** file_cluster_4: 8.746, file_cluster_12: 8.749, file_cluster_5: 9.413
- **Magnitude:** 262.58 | **LOC:** 421 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **14**; blast radius 18.042; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.3%), Complexity Load (formerly Cognitive Load) (70.3%)
- **Documentation Coverage:** 83.871% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_assign_requests_to_connections` **(Compute Cores)** (Impact: 29.0)
    * *Intent:* """ Manage the state of the connection pool, assigning incoming requests to connections as available...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 18.9)
  * `handle_request` **(Defensive Guards)** (Impact: 12.2)
    * *Intent:* """ Send an HTTP request, and return an HTTP response. This is the core implementation that is calle...
  * `create_connection` **(Compute Cores)** (Impact: 9.5)
  * `__repr__` **(Compute Cores)** (Impact: 5.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 133
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 65`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.042
  * `Betweenness (structural):` 0.009878 | `Closeness (structural):` 0.165727
  * `Imports (Out-Degree: 9):` .._backends.base, .._backends.sync, .._exceptions, .._models, .._synchronization, .connection, .http_proxy, .interfaces...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `httpcore-1.0.9/tests/benchmark/client.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.889)
- **Top Global Matches:** file_cluster_5: 7.889, file_cluster_7: 9.811, file_cluster_12: 10.254
- **Magnitude:** 256.38 | **LOC:** 191 | **CtrlFlow:** 13.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 8.45; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_sync_requests` **(Defensive Guards)** (Impact: 16.0)
  * `run_async_requests` **(Defensive Guards)** (Impact: 14.4)
  * `run_in_executor` **(Generic / Templated Code)** (Impact: 5.5)
  * `main` **(I/O & Config Routines)** (Impact: 4.8)
  * `gather_limited_concurrency` **(Generic / Templated Code)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Race Conditions:* 20 instances
* *Amplified Cascading Flux:* 11 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *Async & Concurrency (weighted view):* 129
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, Process Exit, Eval & Shell Execution `high_risk_execution: 10`, State Mutation `state_mutation: 32`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 29`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.45
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` aiohttp, asyncio, concurrent.futures, contextlib, httpcore, matplotlib.axes, matplotlib.pyplot, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `httpcore-1.0.9/tests/_sync/test_connection_pool.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.285)
- **Top Global Matches:** file_cluster_12: 6.285, file_cluster_15: 8.597, file_cluster_5: 9.109
- **Magnitude:** 252.94 | **LOC:** 833 | **CtrlFlow:** 4.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 8.45; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.9%), Connectivity (formerly Api Exposure) (9.9%), Complexity Load (formerly Cognitive Load) (7.1%)
- **Documentation Coverage:** 34.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_connection_pool_with_keepalive` **(Defensive Guards)** (Impact: 11.6)
    * *Intent:* """ By default HTTP/1.1 requests should be returned to the connection pool. """
  * `test_connection_pool_concurrency_same_domain_keepalive` **(I/O & Config Routines)** (Impact: 6.3)
    * *Intent:* """ HTTP/1.1 requests made in concurrency must not ever exceed the maximum number of allowable conne...
  * `test_connection_pool_concurrency` **(I/O & Config Routines)** (Impact: 6.1)
    * *Intent:* """ HTTP/1.1 requests made in concurrency must not ever exceed the maximum number of allowable conne...
  * `test_connection_pool_with_http2` **(I/O & Config Routines)** (Impact: 6.0)
    * *Intent:* """ Test a connection pool with HTTP/2 requests. """
  * `test_connection_pool_concurrency_same_domain_closing` **(I/O & Config Routines)** (Impact: 6.0)
    * *Intent:* """ HTTP/1.1 requests made in concurrency must not ever exceed the maximum number of allowable conne...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 175`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 59`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 27`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 64`, Documentation Blocks `doc: 17`, Test Assertions `test: 26`, Resource Cleanup (close/free/dispose) `cleanup: 43`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.45
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` hpack, httpcore, hyperframe.frame, logging, pytest, tests, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `httpcore-1.0.9/httpcore/_sync/http11.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.592)
- **Top Global Matches:** file_cluster_12: 6.592, file_cluster_16: 7.664, file_cluster_15: 8.304
- **Magnitude:** 250.02 | **LOC:** 380 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **14**; blast radius 14.728; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_request` **(Stateful Encapsulated Methods)** (Impact: 15.7)
  * `_receive_event` **(Stateful Encapsulated Methods)** (Impact: 11.8)
  * `_receive_response_headers` **(Stateful Encapsulated Methods)** (Impact: 9.9)
    * *Intent:* # Receiving the response...
  * `_response_closed` **(Encapsulated Accessors)** (Impact: 7.7)
  * `_receive_response_body` **(Stateful Encapsulated Methods)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 109
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 93`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 59`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 22`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.728
  * `Betweenness (structural):` 0.00179 | `Closeness (structural):` 0.180012
  * `Imports (Out-Degree: 6):` .._backends.base, .._exceptions, .._models, .._synchronization, .._trace, .interfaces, __future__, enum...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `httpcore-1.0.9/httpcore/_async/connection.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.211)
- **Top Global Matches:** file_cluster_12: 7.211, file_cluster_15: 7.703, file_cluster_16: 8.405
- **Magnitude:** 247.98 | **LOC:** 223 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **16**; blast radius 13.519; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 92.5926% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_connect` **(Many-Argument Workhorses)** (Impact: 18.6)
  * `handle_async_request` **(Stateful Encapsulated Methods)** (Impact: 15.6)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 8.4)
  * `is_available` **(Compute Cores)** (Impact: 7.6)
  * `info` **(Compute Cores)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 19 instances
* *Async & Concurrency (weighted view):* 79
* *State Mutation (weighted view):* 74
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 36`
* *Architecture:* Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 19`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.519
  * `Betweenness (structural):` 0.006768 | `Closeness (structural):` 0.162869
  * `Imports (Out-Degree: 10):` .._backends.auto, .._backends.base, .._exceptions, .._models, .._ssl, .._synchronization, .._trace, .http11...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `httpcore-1.0.9/httpcore/_synchronization.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.873)
- **Top Global Matches:** file_cluster_12: 7.873, file_cluster_5: 8.91, file_cluster_15: 9.349
- **Magnitude:** 238.18 | **LOC:** 319 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **7**; blast radius 28.447; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.0%)
- **Documentation Coverage:** 84.7826% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wait` **(Type Conversions)** (Impact: 9.4)
  * `current_async_library` **(Defensive Guards)** (Impact: 8.2)
    * *Intent:* # Determine if we're running under trio or asyncio. # See https://sniffio.readthedocs.io/en/latest/ ...
  * `__aexit__` **(Generic / Templated Code)** (Impact: 7.2)
  * `__exit__` **(Generic / Templated Code)** (Impact: 7.2)
  * `__aenter__` **(Compute Cores)** (Impact: 6.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 16 instances
* *Async & Concurrency (weighted view):* 36
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 26`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 24`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 8`, Locks & Synchronization `sync_locks: 21`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 28.447
  * `Betweenness (structural):` 0.000108 | `Closeness (structural):` 0.291667
  * `Imports (Out-Degree: 1):` ._exceptions, __future__, anyio, sniffio, threading, trio, types
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `httpcore-1.0.9/tests/_async/test_http2.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.981)
- **Top Global Matches:** file_cluster_13: 6.981, file_cluster_2: 8.048, file_cluster_15: 8.213
- **Magnitude:** 221.92 | **LOC:** 383 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 8.45; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.4%), Complexity Load (formerly Cognitive Load) (40.6%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_http2_remote_max_streams_update` **(Defensive Guards)** (Impact: 6.5)
    * *Intent:* """ If the remote server updates the maximum concurrent streams value, we should be adjusting how ma...
  * `test_http2_connection_with_flow_control` **(I/O & Config Routines)** (Impact: 3.9)
  * `test_http2_connection_with_goaway` **(I/O & Config Routines)** (Impact: 3.4)
    * *Intent:* """ If a GoAway frame occurs, then no response will be returned, and the connection will not be reus...
  * `test_http2_connection_with_rst_stream` **(I/O & Config Routines)** (Impact: 3.1)
    * *Intent:* """ If a stream reset occurs, then no response will be returned, but the connection will remain reus...
  * `test_http2_connection` **(Defensive Guards)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 22 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 147
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 26`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 37`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 6`, Test Assertions `test: 28`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.45
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` hpack, httpcore, hyperframe.frame, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `httpcore-1.0.9/httpcore/_sync/http_proxy.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.184)
- **Top Global Matches:** file_cluster_15: 7.184, file_cluster_12: 7.527, file_cluster_16: 8.04
- **Magnitude:** 215.14 | **LOC:** 368 | **CtrlFlow:** 6.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **16**; blast radius 11.647; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_request` **(Stateful Encapsulated Methods)** (Impact: 23.0)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 20.8)
  * `merge_headers` **(Type Conversions)** (Impact: 11.2)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 5.0)
  * `create_connection` **(Compute Cores)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 93
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 55`, Duplicated Logic `duplicate_logic: 16`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 16`
* *Defense:* Documentation Blocks `doc: 3`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.647
  * `Betweenness (structural):` 0.002085 | `Closeness (structural):` 0.154859
  * `Imports (Out-Degree: 11):` .._backends.base, .._exceptions, .._models, .._ssl, .._synchronization, .._trace, .connection, .connection_pool...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `httpcore-1.0.9/httpcore/_sync/socks_proxy.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.126)
- **Top Global Matches:** file_cluster_15: 6.126, file_cluster_16: 7.066, file_cluster_12: 7.648
- **Magnitude:** 212.4 | **LOC:** 342 | **CtrlFlow:** 11.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **15**; blast radius 11.647; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.7%), Complexity Load (formerly Cognitive Load) (56.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_request` **(Stateful Encapsulated Methods)** (Impact: 25.0)
  * `_init_socks5_connection` **(Many-Argument Workhorses)** (Impact: 16.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 13.6)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 7.6)
  * `is_available` **(Compute Cores)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 103
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 51`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 12`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 2`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.647
  * `Betweenness (structural):` 0.002302 | `Closeness (structural):` 0.154859
  * `Imports (Out-Degree: 11):` .._backends.base, .._backends.sync, .._exceptions, .._models, .._ssl, .._synchronization, .._trace, .connection_pool...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `httpcore-1.0.9/tests/test_cancellations.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.352)
- **Top Global Matches:** file_cluster_0: 8.352, file_cluster_13: 9.524, file_cluster_5: 9.897
- **Magnitude:** 195.14 | **LOC:** 246 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 8.45; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.9%), Complexity Load (formerly Cognitive Load) (25.0%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write` **(Stateful Encapsulated Methods)** (Impact: 6.3)
  * `read` **(Generic / Templated Code)** (Impact: 4.3)
  * `connect_tcp` **(Generic / Templated Code)** (Impact: 3.1)
  * `connect_tcp` **(Generic / Templated Code)** (Impact: 3.1)
  * `test_h2_timeout_during_response` **(Annotated & Test Methods)** (Impact: 2.7)
    * *Intent:* """ An async timeout on an HTTP/2 during the response reading should leave the connection in a neatl...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 106
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 17`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 36`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 10`, Test Assertions `test: 18`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.45
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` anyio, hpack, httpcore, hyperframe, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `httpcore-1.0.9/httpcore/_trace.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.973)
- **Top Global Matches:** file_cluster_5: 7.973, file_cluster_12: 8.365, file_cluster_7: 9.754
- **Magnitude:** 185.7 | **LOC:** 108 | **CtrlFlow:** 28.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **6**; blast radius 22.976; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `trace` **(Compute Cores)** (Impact: 18.9)
  * `atrace` **(Compute Cores)** (Impact: 18.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 10.6)
  * `__exit__` **(Many-Argument Workhorses)** (Impact: 9.6)
  * `__aexit__` **(Generic / Templated Code)** (Impact: 9.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 21 instances
* *Async & Concurrency (weighted view):* 37
* *State Mutation (weighted view):* 65
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 23`
* *Architecture:* Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 22.976
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.258036
  * `Imports (Out-Degree: 1):` ._models, __future__, inspect, logging, types, typing
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `httpcore-1.0.9/httpcore/_sync/connection.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.95)
- **Top Global Matches:** file_cluster_12: 6.95, file_cluster_15: 7.4, file_cluster_16: 8.111
- **Magnitude:** 170.98 | **LOC:** 223 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **16**; blast radius 13.984; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.2%), Complexity Load (formerly Cognitive Load) (61.0%)
- **Documentation Coverage:** 92.5926% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_connect` **(Many-Argument Workhorses)** (Impact: 18.6)
  * `handle_request` **(Stateful Encapsulated Methods)** (Impact: 15.6)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 8.4)
  * `is_available` **(Compute Cores)** (Impact: 7.6)
  * `info` **(Compute Cores)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 36`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.984
  * `Betweenness (structural):` 0.004791 | `Closeness (structural):` 0.171429
  * `Imports (Out-Degree: 10):` .._backends.base, .._backends.sync, .._exceptions, .._models, .._ssl, .._synchronization, .._trace, .http11...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `httpcore-1.0.9/httpcore/_backends/sync.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.803)
- **Top Global Matches:** file_cluster_12: 6.803, file_cluster_5: 8.039, file_cluster_7: 8.363
- **Magnitude:** 162.66 | **LOC:** 242 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **9**; blast radius 16.096; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (84.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_extra_info` **(Defensive Guards)** (Impact: 12.7)
  * `connect_tcp` **(Many-Argument Workhorses)** (Impact: 12.0)
  * `_perform_io` **(Stateful Encapsulated Methods)** (Impact: 11.6)
  * `get_extra_info` **(Compute Cores)** (Impact: 11.0)
  * `connect_unix_socket` **(Many-Argument Workhorses)** (Impact: 10.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 22`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 15`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.096
  * `Betweenness (structural):` 0.004978 | `Closeness (structural):` 0.242624
  * `Imports (Out-Degree: 3):` .._exceptions, .._utils, .base, __future__, functools, socket, ssl, sys...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `httpcore-1.0.9/tests/_async/test_http_proxy.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.796)
- **Top Global Matches:** file_cluster_0: 7.796, file_cluster_13: 7.884, file_cluster_11: 8.115
- **Magnitude:** 153.96 | **LOC:** 279 | **CtrlFlow:** 2.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 8.45; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (36.9%), Complexity Load (formerly Cognitive Load) (36.2%)
- **Documentation Coverage:** 37.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_proxy_tunneling_http2` **(Defensive Guards)** (Impact: 6.1)
    * *Intent:* """ Send an HTTP/2 request via a proxy. """
  * `test_proxy_tunneling` **(Defensive Guards)** (Impact: 5.6)
    * *Intent:* """ Send an HTTPS request via a proxy. """
  * `test_proxy_forwarding` **(Defensive Guards)** (Impact: 5.5)
    * *Intent:* """ Send an HTTP request via a proxy. """
  * `connect_tcp` **(Generic / Templated Code)** (Impact: 3.1)
  * `start_tls` **(Encapsulated Accessors)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 85
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 14`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 20`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 5`, Test Assertions `test: 13`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.45
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` hpack, httpcore, hyperframe.frame, pytest, ssl, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `httpcore-1.0.9/tests/_sync/test_connection.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.614)
- **Top Global Matches:** file_cluster_0: 6.614, file_cluster_13: 8.633, file_cluster_15: 8.757
- **Magnitude:** 150.4 | **LOC:** 382 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 8.45; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.9%), Complexity Load (formerly Cognitive Load) (12.0%), Connectivity (formerly Api Exposure) (9.0%)
- **Documentation Coverage:** 80.9524% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `connect_tcp` **(Generic / Templated Code)** (Impact: 6.1)
  * `start_tls` **(Generic / Templated Code)** (Impact: 5.1)
  * `test_write_error_with_response_sent` **(Annotated & Test Methods)** (Impact: 4.6)
    * *Intent:* """ If a server half-closes the connection while the client is sending the request, it may still sen...
  * `write` **(Generic / Templated Code)** (Impact: 4.3)
  * `write` **(Generic / Templated Code)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 41`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 24`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 4`, Test Assertions `test: 18`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.45
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` hpack, httpcore, hyperframe.frame, pytest, ssl, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `httpcore-1.0.9/tests/_async/test_http_proxy.py` (PYTHON) | Magnitude: 153.96 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 198), Structural Keywords (return/def/void/export) (structural_boundaries: 80), Defensive Checks (assert/try/guards) (safety: 38), Variable Declarations (core_var_decl: 34)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `httpcore-1.0.9/tests/_sync/test_http_proxy.py` (PYTHON) | Magnitude: 68.86 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 198), Structural Keywords (return/def/void/export) (structural_boundaries: 75), Defensive Checks (assert/try/guards) (safety: 38), Variable Declarations (core_var_decl: 34)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `httpcore-1.0.9/httpcore/_async/connection_pool.py` (PYTHON) | Magnitude: 332.58 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 259), Structural Keywords (return/def/void/export) (structural_boundaries: 85), Variable Declarations (core_var_decl: 83), snake_case Names (design_snake_case: 69)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `httpcore-1.0.9/tests/test_api.py` (PYTHON) | Magnitude: 11.16 | Delta: **0.152** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 8), Defensive Checks (assert/try/guards) (safety: 4), Calls & Signatures With Arguments (args: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `httpcore-1.0.9/tests/_sync/test_socks_proxy.py` (PYTHON) | Magnitude: 42.64 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 125), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Defensive Checks (assert/try/guards) (safety: 24), Variable Declarations (core_var_decl: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `httpcore-1.0.9/httpcore/_sync/connection_pool.py` (PYTHON) | Magnitude: 262.58 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 259), Variable Declarations (core_var_decl: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 74), snake_case Names (design_snake_case: 69)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `httpcore-1.0.9/httpcore/_models.py` (PYTHON) | Magnitude: 342.92 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 300), Structural Keywords (return/def/void/export) (structural_boundaries: 69), Variable Declarations (core_var_decl: 56), State Mutation (state_mutation: 51)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `httpcore-1.0.9/httpcore/__init__.py` -> **Severity: 8.874** (Bridge: 0.1362 * Flux: 65.1403%)
- `httpcore-1.0.9/httpcore/_sync/connection_pool.py` -> **Severity: 0.988** (Bridge: 0.0099 * Flux: 100.0%)
- `httpcore-1.0.9/httpcore/_async/__init__.py` -> **Severity: 0.756** (Bridge: 0.045 * Flux: 16.7982%)
- `httpcore-1.0.9/httpcore/_async/connection_pool.py` -> **Severity: 0.731** (Bridge: 0.0073 * Flux: 100.0%)
- `httpcore-1.0.9/httpcore/_async/connection.py` -> **Severity: 0.677** (Bridge: 0.0068 * Flux: 99.9999%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `httpcore-1.0.9/httpcore/_models.py` -> **Severity: 36.349** (Embedded: 0.5821 * Error Risk: 62.4495%)
- `httpcore-1.0.9/httpcore/_exceptions.py` -> **Severity: 25.685** (Embedded: 0.4926 * Error Risk: 52.1415%)
- `httpcore-1.0.9/httpcore/_backends/base.py` -> **Severity: 24.232** (Embedded: 0.4527 * Error Risk: 53.5295%)
- `httpcore-1.0.9/httpcore/_trace.py` -> **Severity: 20.445** (Embedded: 0.258 * Error Risk: 79.2347%)
- `httpcore-1.0.9/httpcore/_synchronization.py` -> **Severity: 18.07** (Embedded: 0.2917 * Error Risk: 61.9558%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `httpcore-1.0.9/httpcore/_models.py` -> **Severity: 12702.437** (Blast Radius: 139.122 * Doc Risk: 91.3043%)
- `httpcore-1.0.9/httpcore/_exceptions.py` -> **Severity: 8344.8** (Blast Radius: 83.448 * Doc Risk: 100.0%)
- `httpcore-1.0.9/httpcore/_backends/base.py` -> **Severity: 5565.7** (Blast Radius: 55.657 * Doc Risk: 100.0%)
- `httpcore-1.0.9/httpcore/__init__.py` -> **Severity: 4986.7** (Blast Radius: 49.867 * Doc Risk: 100.0%)
- `httpcore-1.0.9/httpcore/_synchronization.py` -> **Severity: 2411.811** (Blast Radius: 28.447 * Doc Risk: 84.7826%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2120 call pairs -- scoped 38.4%, unique 0.0%, ambiguous 12.8%, external 48.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 2120 | 38.4% | 0.0% | 12.8% | 48.8% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 50 source files by call graph, 0 headers by include count, 7 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `httpcore-1.0.9/httpcore/_models.py` | 26 (+1 possible) | 138 | 81 |
| `httpcore-1.0.9/httpcore/_synchronization.py` | 13 | 31 | 68 |
| `httpcore-1.0.9/httpcore/_backends/mock.py` | 10 | 24 | 0 |
| `httpcore-1.0.9/httpcore/_trace.py` | 10 | 22 | 0 |
| `httpcore-1.0.9/httpcore/_exceptions.py` | 6 | 22 | 3 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 16 | 16 | 0 |
| hpack | 9 | 9 | 0 |
| hyperframe | 9 | 9 | 0 |
| h11 | 2 | 2 | 0 |
| h2 | 2 | 10 | 0 |
| socksio | 2 | 2 | 0 |
| aiohttp | 1 | 1 | 0 |
| certifi | 1 | 1 | 0 |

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
