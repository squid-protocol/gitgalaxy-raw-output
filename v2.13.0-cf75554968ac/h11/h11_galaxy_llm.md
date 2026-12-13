# ARCHITECTURAL_BRIEF: h11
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
- **Scope:** 36 analyzed artifact(s), 4054 LOC.
- **Load-bearing artifact:** `h11-0.16.0/h11/_events.py` -- 15 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `h11-0.16.0/h11/tests/test_against_stdlib_http.py` -- pulls in 10 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `h11-0.16.0/h11/tests/test_connection.py` at magnitude 371.74 (structural weight, not risk).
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
| Total Artifacts | 58 |
| Analyzed Artifacts (Scanned) | 36 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 22 |
| Total LOC | 4054 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 62.1% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2125 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2103 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 5.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.5267 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 3 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 26 | 3588 | 72.2% |
| PLAINTEXT | 6 | 0 | 16.7% |
| JAVASCRIPT | 2 | 203 | 5.6% |
| MAKEFILE | 1 | 194 | 2.8% |
| CSS | 1 | 69 | 2.8% |

## 4.1 SOURCE ENCODINGS
All 36 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 22%, Large Core Modules (3) 22%, Large Core Modules (2) 14%, Declarative / Non-Code 11%, Generic / Templated Code Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 30 | 83.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 6 | 16.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 22*

