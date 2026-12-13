# ARCHITECTURAL_BRIEF: tornado
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/tornadoweb/tornado.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 176 analyzed artifact(s), 28394 LOC.
- **Load-bearing artifact:** `tornado/gen.py` -- 43 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `tornado/web.py` -- pulls in 32 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `tornado/web.py` at magnitude 2595.72 (structural weight, not risk).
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
| Total Artifacts | 319 |
| Analyzed Artifacts (Scanned) | 176 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 143 |
| Total LOC | 28394 |
| Volatility Index | 0.062 |
| % Scanned of codebase = | 55.2% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2369 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2151 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 6.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.0425 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 6 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 110 | 27216 | 62.5% |
| HTML | 16 | 240 | 9.1% |
| MARKDOWN | 9 | 0 | 5.1% |
| SHELL | 9 | 98 | 5.1% |
| PLAINTEXT | 7 | 0 | 4.0% |
| YAML | 5 | 238 | 2.8% |
| CSS | 4 | 243 | 2.3% |
| JAVASCRIPT | 3 | 156 | 1.7% |
| RUBY | 3 | 22 | 1.7% |
| XML | 2 | 0 | 1.1% |
| JSON | 2 | 51 | 1.1% |
| DOCKERFILE | 1 | 8 | 0.6% |
| POSTGRESQL | 1 | 19 | 0.6% |
| MAKEFILE | 1 | 22 | 0.6% |
| M4 | 1 | 8 | 0.6% |
| C | 1 | 72 | 0.6% |
| CSV | 1 | 1 | 0.6% |

## 4.1 SOURCE ENCODINGS
All 176 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 34%, Large Core Modules (3) 23%, Parameter Forwarders Files 19%, Declarative / Non-Code 11%, Large Core Modules (2) 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 160 | 90.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 16 | 9.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 143*

**Composition by Extension & Reason:**
- `.rst`: 112x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ini`: 9x Excluded (Unsupported Extension: '.ini')
- `.cfg`: 4x Excluded (Unsupported Extension: '.cfg')
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.mo`: 1x Excluded (Unsupported Extension: '.mo')
- `.po`: 1x Excluded (Unsupported Extension: '.po')
- `.bz2`: 1x Excluded (Explicitly Denied Extension: '.bz2')
- `.gz`: 1x Excluded (Explicitly Denied Extension: '.gz')
- `.crt`: 1x Excluded (Unsupported Extension: '.crt')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.9 | 27.3 | 19.2 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 89.0 | 46.1 | 53.8 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.9 | 10.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 11.1 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 77.9 | 14.8 | 9.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 29.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 35.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 91.7 | 1.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.1 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 27.4 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 58.2 | 82.7 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 449 | 66 | 7 | `tornado/test/httpserver_test.py` |
| cleanup | 692 | 64 | 11 | `tornado/test/iostream_test.py` |
| guards | 1675 | 86 | 25 | `tornado/web.py` |
| danger | 1365 | 100 | 24 | `tornado/web.py` |
| concurrency | 1498 | 76 | 19 | `tornado/test/locks_test.py` |
| connectivity | 3156 | 116 | 50 | `tornado/test/httpserver_test.py` |
| io | 480 | 72 | 5 | `tornado/test/iostream_test.py` |
| crypto | 19 | 16 | 0 | `tornado/test/iostream_test.py` |
| ipc | 40 | 12 | 0 | `tornado/process.py` |
| time | 125 | 25 | 2 | `tornado/test/httputil_test.py` |
| serialization | 9 | 5 | 0 | `demos/google_auth/main.py` |
| regex | 84 | 22 | 1 | `tornado/httputil.py` |
| events | 85 | 34 | 2 | `tornado/iostream.py` |
| tests | 2552 | 41 | 42 | `tornado/test/httpclient_test.py` |
| docs | 691 | 68 | 13 | `tornado/web.py` |
| debt | 223 | 56 | 4 | `tornado/test/gen_test.py` |
| mutation | 10105 | 126 | 177 | `tornado/web.py` |
| dead_code | 877 | 60 | 16 | `tornado/test/gen_test.py` |
| credential | 2 | 2 | 0 | `tornado/test/escape_test.py` |
| threat | 15 | 4 | 0 | `tornado/test/template_test.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 41 | 11 | 0 | `tornado/test/template_test.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tornado/test/iostream_test.py` (Hits: 88)
- `tornado/test/httpserver_test.py` (Hits: 72)
- `tornado/test/web_test.py` (Hits: 46)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **gen.py** (`tornado/gen.py`) — 43 inbound connections
2. **web.py** (`tornado/web.py`) — 33 inbound connections
3. **ioloop.py** (`tornado/ioloop.py`) — 32 inbound connections
4. **log.py** (`tornado/log.py`) — 32 inbound connections
5. **escape.py** (`tornado/escape.py`) — 30 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **web.py** (`tornado/web.py`) — 32 outbound dependencies
2. **web_test.py** (`tornado/test/web_test.py`) — 30 outbound dependencies
3. **__init__.pyi** (`tornado/__init__.pyi`) — 29 outbound dependencies
4. **httpserver_test.py** (`tornado/test/httpserver_test.py`) — 29 outbound dependencies
5. **simple_httpclient_test.py** (`tornado/test/simple_httpclient_test.py`) — 27 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_curl_setup_request` **(Many-Argument Workhorses)** (@ `tornado/curl_httpclient.py`) -> Impact: **158.0** | LOC: 221
- `_parse` **(Many-Argument Workhorses)** (@ `tornado/template.py`) -> Impact: **126.2** | LOC: 199
- `run` **(Compute Cores)** (@ `tornado/simple_httpclient.py`) -> Impact: **81.5** | LOC: 160
- `format_date` **(Many-Argument Workhorses)** (@ `tornado/locale.py`) -> Impact: **79.3** | LOC: 105
- `bind_sockets` **(Many-Argument Workhorses)** (@ `tornado/netutil.py`) -> Impact: **72.7** | LOC: 132
- `set_cookie` **(Many-Argument Workhorses)** (@ `tornado/web.py`) -> Impact: **70.0** | LOC: 102
- `write_headers` **(Stateful Encapsulated Methods)** (@ `tornado/http1connection.py`) -> Impact: **62.4** | LOC: 86
- `_read_message` **(Stateful Encapsulated Methods)** (@ `tornado/http1connection.py`) -> Impact: **61.5** | LOC: 121
- `get` **(Many-Argument Workhorses)** (@ `tornado/web.py`) -> Impact: **60.1** | LOC: 82
  * *Intent:* # Set up our path instance variables. self.path = self.parse_url_path(path) del path # make sure we don't refer to path instead of self.path again abs...
