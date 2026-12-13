# ARCHITECTURAL_BRIEF: aiohttp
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
- **Scope:** 212 analyzed artifact(s), 76035 LOC.
- **Load-bearing artifact:** `aiohttp-3.13.5/aiohttp/web.py` -- 62 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `aiohttp-3.13.5/tests/test_client_functional.py` -- pulls in 36 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `aiohttp-3.13.5/tests/test_client_functional.py` at magnitude 10339.46 (structural weight, not risk).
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
| Total Artifacts | 290 |
| Analyzed Artifacts (Scanned) | 212 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 78 |
| Total LOC | 76035 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 73.1% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3265 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1446 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 20.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.7751 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 14 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 173 | 65328 | 81.6% |
| M4 | 13 | 74 | 6.1% |
| PLAINTEXT | 10 | 1 | 4.7% |
| XML | 3 | 4 | 1.4% |
| JSON | 3 | 676 | 1.4% |
| MAKEFILE | 2 | 294 | 0.9% |
| C | 2 | 9332 | 0.9% |
| SHELL | 2 | 3 | 0.9% |
| CSS | 1 | 6 | 0.5% |
| BATCH | 1 | 212 | 0.5% |
| HTML | 1 | 94 | 0.5% |
| DOCKERFILE | 1 | 11 | 0.5% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 211 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 29%, Large Core Modules (3) 19%, Data / Markup / Trivial 17%, Parameter Forwarders Files 9%, Declarative / Non-Code 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 200 | 94.3% |
| Unknown | 1 | 0.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 9 | 4.2% |
| Static: Minified & Vendor Opaque Mass | 2 | 0.9% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 78*

**Composition by Extension & Reason:**
- `.rst`: 40x Excluded (Unsupported Extension: '.rst')
- `.txt`: 1x Excluded (Machine-Generated Source Code Signature: 51 LOC), 1x Excluded (Machine-Generated Source Code Signature: 53 LOC), 1x Excluded (Machine-Generated Source Code Signature: 315 LOC)
- `no_extension`: 2x Unsupported Format (.undeterminable), 1x Excluded (Unsupported Extension: '.unknown_mime_type'), 1x Excluded (Unsupported Extension: '.dockerignore')
- `.c`: 1x Excluded (Machine-Generated Source Code Signature: 31398 LOC), 1x Excluded (Machine-Generated Source Code Signature: 10589 LOC), 1x Excluded (Machine-Generated Source Code Signature: 8687 LOC)
- `.svg`: 1x Excluded (Machine-Generated Source Code Signature: 56 LOC), 1x Excluded (Machine-Generated Source Code Signature: 16 LOC), 1x Excluded (Machine-Generated Source Code Signature: 710 LOC)
- `.png`: 2x Excluded (Explicitly Denied Extension: '.png')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 459 LOC)
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')
- `.crt`: 1x Excluded (Unsupported Extension: '.crt')
- `.csr`: 1x Excluded (Unsupported Extension: '.csr')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.jpg`: 1x Excluded (Explicitly Denied Extension: '.jpg')
- `.aiohttp`: 1x Excluded (Unsupported Extension: '.aiohttp')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.9 | 35.3 | 40.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 86.7 | 48.9 | 54.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.9 | 4.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 11.0 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 16.7 | 11.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 60.9 | 100.0 | 100.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 29.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 8.7 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 49.5 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 70.0 | 94.9 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 1.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 749 | 107 | 10 | `aiohttp-3.13.5/tests/test_client_functional.py` |
| cleanup | 2667 | 113 | 36 | `aiohttp-3.13.5/tests/test_connector.py` |
| guards | 9122 | 145 | 123 | `aiohttp-3.13.5/tests/test_client_functional.py` |
| danger | 1968 | 130 | 30 | `aiohttp-3.13.5/tests/test_client_functional.py` |
| concurrency | 10940 | 130 | 113 | `aiohttp-3.13.5/tests/test_client_functional.py` |
| connectivity | 6100 | 167 | 78 | `aiohttp-3.13.5/tests/test_client_functional.py` |
| io | 3568 | 114 | 37 | `aiohttp-3.13.5/tests/test_client_functional.py` |
| crypto | 40 | 28 | 1 | `aiohttp-3.13.5/aiohttp/client_reqrep.py` |
| ipc | 22 | 9 | 0 | `aiohttp-3.13.5/tests/test_run_app.py` |
| time | 82 | 19 | 0 | `aiohttp-3.13.5/tests/test_cookiejar.py` |
| serialization | 63 | 22 | 1 | `aiohttp-3.13.5/tests/test_client_exceptions.py` |
| regex | 102 | 23 | 1 | `aiohttp-3.13.5/aiohttp/web_urldispatcher.py` |
| events | 178 | 34 | 1 | `aiohttp-3.13.5/tests/test_client_request.py` |
| tests | 7173 | 81 | 105 | `aiohttp-3.13.5/tests/test_connector.py` |
| docs | 1325 | 125 | 19 | `aiohttp-3.13.5/tests/test_cookie_helpers.py` |
| debt | 778 | 82 | 10 | `aiohttp-3.13.5/tests/test_client_functional.py` |
| mutation | 30765 | 174 | 419 | `aiohttp-3.13.5/tests/test_client_functional.py` |
| dead_code | 3039 | 89 | 45 | `aiohttp-3.13.5/tests/test_client_functional.py` |
| credential | 62 | 8 | 0 | `aiohttp-3.13.5/examples/token_refresh_middleware.py` |
| threat | 54 | 9 | 0 | `aiohttp-3.13.5/tests/test_cookiejar.py` |
| ml_ai | 3 | 1 | 0 | `aiohttp-3.13.5/aiohttp/_find_header.c` |
| ui | 10 | 1 | 0 | `aiohttp-3.13.5/examples/websocket.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.2111**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.2404**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `aiohttp-3.13.5/tests/test_client_functional.py` (Hits: 780)
- `aiohttp-3.13.5/tests/test_web_functional.py` (Hits: 325)
- `aiohttp-3.13.5/tests/test_connector.py` (Hits: 222)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **web.py** (`aiohttp-3.13.5/aiohttp/web.py`) — 62 inbound connections
2. **__init__.py** (`aiohttp-3.13.5/aiohttp/__init__.py`) — 53 inbound connections
3. **helpers.py** (`aiohttp-3.13.5/aiohttp/helpers.py`) — 44 inbound connections
4. **client.py** (`aiohttp-3.13.5/aiohttp/client.py`) — 43 inbound connections
5. **hdrs.py** (`aiohttp-3.13.5/aiohttp/hdrs.py`) — 39 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_client_functional.py** (`aiohttp-3.13.5/tests/test_client_functional.py`) — 36 outbound dependencies
2. **client_reqrep.py** (`aiohttp-3.13.5/aiohttp/client_reqrep.py`) — 33 outbound dependencies
3. **helpers.py** (`aiohttp-3.13.5/aiohttp/helpers.py`) — 33 outbound dependencies
4. **client.py** (`aiohttp-3.13.5/aiohttp/client.py`) — 30 outbound dependencies
5. **test_utils.py** (`aiohttp-3.13.5/aiohttp/test_utils.py`) — 30 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `find_header` **(Many-Argument Workhorses)** (@ `aiohttp-3.13.5/aiohttp/_find_header.c`) -> Impact: **6511.5** | LOC: 9853
- `_request` **(Many-Argument Workhorses)** (@ `aiohttp-3.13.5/aiohttp/client.py`) -> Impact: **559.2** | LOC: 456
- `__init__` **(Stateful Encapsulated Methods)** (@ `aiohttp-3.13.5/aiohttp/client.py`) -> Impact: **188.7** | LOC: 159
- `_ws_connect` **(Many-Argument Workhorses)** (@ `aiohttp-3.13.5/aiohttp/client.py`) -> Impact: **148.0** | LOC: 216
- `feed_data` **(Many-Argument Workhorses)** (@ `aiohttp-3.13.5/aiohttp/http_parser.py`) -> Impact: **135.4** | LOC: 218
- `feed_data` **(Stateful Encapsulated Methods)** (@ `aiohttp-3.13.5/aiohttp/http_parser.py`) -> Impact: **94.6** | LOC: 148
- `_handle_frame` **(Many-Argument Workhorses)** (@ `aiohttp-3.13.5/aiohttp/_websocket/reader_c.py`) -> Impact: **85.4** | LOC: 140
- `_handle_frame` **(Many-Argument Workhorses)** (@ `aiohttp-3.13.5/aiohttp/_websocket/reader_py.py`) -> Impact: **85.4** | LOC: 140
- `__init__` **(Many-Argument Workhorses)** (@ `aiohttp-3.13.5/aiohttp/client_reqrep.py`) -> Impact: **78.9** | LOC: 78
  * *Intent:* # N.B. # Adding __del__ method with self._writer closing doesn't make sense # because _writer is instance method, thus it keeps a reference to self. #...
