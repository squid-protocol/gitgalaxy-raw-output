# ARCHITECTURAL_BRIEF: flask
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/pallets/flask.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 133 analyzed artifact(s), 11043 LOC.
- **Load-bearing artifact:** `src/flask/__init__.py` -- 45 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/flask/app.py` -- pulls in 34 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `tests/test_apps/.env` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 236 |
| Analyzed Artifacts (Scanned) | 133 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 103 |
| Total LOC | 11043 |
| Volatility Index | 0.03 |
| % Scanned of codebase = | 56.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.258 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2285 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 16.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.1955 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 9 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 82 | 10373 | 61.7% |
| HTML | 20 | 326 | 15.0% |
| PLAINTEXT | 14 | 1 | 10.5% |
| MARKDOWN | 6 | 0 | 4.5% |
| YAML | 6 | 208 | 4.5% |
| SQLITE | 2 | 22 | 1.5% |
| CSS | 2 | 109 | 1.5% |
| JSON | 1 | 4 | 0.8% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 132 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 50%, Large Core Modules (2) 16%, Declarative / Non-Code 9%, Parameter Forwarders Files 8%, Large Core Modules (3) 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 113 | 85.0% |
| Unknown | 1 | 0.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 19 | 14.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 103*

**Composition by Extension & Reason:**
- `.rst`: 76x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 5x Excluded (Explicitly Denied Extension: '.png')
- `.svg`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yaml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.sh`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.py`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.bat`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.txt`: 1x Excluded (Machine-Generated Source Code Signature: 59 LOC)
- `.typed`: 1x Unsupported Format (.typed)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 57.2 | 10.4 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 83.3 | 38.4 | 48.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 67.8 | 1.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 9.6 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 76.8 | 18.4 | 8.8 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 3.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 18.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 10.0 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.1 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 95.5 | 9.3 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 51.6 | 59.3 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 92 | 30 | 2 | `tests/test_basic.py` |
| cleanup | 237 | 33 | 4 | `tests/test_basic.py` |
| guards | 1432 | 59 | 30 | `tests/test_basic.py` |
| danger | 405 | 46 | 10 | `src/flask/cli.py` |
| concurrency | 106 | 23 | 1 | `tests/test_async.py` |
| connectivity | 2054 | 88 | 39 | `tests/test_basic.py` |
| io | 105 | 30 | 3 | `tests/test_instance_config.py` |
| crypto | 6 | 3 | 0 | `src/flask/cli.py` |
| ipc | 0 | 0 | 0 | - |
| time | 16 | 8 | 0 | `tests/test_json.py` |
| serialization | 30 | 10 | 0 | `tests/test_json.py` |
| regex | 3 | 2 | 0 | `tests/test_basic.py` |
| events | 29 | 14 | 1 | `src/flask/app.py` |
| tests | 575 | 32 | 12 | `tests/test_basic.py` |
| docs | 331 | 43 | 6 | `src/flask/app.py` |
| debt | 157 | 20 | 2 | `tests/test_blueprints.py` |
| mutation | 3871 | 86 | 84 | `tests/test_basic.py` |
| dead_code | 620 | 36 | 12 | `tests/test_basic.py` |
| credential | 0 | 0 | 0 | - |
| threat | 2 | 2 | 0 | `tests/conftest.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 57 | 11 | 0 | `tests/test_templating.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/test_instance_config.py` (Hits: 11)
- `tests/test_basic.py` (Hits: 10)
- `examples/javascript/js_example/templates/base.html` (Hits: 9)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`src/flask/__init__.py`) — 45 inbound connections
2. **app.py** (`src/flask/app.py`) — 42 inbound connections
3. **scaffold.py** (`src/flask/sansio/scaffold.py`) — 28 inbound connections
4. **helpers.py** (`src/flask/helpers.py`) — 20 inbound connections
5. **globals.py** (`src/flask/globals.py`) — 19 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **app.py** (`src/flask/app.py`) — 34 outbound dependencies
2. **cli.py** (`src/flask/cli.py`) — 30 outbound dependencies
3. **app.py** (`src/flask/sansio/app.py`) — 22 outbound dependencies
4. **test_basic.py** (`tests/test_basic.py`) — 21 outbound dependencies
5. **ctx.py** (`src/flask/ctx.py`) — 17 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `register` **(Many-Argument Workhorses)** (@ `src/flask/sansio/blueprints.py`) -> Impact: **53.2** | LOC: 105
  * *Intent:* """Called by :meth:`Flask.register_blueprint` to register all views and callbacks registered on the blueprint with the application. Creates a :class:`...
- `url_for` **(Many-Argument Workhorses)** (@ `src/flask/app.py`) -> Impact: **48.5** | LOC: 121
- `run` **(Many-Argument Workhorses)** (@ `src/flask/app.py`) -> Impact: **43.1** | LOC: 122
- `make_response` **(Many-Argument Workhorses)** (@ `src/flask/app.py`) -> Impact: **40.0** | LOC: 141
  * *Intent:* """Convert the return value from a view function to an instance of :attr:`response_class`. :param rv: the return value from the view function. The vie...