- `linkify` **(Many-Argument Workhorses)** (@ `tornado/escape.py`) -> Impact: **56.6** | LOC: 103

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `tornado` | 34 | 15192.96 | 45.49% | 17.4% |
| `tornado/test` | 39 | 9507.94 | 23.63% | 0.0% |
| `tornado/platform` | 4 | 609.42 | 36.35% | 2.63% |
| `demos/blog` | 6 | 435.48 | 14.73% | 2.7% |
| `demos/blog/templates` | 8 | 284.36 | 4.9% | 0.0% |
| `maint/test/redbot` | 2 | 202.7 | 19.92% | 0.0% |
| `demos/file_upload` | 2 | 197.5 | 83.23% | 48.53% |
| `maint/benchmark` | 5 | 179.9 | 44.17% | 28.25% |
| `demos/webspider` | 1 | 124.0 | 84.6% | 64.04% |
| `maint/test/websocket` | 6 | 107.88 | 5.5% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `demos/websocket/chatdemo.py` -> **99.9447%** Exposure
- `tornado/locks.py` -> **99.8327%** Exposure
- `.github/workflows/test.yml` -> **99.6558%** Exposure
- `tornado/queues.py` -> **98.1139%** Exposure
- `demos/file_upload/file_receiver.py` -> **97.0688%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `demos/chat/chatdemo.py` -> **100.0%** Exposure
- `demos/file_upload/file_uploader.py` -> **100.0%** Exposure
- `demos/webspider/webspider.py` -> **100.0%** Exposure
- `maint/benchmark/benchmark.py` -> **100.0%** Exposure
- `maint/scripts/custom_fixers/fix_future_imports.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tornado/test/gen_test.py` -> **75** Orphaned Functions | **16** Duplicates
- `tornado/test/httpserver_test.py` -> **73** Orphaned Functions | **6** Duplicates
- `tornado/test/ioloop_test.py` -> **55** Orphaned Functions | **2** Duplicates
- `tornado/test/iostream_test.py` -> **55** Orphaned Functions | **2** Duplicates
- `tornado/test/websocket_test.py` -> **51** Orphaned Functions | **6** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1084` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `tornado/web.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.174)
- **Top Global Matches:** file_cluster_5: 7.174, file_cluster_12: 8.359, file_cluster_7: 10.179
- **Magnitude:** 2595.72 | **LOC:** 3804 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 81.8%
- **Blast Radius:** changing it is visible to **33** in-repo importer(s); it depends on **32**; blast radius 16.682; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (96.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.3%)
- **Documentation Coverage:** 58.1717% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_cookie` **(Many-Argument Workhorses)** (Impact: 70.0)
  * `get` **(Many-Argument Workhorses)** (Impact: 60.1)
    * *Intent:* # Set up our path instance variables. self.path = self.parse_url_path(path) del path # make sure we ...
  * `render` **(Many-Argument Workhorses)** (Impact: 41.7)
    * *Intent:* """Renders the template with the given arguments as the response. ``render()`` calls ``finish()``, s...
  * `_execute` **(Many-Argument Workhorses)** (Impact: 39.2)
  * `get_content` **(Many-Argument Workhorses)** (Impact: 28.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 310 instances
* *Async & Concurrency (weighted view):* 49
* *State Mutation (weighted view):* 1029
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 343`, Structural Keywords (return/def/void/export) `structural_boundaries: 525`, Calls & Signatures With Arguments `args: 199`, Function Declarations `func_start: 196`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 97`, State Mutation `state_mutation: 409`, TODO / Stub Markers `planned_debt: 8`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 168`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 104`, Documentation Blocks `doc: 117`, Test Assertions `test: 1`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.682
  * `Betweenness (structural):` 0.014949 | `Closeness (structural):` 0.206019
  * `Imports (Out-Degree: 14):` base64, binascii, collections.abc, datetime, email.utils, functools, gzip, hashlib...
  * `Imported By (In-Degree: 33):` (Excluded from Brief to save tokens)

### `tornado/websocket.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.145)
- **Top Global Matches:** file_cluster_5: 7.145, file_cluster_12: 7.433, file_cluster_7: 10.169
- **Magnitude:** 1216.66 | **LOC:** 1721 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **25**; blast radius 3.325; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (84.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 70.1754% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_receive_frame` **(Stateful Encapsulated Methods)** (Impact: 36.6)
    * *Intent:* # Read the frame header. data = await self._read_bytes(2) header, mask_payloadlen = struct.unpack("B...
  * `_write_frame` **(Many-Argument Workhorses)** (Impact: 31.0)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 26.3)
  * `close` **(Stateful Encapsulated Methods)** (Impact: 25.6)
    * *Intent:* """Closes the WebSocket connection."""
  * `_handle_message` **(Stateful Encapsulated Methods)** (Impact: 24.5)
    * *Intent:* """Execute on_message, returning its Future if it is a coroutine."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 21 instances
* *Amplified Cascading Flux:* 127 instances
* *Async & Concurrency (weighted view):* 143
* *State Mutation (weighted view):* 449
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 131`, Structural Keywords (return/def/void/export) `structural_boundaries: 271`, Calls & Signatures With Arguments `args: 104`, Function Declarations `func_start: 100`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, State Mutation `state_mutation: 195`, TODO / Stub Markers `planned_debt: 8`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 75`, Async & Concurrency `concurrency: 38`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 42`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.325
  * `Betweenness (structural):` 0.001041 | `Closeness (structural):` 0.017143
  * `Imports (Out-Degree: 15):` abc, asyncio, base64, collections.abc, functools, hashlib, logging, os...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tornado/iostream.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.714)