- `_run_app` **(Many-Argument Workhorses)** (@ `aiohttp-3.13.5/aiohttp/web.py`) -> Impact: **78.8** | LOC: 121

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `aiohttp-3.13.5/tests` | 76 | 73365.06 | 29.36% | 0.0% |
| `aiohttp-3.13.5/aiohttp` | 55 | 30243.6 | 52.77% | 12.2% |
| `aiohttp-3.13.5/examples` | 26 | 7582.16 | 36.97% | 0.0% |
| `aiohttp-3.13.5/aiohttp/_websocket` | 10 | 1589.54 | 35.59% | 6.21% |
| `aiohttp-3.13.5/docs/code` | 1 | 279.04 | 81.31% | 89.78% |
| `aiohttp-3.13.5/requirements` | 14 | 183.82 | 0.99% | 0.0% |
| `aiohttp-3.13.5/tests/isolated` | 2 | 155.06 | 45.0% | 0.0% |
| `aiohttp-3.13.5` | 5 | 131.92 | 19.6% | 11.1% |
| `aiohttp-3.13.5/tests/autobahn/server` | 2 | 91.2 | 25.0% | 0.0% |
| `aiohttp-3.13.5/tests/autobahn/client` | 2 | 87.78 | 25.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `aiohttp-3.13.5/aiohttp/payload_streamer.py` -> **99.9447%** Exposure
- `aiohttp-3.13.5/aiohttp/client_exceptions.py` -> **97.4129%** Exposure
- `aiohttp-3.13.5/aiohttp/streams.py` -> **90.5292%** Exposure
- `aiohttp-3.13.5/docs/code/client_middleware_cookbook.py` -> **89.7789%** Exposure
- `aiohttp-3.13.5/aiohttp/payload.py` -> **83.5118%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `aiohttp-3.13.5/aiohttp/_http_parser.pyx` -> **100.0%** Exposure
- `aiohttp-3.13.5/aiohttp/_websocket/helpers.py` -> **100.0%** Exposure
- `aiohttp-3.13.5/aiohttp/_websocket/mask.pyx` -> **100.0%** Exposure
- `aiohttp-3.13.5/aiohttp/_websocket/models.py` -> **100.0%** Exposure
- `aiohttp-3.13.5/aiohttp/_websocket/reader_c.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `aiohttp-3.13.5/tests/test_client_functional.py` -> **240** Orphaned Functions | **121** Duplicates
- `aiohttp-3.13.5/tests/test_connector.py` -> **177** Orphaned Functions | **19** Duplicates
- `aiohttp-3.13.5/tests/test_client_request.py` -> **172** Orphaned Functions | **8** Duplicates
- `aiohttp-3.13.5/tests/test_http_parser.py` -> **167** Orphaned Functions | **0** Duplicates
- `aiohttp-3.13.5/tests/test_web_response.py` -> **145** Orphaned Functions | **4** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `aiohttp-3.13.5/examples/token_refresh_middleware.py` -> **100.0%** Exposure
- `aiohttp-3.13.5/examples/fake_server.py` -> **99.9954%** Exposure
- `aiohttp-3.13.5/tests/test_client_functional.py` -> **5.9472%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1345` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `aiohttp-3.13.5/tests/test_client_functional.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.454)
- **Top Global Matches:** file_cluster_12: 9.454, file_cluster_15: 10.339, file_cluster_11: 11.3
- **Magnitude:** 10339.46 | **LOC:** 5805 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **36**; blast radius 1.509; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.4%), Complexity Load (formerly Cognitive Load) (43.3%)
- **Documentation Coverage:** 94.7907% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_amazon_like_cookie_scenario` **(Defensive Guards)** (Impact: 18.5)
    * *Intent:* """Test real-world cookie scenario similar to Amazon."""
  * `test_file_upload_307_302_redirect_chain` **(Defensive Guards)** (Impact: 11.6)
  * `test_ssl_client_shutdown_timeout` **(Many-Argument Workhorses)** (Impact: 9.8)
  * `test_readline_error_on_conn_close` **(Defensive Guards)** (Impact: 9.0)
  * `test_HTTP_200_OK_METHOD_connector` **(Defensive Guards)** (Impact: 8.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1125 instances
* *Amplified Cascading Flux:* 117 instances
* *Async & Concurrency (weighted view):* 7095
* *State Mutation (weighted view):* 1345
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 80`, Structural Keywords (return/def/void/export) `structural_boundaries: 2544`, Calls & Signatures With Arguments `args: 538`, Function Declarations `func_start: 538`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 47`, State Mutation `state_mutation: 1111`, Duplicated Logic `duplicate_logic: 121`, Unreferenced Definitions `unreferenced_by_name: 240`
* *Architecture:* File & Network I/O `io: 780`, Public / Exported Surface `api: 545`, Async & Concurrency `concurrency: 1470`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 587`, Documentation Blocks `doc: 55`, Test Assertions `test: 350`, Locks & Synchronization `sync_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 308`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.509
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 23):` aiohttp, aiohttp.abc, aiohttp.client_exceptions, aiohttp.client_reqrep, aiohttp.compression_utils, aiohttp.connector, aiohttp.http_exceptions, aiohttp.http_writer...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiohttp-3.13.5/aiohttp/_find_header.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 7.476)
- **Top Global Matches:** file_cluster_1: 7.476, file_cluster_3: 48.524, file_cluster_8: 70.29
- **Magnitude:** 6705.94 | **LOC:** 9871 | **CtrlFlow:** 37.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 1.509; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.4%), Guard Balance (formerly Safety Score) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_header` **(Many-Argument Workhorses)** (Impact: 6511.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3474`, Structural Keywords (return/def/void/export) `structural_boundaries: 1739`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.509
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` _find_header.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiohttp-3.13.5/tests/test_connector.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.01)
- **Top Global Matches:** file_cluster_12: 9.01, file_cluster_15: 9.537, file_cluster_11: 10.494
- **Magnitude:** 5682.9 | **LOC:** 4537 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **28**; blast radius 1.509; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.9%), Complexity Load (formerly Cognitive Load) (44.0%)
- **Documentation Coverage:** 94.7581% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_tcp_connector_multiple_hosts_errors` **(Defensive Guards)** (Impact: 27.8)
  * `test_connect_reuse_proxy_headers` **(Many-Argument Workhorses)** (Impact: 26.1)
  * `create_connection` **(Many-Argument Workhorses)** (Impact: 24.6)
  * `test_tcp_connector_multiple_hosts_one_timeout` **(Defensive Guards)** (Impact: 14.2)
  * `test_tcp_connector_happy_eyeballs` **(Defensive Guards)** (Impact: 10.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 529 instances
* *Amplified Cascading Flux:* 91 instances
* *Async & Concurrency (weighted view):* 3405
* *State Mutation (weighted view):* 1148
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 1279`, Calls & Signatures With Arguments `args: 262`, Function Declarations `func_start: 252`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 966`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 19`, Unreferenced Definitions `unreferenced_by_name: 177`
* *Architecture:* File & Network I/O `io: 222`, Public / Exported Surface `api: 240`, Async & Concurrency `concurrency: 760`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 411`, Documentation Blocks `doc: 40`, Test Assertions `test: 534`, Locks & Synchronization `sync_locks: 20`, Resource Cleanup (close/free/dispose) `cleanup: 313`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.509
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` aiohttp, aiohttp.client, aiohttp.client_proto, aiohttp.client_reqrep, aiohttp.connector, aiohttp.pytest_plugin, aiohttp.resolver, aiohttp.test_utils...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiohttp-3.13.5/examples/server.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.509
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiohttp-3.13.5/tests/test_web_functional.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.646)
- **Top Global Matches:** file_cluster_12: 8.646, file_cluster_15: 8.955, file_cluster_11: 9.978
- **Magnitude:** 4978.4 | **LOC:** 2383 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 1.509; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.1%)
- **Documentation Coverage:** 99.1247% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_subapp_middleware_context` **(Defensive Guards)** (Impact: 8.7)
  * `test_request_tracing` **(Stateful Encapsulated Methods)** (Impact: 7.7)
  * `resolve` **(Many-Argument Workhorses)** (Impact: 7.5)
  * `test_files_upload_with_same_key` **(Defensive Guards)** (Impact: 7.3)
  * `handler` **(Defensive Guards)** (Impact: 6.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 563 instances
* *Amplified Cascading Flux:* 40 instances
* *Async & Concurrency (weighted view):* 3508
* *State Mutation (weighted view):* 681
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 1185`, Calls & Signatures With Arguments `args: 229`, Function Declarations `func_start: 229`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 601`, Duplicated Logic `duplicate_logic: 42`, Unreferenced Definitions `unreferenced_by_name: 105`
* *Architecture:* File & Network I/O `io: 325`, Public / Exported Surface `api: 229`, Async & Concurrency `concurrency: 693`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 288`, Documentation Blocks `doc: 3`, Test Assertions `test: 145`, Locks & Synchronization `sync_locks: 87`, Resource Cleanup (close/free/dispose) `cleanup: 82`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.509
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 17):` aiohttp, aiohttp.compression_utils, aiohttp.hdrs, aiohttp.pytest_plugin, aiohttp.typedefs, aiohttp.web_protocol, asyncio, brotli...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiohttp-3.13.5/tests/test_client_ws_functional.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.166)
- **Top Global Matches:** file_cluster_15: 8.166, file_cluster_11: 9.1, file_cluster_12: 9.216
- **Magnitude:** 3786.28 | **LOC:** 1279 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 1.509; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (53.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (45.8%)
- **Documentation Coverage:** 97.8495% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_heartbeat_no_pong_after_receive_many_messages` **(Defensive Guards)** (Impact: 7.4)
  * `test_heartbeat_no_pong_after_send_many_messages` **(Defensive Guards)** (Impact: 7.4)
  * `test_closed_async_for` **(Defensive Guards)** (Impact: 5.9)
  * `test_ws_client_async_for` **(Defensive Guards)** (Impact: 5.4)
  * `handler` **(Defensive Guards)** (Impact: 4.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 508 instances
* *Amplified Cascading Flux:* 35 instances
* *Async & Concurrency (weighted view):* 3071
* *State Mutation (weighted view):* 365
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 716`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 295`, Duplicated Logic `duplicate_logic: 21`, Unreferenced Definitions `unreferenced_by_name: 46`
* *Architecture:* File & Network I/O `io: 95`, Public / Exported Surface `api: 94`, Async & Concurrency `concurrency: 531`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 121`, Documentation Blocks `doc: 8`, Test Assertions `test: 71`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 98`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.509
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` aiohttp, aiohttp._websocket.reader, aiohttp.client_ws, aiohttp.http, aiohttp.pytest_plugin, async_timeout, asyncio, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiohttp-3.13.5/tests/test_web_websocket_functional.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.601)
- **Top Global Matches:** file_cluster_12: 7.601, file_cluster_15: 9.348, file_cluster_7: 10.268
- **Magnitude:** 3696.54 | **LOC:** 1397 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 1.509; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (53.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (44.0%)
- **Documentation Coverage:** 97.8261% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_websocket_shutdown` **(Defensive Guards)** (Impact: 7.0)
    * *Intent:* """Test that the client websocket gets the close message when the server is shutting down."""
  * `test_closed_async_for` **(Defensive Guards)** (Impact: 6.9)
  * `test_server_ws_async_for` **(Defensive Guards)** (Impact: 6.7)
  * `test_heartbeat_no_pong_send_many_messages` **(Defensive Guards)** (Impact: 6.5)
  * `test_heartbeat_no_pong_receive_many_messages` **(Defensive Guards)** (Impact: 6.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 483 instances
* *Amplified Cascading Flux:* 27 instances
* *Async & Concurrency (weighted view):* 2935
* *State Mutation (weighted view):* 378
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 752`, Calls & Signatures With Arguments `args: 92`, Function Declarations `func_start: 92`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 324`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 45`
* *Architecture:* File & Network I/O `io: 98`, Public / Exported Surface `api: 92`, Async & Concurrency `concurrency: 520`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 156`, Documentation Blocks `doc: 12`, Test Assertions `test: 50`, Resource Cleanup (close/free/dispose) `cleanup: 77`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.509
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` aiohttp, aiohttp.http, aiohttp.pytest_plugin, asyncio, contextlib, pytest, sys, typing...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiohttp-3.13.5/tests/test_streams.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 8.983)
- **Top Global Matches:** file_cluster_11: 8.983, file_cluster_15: 9.12, file_cluster_13: 9.804
- **Magnitude:** 2867.18 | **LOC:** 1726 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 1.509; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.5%), Guard Balance (formerly Safety Score) (39.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_memory_usage` **(Defensive Guards)** (Impact: 9.6)
  * `test_unread_data` **(Defensive Guards)** (Impact: 7.3)
  * `test_stream_reader_small_limit_resumes_reading` **(Defensive Guards)** (Impact: 5.8)
  * `test_stream_reader_iter_chunks_chunked_encoding` **(Defensive Guards)** (Impact: 4.9)
  * `test_readchunk_separate_http_chunk_tail` **(Defensive Guards)** (Impact: 4.4)
    * *Intent:* # Test that stream.readchunk returns (b'', True) when end of # http chunk received after body loop =...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 324 instances
* *Amplified Cascading Flux:* 36 instances
* *Async & Concurrency (weighted view):* 2000
* *State Mutation (weighted view):* 408
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 610`, Calls & Signatures With Arguments `args: 137`, Function Declarations `func_start: 137`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 336`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 96`
* *Architecture:* File & Network I/O `io: 123`, Public / Exported Surface `api: 138`, Async & Concurrency `concurrency: 380`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 246`, Documentation Blocks `doc: 6`, Test Assertions `test: 185`, Resource Cleanup (close/free/dispose) `cleanup: 38`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.509
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` abc, aiohttp, aiohttp.http_exceptions, asyncio, collections, gc, itertools, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiohttp-3.13.5/tests/test_http_writer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.248)
- **Top Global Matches:** file_cluster_12: 8.248, file_cluster_7: 8.93, file_cluster_5: 9.314
- **Magnitude:** 2475.18 | **LOC:** 1654 | **CtrlFlow:** 4.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 1.509; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (56.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (39.6%)
- **Documentation Coverage:** 97.561% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_write_large_payload_deflate_compression_data_in_eof_writelines_all_zlib` **(Defensive Guards)** (Impact: 15.7)
  * `test_write_large_payload_deflate_compression_data_in_eof_all_zlib` **(Defensive Guards)** (Impact: 11.5)
  * `test_write_large_payload_deflate_compression_data_in_eof` **(Defensive Guards)** (Impact: 11.2)
  * `test_write_large_payload_deflate_compression_chunked_data_in_eof` **(Type Conversions)** (Impact: 11.2)
  * `test_write_large_payload_deflate_compression_chunked_data_in_eof_all_zlib` **(Type Conversions)** (Impact: 11.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 260 instances
* *Amplified Cascading Flux:* 81 instances
* *Async & Concurrency (weighted view):* 1625
* *State Mutation (weighted view):* 415
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 435`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 82`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 60`, State Mutation `state_mutation: 253`, Unreferenced Definitions `unreferenced_by_name: 72`
* *Architecture:* File & Network I/O `io: 146`, Public / Exported Surface `api: 82`, Async & Concurrency `concurrency: 325`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 172`, Documentation Blocks `doc: 24`, Test Assertions `test: 142`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.509
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` aiohttp, aiohttp.base_protocol, aiohttp.compression_utils, aiohttp.http_writer, array, asyncio, multidict, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiohttp-3.13.5/tests/test_client_request.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.949)
- **Top Global Matches:** file_cluster_12: 7.949, file_cluster_5: 10.125, file_cluster_15: 10.18
- **Magnitude:** 2283.7 | **LOC:** 2283 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 1.509; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (37.2%), Complexity Load (formerly Cognitive Load) (36.8%)
- **Documentation Coverage:** 92.02% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_write_bytes_with_iterable_content_length_limit` **(Defensive Guards)** (Impact: 10.3)
  * `test_warn_stacklevel_points_to_user_code` **(Defensive Guards)** (Impact: 6.0)
  * `test_warn_stacklevel_update_body_from_data` **(Defensive Guards)** (Impact: 5.8)
  * `test_no_warn_for_consumed_payload_via_body_setter` **(Defensive Guards)** (Impact: 5.6)
  * `test_no_warn_for_autoclose_payload_via_body_setter` **(Defensive Guards)** (Impact: 5.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 192 instances
* *Amplified Cascading Flux:* 24 instances
* *Async & Concurrency (weighted view):* 1259
* *State Mutation (weighted view):* 354
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 750`, Calls & Signatures With Arguments `args: 202`, Function Declarations `func_start: 202`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 306`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 172`
* *Architecture:* File & Network I/O `io: 37`, Public / Exported Surface `api: 200`, Async & Concurrency `concurrency: 299`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 296`, Documentation Blocks `doc: 42`, Test Assertions `test: 256`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 150`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.509
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` aiohttp, aiohttp.abc, aiohttp.client_exceptions, aiohttp.client_reqrep, aiohttp.compression_utils, aiohttp.http, asyncio, collections.abc...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiohttp-3.13.5/tests/test_multipart.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.869)
- **Top Global Matches:** file_cluster_15: 7.869, file_cluster_12: 8.638, file_cluster_13: 9.23
- **Magnitude:** 2229.2 | **LOC:** 1864 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 1.509; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (48.7%), Guard Balance (formerly Safety Score) (47.0%)
- **Documentation Coverage:** 98.5915% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_read_boundary_across_chunks` **(Defensive Guards)** (Impact: 12.8)
  * `readline` **(Compute Cores)** (Impact: 9.1)
  * `test_async_for_reader` **(I/O & Config Routines)** (Impact: 9.0)
  * `check` **(Defensive Guards)** (Impact: 8.9)
  * `test_read_chunk_by_length_doesnt_breaks_reader` **(Compute Cores)** (Impact: 7.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 193 instances
* *Amplified Cascading Flux:* 42 instances
* *Async & Concurrency (weighted view):* 1209
* *State Mutation (weighted view):* 477
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 719`, Calls & Signatures With Arguments `args: 145`, Function Declarations `func_start: 145`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 393`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 113`
* *Architecture:* File & Network I/O `io: 154`, Public / Exported Surface `api: 148`, Async & Concurrency `concurrency: 244`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 210`, Documentation Blocks `doc: 4`, Test Assertions `test: 171`, Locks & Synchronization `sync_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 106`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.509
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` aiohttp, aiohttp.abc, aiohttp.compression_utils, aiohttp.hdrs, aiohttp.helpers, aiohttp.multipart, aiohttp.streams, asyncio...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiohttp-3.13.5/tests/test_client_middleware.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.799)
- **Top Global Matches:** file_cluster_12: 7.799, file_cluster_15: 8.399, file_cluster_0: 9.718
- **Magnitude:** 1931.02 | **LOC:** 1272 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 1.509; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (55.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (26.3%)
- **Documentation Coverage:** 82.0809% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_client_middleware_multi_step_auth` **(Defensive Guards)** (Impact: 26.8)
    * *Intent:* """Test middleware with multi-step authentication flow."""
  * `test_client_middleware_challenge_auth` **(Defensive Guards)** (Impact: 20.3)
    * *Intent:* """Test authentication middleware with challenge/response pattern like digest auth."""
  * `multi_step_auth_middleware` **(Defensive Guards)** (Impact: 19.3)
  * `challenge_auth_middleware` **(Compute Cores)** (Impact: 16.9)
  * `test_client_middleware_conditional_retry` **(Defensive Guards)** (Impact: 15.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 172 instances
* *Amplified Cascading Flux:* 61 instances
* *Async & Concurrency (weighted view):* 1095
* *State Mutation (weighted view):* 349
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 540`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 87`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 227`, Duplicated Logic `duplicate_logic: 13`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* File & Network I/O `io: 61`, Public / Exported Surface `api: 84`, Async & Concurrency `concurrency: 235`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 121`, Documentation Blocks `doc: 41`, Test Assertions `test: 32`, Resource Cleanup (close/free/dispose) `cleanup: 68`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.509
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` aiohttp, aiohttp.abc, aiohttp.client_middlewares, aiohttp.client_proto, aiohttp.pytest_plugin, aiohttp.resolver, aiohttp.tracing, json...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiohttp-3.13.5/tests/test_web_sendfile_functional.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.26)
- **Top Global Matches:** file_cluster_12: 8.26, file_cluster_7: 9.116, file_cluster_5: 9.591
- **Magnitude:** 1875.76 | **LOC:** 1153 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 1.509; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (52.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.1%)
- **Documentation Coverage:** 97.6744% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_static_file_range` **(Defensive Guards)** (Impact: 8.1)
  * `sender` **(Defensive Guards)** (Impact: 8.0)
  * `test_static_file_huge_cancel` **(Defensive Guards)** (Impact: 7.2)
  * `test_static_file_huge` **(Defensive Guards)** (Impact: 7.0)
  * `test_zero_bytes_file_mocked_native_sendfile` **(Defensive Guards)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 210 instances
* *Amplified Cascading Flux:* 26 instances
* *Async & Concurrency (weighted view):* 1334
* *State Mutation (weighted view):* 275
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 481`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 64`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, State Mutation `state_mutation: 223`, Duplicated Logic `duplicate_logic: 10`, Unreferenced Definitions `unreferenced_by_name: 42`
* *Architecture:* File & Network I/O `io: 78`, Public / Exported Surface `api: 64`, Async & Concurrency `concurrency: 284`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 148`, Documentation Blocks `doc: 5`, Test Assertions `test: 65`, Locks & Synchronization `sync_locks: 54`, Resource Cleanup (close/free/dispose) `cleanup: 91`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.509
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` aiohttp, aiohttp.compression_utils, aiohttp.pytest_plugin, asyncio, brotli, brotlicffi, bz2, gzip...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiohttp-3.13.5/aiohttp/connector.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.225)
- **Top Global Matches:** file_cluster_5: 8.225, file_cluster_12: 9.006, file_cluster_4: 9.876
- **Magnitude:** 1718.98 | **LOC:** 1855 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **27**; blast radius 7.429; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.5%)
- **Documentation Coverage:** 67.2269% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_start_tls_connection` **(Many-Argument Workhorses)** (Impact: 50.8)
  * `_resolve_host` **(Many-Argument Workhorses)** (Impact: 42.5)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 42.4)
  * `_close` **(Stateful Encapsulated Methods)** (Impact: 41.2)
  * `connect` **(Many-Argument Workhorses)** (Impact: 34.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 55 instances
* *Amplified Cascading Flux:* 157 instances
* *Async & Concurrency (weighted view):* 385
* *State Mutation (weighted view):* 542
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 201`, Structural Keywords (return/def/void/export) `structural_boundaries: 318`, Calls & Signatures With Arguments `args: 79`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, State Mutation `state_mutation: 228`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 42`, Async & Concurrency `concurrency: 110`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 62`, Documentation Blocks `doc: 42`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 38`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.429
  * `Betweenness (structural):` 0.00548 | `Closeness (structural):` 0.225954
  * `Imports (Out-Degree: 10):` .abc, .client, .client_exceptions, .client_proto, .client_reqrep, .hdrs, .helpers, .log...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `aiohttp-3.13.5/aiohttp/client.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.432)