- `__init__` **(Many-Argument Workhorses)** (@ `src/flask/testing.py`) -> Impact: **37.9** | LOC: 38
- `add_url_rule` **(Many-Argument Workhorses)** (@ `src/flask/sansio/app.py`) -> Impact: **37.2** | LOC: 57
- `explain_template_loading_attempts` **(Many-Argument Workhorses)** (@ `src/flask/debughelpers.py`) -> Impact: **32.8** | LOC: 56
- `routes_command` **(Many-Argument Workhorses)** (@ `src/flask/cli.py`) -> Impact: **31.8** | LOC: 47
  * *Intent:* """Show all registered routes with endpoints and methods."""
- `find_app_by_string` **(Defensive Guards)** (@ `src/flask/cli.py`) -> Impact: **24.7** | LOC: 78
  * *Intent:* """Check if the given string is a variable name or a function. Call a function to get the app instance, or return the variable directly. """
- `open` **(Many-Argument Workhorses)** (@ `src/flask/testing.py`) -> Impact: **24.2** | LOC: 44

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `tests/test_apps` | 1 | 5000.0 | 0.0% | 0.0% |
| `tests` | 23 | 4440.22 | 10.46% | 0.0% |
| `src/flask` | 18 | 3053.14 | 27.81% | 2.07% |
| `src/flask/sansio` | 4 | 1082.14 | 31.27% | 0.0% |
| `src/flask/json` | 3 | 313.42 | 21.99% | 31.25% |
| `examples/tutorial/flaskr` | 5 | 218.16 | 17.57% | 0.0% |
| `examples/javascript/js_example/templates` | 4 | 209.64 | 1.49% | 0.0% |
| `examples/tutorial/tests` | 6 | 109.26 | 0.0% | 0.0% |
| `tests/type_check` | 3 | 96.3 | 1.64% | 0.0% |
| `tests/templates` | 8 | 68.76 | 0.34% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/flask/json/tag.py` -> **67.8471%** Exposure
- `src/flask/json/provider.py` -> **25.9086%** Exposure
- `src/flask/views.py` -> **15.7052%** Exposure
- `src/flask/sessions.py` -> **13.3879%** Exposure
- `src/flask/app.py` -> **8.1144%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/flask/cli.py` -> **100.0%** Exposure
- `src/flask/config.py` -> **100.0%** Exposure
- `src/flask/debughelpers.py` -> **100.0%** Exposure
- `src/flask/sansio/blueprints.py` -> **100.0%** Exposure
- `src/flask/templating.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/test_basic.py` -> **150** Orphaned Functions | **26** Duplicates
- `tests/test_blueprints.py` -> **93** Orphaned Functions | **38** Duplicates
- `tests/test_templating.py` -> **34** Orphaned Functions | **24** Duplicates
- `tests/test_cli.py` -> **40** Orphaned Functions | **6** Duplicates
- `tests/test_helpers.py` -> **30** Orphaned Functions | **7** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `407` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `tests/test_apps/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.36
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_basic.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.251)
- **Top Global Matches:** file_cluster_12: 8.251, file_cluster_13: 8.489, file_cluster_15: 9.333
- **Magnitude:** 1220.28 | **LOC:** 1971 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 2.36; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (68.2%), Guard Balance (formerly Safety Score) (37.5%), Complexity Load (formerly Cognitive Load) (24.4%), Connectivity (formerly Api Exposure) (15.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_trap_bad_request_key_error` **(Defensive Guards)** (Impact: 14.7)
  * `test_server_name_matching` **(Defensive Guards)** (Impact: 12.9)
  * `test_subdomain_matching_other_name` **(Defensive Guards)** (Impact: 9.5)
  * `test_error_handler_after_processor_error` **(Defensive Guards)** (Impact: 8.3)
  * `test_session_vary_cookie` **(Annotated & Test Methods)** (Impact: 8.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 331
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 797`, Calls & Signatures With Arguments `args: 250`, Function Declarations `func_start: 249`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 291`, Duplicated Logic `duplicate_logic: 26`, Unreferenced Definitions `unreferenced_by_name: 150`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 355`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 305`, Documentation Blocks `doc: 4`, Test Assertions `test: 134`, Resource Cleanup (close/free/dispose) `cleanup: 49`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.36
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` contextlib, dataclasses, datetime, flask, flask.debughelpers, flask.globals, flask.testing, gc...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/flask/app.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.898)
- **Top Global Matches:** file_cluster_12: 6.898, file_cluster_5: 7.586, file_cluster_7: 9.177
- **Magnitude:** 753.28 | **LOC:** 1626 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **42** in-repo importer(s); it depends on **34**; blast radius 63.493; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (78.0%), Guard Balance (formerly Safety Score) (69.8%)
- **Documentation Coverage:** 55.6818% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `url_for` **(Many-Argument Workhorses)** (Impact: 48.5)
  * `run` **(Many-Argument Workhorses)** (Impact: 43.1)
  * `make_response` **(Many-Argument Workhorses)** (Impact: 40.0)
    * *Intent:* """Convert the return value from a view function to an instance of :attr:`response_class`. :param rv...
  * `__init_subclass__` **(Many-Argument Workhorses)** (Impact: 20.1)
  * `handle_user_exception` **(Many-Argument Workhorses)** (Impact: 15.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 86 instances
* *State Mutation (weighted view):* 286
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 105`, Structural Keywords (return/def/void/export) `structural_boundaries: 233`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 114`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 41`, Imports & Includes `import: 64`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 34`, Test Assertions `test: 3`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 63.493
  * `Betweenness (structural):` 0.029513 | `Closeness (structural):` 0.361133
  * `Imports (Out-Degree: 13):` .cli, .ctx, .debughelpers, .globals, .helpers, .sansio.app, .sessions, .signals...
  * `Imported By (In-Degree: 42):` (Excluded from Brief to save tokens)

### `src/flask/cli.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.312)
- **Top Global Matches:** file_cluster_12: 7.312, file_cluster_5: 7.535, file_cluster_4: 9.841
- **Magnitude:** 687.72 | **LOC:** 1128 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **30**; blast radius 14.746; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.4%), Connectivity (formerly Api Exposure) (48.9%), Complexity Load (formerly Cognitive Load) (48.8%)
- **Documentation Coverage:** 61.9718% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `routes_command` **(Many-Argument Workhorses)** (Impact: 31.8)
    * *Intent:* """Show all registered routes with endpoints and methods."""
  * `find_app_by_string` **(Defensive Guards)** (Impact: 24.7)
    * *Intent:* """Check if the given string is a variable name or a function. Call a function to get the app instan...
  * `load_dotenv` **(Many-Argument Workhorses)** (Impact: 24.1)
  * `_validate_key` **(Stateful Encapsulated Methods)** (Impact: 21.9)
    * *Intent:* """The ``--key`` option must be specified when ``--cert`` is a file. Modifies the ``cert`` param to ...
  * `run_command` **(Many-Argument Workhorses)** (Impact: 18.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 100 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 314
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 103`, Structural Keywords (return/def/void/export) `structural_boundaries: 172`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 114`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 33`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Documentation Blocks `doc: 22`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.746
  * `Betweenness (structural):` 0.00362 | `Closeness (structural):` 0.244906
  * `Imports (Out-Degree: 5):` .Flask, .app, .globals, .helpers, __future__, _typeshed.wsgi, ast, click...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `tests/test_blueprints.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 9.781)