- **Top Global Matches:** file_cluster_12: 6.714, file_cluster_5: 7.866, file_cluster_7: 8.696
- **Magnitude:** 940.1 | **LOC:** 1609 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **19**; blast radius 11.555; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (84.8%), Guard Balance (formerly Safety Score) (71.1%), Complexity Load (formerly Cognitive Load) (38.1%)
- **Documentation Coverage:** 61.2613% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_handle_events` **(Stateful Encapsulated Methods)** (Impact: 30.6)
  * `start_tls` **(Many-Argument Workhorses)** (Impact: 26.1)
  * `close` **(Stateful Encapsulated Methods)** (Impact: 23.1)
  * `_read_to_buffer_loop` **(Stateful Encapsulated Methods)** (Impact: 17.6)
    * *Intent:* # This method is called from _handle_read and _try_inline_read. if self._read_bytes is not None: tar...
  * `_signal_closed` **(Stateful Encapsulated Methods)** (Impact: 17.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 116 instances
* *Async & Concurrency (weighted view):* 8
* *State Mutation (weighted view):* 416
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 138`, Structural Keywords (return/def/void/export) `structural_boundaries: 235`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 71`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, State Mutation `state_mutation: 184`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 47`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Documentation Blocks `doc: 39`, Resource Cleanup (close/free/dispose) `cleanup: 36`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.555
  * `Betweenness (structural):` 0.001193 | `Closeness (structural):` 0.204096
  * `Imports (Out-Degree: 5):` asyncio, collections, collections.abc, doctest, errno, io, numbers, os...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `tornado/auth.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.642)
- **Top Global Matches:** file_cluster_5: 8.642, file_cluster_7: 10.265, file_cluster_12: 10.745
- **Magnitude:** 921.92 | **LOC:** 1233 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 80.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **14**; blast radius 3.314; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (89.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 78.8462% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_on_authentication_verified` **(Many-Argument Workhorses)** (Impact: 36.0)
  * `twitter_request` **(Many-Argument Workhorses)** (Impact: 28.0)
  * `authorize_redirect` **(Many-Argument Workhorses)** (Impact: 19.0)
  * `_oauth_request_token_url` **(Stateful Encapsulated Methods)** (Impact: 16.9)
  * `get_authenticated_user` **(Many-Argument Workhorses)** (Impact: 16.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 132 instances
* *Async & Concurrency (weighted view):* 121
* *State Mutation (weighted view):* 459
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 81`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 70`, State Mutation `state_mutation: 195`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 26`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 27`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.314
  * `Betweenness (structural):` 0.000298 | `Closeness (structural):` 0.022857
  * `Imports (Out-Degree: 5):` base64, binascii, collections.abc, hashlib, hmac, time, tornado, tornado.httputil...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `tornado/http1connection.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.768)
- **Top Global Matches:** file_cluster_4: 6.768, file_cluster_12: 8.487, file_cluster_16: 9.048
- **Magnitude:** 882.24 | **LOC:** 887 | **CtrlFlow:** 23.8% | **Authorship Centralization:** 83.3%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **11**; blast radius 3.882; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.5%)
- **Documentation Coverage:** 58.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write_headers` **(Stateful Encapsulated Methods)** (Impact: 62.4)
  * `_read_message` **(Stateful Encapsulated Methods)** (Impact: 61.5)
  * `_read_body` **(Many-Argument Workhorses)** (Impact: 31.7)
  * `_read_chunked_body` **(Stateful Encapsulated Methods)** (Impact: 17.2)
    * *Intent:* # TODO: "chunk extensions" http://tools.ietf.org/html/rfc2616#section-3.6.1 total_size = 0 while Tru...
  * `data_received` **(Compute Cores)** (Impact: 16.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 20 instances
* *Amplified Cascading Flux:* 101 instances
* *Async & Concurrency (weighted view):* 132
* *State Mutation (weighted view):* 340
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 140`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 138`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 32`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 23`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.882
  * `Betweenness (structural):` 0.000163 | `Closeness (structural):` 0.120879
  * `Imports (Out-Degree: 7):` asyncio, collections.abc, logging, re, tornado, tornado.concurrent, tornado.escape, tornado.log...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `tornado/httputil.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.29)
- **Top Global Matches:** file_cluster_12: 7.29, file_cluster_5: 7.548, file_cluster_0: 9.929
- **Magnitude:** 862.54 | **LOC:** 1373 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **21**; blast radius 11.122; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.0%)
- **Documentation Coverage:** 54.4554% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_body_arguments` **(Many-Argument Workhorses)** (Impact: 42.3)
  * `parse_multipart_form_data` **(Many-Argument Workhorses)** (Impact: 42.3)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 41.5)
  * `parse_line` **(Many-Argument Workhorses)** (Impact: 22.5)
  * `add` **(Stateful Encapsulated Methods)** (Impact: 18.8)
    * *Intent:* # new public methods """Adds a new value for the given key."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 118 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 398
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 111`, Structural Keywords (return/def/void/export) `structural_boundaries: 170`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 162`, TODO / Stub Markers `planned_debt: 9`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 54`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 48`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.122
  * `Betweenness (structural):` 0.00023 | `Closeness (structural):` 0.181348
  * `Imports (Out-Degree: 2):` __future__, asyncio, calendar, collections.abc, copy, dataclasses, datetime, doctest...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `tornado/test/iostream_test.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.847)
- **Top Global Matches:** file_cluster_13: 7.847, file_cluster_15: 8.049, file_cluster_12: 8.164
- **Magnitude:** 820.32 | **LOC:** 1420 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 66.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **25**; blast radius 2.244; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.6%), Guard Balance (formerly Safety Score) (53.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (51.9%), Complexity Load (formerly Cognitive Load) (43.7%)
- **Documentation Coverage:** 96.9072% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_many_mixed_reads` **(Defensive Guards)** (Impact: 9.5)
    * *Intent:* # Stress buffer handling when going back and forth between # read_bytes() (using an internal buffer)...
  * `check_append_all_then_skip_all` **(Many-Argument Workhorses)** (Impact: 7.7)
  * `to_bytes` **(Defensive Guards)** (Impact: 7.3)
  * `test_future_write` **(Defensive Guards)** (Impact: 7.1)
    * *Intent:* """ Test that write() Futures are never orphaned. """
  * `test_large_read_until` **(Defensive Guards)** (Impact: 6.8)
    * *Intent:* # Performance test: read_until used to have a quadratic component # so a read_until of 4MB would tak...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 42 instances
* *Async & Concurrency (weighted view):* 100
* *State Mutation (weighted view):* 311
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 239`, Calls & Signatures With Arguments `args: 105`, Function Declarations `func_start: 104`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 227`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 55`
* *Architecture:* File & Network I/O `io: 88`, Public / Exported Surface `api: 107`, Async & Concurrency `concurrency: 25`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Documentation Blocks `doc: 4`, Test Assertions `test: 151`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 133`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.244
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` asyncio, errno, hashlib, logging, os, platform, random, socket...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tornado/template.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.242)
- **Top Global Matches:** file_cluster_12: 7.242, file_cluster_5: 8.047, file_cluster_15: 9.556
- **Magnitude:** 782.12 | **LOC:** 1043 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 85.7%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **12**; blast radius 5.093; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (79.9%), Debt Markers (formerly Tech Debt) (79.7%)
- **Documentation Coverage:** 90.566% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parse` **(Many-Argument Workhorses)** (Impact: 126.2)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 46.1)
    * *Intent:* # note that the constructor's signature is not extracted with # autodoc because _UNSET looks like ga...
  * `__getitem__` **(Defensive Guards)** (Impact: 12.9)
  * `resolve_path` **(Compute Cores)** (Impact: 12.7)
  * `resolve_path` **(Compute Cores)** (Impact: 10.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 83 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 332
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 90`, Structural Keywords (return/def/void/export) `structural_boundaries: 175`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 166`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 44`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 13`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.093
  * `Betweenness (structural):` 0.000153 | `Closeness (structural):` 0.136108
  * `Imports (Out-Degree: 3):` collections.abc, datetime, io, linecache, os.path, posixpath, re, threading...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `tornado/test/httpserver_test.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.642)
- **Top Global Matches:** file_cluster_12: 7.642, file_cluster_15: 8.03, file_cluster_13: 8.522
- **Magnitude:** 769.84 | **LOC:** 1508 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 80.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **29**; blast radius 2.244; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (68.2%), Guard Balance (formerly Safety Score) (51.8%), Concurrency Surface (formerly Concurrency) (23.7%), Complexity Load (formerly Cognitive Load) (17.2%)
- **Documentation Coverage:** 98.7302% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_invalid_methods` **(Annotated & Test Methods)** (Impact: 7.2)
    * *Intent:* # RFC 9110 distinguishes between syntactically invalid methods and those that are # valid but unknow...
  * `test_post_encodings` **(Compute Cores)** (Impact: 6.5)
  * `get_app` **(Type Conversions)** (Impact: 5.5)
  * `get_app` **(Parameter Forwarders)** (Impact: 5.2)
  * `check_type` **(Parameter Forwarders)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 22 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 202
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 322`, Calls & Signatures With Arguments `args: 172`, Function Declarations `func_start: 158`, Class / Struct Declarations `class_start: 41`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 158`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 73`
* *Architecture:* File & Network I/O `io: 72`, Public / Exported Surface `api: 197`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 4`, Test Assertions `test: 173`, Resource Cleanup (close/free/dispose) `cleanup: 58`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.244
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` contextlib, datetime, gzip, io, logging, os, shutil, socket...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tornado/test/gen_test.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.716)
- **Top Global Matches:** file_cluster_12: 7.716, file_cluster_13: 8.996, file_cluster_15: 9.812
- **Magnitude:** 739.7 | **LOC:** 1112 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 83.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 2.244; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.5%), Guard Balance (formerly Safety Score) (48.4%), Complexity Load (formerly Cognitive Load) (43.8%)
- **Documentation Coverage:** 99.2453% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_already_done` **(I/O & Config Routines)** (Impact: 18.1)
  * `test_iterator_async_await` **(Defensive Guards)** (Impact: 13.1)
    * *Intent:* # Recreate the previous test with py35 syntax. It's a little clunky # because of the way the previou...
  * `finish_coroutines` **(Compute Cores)** (Impact: 10.6)
  * `test_iterator` **(Annotated & Test Methods)** (Impact: 9.7)
  * `f` **(I/O & Config Routines)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 116
* *State Mutation (weighted view):* 164
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 242`, Calls & Signatures With Arguments `args: 154`, Function Declarations `func_start: 149`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 118`, Duplicated Logic `duplicate_logic: 16`, Unreferenced Definitions `unreferenced_by_name: 75`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 130`, Async & Concurrency `concurrency: 36`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 1`, Test Assertions `test: 192`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.244
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` asyncio, concurrent, contextvars, datetime, gc, platform, sys, time...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tornado/simple_httpclient.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.433)
- **Top Global Matches:** file_cluster_12: 7.433, file_cluster_5: 8.589, file_cluster_4: 8.73
- **Magnitude:** 588.34 | **LOC:** 697 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 85.7%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **23**; blast radius 4.464; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (88.7%), Complexity Load (formerly Cognitive Load) (87.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 95.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Compute Cores)** (Impact: 81.5)
  * `_get_ssl_options` **(Stateful Encapsulated Methods)** (Impact: 18.7)
  * `_handle_exception` **(Stateful Encapsulated Methods)** (Impact: 17.4)
  * `finish` **(Defensive Guards)** (Impact: 15.9)
  * `initialize` **(Many-Argument Workhorses)** (Impact: 13.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 81 instances
* *Async & Concurrency (weighted view):* 29
* *State Mutation (weighted view):* 273
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 92`, Structural Keywords (return/def/void/export) `structural_boundaries: 113`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 111`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.464
  * `Betweenness (structural):` 0.002909 | `Closeness (structural):` 0.105657
  * `Imports (Out-Degree: 12):` base64, collections, collections.abc, copy, functools, io, re, socket...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `tornado/test/web_test.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.782)