- **Top Global Matches:** file_cluster_5: 8.432, file_cluster_12: 9.797, file_cluster_4: 10.447
- **Magnitude:** 1679.0 | **LOC:** 1647 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **43** in-repo importer(s); it depends on **30**; blast radius 15.791; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.4%)
- **Documentation Coverage:** 64.6018% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_request` **(Many-Argument Workhorses)** (Impact: 559.2)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 188.7)
  * `_ws_connect` **(Many-Argument Workhorses)** (Impact: 148.0)
  * `_prepare_headers` **(Stateful Encapsulated Methods)** (Impact: 11.1)
    * *Intent:* """Add default headers and transform it to CIMultiDict"""
  * `request` **(Many-Argument Workhorses)** (Impact: 8.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 121 instances
* *Async & Concurrency (weighted view):* 139
* *State Mutation (weighted view):* 408
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 143`, Structural Keywords (return/def/void/export) `structural_boundaries: 229`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 36`, State Mutation `state_mutation: 166`
* *Architecture:* Public / Exported Surface `api: 50`, Async & Concurrency `concurrency: 44`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 33`, Test Assertions `test: 2`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.791
  * `Betweenness (structural):` 0.020267 | `Closeness (structural):` 0.248609
  * `Imports (Out-Degree: 15):` ._websocket.reader, .abc, .client_exceptions, .client_middlewares, .client_reqrep, .client_ws, .connector, .cookiejar...
  * `Imported By (In-Degree: 43):` (Excluded from Brief to save tokens)