**Composition by Extension & Reason:**
- `.rst`: 8x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 7x Unsupported Format (.undeterminable)
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')
- `.gif`: 1x Excluded (Explicitly Denied Extension: '.gif')
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 326 LOC)
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.org`: 1x Excluded (Unsupported Extension: '.org')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 88.8 | 27.6 | 13.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 53.8 | 57.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 97.1 | 7.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 11.4 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 68.2 | 18.7 | 8.3 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 93.3 | 3.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 47.9 | 23.6 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 76.0 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 66 | 16 | 5 | `h11-0.16.0/h11/tests/test_receivebuffer.py` |
| cleanup | 105 | 12 | 10 | `h11-0.16.0/h11/tests/test_connection.py` |
| guards | 453 | 20 | 32 | `h11-0.16.0/h11/tests/test_connection.py` |
| danger | 194 | 22 | 12 | `h11-0.16.0/h11/tests/test_connection.py` |
| concurrency | 12 | 3 | 0 | `h11-0.16.0/h11/tests/test_against_stdlib_http.py` |
| connectivity | 253 | 23 | 19 | `h11-0.16.0/h11/tests/test_connection.py` |
| io | 25 | 6 | 2 | `h11-0.16.0/docs/source/make-state-diagrams.py` |
| crypto | 1 | 1 | 0 | `h11-0.16.0/docs/source/_examples/myclient.py` |
| ipc | 9 | 3 | 0 | `h11-0.16.0/h11/tests/test_against_stdlib_http.py` |
| time | 0 | 0 | 0 | - |
| serialization | 2 | 1 | 0 | `h11-0.16.0/h11/tests/test_against_stdlib_http.py` |
| regex | 31 | 8 | 3 | `h11-0.16.0/docs/source/_static/show-code.js` |
| events | 100 | 4 | 1 | `h11-0.16.0/h11/tests/test_connection.py` |
| tests | 174 | 9 | 19 | `h11-0.16.0/h11/tests/test_connection.py` |
| docs | 23 | 5 | 1 | `h11-0.16.0/h11/_connection.py` |
| debt | 81 | 10 | 2 | `h11-0.16.0/docs/Makefile` |
| mutation | 1148 | 27 | 80 | `h11-0.16.0/h11/tests/test_connection.py` |
| dead_code | 80 | 12 | 6 | `h11-0.16.0/h11/tests/test_connection.py` |
| credential | 0 | 0 | 0 | - |
| threat | 4 | 3 | 0 | `h11-0.16.0/h11/tests/test_connection.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 3 | 1 | 0 | `h11-0.16.0/docs/source/_static/facebox.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.375**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `h11-0.16.0/docs/source/make-state-diagrams.py` (Hits: 12)
- `h11-0.16.0/h11/tests/test_against_stdlib_http.py` (Hits: 5)
- `h11-0.16.0/setup.py` (Hits: 4)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **_events.py** (`h11-0.16.0/h11/_events.py`) — 15 inbound connections
2. **_util.py** (`h11-0.16.0/h11/_util.py`) — 14 inbound connections
3. **_state.py** (`h11-0.16.0/h11/_state.py`) — 9 inbound connections
4. **_connection.py** (`h11-0.16.0/h11/_connection.py`) — 6 inbound connections
5. **_headers.py** (`h11-0.16.0/h11/_headers.py`) — 5 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_against_stdlib_http.py** (`h11-0.16.0/h11/tests/test_against_stdlib_http.py`) — 10 outbound dependencies
2. **test_io.py** (`h11-0.16.0/h11/tests/test_io.py`) — 10 outbound dependencies
3. **_connection.py** (`h11-0.16.0/h11/_connection.py`) — 8 outbound dependencies
4. **_events.py** (`h11-0.16.0/h11/_events.py`) — 7 outbound dependencies
5. **_readers.py** (`h11-0.16.0/h11/_readers.py`) — 7 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `make_dot` **(Many-Argument Workhorses)** (@ `h11-0.16.0/docs/source/make-state-diagrams.py`) -> Impact: **35.2** | LOC: 81
- `_process_event` **(Stateful Encapsulated Methods)** (@ `h11-0.16.0/h11/_connection.py`) -> Impact: **34.4** | LOC: 47
  * *Intent:* # All events go through here # First, pass the event through the state machine to make sure it # succeeds. old_states = dict(self._cstate.states) if r...
- `__init__` **(Many-Argument Workhorses)** (@ `h11-0.16.0/h11/_events.py`) -> Impact: **28.5** | LOC: 41
- `__call__` **(Stateful Encapsulated Methods)** (@ `h11-0.16.0/h11/_readers.py`) -> Impact: **26.7** | LOC: 49
- `normalize_and_validate` **(Defensive Guards)** (@ `h11-0.16.0/h11/_headers.py`) -> Impact: **25.3** | LOC: 55
- `t_body_reader` **(Defensive Guards)** (@ `h11-0.16.0/h11/tests/test_io.py`) -> Impact: **21.8** | LOC: 33
  * *Intent:* # Simple: consume whole thing print("Test 1") buf = makebuf(data) try: assert _run_reader(thunk(), buf, do_eof) == expected except LocalProtocolError:...
- `send` **(Many-Argument Workhorses)** (@ `h11-0.16.0/h11/tests/helpers.py`) -> Impact: **21.6** | LOC: 30
  * *Intent:* # expect="match" if expect=send_events; expect=[...] to say what expected
- `_body_framing` **(Stateful Encapsulated Methods)** (@ `h11-0.16.0/h11/_connection.py`) -> Impact: **19.8** | LOC: 49
- `_clean_up_response_headers_for_sending` **(Many-Argument Workhorses)** (@ `h11-0.16.0/h11/_connection.py`) -> Impact: **18.5** | LOC: 58
  * *Intent:* # # - Sometimes you MUST set Connection: close. We take care of those # times. (You can also set it yourself if you want, and if you do then # we'll r...
- `__init__` **(Many-Argument Workhorses)** (@ `h11-0.16.0/h11/_events.py`) -> Impact: **17.4** | LOC: 30

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `h11-0.16.0/h11` | 11 | 1211.7 | 39.88% | 9.12% |
| `h11-0.16.0/h11/tests` | 11 | 921.92 | 11.44% | 0.0% |
| `h11-0.16.0/docs/source/_static` | 3 | 151.98 | 26.48% | 4.25% |
| `h11-0.16.0/docs/source` | 1 | 138.84 | 88.82% | 14.9% |
| `h11-0.16.0/docs` | 2 | 72.48 | 1.87% | 0.0% |
| `h11-0.16.0/docs/source/_examples` | 1 | 38.86 | 58.9% | 97.07% |
| `h11-0.16.0/fuzz` | 1 | 21.02 | 33.63% | 0.0% |
| `h11-0.16.0` | 3 | 17.64 | 0.0% | 0.0% |
| `h11-0.16.0/h11.egg-info` | 3 | 3.12 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `h11-0.16.0/docs/source/_examples/myclient.py` -> **97.0688%** Exposure
- `h11-0.16.0/h11/_writers.py` -> **31.0999%** Exposure
- `h11-0.16.0/h11/_connection.py` -> **18.1931%** Exposure
- `h11-0.16.0/h11/__init__.py` -> **17.9519%** Exposure
- `h11-0.16.0/h11/_events.py` -> **17.9519%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `h11-0.16.0/docs/source/make-state-diagrams.py` -> **100.0%** Exposure
- `h11-0.16.0/h11/_connection.py` -> **100.0%** Exposure
- `h11-0.16.0/h11/_headers.py` -> **100.0%** Exposure
- `h11-0.16.0/h11/_readers.py` -> **100.0%** Exposure
- `h11-0.16.0/h11/_receivebuffer.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `h11-0.16.0/h11/tests/test_connection.py` -> **29** Orphaned Functions | **0** Duplicates
- `h11-0.16.0/h11/tests/test_io.py` -> **17** Orphaned Functions | **0** Duplicates
- `h11-0.16.0/h11/tests/test_state.py` -> **10** Orphaned Functions | **0** Duplicates
- `h11-0.16.0/h11/tests/test_util.py` -> **6** Orphaned Functions | **0** Duplicates
- `h11-0.16.0/h11/tests/test_against_stdlib_http.py` -> **4** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `62` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `h11-0.16.0/h11/tests/test_connection.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.546)
- **Top Global Matches:** file_cluster_12: 7.546, file_cluster_5: 8.088, file_cluster_7: 8.119
- **Magnitude:** 371.74 | **LOC:** 1121 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 14.723; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.1%), Complexity Load (formerly Cognitive Load) (10.7%), Connectivity (formerly Api Exposure) (10.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_protocol_switch` **(I/O & Config Routines)** (Impact: 13.2)
  * `test_errors` **(Defensive Guards)** (Impact: 10.4)
    * *Intent:* # After a receive error, you can't receive for role in [CLIENT, SERVER]: c = Connection(our_role=rol...
  * `test__body_framing` **(Defensive Guards)** (Impact: 10.1)
  * `test_Connection_basics_and_content_length` **(Defensive Guards)** (Impact: 8.2)
  * `test_100_continue` **(Defensive Guards)** (Impact: 7.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 165
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 262`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 47`, State Mutation `state_mutation: 97`, Unreferenced Definitions `unreferenced_by_name: 29`
* *Architecture:* Public / Exported Surface `api: 38`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 170`, Test Assertions `test: 55`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 14.723
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` .._connection, .._events, .._state, .._util, .helpers, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `h11-0.16.0/h11/_connection.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.223)
- **Top Global Matches:** file_cluster_5: 7.223, file_cluster_12: 9.707, file_cluster_7: 11.273
- **Magnitude:** 351.52 | **LOC:** 660 | **CtrlFlow:** 24.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **8**; blast radius 44.575; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (46.8%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_process_event` **(Stateful Encapsulated Methods)** (Impact: 34.4)
    * *Intent:* # All events go through here # First, pass the event through the state machine to make sure it # suc...
  * `_body_framing` **(Stateful Encapsulated Methods)** (Impact: 19.8)
  * `_clean_up_response_headers_for_sending` **(Many-Argument Workhorses)** (Impact: 18.5)
    * *Intent:* # # - Sometimes you MUST set Connection: close. We take care of those # times. (You can also set it ...
  * `_extract_next_receive_event` **(Stateful Encapsulated Methods)** (Impact: 16.9)
  * `next_event` **(I/O & Config Routines)** (Impact: 14.5)
    * *Intent:* """Parse the next event out of our receive buffer, update our internal state, and return it. This is...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 135
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 53`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 44.575
  * `Betweenness (structural):` 0.02549 | `Closeness (structural):` 0.182857
  * `Imports (Out-Degree: 7):` ._events, ._headers, ._readers, ._receivebuffer, ._state, ._util, ._writers, typing
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `h11-0.16.0/h11/_readers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.166)
- **Top Global Matches:** file_cluster_5: 8.166, file_cluster_12: 8.389, file_cluster_0: 8.948
- **Magnitude:** 201.46 | **LOC:** 251 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 21.7; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.7%), Complexity Load (formerly Cognitive Load) (73.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Stateful Encapsulated Methods)** (Impact: 26.7)
  * `_obsolete_line_fold` **(Stateful Encapsulated Methods)** (Impact: 12.3)
  * `maybe_read_from_SEND_RESPONSE_server` **(Type Conversions)** (Impact: 11.2)
  * `maybe_read_from_IDLE_client` **(Type Conversions)** (Impact: 6.4)
  * `__call__` **(Generic / Templated Code)** (Impact: 5.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 43`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.7
  * `Betweenness (structural):` 0.00098 | `Closeness (structural):` 0.136134
  * `Imports (Out-Degree: 5):` ._abnf, ._events, ._receivebuffer, ._state, ._util, re, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `h11-0.16.0/h11/tests/test_io.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.188)
- **Top Global Matches:** file_cluster_12: 6.188, file_cluster_5: 7.742, file_cluster_7: 8.136
- **Magnitude:** 180.46 | **LOC:** 584 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 14.723; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (12.8%), Connectivity (formerly Api Exposure) (9.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `t_body_reader` **(Defensive Guards)** (Impact: 21.8)
    * *Intent:* # Simple: consume whole thing print("Test 1") buf = makebuf(data) try: assert _run_reader(thunk(), b...
  * `_run_reader_iter` **(Stateful Encapsulated Methods)** (Impact: 10.8)
  * `tr` **(Defensive Guards)** (Impact: 7.3)
  * `test_readers_unusual` **(I/O & Config Routines)** (Impact: 4.5)
    * *Intent:* # Reading HTTP/1.0 tr( READERS[CLIENT, IDLE], b"HEAD /foo HTTP/1.0\r\nSome: header\r\n\r\n", Request...
  * `check` **(Defensive Guards)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 30`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Test Assertions `test: 34`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 14.723
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` .._events, .._headers, .._readers, .._receivebuffer, .._state, .._util, .._writers, .helpers...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `h11-0.16.0/h11/_headers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.134)
- **Top Global Matches:** file_cluster_5: 6.134, file_cluster_12: 9.209, file_cluster_7: 10.287
- **Magnitude:** 159.92 | **LOC:** 283 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **6**; blast radius 63.096; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.9%), Guard Balance (formerly Safety Score) (76.9%), Connectivity (formerly Api Exposure) (52.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `normalize_and_validate` **(Defensive Guards)** (Impact: 25.3)
  * `get_comma_header` **(Many-Argument Workhorses)** (Impact: 10.9)
    * *Intent:* # Should only be used for headers whose value is a list of # comma-separated, case-insensitive value...
  * `set_comma_header` **(Generic / Templated Code)** (Impact: 8.8)
    * *Intent:* # The header name `name` is expected to be lower-case bytes. # # Note that when we store the header ...
  * `has_expect_100_continue` **(Parameter Forwarders)** (Impact: 3.2)
    * *Intent:* # https://tools.ietf.org/html/rfc7231#section-5.1.1 # "A server that receives a 100-continue expecta...
  * `raw_items` **(Generic / Templated Code)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 30`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 63.096
  * `Betweenness (structural):` 0.001821 | `Closeness (structural):` 0.284729
  * `Imports (Out-Degree: 3):` ._abnf, ._events, ._util, re, typing, typing_extensions
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `h11-0.16.0/docs/source/make-state-diagrams.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.893)
- **Top Global Matches:** file_cluster_6: 7.893, file_cluster_4: 11.462, file_cluster_8: 16.145
- **Magnitude:** 138.84 | **LOC:** 190 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 14.723; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make_dot` **(Many-Argument Workhorses)** (Impact: 35.2)
  * `e` **(Many-Argument Workhorses)** (Impact: 9.1)
  * `make_dot_special_state` **(I/O & Config Routines)** (Impact: 4.7)
  * `write` **(Parameter Forwarders)** (Impact: 1.9)
  * `finish` **(Parameter Forwarders)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 77
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 31`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 14.723
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` h11._events, h11._state, os.path, subprocess, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `h11-0.16.0/docs/source/_static/facebox.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.182)
- **Top Global Matches:** file_cluster_10: 7.182, file_cluster_15: 8.057, file_cluster_11: 8.407
- **Magnitude:** 136.26 | **LOC:** 313 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.3%), Guard Balance (formerly Safety Score) (62.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `facebox` **(Compute Cores)** (Impact: 16.0)
  * `fillFaceboxFromHref` **(Compute Cores)** (Impact: 11.2)
    * *Intent:* // Figures out what you want to display and displays it // formats are: // div: #id // image: blah.e...
  * `getPageScroll` **(Compute Cores)** (Impact: 7.7)
    * *Intent:* // getPageScroll() by quirksmode.com
  * `getPageHeight` **(Compute Cores)** (Impact: 7.5)
    * *Intent:* // Adapted from getPageSize() by quirksmode.com
  * `init` **(Compute Cores)** (Impact: 6.9)
    * *Intent:* /* * Private methods */ // called one time to setup facebox on this page
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 17`
* *Risk/State:* State Mutation `state_mutation: 22`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* None
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 14.723
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `h11-0.16.0/h11/_state.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.534)
- **Top Global Matches:** file_cluster_0: 7.534, file_cluster_5: 8.326, file_cluster_12: 8.962
- **Magnitude:** 104.58 | **LOC:** 366 | **CtrlFlow:** 8.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **3**; blast radius 53.594; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Connectivity (formerly Api Exposure) (61.2%), Guard Balance (formerly Safety Score) (58.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_fire_state_triggered_transitions` **(Stateful Encapsulated Methods)** (Impact: 16.1)
    * *Intent:* # We apply these rules repeatedly until converging on a fixed point while True: start_states = dict(...
  * `process_event` **(Generic / Templated Code)** (Impact: 14.6)
  * `start_next_cycle` **(Defensive Guards)** (Impact: 3.3)
  * `_fire_event_triggered_transitions` **(Stateful Encapsulated Methods)** (Impact: 2.8)
  * `__init__` **(Generic / Templated Code)** (Impact: 2.0)
    * *Intent:* # Extra bits of state that don't quite fit into the state model. # If this is False then it enables ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 20`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 53.594
  * `Betweenness (structural):` 0.00042 | `Closeness (structural):` 0.284034
  * `Imports (Out-Degree: 2):` ._events, ._util, typing
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `h11-0.16.0/h11/tests/helpers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.96)
- **Top Global Matches:** file_cluster_5: 6.96, file_cluster_12: 9.479, file_cluster_7: 10.48
- **Magnitude:** 100.58 | **LOC:** 102 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 25.048; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (74.1%), Connectivity (formerly Api Exposure) (57.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (34.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(Many-Argument Workhorses)** (Impact: 21.6)
    * *Intent:* # expect="match" if expect=send_events; expect=[...] to say what expected
  * `normalize_data_events` **(Generic / Templated Code)** (Impact: 9.2)
    * *Intent:* # Merges adjacent Data events, converts payloads to bytestrings, and removes # chunk boundaries.
  * `get_all_events` **(Type Conversions)** (Impact: 6.2)
  * `receive_and_get` **(Generic / Templated Code)** (Impact: 1.9)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 25.048
  * `Betweenness (structural):` 0.005462 | `Closeness (structural):` 0.085714
  * `Imports (Out-Degree: 4):` .._connection, .._events, .._state, .._util, typing, typing_extensions
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `h11-0.16.0/h11/_events.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.296)
- **Top Global Matches:** file_cluster_5: 7.296, file_cluster_12: 8.357, file_cluster_7: 9.664
- **Magnitude:** 100.06 | **LOC:** 370 | **CtrlFlow:** 11.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **7**; blast radius 115.106; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.8%), Guard Balance (formerly Safety Score) (59.9%), Connectivity (formerly Api Exposure) (50.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 28.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 17.4)
  * `__init__` **(Generic / Templated Code)** (Impact: 6.8)
  * `__post_init__` **(Parameter Forwarders)** (Impact: 3.2)
  * `__post_init__` **(Parameter Forwarders)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 18`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 115.106
  * `Betweenness (structural):` 0.017647 | `Closeness (structural):` 0.434586
  * `Imports (Out-Degree: 3):` ._abnf, ._headers, ._util, abc, dataclasses, re, typing
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `h11-0.16.0/h11/_writers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.414)
- **Top Global Matches:** file_cluster_12: 7.414, file_cluster_5: 7.563, file_cluster_0: 9.363
- **Magnitude:** 91.56 | **LOC:** 146 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 21.7; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (68.2%), Guard Balance (formerly Safety Score) (59.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write_headers` **(Compute Cores)** (Impact: 9.3)
    * *Intent:* # "Since the Host field-value is critical information for handling a # request, a user agent SHOULD ...
  * `__call__` **(Defensive Guards)** (Impact: 8.3)
  * `send_eom` **(Compute Cores)** (Impact: 6.2)
  * `send_data` **(Parameter Forwarders)** (Impact: 4.4)
    * *Intent:* # if we encoded 0-length data in the naive way, it would look like an # end-of-message. if not data:...
  * `write_any_response` **(Type Conversions)** (Impact: 4.3)
    * *Intent:* # Shared between InformationalResponse and Response
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 7`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.136134
  * `Imports (Out-Degree: 4):` ._events, ._headers, ._state, ._util, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `h11-0.16.0/h11/_receivebuffer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.563)
- **Top Global Matches:** file_cluster_0: 7.563, file_cluster_16: 8.258, file_cluster_15: 8.97
- **Magnitude:** 80.86 | **LOC:** 154 | **CtrlFlow:** 11.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **3**; blast radius 37.904; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (45.2%)
- **Documentation Coverage:** 68.4211% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `maybe_extract_lines` **(Stateful Encapsulated Methods)** (Impact: 10.1)
    * *Intent:* """ Extract everything up to the first blank line, and return a list of lines. """
  * `maybe_extract_at_most` **(Generic / Templated Code)** (Impact: 3.9)
    * *Intent:* """ Extract a fixed number of bytes from the buffer. """
  * `maybe_extract_next_line` **(Stateful Encapsulated Methods)** (Impact: 3.6)
    * *Intent:* """ Extract the first line, if it is completed in the buffer. """
  * `_extract` **(Encapsulated Accessors)** (Impact: 2.2)
    * *Intent:* # extracting an initial slice of the data buffer and return it out = self._data[:count] del self._da...
  * `__iadd__` **(Generic / Templated Code)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 37.904
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.181955
  * `Imports (Out-Degree: 0):` re, sys, typing
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `h11-0.16.0/h11/tests/test_against_stdlib_http.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.124)
- **Top Global Matches:** file_cluster_12: 8.124, file_cluster_5: 9.031, file_cluster_7: 10.238
- **Magnitude:** 72.82 | **LOC:** 116 | **CtrlFlow:** 10.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 14.723; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (93.3%), Guard Balance (formerly Safety Score) (60.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (37.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle` **(Compute Cores)** (Impact: 9.9)
  * `test_h11_as_client` **(I/O & Config Routines)** (Impact: 7.5)
  * `socket_server` **(Generic / Templated Code)** (Impact: 2.1)
  * `translate_path` **(Parameter Forwarders)** (Impact: 1.8)
  * `test_h11_as_server` **(Defensive Guards)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 18`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 14.723
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` contextlib, h11, http.server, json, os.path, socket, socketserver, threading...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `h11-0.16.0/docs/Makefile` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.707)
- **Top Global Matches:** file_cluster_2: 5.707, file_cluster_17: 7.398, file_cluster_15: 7.69
- **Magnitude:** 71.48 | **LOC:** 234 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (12.6%), Complexity Load (formerly Cognitive Load) (3.7%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `help` **(I/O & Config Routines)** (Impact: 1.5)
  * `qthelp` **(I/O & Config Routines)** (Impact: 1.5)
  * `devhelp` **(I/O & Config Routines)** (Impact: 1.5)
  * `htmlhelp` **(I/O & Config Routines)** (Impact: 1.4)
  * `applehelp` **(I/O & Config Routines)** (Impact: 1.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Function Declarations `func_start: 28`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 30`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 14.723
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `h11-0.16.0/h11/tests/test_state.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.961)
- **Top Global Matches:** file_cluster_11: 6.961, file_cluster_15: 7.357, file_cluster_12: 7.383
- **Magnitude:** 67.7 | **LOC:** 272 | **CtrlFlow:** 5.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 14.723; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (37.0%), Complexity Load (formerly Cognitive Load) (9.7%), Connectivity (formerly Api Exposure) (7.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_ConnectionState_switch_denied` **(Defensive Guards)** (Impact: 7.8)
  * `test_ConnectionState_double_protocol_switch` **(Defensive Guards)** (Impact: 4.8)
    * *Intent:* # CONNECT + Upgrade is legal! Very silly, but legal. So we support # it. Because sometimes doing the...
  * `test_ConnectionState_reuse` **(I/O & Config Routines)** (Impact: 4.2)
  * `test_ConnectionState_inconsistent_protocol_switch` **(I/O & Config Routines)** (Impact: 3.6)
  * `test_ConnectionState_protocol_switch_accepted` **(Defensive Guards)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 14`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Test Assertions `test: 19`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 14.723
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .._events, .._state, .._util, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `h11-0.16.0/h11/_util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.803)
- **Top Global Matches:** file_cluster_5: 7.803, file_cluster_7: 9.667, file_cluster_12: 10.864
- **Magnitude:** 55.34 | **LOC:** 136 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **1**; blast radius 143.548; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Connectivity (formerly Api Exposure) (65.9%), Complexity Load (formerly Cognitive Load) (61.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validate` **(Generic / Templated Code)** (Impact: 7.2)
  * `bytesify` **(Defensive Guards)** (Impact: 6.1)
    * *Intent:* # Used for methods, request targets, HTTP versions, header names, and header # values. Accepts ascii...
  * `__init__` **(Parameter Forwarders)** (Impact: 4.2)
  * `__new__` **(Generic / Templated Code)** (Impact: 3.0)
  * `_reraise_as_remote_protocol_error` **(Stateful Encapsulated Methods)** (Impact: 2.3)
    * *Intent:* # After catching a LocalProtocolError, use this method to re-raise it # as a RemoteProtocolError. Th...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 143.548
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.429762
  * `Imports (Out-Degree: 0):` typing
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `h11-0.16.0/docs/source/_examples/myclient.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.882)
- **Top Global Matches:** file_cluster_15: 5.882, file_cluster_11: 8.075, file_cluster_2: 8.256
- **Magnitude:** 38.86 | **LOC:** 33 | **CtrlFlow:** 26.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 14.723; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (97.1%), Guard Balance (formerly Safety Score) (62.6%), Complexity Load (formerly Cognitive Load) (58.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(Compute Cores)** (Impact: 7.4)
  * `next_event` **(Compute Cores)** (Impact: 5.7)
    * *Intent:* # max_bytes_per_recv intentionally set low for pedagogical purposes
  * `__init__` **(Parameter Forwarders)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 14.723
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` h11, socket, ssl
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `h11-0.16.0/h11/tests/test_events.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.115)
- **Top Global Matches:** file_cluster_7: 7.115, file_cluster_12: 8.654, file_cluster_5: 9.848
- **Magnitude:** 38.72 | **LOC:** 149 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 14.723; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.3%), Complexity Load (formerly Cognitive Load) (10.4%), Connectivity (formerly Api Exposure) (5.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_events` **(I/O & Config Routines)** (Impact: 8.4)
  * `test_header_casing` **(Defensive Guards)** (Impact: 1.7)
  * `test_intenum_status_code` **(Defensive Guards)** (Impact: 1.4)
    * *Intent:* # https://github.com/python-hyper/h11/issues/72 r = Response(status_code=HTTPStatus.OK, headers=[], ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 16`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Test Assertions `test: 14`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 14.723
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .._events, .._util, http, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `h11-0.16.0/h11/_abnf.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.767)
- **Top Global Matches:** file_cluster_2: 3.767, file_cluster_17: 5.836, file_cluster_13: 6.966
- **Magnitude:** 35.86 | **LOC:** 133 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 68.902; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (63.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* State Mutation `state_mutation: 20`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 68.902
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.26449
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `h11-0.16.0/h11/tests/test_receivebuffer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.361)
- **Top Global Matches:** file_cluster_12: 7.361, file_cluster_15: 8.496, file_cluster_2: 8.543
- **Magnitude:** 31.24 | **LOC:** 136 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 14.723; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (26.1%), Complexity Load (formerly Cognitive Load) (10.0%), Connectivity (formerly Api Exposure) (4.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_receivebuffer` **(Defensive Guards)** (Impact: 4.8)
  * `test_receivebuffer_for_invalid_delimiter` **(Defensive Guards)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 13`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Test Assertions `test: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 14.723
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` .._receivebuffer, pytest, re, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `h11-0.16.0/h11/tests/test_util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 8.095)
- **Top Global Matches:** file_cluster_11: 8.095, file_cluster_13: 8.687, file_cluster_15: 8.953
- **Magnitude:** 25.98 | **LOC:** 113 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 14.723; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (19.1%), Connectivity (formerly Api Exposure) (9.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_LocalProtocolError` **(Defensive Guards)** (Impact: 2.4)
  * `test_make_sentinel` **(Defensive Guards)** (Impact: 1.9)
  * `test_validate_formatting` **(Type Conversions)** (Impact: 1.7)
  * `test_validate` **(Annotated & Test Methods)** (Impact: 1.6)
  * `test_bytesify` **(Defensive Guards)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Test Assertions `test: 16`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 14.723
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` .._util, pytest, re, sys, traceback, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `h11-0.16.0/fuzz/afl-server.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.31)
- **Top Global Matches:** file_cluster_7: 7.31, file_cluster_12: 8.267, file_cluster_5: 9.813
- **Magnitude:** 21.02 | **LOC:** 52 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 14.723; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (57.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (33.6%)
- **Documentation Coverage:** 61.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_all` **(Compute Cores)** (Impact: 7.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 4 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 4`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 14.723
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` afl, h11, os, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `h11-0.16.0/h11/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.746)
- **Top Global Matches:** file_cluster_2: 4.746, file_cluster_17: 5.496, file_cluster_13: 6.223
- **Magnitude:** 19.02 | **LOC:** 63 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 31.41; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (30.3%), Connectivity (formerly Api Exposure) (21.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`
* *Risk/State:* State Mutation `state_mutation: 2`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 5`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 31.41
  * `Betweenness (structural):` 0.006162 | `Closeness (structural):` 0.085714
  * `Imports (Out-Degree: 5):` h11._connection, h11._events, h11._state, h11._util, h11._version
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `h11-0.16.0/h11/tests/test_headers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.32)
- **Top Global Matches:** file_cluster_12: 7.32, file_cluster_7: 8.821, file_cluster_2: 9.601
- **Magnitude:** 18.72 | **LOC:** 160 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 14.723; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (34.0%), Connectivity (formerly Api Exposure) (5.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_normalize_and_validate` **(I/O & Config Routines)** (Impact: 5.0)
  * `test_get_set_comma_header` **(I/O & Config Routines)** (Impact: 2.7)
  * `test_has_100_continue` **(Defensive Guards)** (Impact: 2.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Test Assertions `test: 26`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 14.723
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .._events, .._headers, .._util, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `h11-0.16.0/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.195)
- **Top Global Matches:** file_cluster_2: 3.195, file_cluster_17: 5.307, file_cluster_13: 6.102
- **Magnitude:** 15.64 | **LOC:** 36 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 14.723; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`
* *Architecture:* File & Network I/O `io: 4`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 14.723
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` setuptools
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

*No file sits within 2% of a second archetype -- no mixed-responsibility candidates.*

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `h11-0.16.0/h11/_connection.py` -> **Severity: 2.549** (Bridge: 0.0255 * Flux: 100.0%)
- `h11-0.16.0/h11/_events.py` -> **Severity: 1.743** (Bridge: 0.0176 * Flux: 98.784%)
- `h11-0.16.0/h11/__init__.py` -> **Severity: 0.187** (Bridge: 0.0062 * Flux: 30.3355%)
- `h11-0.16.0/h11/_headers.py` -> **Severity: 0.182** (Bridge: 0.0018 * Flux: 100.0%)
- `h11-0.16.0/h11/_readers.py` -> **Severity: 0.098** (Bridge: 0.001 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `h11-0.16.0/h11/_util.py` -> **Severity: 34.381** (Embedded: 0.4298 * Error Risk: 80.0%)
- `h11-0.16.0/h11/_events.py` -> **Severity: 26.018** (Embedded: 0.4346 * Error Risk: 59.8688%)
- `h11-0.16.0/h11/_headers.py` -> **Severity: 21.897** (Embedded: 0.2847 * Error Risk: 76.9048%)
- `h11-0.16.0/h11/_abnf.py` -> **Severity: 16.903** (Embedded: 0.2645 * Error Risk: 63.9093%)
- `h11-0.16.0/h11/_state.py` -> **Severity: 16.583** (Embedded: 0.284 * Error Risk: 58.3856%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `h11-0.16.0/h11/_util.py` -> **Severity: 14354.8** (Blast Radius: 143.548 * Doc Risk: 100.0%)
- `h11-0.16.0/h11/_events.py` -> **Severity: 11510.6** (Blast Radius: 115.106 * Doc Risk: 100.0%)
- `h11-0.16.0/h11/_headers.py` -> **Severity: 6309.6** (Blast Radius: 63.096 * Doc Risk: 100.0%)
- `h11-0.16.0/h11/_state.py` -> **Severity: 5359.4** (Blast Radius: 53.594 * Doc Risk: 100.0%)
- `h11-0.16.0/h11/_receivebuffer.py` -> **Severity: 2593.433** (Blast Radius: 37.904 * Doc Risk: 68.4211%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 47 literal sites + 5 sites through wrappers = 52

- `thunk` (function, panics_and_aborts, primitive): 5 call sites in 2 files -- `h11-0.16.0/h11/tests/test_util.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 864 call pairs -- scoped 53.7%, unique 0.0%, ambiguous 1.4%, external 44.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 754 | 59.3% | 0.0% | 1.6% | 39.1% |
| javascript | 110 | 15.5% | 0.0% | 0.0% | 84.5% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 24 source files by call graph, 0 headers by include count, 12 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `h11-0.16.0/h11/_events.py` | 8 | 44 | 7 |
| `h11-0.16.0/h11/_connection.py` | 5 | 31 | 42 |
| `h11-0.16.0/h11/_headers.py` | 5 | 13 | 52 |
| `h11-0.16.0/h11/_util.py` | 5 | 13 | 35 |
| `h11-0.16.0/h11/_receivebuffer.py` | 4 | 11 | 42 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 7 | 7 | 0 |
| typing_extensions | 2 | 2 | 0 |
| afl | 1 | 1 | 0 |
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