- **Top Global Matches:** file_cluster_12: 6.782, file_cluster_15: 6.975, file_cluster_13: 8.542
- **Magnitude:** 583.2 | **LOC:** 3441 | **CtrlFlow:** 2.7% | **Authorship Centralization:** 71.4%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **30**; blast radius 2.244; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (87.2%), Guard Balance (formerly Safety Score) (52.4%), Connectivity (formerly Api Exposure) (11.9%), Complexity Load (formerly Cognitive Load) (7.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get` **(Compute Cores)** (Impact: 16.8)
    * *Intent:* # Type checks: web.py interfaces convert argument values to # unicode strings (by default, but see a...
  * `get_handlers` **(Defensive Guards)** (Impact: 14.7)
  * `get` **(Defensive Guards)** (Impact: 11.1)
    * *Intent:* # Control characters and semicolons raise errors in cookie names and attributes # (but not values, w...
  * `decode_argument` **(Compute Cores)** (Impact: 8.4)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 6.5)
    * *Intent:* # stub out enough methods to make the signed_cookie functions work # don't call super.__init__ self....
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 167
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 270`, Calls & Signatures With Arguments `args: 135`, Function Declarations `func_start: 134`, Class / Struct Declarations `class_start: 86`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 133`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 38`
* *Architecture:* File & Network I/O `io: 46`, Public / Exported Surface `api: 132`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 3`, Test Assertions `test: 100`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.244
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 16):` binascii, contextlib, copy, datetime, email.utils, gzip, http, io...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tornado/test/websocket_test.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.557)
- **Top Global Matches:** file_cluster_12: 6.557, file_cluster_13: 8.367, file_cluster_15: 8.571
- **Magnitude:** 558.36 | **LOC:** 990 | **CtrlFlow:** 2.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 2.244; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.3%), Concurrency Surface (formerly Concurrency) (44.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (40.5%), Complexity Load (formerly Cognitive Load) (22.1%)
- **Documentation Coverage:** 99.0521% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_inner` **(Stateful Encapsulated Methods)** (Impact: 5.6)
  * `select_subprotocol` **(Compute Cores)** (Impact: 5.5)
  * `test_check_origin_invalid_subdomains` **(Annotated & Test Methods)** (Impact: 5.3)
  * `install_hook` **(Stateful Encapsulated Methods)** (Impact: 5.2)
    * *Intent:* """Optionally suppress the client's "pong" response."""
  * `wrapper` **(Encapsulated Accessors)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 17
* *State Mutation (weighted view):* 148
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 247`, Calls & Signatures With Arguments `args: 107`, Function Declarations `func_start: 106`, Class / Struct Declarations `class_start: 41`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 120`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 51`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 146`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 3`, Test Assertions `test: 128`, Resource Cleanup (close/free/dispose) `cleanup: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.244
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` asyncio, contextlib, datetime, functools, socket, tornado, tornado.concurrent, tornado.httpclient...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tornado/test/ioloop_test.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.125)
- **Top Global Matches:** file_cluster_12: 7.125, file_cluster_10: 9.121, file_cluster_15: 9.381
- **Magnitude:** 546.46 | **LOC:** 808 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 80.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 2.244; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (68.2%), Guard Balance (formerly Safety Score) (54.3%), Complexity Load (formerly Cognitive Load) (41.5%)
- **Documentation Coverage:** 92.5134% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_remove_handler_from_handler` **(Annotated & Test Methods)** (Impact: 5.6)
    * *Intent:* # Create two sockets with simultaneous read events. client, server = socket.socketpair() try: client...
  * `handle_read` **(Compute Cores)** (Impact: 5.5)
  * `test_init_close_race` **(Annotated & Test Methods)** (Impact: 4.8)
    * *Intent:* # Regression test for #2367 # # Skipped on windows because of what looks like a bug in the # proacto...
  * `simulate_calls` **(Many-Argument Workhorses)** (Impact: 4.8)
    * *Intent:* """Simulate a series of calls to the PeriodicCallback. Pass a list of call durations in seconds (neg...
  * `test_add_callback_while_closing` **(Callbacks & Closures)** (Impact: 3.7)
    * *Intent:* # add_callback should not fail if it races with another thread # closing the IOLoop. The callbacks a...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 21 instances
* *Async & Concurrency (weighted view):* 93
* *State Mutation (weighted view):* 144
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 184`, Calls & Signatures With Arguments `args: 118`, Function Declarations `func_start: 98`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 102`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 55`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 99`, Async & Concurrency `concurrency: 28`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 7`, Test Assertions `test: 114`, Resource Cleanup (close/free/dispose) `cleanup: 39`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.244
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` asyncio, collections.abc, concurrent, concurrent.futures, contextlib, datetime, functools, socket...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tornado/test/simple_httpclient_test.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.375)
- **Top Global Matches:** file_cluster_12: 6.375, file_cluster_15: 8.683, file_cluster_5: 8.853
- **Magnitude:** 542.86 | **LOC:** 886 | **CtrlFlow:** 3.9% | **Authorship Centralization:** 60.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **27**; blast radius 2.244; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (93.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (68.2%), Guard Balance (formerly Safety Score) (51.7%), Complexity Load (formerly Cognitive Load) (28.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `respond_204` **(Compute Cores)** (Impact: 8.1)
  * `test_connection_refused` **(Type Conversions)** (Impact: 6.6)
  * `test_connection_limit` **(Callbacks & Closures)** (Impact: 5.7)
  * `test_streaming_follow_redirects` **(Generic / Templated Code)** (Impact: 5.2)
    * *Intent:* # When following redirects, header and streaming callbacks # should only be called for the final res...
  * `test_streaming_callback_coroutine` **(Stateful Encapsulated Methods)** (Impact: 5.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 19 instances
* *Async & Concurrency (weighted view):* 40
* *State Mutation (weighted view):* 118
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 266`, Calls & Signatures With Arguments `args: 116`, Function Declarations `func_start: 108`, Class / Struct Declarations `class_start: 32`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 80`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 10`, Unreferenced Definitions `unreferenced_by_name: 45`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 139`, Async & Concurrency `concurrency: 20`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 128`, Resource Cleanup (close/free/dispose) `cleanup: 38`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.244
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 17):` asyncio, collections, contextlib, errno, logging, os, re, socket...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tornado/test/httpclient_test.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.803)
- **Top Global Matches:** file_cluster_12: 6.803, file_cluster_5: 9.356, file_cluster_15: 9.405
- **Magnitude:** 533.82 | **LOC:** 951 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **24**; blast radius 2.774; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (77.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.5%), Guard Balance (formerly Safety Score) (50.7%), Concurrency Surface (formerly Concurrency) (37.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_method_after_redirect` **(Compute Cores)** (Impact: 11.3)
    * *Intent:* # Legacy redirect codes (301, 302) convert POST requests to GET. for status in [301, 302, 303]: url ...
  * `test_header_callback` **(Compute Cores)** (Impact: 7.2)
  * `test_body_sanity_checks` **(Type Conversions)** (Impact: 7.2)
    * *Intent:* # These methods require a body. for method in ("POST", "PUT", "PATCH"): with self.assertRaises(Value...
  * `header_callback` **(Compute Cores)** (Impact: 6.1)
  * `test_destructor_log` **(I/O & Config Routines)** (Impact: 5.6)
    * *Intent:* # Regression test for # https://github.com/tornadoweb/tornado/issues/2539 # # In the past, the follo...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 25 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 168
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 192`, Calls & Signatures With Arguments `args: 91`, Function Declarations `func_start: 90`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 118`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 113`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Test Assertions `test: 193`, Resource Cleanup (close/free/dispose) `cleanup: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.774
  * `Betweenness (structural):` 0.00019 | `Closeness (structural):` 0.011429
  * `Imports (Out-Degree: 14):` base64, binascii, contextlib, copy, datetime, gzip, io, subprocess...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tornado/platform/asyncio.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.092)