### `aiohttp-3.13.5/tests/test_web_response.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.457)
- **Top Global Matches:** file_cluster_12: 9.457, file_cluster_11: 9.48, file_cluster_15: 9.575
- **Magnitude:** 1658.52 | **LOC:** 1608 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 1.509; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (46.0%), Guard Balance (formerly Safety Score) (34.8%)
- **Documentation Coverage:** 94.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make_request` **(Many-Argument Workhorses)** (Impact: 11.5)
  * `test_payload_body_get_text` **(Annotated & Test Methods)** (Impact: 5.5)
  * `_strip_server` **(Encapsulated Accessors)** (Impact: 3.7)
  * `test_response_prepared_after_header_preparation` **(Stateful Encapsulated Methods)** (Impact: 3.1)
  * `writer` **(Annotated & Test Methods)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 138 instances
* *Amplified Cascading Flux:* 9 instances
* *Async & Concurrency (weighted view):* 843
* *State Mutation (weighted view):* 368
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 582`, Calls & Signatures With Arguments `args: 163`, Function Declarations `func_start: 163`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 350`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 145`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 163`, Async & Concurrency `concurrency: 153`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 256`, Documentation Blocks `doc: 9`, Test Assertions `test: 231`, Resource Cleanup (close/free/dispose) `cleanup: 38`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.509
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` aiohttp, aiohttp.abc, aiohttp.helpers, aiohttp.http_writer, aiohttp.multipart, aiohttp.payload, aiohttp.test_utils, aiohttp.web...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiohttp-3.13.5/tests/test_http_parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.194)
- **Top Global Matches:** file_cluster_12: 7.194, file_cluster_7: 9.077, file_cluster_5: 9.385
- **Magnitude:** 1578.86 | **LOC:** 2232 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 1.509; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (46.0%), Guard Balance (formerly Safety Score) (35.7%)
- **Documentation Coverage:** 97.7337% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_invalid_header_spacing` **(Annotated & Test Methods)** (Impact: 7.1)
  * `test_max_headers` **(Annotated & Test Methods)** (Impact: 6.8)
  * `test_max_trailer_size` **(Defensive Guards)** (Impact: 6.3)
  * `test_parse_content_length_than_chunked_payload` **(Defensive Guards)** (Impact: 6.2)
  * `test_parse_content_length_payload_multiple` **(Defensive Guards)** (Impact: 6.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 83 instances
* *Amplified Cascading Flux:* 29 instances
* *Async & Concurrency (weighted view):* 501
* *State Mutation (weighted view):* 463
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 692`, Calls & Signatures With Arguments `args: 175`, Function Declarations `func_start: 175`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 50`, State Mutation `state_mutation: 405`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 167`
* *Architecture:* File & Network I/O `io: 40`, Public / Exported Surface `api: 176`, Async & Concurrency `concurrency: 86`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 412`, Documentation Blocks `doc: 13`, Test Assertions `test: 294`, Resource Cleanup (close/free/dispose) `cleanup: 66`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.509
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` aiohttp, aiohttp.base_protocol, aiohttp.http_parser, asyncio, backports.zstd, brotli, brotlicffi, compression.zstd...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiohttp-3.13.5/aiohttp/multipart.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.551)
- **Top Global Matches:** file_cluster_5: 7.551, file_cluster_12: 7.827, file_cluster_0: 10.011
- **Magnitude:** 1577.66 | **LOC:** 1214 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **23**; blast radius 10.055; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (78.2%), Complexity Load (formerly Cognitive Load) (54.8%)
- **Documentation Coverage:** 61.8321% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_content_disposition` **(Compute Cores)** (Impact: 40.4)
  * `read_chunk` **(Stateful Encapsulated Methods)** (Impact: 26.4)
    * *Intent:* """Reads body part content chunk of the specified size. size: chunk size """
  * `content_disposition_filename` **(Compute Cores)** (Impact: 25.8)
  * `append_payload` **(Many-Argument Workhorses)** (Impact: 22.6)
    * *Intent:* """Adds a new body part to multipart writer."""
  * `_read_chunk_from_stream` **(Stateful Encapsulated Methods)** (Impact: 21.3)
    * *Intent:* # Reads content chunk of body part with unknown length. # The Content-Length header for body part is...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 70 instances
* *Amplified Cascading Flux:* 171 instances
* *Async & Concurrency (weighted view):* 440
* *State Mutation (weighted view):* 556
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 175`, Structural Keywords (return/def/void/export) `structural_boundaries: 305`, Calls & Signatures With Arguments `args: 79`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 214`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 25`, Public / Exported Surface `api: 61`, Async & Concurrency `concurrency: 90`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 39`, Locks & Synchronization `sync_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.055
  * `Betweenness (structural):` 0.005557 | `Closeness (structural):` 0.280425
  * `Imports (Out-Degree: 11):` .abc, .client_reqrep, .compression_utils, .hdrs, .helpers, .http, .http_exceptions, .log...
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `aiohttp-3.13.5/tests/test_payload.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.144)
- **Top Global Matches:** file_cluster_12: 8.144, file_cluster_0: 9.446, file_cluster_15: 9.635
- **Magnitude:** 1577.48 | **LOC:** 1356 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 1.509; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.2%), Complexity Load (formerly Cognitive Load) (25.0%)
- **Documentation Coverage:** 41.704% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_textio_payload_reads_in_chunks` **(I/O & Config Routines)** (Impact: 8.1)
    * *Intent:* """Test TextIOPayload reads data in chunks of READ_SIZE, not all at once."""
  * `test_iobase_payload_reads_in_chunks` **(I/O & Config Routines)** (Impact: 8.0)
    * *Intent:* """Test IOBasePayload reads data in chunks of READ_SIZE, not all at once."""
  * `mock_read` **(Compute Cores)** (Impact: 7.7)
  * `mock_read` **(Compute Cores)** (Impact: 7.7)
  * `mock_read` **(Generic / Templated Code)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 138 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 865
* *State Mutation (weighted view):* 341
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 452`, Calls & Signatures With Arguments `args: 117`, Function Declarations `func_start: 115`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 295`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 20`, Unreferenced Definitions `unreferenced_by_name: 66`
* *Architecture:* File & Network I/O `io: 98`, Public / Exported Surface `api: 118`, Async & Concurrency `concurrency: 175`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 179`, Documentation Blocks `doc: 74`, Test Assertions `test: 76`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.509
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` aiohttp, aiohttp.abc, aiohttp.payload, array, asyncio, collections.abc, io, json...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiohttp-3.13.5/tests/test_urldispatch.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.762)
- **Top Global Matches:** file_cluster_15: 8.762, file_cluster_11: 9.919, file_cluster_13: 10.071
- **Magnitude:** 1475.12 | **LOC:** 1386 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 1.509; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.1%), Guard Balance (formerly Safety Score) (37.0%)
- **Documentation Coverage:** 96.0784% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_set_options_route` **(Defensive Guards)** (Impact: 7.8)
  * `test_match_domain` **(Defensive Guards)** (Impact: 6.3)
  * `test_routes_view_contains` **(Defensive Guards)** (Impact: 3.7)
  * `test_register_uncommon_http_methods` **(Compute Cores)** (Impact: 3.6)
  * `test_add_route_invalid_method` **(Compute Cores)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 108 instances
* *Amplified Cascading Flux:* 13 instances
* *Async & Concurrency (weighted view):* 657
* *State Mutation (weighted view):* 353
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 494`, Calls & Signatures With Arguments `args: 153`, Function Declarations `func_start: 153`
* *Risk/State:* State Mutation `state_mutation: 327`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 137`
* *Architecture:* File & Network I/O `io: 55`, Public / Exported Surface `api: 153`, Async & Concurrency `concurrency: 117`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 224`, Documentation Blocks `doc: 6`, Test Assertions `test: 180`, Resource Cleanup (close/free/dispose) `cleanup: 33`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.509
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` aiohttp, aiohttp.test_utils, aiohttp.web, aiohttp.web_urldispatcher, collections.abc, pathlib, platform, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiohttp-3.13.5/aiohttp/client_reqrep.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.231)
- **Top Global Matches:** file_cluster_5: 7.231, file_cluster_12: 8.232, file_cluster_0: 10.63
- **Magnitude:** 1474.88 | **LOC:** 1537 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **33**; blast radius 17.72; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.8%)
- **Documentation Coverage:** 72.3404% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 78.9)
    * *Intent:* # N.B. # Adding __del__ method with self._writer closing doesn't make sense # because _writer is ins...
  * `send` **(Many-Argument Workhorses)** (Impact: 48.2)
    * *Intent:* # Specify request target: # - CONNECT request must send authority form URI # - not CONNECT proxy mus...
  * `update_body_from_data` **(Stateful Encapsulated Methods)** (Impact: 32.0)
    * *Intent:* """Update request body from data."""
  * `_merge_ssl_params` **(Many-Argument Workhorses)** (Impact: 31.7)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 25.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 27 instances
* *Amplified Cascading Flux:* 179 instances
* *Async & Concurrency (weighted view):* 182
* *State Mutation (weighted view):* 571
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 187`, Structural Keywords (return/def/void/export) `structural_boundaries: 254`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 213`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 64`, Async & Concurrency `concurrency: 47`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 25`, Locks & Synchronization `sync_locks: 5`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.72
  * `Betweenness (structural):` 0.015302 | `Closeness (structural):` 0.258854
  * `Imports (Out-Degree: 15):` ._cookie_helpers, .abc, .client, .client_exceptions, .compression_utils, .connector, .formdata, .hdrs...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `aiohttp-3.13.5/tests/test_web_urldispatcher.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.933)