- **Top Global Matches:** file_cluster_13: 9.781, file_cluster_12: 10.437, file_cluster_15: 10.529
- **Magnitude:** 646.68 | **LOC:** 1119 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 2.36; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (42.7%), Guard Balance (formerly Safety Score) (35.8%), Connectivity (formerly Api Exposure) (15.3%), Complexity Load (formerly Cognitive Load) (13.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_nested_callback_order` **(Annotated & Test Methods)** (Impact: 5.6)
  * `test_templates_and_static` **(Defensive Guards)** (Impact: 5.1)
  * `test_nested_blueprint` **(Annotated & Test Methods)** (Impact: 4.1)
  * `test_template_global` **(Defensive Guards)** (Impact: 4.0)
  * `test_context_processing` **(Defensive Guards)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 435`, Calls & Signatures With Arguments `args: 166`, Function Declarations `func_start: 165`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 123`, Duplicated Logic `duplicate_logic: 38`, Unreferenced Definitions `unreferenced_by_name: 93`
* *Architecture:* Public / Exported Surface `api: 217`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 159`, Test Assertions `test: 59`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.36
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` blueprintapp, flask, jinja2, pytest, werkzeug.http, werkzeug.routing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/flask/sansio/blueprints.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.966)
- **Top Global Matches:** file_cluster_12: 7.966, file_cluster_5: 8.198, file_cluster_0: 9.092
- **Magnitude:** 450.54 | **LOC:** 693 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 9.003; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.3%), Connectivity (formerly Api Exposure) (67.6%)
- **Documentation Coverage:** 76.4063% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `register` **(Many-Argument Workhorses)** (Impact: 53.2)
    * *Intent:* """Called by :meth:`Flask.register_blueprint` to register all views and callbacks registered on the ...
  * `_merge_blueprint_funcs` **(Stateful Encapsulated Methods)** (Impact: 17.6)
  * `add_url_rule` **(Many-Argument Workhorses)** (Impact: 17.3)
  * `add_url_rule` **(Many-Argument Workhorses)** (Impact: 16.2)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 15.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 54 instances
* *State Mutation (weighted view):* 186
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 78`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 22`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.003
  * `Betweenness (structural):` 0.00023 | `Closeness (structural):` 0.206862
  * `Imports (Out-Degree: 3):` ..typing, .app, .scaffold, __future__, collections, functools, os, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/flask/sansio/app.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.147)
- **Top Global Matches:** file_cluster_5: 6.147, file_cluster_12: 7.455, file_cluster_7: 9.866
- **Magnitude:** 360.54 | **LOC:** 1011 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **22**; blast radius 51.578; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (74.5%), Guard Balance (formerly Safety Score) (66.4%)
- **Documentation Coverage:** 59.3358% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add_url_rule` **(Many-Argument Workhorses)** (Impact: 37.2)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 16.9)
  * `_find_error_handler` **(Stateful Encapsulated Methods)** (Impact: 15.2)
  * `handle_url_build_error` **(Many-Argument Workhorses)** (Impact: 12.8)
  * `trap_http_exception` **(Defensive Guards)** (Impact: 12.1)
    * *Intent:* """Checks if an HTTP exception should be trapped or not. By default this will return ``False`` for a...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 110
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 152`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 54`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 28`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 51.578
  * `Betweenness (structural):` 0.015658 | `Closeness (structural):` 0.289889
  * `Imports (Out-Degree: 10):` ..config, ..ctx, ..helpers, ..json.provider, ..logging, ..templating, ..testing, ..typing...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `tests/test_cli.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.533)
- **Top Global Matches:** file_cluster_12: 7.533, file_cluster_13: 7.614, file_cluster_11: 8.405
- **Magnitude:** 321.54 | **LOC:** 704 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 2.36; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (39.6%), Guard Balance (formerly Safety Score) (37.9%), Complexity Load (formerly Cognitive Load) (17.5%), Connectivity (formerly Api Exposure) (13.3%)
- **Documentation Coverage:** 94.0741% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_find_best_app` **(Annotated & Test Methods)** (Impact: 5.7)
  * `test_sort` **(Defensive Guards)** (Impact: 4.7)
  * `expect_order` **(Defensive Guards)** (Impact: 4.2)
    * *Intent:* # skip the header and match the start of each row for expect, line in zip(order, output.splitlines()...
  * `test_load_dotenv` **(Defensive Guards)** (Impact: 3.9)
    * *Intent:* # can't use monkeypatch.delitem since the keys don't exist yet for item in ("FOO", "BAR", "SPAM", "H...
  * `test_scriptinfo` **(Defensive Guards)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 102
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 248`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 96`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 40`
* *Architecture:* Public / Exported Surface `api: 81`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 94`, Documentation Blocks `doc: 4`, Test Assertions `test: 58`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.36
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` _pytest.monkeypatch, cliapp.app, click, click.testing, dotenv, flask, flask.cli, functools...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_templating.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.863)
- **Top Global Matches:** file_cluster_13: 6.863, file_cluster_15: 8.403, file_cluster_11: 8.847
- **Magnitude:** 292.1 | **LOC:** 533 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 2.36; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (25.7%), Connectivity (formerly Api Exposure) (14.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_add_template_global` **(Defensive Guards)** (Impact: 3.9)
  * `test_template_loader_debugging` **(Defensive Guards)** (Impact: 3.4)
  * `test_template_filter` **(Defensive Guards)** (Impact: 3.0)
  * `test_template_test` **(Defensive Guards)** (Impact: 3.0)
  * `test_templates_auto_reload` **(Defensive Guards)** (Impact: 2.9)
    * *Intent:* # debug is False, config option is None assert app.debug is False assert app.config["TEMPLATES_AUTO_...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 248`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 80`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 46`, Duplicated Logic `duplicate_logic: 24`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* Public / Exported Surface `api: 99`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 112`, Documentation Blocks `doc: 1`, Test Assertions `test: 34`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.36
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` blueprintapp, flask, jinja2, logging, markupsafe, pytest, werkzeug.serving
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/flask/sansio/scaffold.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.615)
- **Top Global Matches:** file_cluster_0: 7.615, file_cluster_5: 8.084, file_cluster_12: 8.212
- **Magnitude:** 270.06 | **LOC:** 793 | **CtrlFlow:** 11.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **28** in-repo importer(s); it depends on **15**; blast radius 33.275; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.4%), Connectivity (formerly Api Exposure) (56.9%)
- **Documentation Coverage:** 45.1492% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_find_package_path` **(Stateful Encapsulated Methods)** (Impact: 19.1)
    * *Intent:* """Find the path that contains the package or module."""
  * `_get_exc_class_and_code` **(Defensive Guards)** (Impact: 12.0)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 10.3)
  * `find_package` **(Compute Cores)** (Impact: 9.0)
    * *Intent:* """Find the prefix that a package is installed under, and the path that it would be imported from. T...
  * `add_url_rule` **(Many-Argument Workhorses)** (Impact: 5.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 93
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 45`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 32`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 25`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 33.275
  * `Betweenness (structural):` 0.001701 | `Closeness (structural):` 0.306573
  * `Imports (Out-Degree: 3):` ..helpers, ..templating, ..typing, __future__, click, collections, functools, importlib.util...
  * `Imported By (In-Degree: 28):` (Excluded from Brief to save tokens)

### `tests/test_testing.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.041)
- **Top Global Matches:** file_cluster_13: 7.041, file_cluster_15: 8.35, file_cluster_11: 8.37
- **Magnitude:** 223.84 | **LOC:** 385 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 2.36; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (36.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (24.8%), Connectivity (formerly Api Exposure) (14.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.6%)
- **Documentation Coverage:** 97.8723% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_test_client_context_binding` **(Defensive Guards)** (Impact: 3.1)
  * `test_redirect_session` **(Annotated & Test Methods)** (Impact: 2.8)
  * `test_client_pop_all_preserved` **(Annotated & Test Methods)** (Impact: 2.8)
  * `test_environ_defaults` **(Defensive Guards)** (Impact: 2.7)
  * `test_client_open_environ` **(Defensive Guards)** (Impact: 2.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 68`, Duplicated Logic `duplicate_logic: 10`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 68`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 61`, Documentation Blocks `doc: 1`, Test Assertions `test: 29`, Resource Cleanup (close/free/dispose) `cleanup: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.36
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` click, flask, flask.cli, flask.globals, flask.json, flask.testing, importlib.metadata, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/flask/helpers.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.058)
- **Top Global Matches:** file_cluster_5: 6.058, file_cluster_12: 8.144, file_cluster_7: 9.596
- **Magnitude:** 217.48 | **LOC:** 683 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **14**; blast radius 55.804; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (66.4%)
- **Documentation Coverage:** 60.4167% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_root_path` **(Defensive Guards)** (Impact: 16.9)
    * *Intent:* """Find the root path of a package, or the path that contains a module. If it cannot be found, retur...
  * `get_flashed_messages` **(Many-Argument Workhorses)** (Impact: 12.4)
  * `stream_with_context` **(Defensive Guards)** (Impact: 8.5)
  * `send_file` **(Many-Argument Workhorses)** (Impact: 8.5)
  * `raise_any` **(Compute Cores)** (Impact: 7.3)
    * *Intent:* """Raise if any errors were collected."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 30`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 55.804
  * `Betweenness (structural):` 0.00152 | `Closeness (structural):` 0.304383
  * `Imports (Out-Degree: 3):` .globals, .signals, .wrappers, __future__, datetime, functools, importlib.util, os...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `tests/test_helpers.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.931)
- **Top Global Matches:** file_cluster_13: 7.931, file_cluster_15: 8.404, file_cluster_11: 8.477
- **Magnitude:** 211.06 | **LOC:** 378 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 2.36; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (44.0%), Guard Balance (formerly Safety Score) (34.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (24.8%), Complexity Load (formerly Cognitive Load) (15.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_url_with_method` **(Defensive Guards)** (Impact: 5.0)
  * `test_static_file` **(Defensive Guards)** (Impact: 4.0)
    * *Intent:* # Default max_age is None. # Test with static file handler. with app.send_static_file("index.html") ...
  * `get` **(Parameter Forwarders)** (Impact: 3.7)
  * `test_streaming_with_context_and_custom_close` **(C Struct Operations)** (Impact: 3.5)
  * `test_async_view` **(Defensive Guards)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 167`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 32`, Duplicated Logic `duplicate_logic: 7`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 66`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 2`, Test Assertions `test: 36`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.36
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` flask, flask.helpers, flask.views, io, os, pytest, werkzeug.exceptions
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/flask/testing.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.257)
- **Top Global Matches:** file_cluster_12: 6.257, file_cluster_5: 7.956, file_cluster_16: 8.588
- **Magnitude:** 208.2 | **LOC:** 299 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **14**; blast radius 13.204; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.1%), Complexity Load (formerly Cognitive Load) (56.6%)
- **Documentation Coverage:** 88.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 37.9)
  * `open` **(Many-Argument Workhorses)** (Impact: 24.2)
  * `session_transaction` **(Many-Argument Workhorses)** (Impact: 10.4)
  * `invoke` **(Many-Argument Workhorses)** (Impact: 7.9)
  * `_copy_environ` **(Encapsulated Accessors)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 94
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 38`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 9`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.204
  * `Betweenness (structural):` 0.00176 | `Closeness (structural):` 0.249203
  * `Imports (Out-Degree: 3):` .app, .cli, .sessions, __future__, _typeshed.wsgi, click.testing, contextlib, copy...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/flask/json/tag.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.723)
- **Top Global Matches:** file_cluster_12: 6.723, file_cluster_15: 7.719, file_cluster_0: 8.247
- **Magnitude:** 207.88 | **LOC:** 328 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 13.173; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (76.8%), Debt Markers (formerly Tech Debt) (67.8%)
- **Documentation Coverage:** 74.2424% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `register` **(Many-Argument Workhorses)** (Impact: 15.0)
  * `_untag_scan` **(Stateful Encapsulated Methods)** (Impact: 9.2)
  * `untag` **(Generic / Templated Code)** (Impact: 5.7)
    * *Intent:* """Convert a tagged representation back to the original type."""
  * `check` **(Defensive Guards)** (Impact: 5.5)
  * `tag` **(Compute Cores)** (Impact: 5.5)
    * *Intent:* """Convert a value to a tagged representation if necessary."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 63
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 31`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 41`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.173
  * `Betweenness (structural):` 0.001281 | `Closeness (structural):` 0.179049
  * `Imports (Out-Degree: 1):` ..json, __future__, base64, datetime, markupsafe, typing, uuid, werkzeug.http
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/flask/config.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.341)
- **Top Global Matches:** file_cluster_5: 6.341, file_cluster_12: 8.187, file_cluster_7: 9.197
- **Magnitude:** 200.42 | **LOC:** 368 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **9**; blast radius 11.976; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.5%), Connectivity (formerly Api Exposure) (51.3%)
- **Documentation Coverage:** 76.9231% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_namespace` **(Many-Argument Workhorses)** (Impact: 15.5)
  * `from_prefixed_env` **(Many-Argument Workhorses)** (Impact: 15.0)
  * `from_file` **(Many-Argument Workhorses)** (Impact: 12.1)
  * `from_mapping` **(Generic / Templated Code)** (Impact: 8.9)
  * `from_object` **(Many-Argument Workhorses)** (Impact: 8.8)
    * *Intent:* """Updates the values from the given object. An object can be of one of the following two types: - a...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 28 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 35`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 11`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.976
  * `Betweenness (structural):` 0.000346 | `Closeness (structural):` 0.253653
  * `Imports (Out-Degree: 1):` .sansio.app, __future__, errno, json, os, types, typing, typing_extensions...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/flask/ctx.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.663)
- **Top Global Matches:** file_cluster_12: 6.663, file_cluster_5: 7.554, file_cluster_15: 9.48
- **Magnitude:** 196.14 | **LOC:** 541 | **CtrlFlow:** 12.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **17**; blast radius 34.574; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (78.9%), Guard Balance (formerly Safety Score) (62.8%)
- **Documentation Coverage:** 47.619% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pop` **(Many-Argument Workhorses)** (Impact: 15.1)
    * *Intent:* """Pop this context so that it is no longer the active context. Then call teardown functions and sig...
  * `push` **(Stateful Encapsulated Methods)** (Impact: 7.1)
    * *Intent:* """Push this context so that it is the active context. If this is a request context, calls :meth:`ma...
  * `pop` **(Compute Cores)** (Impact: 6.7)
    * *Intent:* """Get and remove an attribute by name. Like :meth:`dict.pop`. :param name: Name of attribute to pop...
  * `_get_session` **(Encapsulated Accessors)** (Impact: 6.3)
    * *Intent:* """Open the session if it is not already open for this request context."""
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 6.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 65
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 104`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 31`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 23`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 34.574
  * `Betweenness (structural):` 0.00212 | `Closeness (structural):` 0.27852
  * `Imports (Out-Degree: 7):` .app, .globals, .helpers, .sessions, .signals, .typing, .wrappers, __future__...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `tests/test_json.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.246)