- **Top Global Matches:** file_cluster_5: 7.092, file_cluster_12: 8.767, file_cluster_7: 9.151
- **Magnitude:** 495.18 | **LOC:** 749 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **16**; blast radius 10.388; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.7%), Guard Balance (formerly Safety Score) (70.6%)
- **Documentation Coverage:** 95.2941% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update_handler` **(Compute Cores)** (Impact: 18.9)
  * `_run_select` **(Stateful Encapsulated Methods)** (Impact: 16.0)
  * `initialize` **(Many-Argument Workhorses)** (Impact: 14.4)
  * `__getattr__` **(Defensive Guards)** (Impact: 11.8)
    * *Intent:* # The event loop policy system is deprecated in Python 3.14; simply accessing # the name asyncio.Def...
  * `add_handler` **(Many-Argument Workhorses)** (Impact: 9.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 18 instances
* *Amplified Cascading Flux:* 36 instances
* *Async & Concurrency (weighted view):* 119
* *State Mutation (weighted view):* 132
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, State Mutation `state_mutation: 60`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 40`, Async & Concurrency `concurrency: 29`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 8`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.187182
  * `Imports (Out-Degree: 2):` asyncio, atexit, collections.abc, concurrent.futures, contextvars, errno, functools, select...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `tornado/locale.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.814)