- **Top Global Matches:** file_cluster_12: 7.933, file_cluster_15: 8.535, file_cluster_11: 9.529
- **Magnitude:** 1457.42 | **LOC:** 1053 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 1.509; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.5%), Complexity Load (formerly Cognitive Load) (40.6%)
- **Documentation Coverage:** 89.0625% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_static_directory_with_mock_permission_error` **(Defensive Guards)** (Impact: 8.4)
  * `test_access_root_of_static_handler_xss` **(Many-Argument Workhorses)** (Impact: 7.7)
  * `test_access_root_of_static_handler` **(Many-Argument Workhorses)** (Impact: 7.6)
  * `test_access_to_the_file_with_spaces` **(Many-Argument Workhorses)** (Impact: 6.2)
  * `test_static_file_with_mock_permission_error` **(Defensive Guards)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 161 instances
* *Amplified Cascading Flux:* 15 instances
* *Async & Concurrency (weighted view):* 1000
* *State Mutation (weighted view):* 205
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 365`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 175`, Duplicated Logic `duplicate_logic: 14`, Unreferenced Definitions `unreferenced_by_name: 35`
* *Architecture:* File & Network I/O `io: 112`, Public / Exported Surface `api: 66`, Async & Concurrency `concurrency: 195`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 98`, Documentation Blocks `doc: 14`, Test Assertions `test: 65`, Locks & Synchronization `sync_locks: 16`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.509
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` aiohttp, aiohttp.pytest_plugin, aiohttp.web_urldispatcher, asyncio, functools, os, pathlib, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiohttp-3.13.5/tests/test_client_session.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.122)
- **Top Global Matches:** file_cluster_12: 8.122, file_cluster_5: 9.459, file_cluster_7: 10.349
- **Magnitude:** 1416.4 | **LOC:** 1414 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **26**; blast radius 1.509; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (45.9%), Guard Balance (formerly Safety Score) (42.8%)
- **Documentation Coverage:** 92.5581% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_request_tracing_url_params` **(Defensive Guards)** (Impact: 17.0)
  * `test_ws_connect_unix_socket_allowed_protocols` **(Many-Argument Workhorses)** (Impact: 7.9)
  * `test_ws_connect_allowed_protocols` **(Many-Argument Workhorses)** (Impact: 7.6)
  * `test_ssl_shutdown_timeout_passed_to_connector_pre_311` **(Defensive Guards)** (Impact: 6.8)
    * *Intent:* """Test that both deprecation and runtime warnings are issued on Python < 3.11."""
  * `test_cookie_jar_usage` **(Stateful Encapsulated Methods)** (Impact: 5.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 124 instances
* *Amplified Cascading Flux:* 9 instances
* *Async & Concurrency (weighted view):* 802
* *State Mutation (weighted view):* 229
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 521`, Calls & Signatures With Arguments `args: 116`, Function Declarations `func_start: 107`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 36`, State Mutation `state_mutation: 211`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 69`
* *Architecture:* File & Network I/O `io: 32`, Public / Exported Surface `api: 107`, Async & Concurrency `concurrency: 182`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 164`, Documentation Blocks `doc: 9`, Test Assertions `test: 169`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 90`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.509
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` aiohttp, aiohttp.client, aiohttp.client_proto, aiohttp.client_reqrep, aiohttp.connector, aiohttp.helpers, aiohttp.http, aiohttp.pytest_plugin...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiohttp-3.13.5/tests/test_proxy_functional.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.11)
- **Top Global Matches:** file_cluster_15: 8.11, file_cluster_12: 8.653, file_cluster_13: 8.694
- **Magnitude:** 1205.48 | **LOC:** 943 | **CtrlFlow:** 2.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 1.509; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (46.3%), Guard Balance (formerly Safety Score) (41.4%)
- **Documentation Coverage:** 98.0392% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `xtest_proxy_https_multi_conn_limit` **(Defensive Guards)** (Impact: 10.3)
  * `proxy_test_server` **(Many-Argument Workhorses)** (Impact: 10.2)
    * *Intent:* # Handle all proxy requests and imitate remote server response. _patch_ssl_transport(monkeypatch) de...
  * `secure_proxy_url` **(Compute Cores)** (Impact: 7.1)
    * *Intent:* """Return the URL of an instance of a running secure proxy. This fixture also spawns that instance a...
  * `proxy_handler` **(Defensive Guards)** (Impact: 6.7)
  * `test_proxy_http_multi_conn_limit` **(Defensive Guards)** (Impact: 6.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 120 instances
* *Amplified Cascading Flux:* 21 instances
* *Async & Concurrency (weighted view):* 773
* *State Mutation (weighted view):* 205
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 365`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 52`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 163`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 33`
* *Architecture:* File & Network I/O `io: 45`, Public / Exported Surface `api: 49`, Async & Concurrency `concurrency: 173`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 130`, Documentation Blocks `doc: 5`, Test Assertions `test: 70`, Resource Cleanup (close/free/dispose) `cleanup: 51`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.509
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` aiohttp, aiohttp.client_exceptions, aiohttp.helpers, aiohttp.pytest_plugin, aiohttp.test_utils, asyncio, contextlib, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiohttp-3.13.5/tests/test_client_middleware_digest_auth.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.204)
- **Top Global Matches:** file_cluster_12: 7.204, file_cluster_15: 7.894, file_cluster_13: 8.837
- **Magnitude:** 1195.6 | **LOC:** 1356 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 1.509; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (53.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (30.8%)
- **Documentation Coverage:** 80.1802% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compute_expected_digest` **(Many-Argument Workhorses)** (Impact: 19.2)
  * `test_template_based_header_construction` **(Defensive Guards)** (Impact: 16.9)
  * `test_digest_auth_no_qop` **(Many-Argument Workhorses)** (Impact: 10.1)
  * `test_middleware_retry_on_401` **(Defensive Guards)** (Impact: 8.9)
  * `test_preemptive_auth_with_stale_nonce` **(Defensive Guards)** (Impact: 8.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 86 instances
* *Amplified Cascading Flux:* 71 instances
* *Async & Concurrency (weighted view):* 534
* *State Mutation (weighted view):* 349
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 363`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 56`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 207`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 55`, Async & Concurrency `concurrency: 104`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 123`, Documentation Blocks `doc: 38`, Test Assertions `test: 63`, Resource Cleanup (close/free/dispose) `cleanup: 40`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.509
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` aiohttp, aiohttp.client_exceptions, aiohttp.client_middleware_digest_auth, aiohttp.client_reqrep, aiohttp.payload, aiohttp.pytest_plugin, aiohttp.web, hashlib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `aiohttp-3.13.5/tests/test_benchmarks_client.py` (PYTHON) | Magnitude: 1166.64 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 359), Structural Keywords (return/def/void/export) (structural_boundaries: 176), Async & Concurrency (concurrency: 130), Variable Declarations (core_var_decl: 95)
- `aiohttp-3.13.5/tests/isolated/check_for_client_response_leak.py` (PYTHON) | Magnitude: 74.58 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Async & Concurrency (concurrency: 13), State Mutation (state_mutation: 8)
- `aiohttp-3.13.5/tests/test_client_connection.py` (PYTHON) | Magnitude: 81.8 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), Structural Keywords (return/def/void/export) (structural_boundaries: 52), State Mutation (state_mutation: 23), Test Assertions (test: 21)
- `aiohttp-3.13.5/tests/test_streams.py` (PYTHON) | Magnitude: 2867.18 | Delta: **0.137** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1143), Structural Keywords (return/def/void/export) (structural_boundaries: 610), Async & Concurrency (concurrency: 380), State Mutation (state_mutation: 336)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `aiohttp-3.13.5/examples/background_tasks.py` (PYTHON) | Magnitude: 136.98 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Async & Concurrency (concurrency: 20), State Mutation (state_mutation: 12)
- `aiohttp-3.13.5/tests/test_web_response.py` (PYTHON) | Magnitude: 1658.52 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 934), Structural Keywords (return/def/void/export) (structural_boundaries: 582), State Mutation (state_mutation: 350), Variable Declarations (core_var_decl: 304)
- `aiohttp-3.13.5/aiohttp/tcp_helpers.py` (PYTHON) | Magnitude: 45.84 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Branches & Conditionals (branch: 5), Public / Exported Surface (api: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `aiohttp-3.13.5/tests/test_client_exceptions.py` (PYTHON) | Magnitude: 225.06 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 277), Structural Keywords (return/def/void/export) (structural_boundaries: 133), Variable Declarations (core_var_decl: 114), snake_case Names (design_snake_case: 114)
- `aiohttp-3.13.5/tests/test_tracing.py` (PYTHON) | Magnitude: 38.82 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 103), Test Assertions (test: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Defensive Checks (assert/try/guards) (safety: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `aiohttp-3.13.5/tests/test_benchmarks_web_response.py` (PYTHON) | Magnitude: 46.68 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Calls & Signatures With Arguments (args: 10), Function Declarations (func_start: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `aiohttp-3.13.5/aiohttp/client_proto.py` (PYTHON) | Magnitude: 309.72 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 254), State Mutation (state_mutation: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 55), Private Scope (private/static/_name) (encapsulation: 46)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `aiohttp-3.13.5/aiohttp/web.py` -> **Severity: 3.855** (Bridge: 0.0414 * Flux: 93.0862%)
- `aiohttp-3.13.5/aiohttp/client.py` -> **Severity: 2.027** (Bridge: 0.0203 * Flux: 99.9955%)
- `aiohttp-3.13.5/aiohttp/client_reqrep.py` -> **Severity: 1.53** (Bridge: 0.0153 * Flux: 100.0%)
- `aiohttp-3.13.5/aiohttp/abc.py` -> **Severity: 1.468** (Bridge: 0.0148 * Flux: 99.2406%)
- `aiohttp-3.13.5/aiohttp/typedefs.py` -> **Severity: 1.321** (Bridge: 0.0132 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `aiohttp-3.13.5/aiohttp/helpers.py` -> **Severity: 29.62** (Embedded: 0.3915 * Error Risk: 75.6526%)
- `aiohttp-3.13.5/aiohttp/typedefs.py` -> **Severity: 28.151** (Embedded: 0.349 * Error Risk: 80.6679%)
- `aiohttp-3.13.5/aiohttp/streams.py` -> **Severity: 24.611** (Embedded: 0.3216 * Error Risk: 76.531%)
- `aiohttp-3.13.5/aiohttp/multipart.py` -> **Severity: 21.932** (Embedded: 0.2804 * Error Risk: 78.2095%)
- `aiohttp-3.13.5/aiohttp/_cookie_helpers.py` -> **Severity: 21.641** (Embedded: 0.2564 * Error Risk: 84.4078%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `aiohttp-3.13.5/aiohttp/web.py` -> **Severity: 7328.1** (Blast Radius: 73.281 * Doc Risk: 100.0%)
- `aiohttp-3.13.5/aiohttp/typedefs.py` -> **Severity: 5412.8** (Blast Radius: 54.128 * Doc Risk: 100.0%)
- `aiohttp-3.13.5/aiohttp/web_response.py` -> **Severity: 2971.791** (Blast Radius: 30.872 * Doc Risk: 96.2617%)
- `aiohttp-3.13.5/aiohttp/helpers.py` -> **Severity: 2888.685** (Blast Radius: 42.978 * Doc Risk: 67.2131%)
- `aiohttp-3.13.5/aiohttp/__init__.py` -> **Severity: 1805.4** (Blast Radius: 18.054 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 208 literal sites + 2 sites through wrappers = 210
- **`panics_and_aborts`:** 556 literal sites + 31 sites through wrappers = 587

- `stopper` (function, panics_and_aborts, primitive): 27 call sites in 1 files -- `aiohttp-3.13.5/tests/test_run_app.py`
- `shutdown` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `aiohttp-3.13.5/tests/test_web_runner.py`
- `dns_response_error` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `aiohttp-3.13.5/tests/test_connector.py`
- `fail` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `aiohttp-3.13.5/tests/test_run_app.py`
- `fetch` (function, debug_prints, primitive): 1 call sites in 1 files -- `aiohttp-3.13.5/examples/client_auth.py`
- `fetch` (function, debug_prints, primitive): 1 call sites in 1 files -- `aiohttp-3.13.5/examples/client_json.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 22457 call pairs -- scoped 39.1%, unique 0.0%, ambiguous 16.5%, external 44.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 22417 | 39.1% | 0.0% | 16.5% | 44.3% |
| html | 23 | 39.1% | 0.0% | 0.0% | 60.9% |
| makefile | 12 | 0.0% | 0.0% | 0.0% | 100.0% |
| shell | 3 | 0.0% | 0.0% | 0.0% | 100.0% |
| c | 1 | 0.0% | 0.0% | 0.0% | 100.0% |
| embedded_python | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 165 source files by call graph, 1 headers by include count, 46 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `aiohttp-3.13.5/aiohttp/web_urldispatcher.py` | 53 (+1 possible) | 720 | 961 |
| `aiohttp-3.13.5/aiohttp/helpers.py` | 49 (+10 possible) | 252 | 397 |
| `aiohttp-3.13.5/aiohttp/connector.py` | 36 (+6 possible) | 292 | 400 |
| `aiohttp-3.13.5/aiohttp/client.py` | 30 (+20 possible) | 181 | 13 |
| `aiohttp-3.13.5/aiohttp/test_utils.py` | 24 (+1 possible) | 288 | 212 |

| Header | Files that include it |
|---|---|
| `aiohttp-3.13.5/aiohttp/_find_header.h` | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 65 | 65 | 0 |
| yarl | 41 | 41 | 0 |
| pytest_codspeed | 10 | 10 | 0 |
| attr | 9 | 9 | 0 |
| aiosignal | 6 | 6 | 0 |
| brotli | 5 | 5 | 0 |
| brotlicffi | 5 | 5 | 0 |
| async_timeout | 4 | 4 | 0 |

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