- **Top Global Matches:** file_cluster_13: 7.246, file_cluster_15: 7.516, file_cluster_12: 8.087
- **Magnitude:** 194.96 | **LOC:** 347 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 2.36; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (45.6%), Complexity Load (formerly Cognitive Load) (16.0%), Connectivity (formerly Api Exposure) (12.5%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_json_customization` **(Defensive Guards)** (Impact: 8.7)
  * `test_json_key_sorting` **(Defensive Guards)** (Impact: 6.9)
  * `object_hook` **(Compute Cores)** (Impact: 5.4)
  * `test_jsonify_arrays` **(Defensive Guards)** (Impact: 4.8)
    * *Intent:* """Test jsonify of lists and args unpacking."""
  * `test_jsonify_dicts` **(Defensive Guards)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 44`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* Public / Exported Surface `api: 48`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 4`, Test Assertions `test: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.36
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` codecs, datetime, decimal, flask, flask.json.provider, io, pytest, uuid...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/javascript/js_example/templates/base.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.252)
- **Top Global Matches:** file_cluster_7: 7.252, file_cluster_12: 7.746, file_cluster_13: 9.511
- **Magnitude:** 192.62 | **LOC:** 34 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 2.36; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.0%), Connectivity (formerly Api Exposure) (8.2%), Complexity Load (formerly Cognitive Load) (6.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 4`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.36
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` normalize.css, sakura.css
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_views.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.46)
- **Top Global Matches:** file_cluster_15: 6.46, file_cluster_11: 7.666, file_cluster_13: 8.14
- **Magnitude:** 178.24 | **LOC:** 273 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 2.36; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (39.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (22.8%), Connectivity (formerly Api Exposure) (14.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_view_decorators` **(Defensive Guards)** (Impact: 2.7)
  * `test_view_provide_automatic_options_attr_enable` **(Defensive Guards)** (Impact: 2.6)
  * `test_multiple_inheritance` **(Defensive Guards)** (Impact: 2.6)
  * `test_remove_method_from_parent` **(Defensive Guards)** (Impact: 2.6)
  * `test_view_inheritance` **(Parameter Forwarders)** (Impact: 2.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* State Mutation `state_mutation: 29`, Duplicated Logic `duplicate_logic: 17`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 65`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 3`, Test Assertions `test: 17`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.36
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` flask.testing, flask.views, pytest, werkzeug.http
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_user_error_handler.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.983)
- **Top Global Matches:** file_cluster_13: 6.983, file_cluster_15: 8.51, file_cluster_11: 9.029
- **Magnitude:** 166.56 | **LOC:** 296 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 2.36; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (25.6%), Connectivity (formerly Api Exposure) (15.0%), Complexity Load (formerly Cognitive Load) (4.4%)
- **Documentation Coverage:** 93.2584% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_error_handler_no_match` **(Defensive Guards)** (Impact: 5.9)
  * `report_error` **(Parameter Forwarders)** (Impact: 3.8)
  * `test_default_error_handler` **(Annotated & Test Methods)** (Impact: 3.6)
  * `test_error_handler_subclass` **(Annotated & Test Methods)** (Impact: 3.3)
  * `handle_500` **(Defensive Guards)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 10`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* Public / Exported Surface `api: 71`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 58`, Documentation Blocks `doc: 4`, Test Assertions `test: 14`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.36
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` flask, pytest, werkzeug.exceptions
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test_reqctx.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.475)
- **Top Global Matches:** file_cluster_12: 7.475, file_cluster_7: 8.082, file_cluster_5: 9.121
- **Magnitude:** 165.32 | **LOC:** 306 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 2.36; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (45.0%), Guard Balance (formerly Safety Score) (43.2%), Complexity Load (formerly Cognitive Load) (19.5%), Connectivity (formerly Api Exposure) (13.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_session_dynamic_cookie_name` **(Annotated & Test Methods)** (Impact: 5.5)
    * *Intent:* # This session interface will use a cookie with a different name if the # requested url ends with th...
  * `get_cookie_name` **(Compute Cores)** (Impact: 5.4)
  * `test_proper_test_request_context` **(Annotated & Test Methods)** (Impact: 3.5)
  * `test_greenlet_context_copying` **(Defensive Guards)** (Impact: 3.4)
  * `test_greenlet_context_copying_api` **(Defensive Guards)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 130`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 45`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 50`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 47`, Test Assertions `test: 16`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.36
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` flask, flask.globals, flask.sessions, flask.testing, greenlet, pytest, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/flask/sessions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.567)
- **Top Global Matches:** file_cluster_5: 6.567, file_cluster_7: 7.449, file_cluster_12: 7.492
- **Magnitude:** 157.56 | **LOC:** 386 | **CtrlFlow:** 8.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **11**; blast radius 31.088; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.6%), Connectivity (formerly Api Exposure) (70.3%)
- **Documentation Coverage:** 35.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `save_session` **(Many-Argument Workhorses)** (Impact: 13.6)
  * `should_set_cookie` **(Parameter Forwarders)** (Impact: 6.8)
    * *Intent:* """Used by session backends to determine if a ``Set-Cookie`` header should be set for this session c...
  * `open_session` **(Defensive Guards)** (Impact: 6.7)
  * `get_signing_serializer` **(Generic / Templated Code)** (Impact: 6.1)
  * `get_expiration_time` **(Parameter Forwarders)** (Impact: 4.5)
    * *Intent:* """A helper method that returns an expiration date for the session or ``None`` if the session is lin...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 31`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 21`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 31.088
  * `Betweenness (structural):` 0.004331 | `Closeness (structural):` 0.250668
  * `Imports (Out-Degree: 3):` .app, .json.tag, .wrappers, __future__, collections.abc, datetime, hashlib, itsdangerous...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/flask/debughelpers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.185)
- **Top Global Matches:** file_cluster_12: 7.185, file_cluster_15: 7.395, file_cluster_16: 7.936
- **Magnitude:** 157.38 | **LOC:** 180 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **9**; blast radius 25.708; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.5%), Connectivity (formerly Api Exposure) (49.7%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `explain_template_loading_attempts` **(Many-Argument Workhorses)** (Impact: 32.8)
  * `_dump_loader_info` **(Stateful Encapsulated Methods)** (Impact: 12.1)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 6.8)
  * `__init__` **(Defensive Guards)** (Impact: 4.6)
  * `attach_enctype_error_multidict` **(Defensive Guards)** (Impact: 4.0)
    * *Intent:* """Patch ``request.files.__getitem__`` to raise a descriptive error about ``enctype=multipart/form-d...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 35`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 25.708
  * `Betweenness (structural):` 0.001885 | `Closeness (structural):` 0.252152
  * `Imports (Out-Degree: 5):` .blueprints, .globals, .sansio.app, .sansio.scaffold, .wrappers, __future__, jinja2.loaders, typing...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `tests/test_appctx.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.678)
- **Top Global Matches:** file_cluster_7: 8.678, file_cluster_12: 8.949, file_cluster_5: 9.815
- **Magnitude:** 149.22 | **LOC:** 266 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 2.36; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (42.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (24.8%), Complexity Load (formerly Cognitive Load) (19.5%), Connectivity (formerly Api Exposure) (13.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_robust_teardown` **(Defensive Guards)** (Impact: 7.7)
  * `test_context_refcounts` **(Defensive Guards)** (Impact: 2.9)
  * `test_app_tearing_down_with_handled_exception_by_app_handler` **(Annotated & Test Methods)** (Impact: 2.8)
  * `test_app_tearing_down_with_unhandled_exception` **(Defensive Guards)** (Impact: 2.8)
  * `test_app_ctx_globals_methods` **(Defensive Guards)** (Impact: 2.8)
    * *Intent:* # get assert flask.g.get("foo") is None assert flask.g.get("foo", "bar") == "bar" # __contains__ ass...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 113`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 39`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Test Assertions `test: 22`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.36
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` flask, flask.globals, flask.testing, pytest, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `tests/test_cli.py` (PYTHON) | Magnitude: 321.54 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 415), Structural Keywords (return/def/void/export) (structural_boundaries: 248), Variable Declarations (core_var_decl: 105), snake_case Names (design_snake_case: 105)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/conftest.py` (PYTHON) | Magnitude: 64.94 | Delta: **0.157** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Calls & Signatures With Arguments (args: 14), State Mutation (state_mutation: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `examples/tutorial/tests/test_factory.py` (PYTHON) | Magnitude: 5.94 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 4), Defensive Checks (assert/try/guards) (safety: 3), Calls & Signatures With Arguments (args: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `src/flask/blueprints.py` (PYTHON) | Magnitude: 41.46 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Variable Declarations (core_var_decl: 14), Imports & Includes (import: 11)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `tests/test_basic.py` -> **David Lord** (100.0% isolated ownership) | Magnitude: 1220.28
- `src/flask/app.py` -> **David Lord** (100.0% isolated ownership) | Magnitude: 753.28
- `tests/test_blueprints.py` -> **David Lord** (100.0% isolated ownership) | Magnitude: 646.68
- `src/flask/sansio/app.py` -> **David Lord** (100.0% isolated ownership) | Magnitude: 360.54
- `tests/test_cli.py` -> **David Lord** (100.0% isolated ownership) | Magnitude: 321.54

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/flask/app.py` -> **Severity: 2.951** (Bridge: 0.0295 * Flux: 99.9999%)
- `src/flask/sansio/app.py` -> **Severity: 1.566** (Bridge: 0.0157 * Flux: 99.9966%)
- `src/flask/templating.py` -> **Severity: 0.508** (Bridge: 0.0051 * Flux: 100.0%)
- `src/flask/sessions.py` -> **Severity: 0.433** (Bridge: 0.0043 * Flux: 99.999%)
- `src/flask/cli.py` -> **Severity: 0.362** (Bridge: 0.0036 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/flask/app.py` -> **Severity: 25.214** (Embedded: 0.3611 * Error Risk: 69.8178%)
- `src/flask/globals.py` -> **Severity: 24.351** (Embedded: 0.3044 * Error Risk: 80.0%)
- `src/flask/helpers.py` -> **Severity: 20.694** (Embedded: 0.3044 * Error Risk: 67.9862%)
- `src/flask/wrappers.py` -> **Severity: 19.592** (Embedded: 0.2879 * Error Risk: 68.0435%)
- `src/flask/config.py` -> **Severity: 19.415** (Embedded: 0.2537 * Error Risk: 76.5417%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/flask/globals.py` -> **Severity: 7537.9** (Blast Radius: 75.379 * Doc Risk: 100.0%)
- `src/flask/app.py` -> **Severity: 3535.405** (Blast Radius: 63.493 * Doc Risk: 55.6818%)
- `src/flask/helpers.py` -> **Severity: 3371.494** (Blast Radius: 55.804 * Doc Risk: 60.4167%)
- `src/flask/sansio/app.py` -> **Severity: 3060.422** (Blast Radius: 51.578 * Doc Risk: 59.3358%)
- `src/flask/wrappers.py` -> **Severity: 3037.044** (Blast Radius: 72.889 * Doc Risk: 41.6667%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 188 literal sites + 1 sites through wrappers = 189

- `redirect` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `tests/test_helpers.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 3078 call pairs -- scoped 35.0%, unique 0.0%, ambiguous 20.3%, external 44.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 3031 | 35.5% | 0.0% | 20.7% | 43.9% |
| html | 47 | 4.3% | 0.0% | 0.0% | 95.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 72 source files by call graph, 0 headers by include count, 61 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/flask/sansio/scaffold.py` | 31 (+3 possible) | 179 | 22 |
| `src/flask/app.py` | 30 (+17 possible) | 120 | 92 |
| `src/flask/helpers.py` | 18 (+1 possible) | 54 | 65 |
| `src/flask/ctx.py` | 14 (+19 possible) | 34 | 73 |
| `src/flask/templating.py` | 13 | 53 | 56 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| werkzeug | 27 | 51 | 0 |
| pytest | 23 | 23 | 0 |
| click | 7 | 9 | 0 |
| _typeshed | 5 | 5 | 0 |
| jinja2 | 5 | 5 | 0 |
| markupsafe | 4 | 4 | 0 |
| typing_extensions | 3 | 3 | 0 |
| _pytest | 2 | 2 | 0 |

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