- **Top Global Matches:** file_cluster_12: 7.814, file_cluster_4: 8.164, file_cluster_5: 9.4
- **Magnitude:** 475.98 | **LOC:** 589 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 80.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **13**; blast radius 4.012; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (75.0%)
- **Documentation Coverage:** 51.3514% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `format_date` **(Many-Argument Workhorses)** (Impact: 79.3)
  * `load_translations` **(Many-Argument Workhorses)** (Impact: 30.2)
    * *Intent:* """Loads translations from CSV files in a directory. Translations are strings with optional Python-s...
  * `pgettext` **(Many-Argument Workhorses)** (Impact: 14.5)
  * `get_closest` **(Compute Cores)** (Impact: 12.9)
    * *Intent:* """Returns the closest match for the given locale code."""
  * `translate` **(Many-Argument Workhorses)** (Impact: 12.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 70 instances
* *State Mutation (weighted view):* 229
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 89`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 20`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 17`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.012
  * `Betweenness (structural):` 0.001839 | `Closeness (structural):` 0.131204
  * `Imports (Out-Degree: 3):` __future__, codecs, collections.abc, csv, datetime, gettext, glob, os...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `tornado/curl_httpclient.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.337)
- **Top Global Matches:** file_cluster_12: 8.337, file_cluster_5: 9.141, file_cluster_4: 9.256
- **Magnitude:** 462.2 | **LOC:** 594 | **CtrlFlow:** 22.6% | **Authorship Centralization:** 85.7%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **15**; blast radius 2.948; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (79.9%), Complexity Load (formerly Cognitive Load) (77.0%)
- **Documentation Coverage:** 77.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_curl_setup_request` **(Many-Argument Workhorses)** (Impact: 158.0)
  * `_handle_socket` **(Stateful Encapsulated Methods)** (Impact: 13.6)
    * *Intent:* """Called by libcurl when it wants to change the file descriptors it cares about. """
  * `_handle_events` **(Stateful Encapsulated Methods)** (Impact: 10.8)
    * *Intent:* """Called by IOLoop when there is activity on one of our file descriptors. """
  * `_curl_debug` **(Stateful Encapsulated Methods)** (Impact: 10.6)
  * `_process_queue` **(Stateful Encapsulated Methods)** (Impact: 10.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 170
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 84`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 64`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.948
  * `Betweenness (structural):` 8.6e-05 | `Closeness (structural):` 0.017143
  * `Imports (Out-Degree: 7):` collections, collections.abc, functools, inspect, io, logging, pycurl, re...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tornado/options.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.947)
- **Top Global Matches:** file_cluster_5: 6.947, file_cluster_12: 8.619, file_cluster_7: 8.887
- **Magnitude:** 460.92 | **LOC:** 734 | **CtrlFlow:** 21.0% | **Authorship Centralization:** 83.3%
- **Blast Radius:** changing it is visible to **26** in-repo importer(s); it depends on **11**; blast radius 35.446; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.5%)
- **Documentation Coverage:** 68.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `define` **(Many-Argument Workhorses)** (Impact: 48.8)
  * `print_help` **(Compute Cores)** (Impact: 24.0)
    * *Intent:* """Prints all the command line options to stderr (or another file)."""
  * `parse_config_file` **(Many-Argument Workhorses)** (Impact: 23.5)
    * *Intent:* """Parses and loads the config file at the given path. The config file contains Python code that wil...
  * `parse_command_line` **(Many-Argument Workhorses)** (Impact: 22.6)
  * `set` **(Stateful Encapsulated Methods)** (Impact: 18.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 175
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 73`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 26`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 20`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 35.446
  * `Betweenness (structural):` 0.001477 | `Closeness (structural):` 0.265346
  * `Imports (Out-Degree: 3):` collections.abc, datetime, numbers, os, re, sys, textwrap, tornado.escape...
  * `Imported By (In-Degree: 26):` (Excluded from Brief to save tokens)

### `tornado/testing.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.129)
- **Top Global Matches:** file_cluster_5: 6.129, file_cluster_12: 8.128, file_cluster_7: 8.999
- **Magnitude:** 445.3 | **LOC:** 864 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 87.5%
- **Blast Radius:** changing it is visible to **28** in-repo importer(s); it depends on **24**; blast radius 17.053; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (91.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (84.8%), Guard Balance (formerly Safety Score) (72.2%)
- **Documentation Coverage:** 72.619% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `gen_test` **(Stateful Encapsulated Methods)** (Impact: 24.3)
  * `wait` **(Stateful Encapsulated Methods)** (Impact: 20.7)
  * `main` **(Compute Cores)** (Impact: 20.1)
    * *Intent:* """A simple test runner. This test runner is essentially equivalent to `unittest.main` from the stan...
  * `__exit__` **(Many-Argument Workhorses)** (Impact: 18.9)
  * `wrap` **(Stateful Encapsulated Methods)** (Impact: 13.8)
    * *Intent:* # Stack up several decorators to allow us to access the generator # object itself. In the innermost ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 39 instances
* *Async & Concurrency (weighted view):* 22
* *State Mutation (weighted view):* 142
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 64`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 39`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 21`, Test Assertions `test: 7`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.053
  * `Betweenness (structural):` 0.01123 | `Closeness (structural):` 0.161513
  * `Imports (Out-Degree: 12):` asyncio, collections.abc, functools, inspect, logging, os, re, signal...
  * `Imported By (In-Degree: 28):` (Excluded from Brief to save tokens)

### `tornado/httpclient.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.022)
- **Top Global Matches:** file_cluster_5: 6.022, file_cluster_12: 7.792, file_cluster_7: 9.375
- **Magnitude:** 443.0 | **LOC:** 789 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 71.4%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **15**; blast radius 8.984; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (79.9%), Guard Balance (formerly Safety Score) (78.8%), Complexity Load (formerly Cognitive Load) (47.2%)
- **Documentation Coverage:** 89.6552% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 50.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 33.3)
  * `fetch` **(Many-Argument Workhorses)** (Impact: 20.8)
  * `__new__` **(Compute Cores)** (Impact: 12.8)
  * `close` **(Stateful Encapsulated Methods)** (Impact: 8.3)
    * *Intent:* """Destroys this HTTP client, freeing any file descriptors used. This method is **not needed in norm...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 203
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 93`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 26`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 13`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.984
  * `Betweenness (structural):` 0.004341 | `Closeness (structural):` 0.155378
  * `Imports (Out-Degree: 8):` collections.abc, datetime, functools, io, ssl, time, tornado, tornado.concurrent...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `tornado/test/locks_test.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.342)
- **Top Global Matches:** file_cluster_12: 8.342, file_cluster_13: 9.404, file_cluster_15: 9.974
- **Magnitude:** 429.12 | **LOC:** 535 | **CtrlFlow:** 4.0% | **Authorship Centralization:** 80.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 2.244; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (80.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (68.2%), Guard Balance (formerly Safety Score) (49.7%), Complexity Load (formerly Cognitive Load) (47.3%)
- **Documentation Coverage:** 95.6522% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `record_done` **(Parameter Forwarders)** (Impact: 6.5)
    * *Intent:* """Record the resolution of a Future returned by Condition.wait."""
  * `test_garbage_collection` **(Annotated & Test Methods)** (Impact: 5.4)
    * *Intent:* # Test that timed-out waiters are occasionally cleaned from the queue. sem = locks.Semaphore(value=0...
  * `test_context_manager_contended` **(Annotated & Test Methods)** (Impact: 5.1)
  * `test_acquire_fifo` **(Annotated & Test Methods)** (Impact: 5.0)
  * `test_nested_notify` **(Annotated & Test Methods)** (Impact: 4.9)
    * *Intent:* # Ensure no notifications lost, even if notify() is reentered by a # waiter calling notify(). c = lo...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 23 instances
* *Amplified Cascading Flux:* 17 instances
* *Async & Concurrency (weighted view):* 149
* *State Mutation (weighted view):* 108
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 93`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 74`, Unreferenced Definitions `unreferenced_by_name: 29`
* *Architecture:* Public / Exported Surface `api: 50`, Async & Concurrency `concurrency: 34`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 2`, Test Assertions `test: 128`, Locks & Synchronization `sync_locks: 88`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.244
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` asyncio, datetime, tornado, tornado.gen, tornado.testing, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tornado/gen.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.437)
- **Top Global Matches:** file_cluster_5: 7.437, file_cluster_7: 9.837, file_cluster_12: 9.872
- **Magnitude:** 426.4 | **LOC:** 888 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 87.5%
- **Blast Radius:** changing it is visible to **43** in-repo importer(s); it depends on **16**; blast radius 44.383; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (84.8%), Guard Balance (formerly Safety Score) (80.0%), Connectivity (formerly Api Exposure) (51.3%)
- **Documentation Coverage:** 75.3846% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `multi_future` **(Defensive Guards)** (Impact: 32.5)
  * `run` **(Defensive Guards)** (Impact: 17.0)
    * *Intent:* """Starts or resumes the generator, running until it reaches a yield point that is not ready. """
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 16.9)
  * `with_timeout` **(Many-Argument Workhorses)** (Impact: 13.9)
  * `callback` **(Defensive Guards)** (Impact: 13.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 41 instances
* *Async & Concurrency (weighted view):* 8
* *State Mutation (weighted view):* 158
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 133`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, State Mutation `state_mutation: 76`
* *Architecture:* Public / Exported Surface `api: 35`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 44.383
  * `Betweenness (structural):` 0.002909 | `Closeness (structural):` 0.297193
  * `Imports (Out-Degree: 4):` asyncio, builtins, collections, collections.abc, concurrent.futures, contextvars, datetime, functools...
  * `Imported By (In-Degree: 43):` (Excluded from Brief to save tokens)

### `tornado/ioloop.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.584)
- **Top Global Matches:** file_cluster_5: 6.584, file_cluster_12: 8.561, file_cluster_7: 9.323
- **Magnitude:** 421.02 | **LOC:** 979 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 87.5%
- **Blast Radius:** changing it is visible to **32** in-repo importer(s); it depends on **22**; blast radius 53.318; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (84.8%), Guard Balance (formerly Safety Score) (63.5%)
- **Documentation Coverage:** 55.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_sync` **(Many-Argument Workhorses)** (Impact: 28.4)
    * *Intent:* """Starts the `IOLoop`, runs the given function, and stops the loop. The function must return either...
  * `add_timeout` **(Many-Argument Workhorses)** (Impact: 11.8)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 9.7)
  * `configure` **(Defensive Guards)** (Impact: 8.4)
  * `_update_next` **(Stateful Encapsulated Methods)** (Impact: 8.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 26 instances
* *Async & Concurrency (weighted view):* 57
* *State Mutation (weighted view):* 95
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 136`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 43`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 48`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 36`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 53.318
  * `Betweenness (structural):` 0.004814 | `Closeness (structural):` 0.260615
  * `Imports (Out-Degree: 6):` __future__, asyncio, collections.abc, concurrent.futures, datetime, functools, inspect, math...
  * `Imported By (In-Degree: 32):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `maint/benchmark/chunk_benchmark.py` (PYTHON) | Magnitude: 15.72 | Delta: **0.122** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tornado/test/testing_test.py` (PYTHON) | Magnitude: 210.88 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 205), Structural Keywords (return/def/void/export) (structural_boundaries: 94), Test Assertions (test: 66), Public / Exported Surface (api: 60)
- `tornado/test/wsgi_test.py` (PYTHON) | Magnitude: 189.94 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Async & Concurrency (concurrency: 22), Public / Exported Surface (api: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `tornado/test/import_test.py` (PYTHON) | Magnitude: 15.8 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Test Assertions (test: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 5)
- `demos/file_upload/file_receiver.py` (PYTHON) | Magnitude: 57.02 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Public / Exported Surface (api: 8), State Mutation (state_mutation: 7)
- `maint/benchmark/parsing_benchmark.py` (PYTHON) | Magnitude: 65.64 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Variable Declarations (core_var_decl: 19), State Mutation (state_mutation: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `tornado/__init__.pyi` (PYTHON) | Magnitude: 15.66 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Imports & Includes (import: 2), Generics & Type Parameters (generics: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `tornado/tcpclient.py` (PYTHON) | Magnitude: 259.18 | Delta: **0.129** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 193), Structural Keywords (return/def/void/export) (structural_boundaries: 54), Variable Declarations (core_var_decl: 37), State Mutation (state_mutation: 35)
- `tornado/process.py` (PYTHON) | Magnitude: 283.14 | Delta: **0.146** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 175), Structural Keywords (return/def/void/export) (structural_boundaries: 60), State Mutation (state_mutation: 54), Branches & Conditionals (branch: 34)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `tornado/websocket.py` -> Churn: **84.78%** | Cog Load: 56.6573% | Debt: 76.1743%
- `tornado/curl_httpclient.py` -> Churn: **79.94%** | Cog Load: 76.9742% | Debt: 15.6296%
- `tornado/template.py` -> Churn: **79.94%** | Cog Load: 72.8121% | Debt: 79.7146%
- `tornado/httpserver.py` -> Churn: **79.94%** | Cog Load: 75.595% | Debt: 12.0836%
- `tornado/simple_httpclient.py` -> Churn: **79.94%** | Cog Load: 87.4224% | Debt: 29.8456%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `tornado/web.py` -> **Ben Darnell** (81.8% isolated ownership) | Magnitude: 2595.72
- `tornado/http1connection.py` -> **Ben Darnell** (83.3% isolated ownership) | Magnitude: 882.24
- `tornado/template.py` -> **Ben Darnell** (85.7% isolated ownership) | Magnitude: 782.12
- `tornado/test/gen_test.py` -> **Ben Darnell** (83.3% isolated ownership) | Magnitude: 739.7
- `tornado/simple_httpclient.py` -> **Ben Darnell** (85.7% isolated ownership) | Magnitude: 588.34

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `tornado/web.py` -> **Severity: 1.495** (Bridge: 0.0149 * Flux: 100.0%)
- `tornado/testing.py` -> **Severity: 1.123** (Bridge: 0.0112 * Flux: 99.9997%)
- `tornado/ioloop.py` -> **Severity: 0.481** (Bridge: 0.0048 * Flux: 99.9781%)
- `tornado/util.py` -> **Severity: 0.463** (Bridge: 0.0046 * Flux: 100.0%)
- `tornado/httpclient.py` -> **Severity: 0.434** (Bridge: 0.0043 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `tornado/util.py` -> **Severity: 25.152** (Embedded: 0.3081 * Error Risk: 81.6446%)
- `tornado/gen.py` -> **Severity: 23.775** (Embedded: 0.2972 * Error Risk: 80.0%)
- `tornado/log.py` -> **Severity: 21.5** (Embedded: 0.3025 * Error Risk: 71.0858%)
- `tornado/escape.py` -> **Severity: 20.932** (Embedded: 0.2784 * Error Risk: 75.1999%)
- `tornado/options.py` -> **Severity: 20.64** (Embedded: 0.2653 * Error Risk: 77.7853%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `tornado/util.py` -> **Severity: 6120.06** (Blast Radius: 110.556 * Doc Risk: 55.3571%)
- `tornado/__init__.py` -> **Severity: 6031.5** (Blast Radius: 60.315 * Doc Risk: 100.0%)
- `tornado/log.py` -> **Severity: 5171.572** (Blast Radius: 60.335 * Doc Risk: 85.7143%)
- `tornado/speedups.pyi` -> **Severity: 4936.5** (Blast Radius: 49.365 * Doc Risk: 100.0%)
- `tornado/gen.py` -> **Severity: 3345.795** (Blast Radius: 44.383 * Doc Risk: 75.3846%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 415 literal sites + 6 sites through wrappers = 421

- `f3` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `tornado/test/gen_test.py`
- `tornado_coroutine` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `tornado/test/asyncio_test.py`
- `wrapper` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `tornado/websocket.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 9725 call pairs -- scoped 44.1%, unique 0.0%, ambiguous 12.2%, external 43.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 9613 | 44.4% | 0.0% | 12.3% | 43.2% |
| javascript | 62 | 17.7% | 0.0% | 0.0% | 82.3% |
| ruby | 21 | 0.0% | 0.0% | 0.0% | 100.0% |
| shell | 20 | 0.0% | 0.0% | 0.0% | 100.0% |
| c | 4 | 0.0% | 0.0% | 0.0% | 100.0% |
| html | 4 | 0.0% | 0.0% | 0.0% | 100.0% |
| postgresql | 1 | 100.0% | 0.0% | 0.0% | 0.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 105 source files by call graph, 0 headers by include count, 71 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `tornado/iostream.py` | 47 | 213 | 335 |
| `tornado/ioloop.py` | 44 (+2 possible) | 185 | 306 |
| `tornado/queues.py` | 42 | 129 | 124 |
| `tornado/options.py` | 39 | 75 | 128 |
| `tornado/gen.py` | 32 (+6 possible) | 173 | 230 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pycares | 3 | 3 | 0 |
| setuptools | 3 | 3 | 0 |
| pycurl | 2 | 2 | 0 |
| _typeshed | 1 | 1 | 0 |
| aiopg | 1 | 1 | 0 |
| bcrypt | 1 | 1 | 0 |
| colorama | 1 | 1 | 0 |
| markdown | 1 | 1 | 0 |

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
