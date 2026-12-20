# ARCHITECTURAL_BRIEF: starlette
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
- **Scope:** 113 analyzed artifact(s), 13447 LOC.
- **Load-bearing artifact:** `starlette-1.0.0/starlette/responses.py` -- 39 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `starlette-1.0.0/starlette/responses.py` -- pulls in 23 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `starlette-1.0.0/tests/middleware/test_base.py` at magnitude 1458.16 (structural weight, not risk).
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
| Total Artifacts | 127 |
| Analyzed Artifacts (Scanned) | 113 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 14 |
| Total LOC | 13447 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 89.0% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.226 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0618 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 12.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.1543 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 6 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 67 | 13161 | 59.3% |
| MARKDOWN | 29 | 0 | 25.7% |
| YAML | 5 | 163 | 4.4% |
| SHELL | 3 | 18 | 2.7% |
| PLAINTEXT | 3 | 0 | 2.7% |
| XML | 2 | 2 | 1.8% |
| HTML | 2 | 37 | 1.8% |
| CSS | 1 | 34 | 0.9% |
| JAVASCRIPT | 1 | 32 | 0.9% |

## 4.1 SOURCE ENCODINGS
All 113 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 41%, Large Core Modules (2) 24%, Large Core Modules (3) 12%, Parameter Forwarders Files 11%, Generic / Templated Code Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 79 | 69.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 32 | 28.3% |
| Static: Minified & Vendor Opaque Mass | 2 | 1.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 14*

**Composition by Extension & Reason:**
- `no_extension`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable)
- `.png`: 3x Excluded (Explicitly Denied Extension: '.png')
- `.cff`: 1x Excluded (Unsupported Extension: '.cff')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')
- `.yml`: 1x Zero-Density Threshold (LOC: 108, Signals: 0)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 40.6 | 42.4 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 87.8 | 50.9 | 52.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 94.4 | 2.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 11.8 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 86.3 | 25.5 | 12.8 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 56.3 | 97.8 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 42.1 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 48.8 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 77.6 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 253 | 43 | 5 | `starlette-1.0.0/tests/test_datastructures.py` |
| cleanup | 365 | 36 | 7 | `starlette-1.0.0/tests/test_websockets.py` |
| guards | 1753 | 56 | 43 | `starlette-1.0.0/tests/test_datastructures.py` |
| danger | 652 | 54 | 14 | `starlette-1.0.0/starlette/datastructures.py` |
| concurrency | 1316 | 51 | 35 | `starlette-1.0.0/tests/middleware/test_base.py` |
| connectivity | 1585 | 70 | 36 | `starlette-1.0.0/tests/middleware/test_base.py` |
| io | 177 | 20 | 2 | `starlette-1.0.0/tests/test_staticfiles.py` |
| crypto | 1 | 1 | 0 | `starlette-1.0.0/starlette/responses.py` |
| ipc | 0 | 0 | 0 | - |
| time | 11 | 3 | 0 | `starlette-1.0.0/tests/test_convertors.py` |
| serialization | 12 | 8 | 0 | `starlette-1.0.0/starlette/middleware/sessions.py` |
| regex | 15 | 5 | 0 | `starlette-1.0.0/starlette/routing.py` |
| events | 561 | 34 | 12 | `starlette-1.0.0/tests/test_websockets.py` |
| tests | 702 | 34 | 19 | `starlette-1.0.0/tests/test_responses.py` |
| docs | 105 | 31 | 3 | `starlette-1.0.0/starlette/datastructures.py` |
| debt | 108 | 20 | 2 | `starlette-1.0.0/tests/middleware/test_base.py` |
| mutation | 6604 | 70 | 239 | `starlette-1.0.0/tests/test_responses.py` |
| dead_code | 484 | 30 | 15 | `starlette-1.0.0/tests/test_responses.py` |
| credential | 0 | 0 | 0 | - |
| threat | 4 | 1 | 0 | `starlette-1.0.0/tests/test_formparsers.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 33 | 8 | 0 | `starlette-1.0.0/starlette/templating.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `starlette-1.0.0/tests/test_staticfiles.py` (Hits: 67)
- `starlette-1.0.0/tests/test_formparsers.py` (Hits: 28)
- `starlette-1.0.0/tests/test_datastructures.py` (Hits: 15)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **responses.py** (`starlette-1.0.0/starlette/responses.py`) — 39 inbound connections
2. **types.py** (`starlette-1.0.0/starlette/types.py`) — 37 inbound connections
3. **requests.py** (`starlette-1.0.0/starlette/requests.py`) — 36 inbound connections
4. **types.py** (`starlette-1.0.0/tests/types.py`) — 25 inbound connections
5. **routing.py** (`starlette-1.0.0/starlette/routing.py`) — 23 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **responses.py** (`starlette-1.0.0/starlette/responses.py`) — 23 outbound dependencies
2. **routing.py** (`starlette-1.0.0/starlette/routing.py`) — 22 outbound dependencies
3. **testclient.py** (`starlette-1.0.0/starlette/testclient.py`) — 22 outbound dependencies
4. **test_applications.py** (`starlette-1.0.0/tests/test_applications.py`) — 22 outbound dependencies
5. **test_testclient.py** (`starlette-1.0.0/tests/test_testclient.py`) — 21 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `handle_request` **(Many-Argument Workhorses)** (@ `starlette-1.0.0/starlette/testclient.py`) -> Impact: **55.9** | LOC: 149
- `__init__` **(Many-Argument Workhorses)** (@ `starlette-1.0.0/starlette/middleware/cors.py`) -> Impact: **46.2** | LOC: 61
- `set_cookie` **(Many-Argument Workhorses)** (@ `starlette-1.0.0/starlette/responses.py`) -> Impact: **43.8** | LOC: 44
- `requires` **(Defensive Guards)** (@ `starlette-1.0.0/starlette/authentication.py`) -> Impact: **39.4** | LOC: 67
- `__init__` **(Many-Argument Workhorses)** (@ `starlette-1.0.0/starlette/routing.py`) -> Impact: **38.8** | LOC: 40
- `__call__` **(Many-Argument Workhorses)** (@ `starlette-1.0.0/starlette/middleware/base.py`) -> Impact: **36.2** | LOC: 98
- `app` **(Many-Argument Workhorses)** (@ `starlette-1.0.0/starlette/routing.py`) -> Impact: **36.0** | LOC: 49
- `__call__` **(Many-Argument Workhorses)** (@ `starlette-1.0.0/starlette/responses.py`) -> Impact: **35.7** | LOC: 43
- `get_endpoints` **(Defensive Guards)** (@ `starlette-1.0.0/starlette/schemas.py`) -> Impact: **31.8** | LOC: 48
  * *Intent:* """ Given the routes, yields the following information: - path eg: /users/ - http_method one of 'get', 'post', 'put', 'patch', 'delete', 'options' - f...
- `send_with_compression` **(Compute Cores)** (@ `starlette-1.0.0/starlette/middleware/gzip.py`) -> Impact: **30.7** | LOC: 60

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `starlette-1.0.0/tests` | 23 | 6681.52 | 19.31% | 0.0% |
| `starlette-1.0.0/starlette` | 23 | 5877.5 | 70.74% | 8.62% |
| `starlette-1.0.0/tests/middleware` | 10 | 2206.12 | 11.47% | 0.0% |
| `starlette-1.0.0/starlette/middleware` | 11 | 1622.52 | 89.77% | 1.41% |
| `starlette-1.0.0/docs` | 24 | 109.9 | 0.0% | 0.0% |
| `starlette-1.0.0/docs/overrides` | 1 | 42.44 | 5.52% | 0.0% |
| `starlette-1.0.0/docs/js` | 1 | 35.54 | 90.03% | 0.0% |
| `starlette-1.0.0/.github` | 3 | 26.88 | 0.0% | 0.0% |
| `starlette-1.0.0/.github/ISSUE_TEMPLATE` | 2 | 16.2 | 0.0% | 0.0% |
| `starlette-1.0.0/docs/overrides/partials` | 1 | 15.3 | 5.13% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `starlette-1.0.0/starlette/endpoints.py` -> **94.3702%** Exposure
- `starlette-1.0.0/starlette/websockets.py` -> **64.6934%** Exposure
- `starlette-1.0.0/starlette/routing.py` -> **23.9411%** Exposure
- `starlette-1.0.0/starlette/middleware/exceptions.py` -> **15.531%** Exposure
- `starlette-1.0.0/starlette/testclient.py` -> **15.1719%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `starlette-1.0.0/starlette/_exception_handler.py` -> **100.0%** Exposure
- `starlette-1.0.0/starlette/applications.py` -> **100.0%** Exposure
- `starlette-1.0.0/starlette/datastructures.py` -> **100.0%** Exposure
- `starlette-1.0.0/starlette/endpoints.py` -> **100.0%** Exposure
- `starlette-1.0.0/starlette/formparsers.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `starlette-1.0.0/tests/test_responses.py` -> **63** Orphaned Functions | **6** Duplicates
- `starlette-1.0.0/tests/middleware/test_base.py` -> **30** Orphaned Functions | **33** Duplicates
- `starlette-1.0.0/tests/test_routing.py` -> **46** Orphaned Functions | **5** Duplicates
- `starlette-1.0.0/tests/test_websockets.py` -> **40** Orphaned Functions | **0** Duplicates
- `starlette-1.0.0/tests/test_requests.py` -> **33** Orphaned Functions | **5** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `9` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `668` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `starlette-1.0.0/tests/middleware/test_base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.776)
- **Top Global Matches:** file_cluster_12: 6.776, file_cluster_5: 8.748, file_cluster_15: 9.205
- **Magnitude:** 1458.16 | **LOC:** 1305 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 3.219; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (50.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (48.0%)
- **Documentation Coverage:** 97.6654% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `downstream_app` **(Many-Argument Workhorses)** (Impact: 10.2)
  * `test_app_receives_http_disconnect_while_sending_if_discarded` **(Compute Cores)** (Impact: 9.4)
  * `dispatch` **(Defensive Guards)** (Impact: 8.8)
  * `test_multiple_middlewares_stacked_client_disconnected` **(I/O & Config Routines)** (Impact: 8.2)
    * *Intent:* """ Tests for: - https://github.com/Kludex/starlette/issues/2516 - https://github.com/Kludex/starlet...
  * `test_poll_for_disconnect_repeated` **(Annotated & Test Methods)** (Impact: 8.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 100 instances
* *Amplified Cascading Flux:* 31 instances
* *Async & Concurrency (weighted view):* 699
* *State Mutation (weighted view):* 209
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 462`, Calls & Signatures With Arguments `args: 131`, Function Declarations `func_start: 131`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 147`, Duplicated Logic `duplicate_logic: 33`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 150`, Async & Concurrency `concurrency: 199`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 92`, Documentation Blocks `doc: 4`, Test Assertions `test: 53`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.219
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` __future__, anyio, anyio.abc, collections.abc, contextlib, contextvars, pathlib, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `starlette-1.0.0/tests/test_websockets.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.562)
- **Top Global Matches:** file_cluster_12: 8.562, file_cluster_15: 9.066, file_cluster_11: 9.839
- **Magnitude:** 1187.84 | **LOC:** 654 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 3.219; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.0%), Guard Balance (formerly Safety Score) (47.6%)
- **Documentation Coverage:** 98.8372% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_websocket_concurrency_pattern` **(Generic / Templated Code)** (Impact: 5.6)
  * `app` **(Parameter Forwarders)** (Impact: 4.2)
  * `app` **(Parameter Forwarders)** (Impact: 4.2)
  * `app` **(Parameter Forwarders)** (Impact: 4.2)
  * `test_websocket_iter_text` **(Defensive Guards)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 122 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 761
* *State Mutation (weighted view):* 130
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 371`, Calls & Signatures With Arguments `args: 86`, Function Declarations `func_start: 86`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 118`, Unreferenced Definitions `unreferenced_by_name: 40`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 86`, Async & Concurrency `concurrency: 151`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 52`, Documentation Blocks `doc: 1`, Test Assertions `test: 66`, Resource Cleanup (close/free/dispose) `cleanup: 86`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.219
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` anyio, anyio.abc, collections.abc, pathlib, pytest, starlette, starlette.responses, starlette.testclient...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `starlette-1.0.0/tests/test_responses.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.101)
- **Top Global Matches:** file_cluster_12: 7.101, file_cluster_5: 8.94, file_cluster_15: 9.178
- **Magnitude:** 1083.58 | **LOC:** 993 | **CtrlFlow:** 4.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 3.219; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (50.0%), Guard Balance (formerly Safety Score) (44.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `app` **(Type Conversions)** (Impact: 8.8)
  * `test_file_response` **(Defensive Guards)** (Impact: 8.8)
  * `test_file_response_insert_ranges` **(Defensive Guards)** (Impact: 7.6)
  * `test_streaming_response` **(Defensive Guards)** (Impact: 7.0)
  * `test_file_response_multi_small_chunk_size` **(Defensive Guards)** (Impact: 6.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 49 instances
* *Amplified Cascading Flux:* 43 instances
* *Async & Concurrency (weighted view):* 322
* *State Mutation (weighted view):* 295
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 376`, Calls & Signatures With Arguments `args: 114`, Function Declarations `func_start: 112`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 209`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 63`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 112`, Async & Concurrency `concurrency: 77`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 167`, Test Assertions `test: 81`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.219
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` __future__, anyio, collections.abc, dataclasses, datetime, http.cookies, pathlib, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `starlette-1.0.0/starlette/routing.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.954)
- **Top Global Matches:** file_cluster_5: 6.954, file_cluster_12: 9.086, file_cluster_7: 9.896
- **Magnitude:** 1058.16 | **LOC:** 748 | **CtrlFlow:** 22.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **22**; blast radius 22.392; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.4%), Guard Balance (formerly Safety Score) (84.2%)
- **Documentation Coverage:** 94.3925% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 38.8)
  * `app` **(Many-Argument Workhorses)** (Impact: 36.0)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 25.7)
  * `url_path_for` **(Defensive Guards)** (Impact: 25.3)
  * `url_path_for` **(Defensive Guards)** (Impact: 23.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 25 instances
* *Amplified Cascading Flux:* 123 instances
* *Async & Concurrency (weighted view):* 171
* *State Mutation (weighted view):* 418
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 94`, Structural Keywords (return/def/void/export) `structural_boundaries: 198`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, State Mutation `state_mutation: 172`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 43`, Async & Concurrency `concurrency: 46`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 22.392
  * `Betweenness (structural):` 0.013575 | `Closeness (structural):` 0.241324
  * `Imports (Out-Degree: 11):` __future__, collections.abc, contextlib, enum, functools, inspect, re, starlette._exception_handler...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `starlette-1.0.0/tests/test_requests.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.553)
- **Top Global Matches:** file_cluster_12: 7.553, file_cluster_5: 9.209, file_cluster_15: 9.899
- **Magnitude:** 904.46 | **LOC:** 672 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 3.219; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (57.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.5%)
- **Documentation Coverage:** 95.2381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `app` **(Compute Cores)** (Impact: 6.5)
  * `test_request_cookies` **(Defensive Guards)** (Impact: 5.1)
  * `app` **(Defensive Guards)** (Impact: 4.5)
  * `app` **(Parameter Forwarders)** (Impact: 4.4)
  * `app` **(Parameter Forwarders)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 78 instances
* *Amplified Cascading Flux:* 18 instances
* *Async & Concurrency (weighted view):* 472
* *State Mutation (weighted view):* 206
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 204`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 170`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 33`
* *Architecture:* Public / Exported Surface `api: 62`, Async & Concurrency `concurrency: 82`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Documentation Blocks `doc: 8`, Test Assertions `test: 45`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.219
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` __future__, anyio, collections.abc, pytest, starlette.applications, starlette.datastructures, starlette.middleware, starlette.requests...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `starlette-1.0.0/starlette/datastructures.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.918)
- **Top Global Matches:** file_cluster_5: 7.918, file_cluster_7: 10.365, file_cluster_14: 11.302
- **Magnitude:** 841.82 | **LOC:** 707 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **7**; blast radius 53.499; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.4%)
- **Documentation Coverage:** 96.2025% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 26.5)
  * `replace` **(Compute Cores)** (Impact: 18.7)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 17.4)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 14.8)
  * `__setitem__` **(Many-Argument Workhorses)** (Impact: 13.1)
    * *Intent:* """ Set the header `key` to `value`, removing any duplicate entries. Retains insertion order. """
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 109 instances
* *Async & Concurrency (weighted view):* 20
* *State Mutation (weighted view):* 359
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 104`, Structural Keywords (return/def/void/export) `structural_boundaries: 223`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 99`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 70`, State Mutation `state_mutation: 141`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 65`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 53.499
  * `Betweenness (structural):` 0.004458 | `Closeness (structural):` 0.261813
  * `Imports (Out-Degree: 2):` __future__, collections.abc, shlex, starlette.concurrency, starlette.types, typing, urllib.parse
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `starlette-1.0.0/starlette/responses.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.72)
- **Top Global Matches:** file_cluster_12: 7.72, file_cluster_5: 8.386, file_cluster_16: 9.824
- **Magnitude:** 841.44 | **LOC:** 569 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **39** in-repo importer(s); it depends on **23**; blast radius 78.39; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_cookie` **(Many-Argument Workhorses)** (Impact: 43.8)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 35.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 26.8)
  * `init_headers` **(Compute Cores)** (Impact: 23.9)
  * `_parse_range_header` **(Stateful Encapsulated Methods)** (Impact: 23.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 34 instances
* *Amplified Cascading Flux:* 80 instances
* *Async & Concurrency (weighted view):* 227
* *State Mutation (weighted view):* 275
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 148`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 115`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 57`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 78.39
  * `Betweenness (structural):` 0.010998 | `Closeness (structural):` 0.351294
  * `Imports (Out-Degree: 6):` __future__, anyio, anyio.to_thread, collections.abc, datetime, email.utils, functools, hashlib...
  * `Imported By (In-Degree: 39):` (Excluded from Brief to save tokens)

### `starlette-1.0.0/tests/test_routing.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.395)
- **Top Global Matches:** file_cluster_15: 7.395, file_cluster_11: 7.793, file_cluster_13: 8.247
- **Magnitude:** 690.2 | **LOC:** 1183 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 3.219; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (46.3%), Guard Balance (formerly Safety Score) (39.7%)
- **Documentation Coverage:** 98.0583% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_mounted_middleware_does_not_catch_exception` **(Defensive Guards)** (Impact: 5.5)
  * `__call__` **(Parameter Forwarders)** (Impact: 4.9)
  * `__call__` **(Parameter Forwarders)** (Impact: 4.8)
  * `__call__` **(Parameter Forwarders)** (Impact: 4.8)
  * `test_websocket_route_middleware` **(Defensive Guards)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 25 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 191
* *State Mutation (weighted view):* 168
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 393`, Calls & Signatures With Arguments `args: 104`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 156`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 46`
* *Architecture:* Public / Exported Surface `api: 100`, Async & Concurrency `concurrency: 66`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 144`, Documentation Blocks `doc: 3`, Test Assertions `test: 73`, Resource Cleanup (close/free/dispose) `cleanup: 38`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.219
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` __future__, collections.abc, contextlib, functools, json, pytest, starlette.applications, starlette.exceptions...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `starlette-1.0.0/tests/test_formparsers.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.858)
- **Top Global Matches:** file_cluster_12: 6.858, file_cluster_7: 7.588, file_cluster_5: 8.127
- **Magnitude:** 630.58 | **LOC:** 804 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 3.219; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (63.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.6%)
- **Documentation Coverage:** 97.4684% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `multi_items_app` **(Defensive Guards)** (Impact: 11.1)
  * `make_app_max_parts` **(Defensive Guards)** (Impact: 9.1)
  * `app` **(Defensive Guards)** (Impact: 8.9)
  * `app_with_headers` **(Type Conversions)** (Impact: 8.9)
  * `app` **(Defensive Guards)** (Impact: 8.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 30 instances
* *Amplified Cascading Flux:* 56 instances
* *Async & Concurrency (weighted view):* 182
* *State Mutation (weighted view):* 245
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 188`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 133`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* File & Network I/O `io: 28`, Public / Exported Surface `api: 41`, Async & Concurrency `concurrency: 32`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 50`, Documentation Blocks `doc: 3`, Test Assertions `test: 54`, Resource Cleanup (close/free/dispose) `cleanup: 31`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.219
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` __future__, collections.abc, contextlib, io, os, pathlib, pytest, starlette.applications...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `starlette-1.0.0/starlette/testclient.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.309)
- **Top Global Matches:** file_cluster_5: 7.309, file_cluster_12: 9.112, file_cluster_7: 9.641
- **Magnitude:** 605.64 | **LOC:** 740 | **CtrlFlow:** 8.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **22**; blast radius 13.252; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.2%), Guard Balance (formerly Safety Score) (72.6%)
- **Documentation Coverage:** 98.6301% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_request` **(Many-Argument Workhorses)** (Impact: 55.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 19.3)
  * `send` **(Defensive Guards)** (Impact: 10.9)
  * `request` **(Many-Argument Workhorses)** (Impact: 9.7)
  * `_raise_on_close` **(Stateful Encapsulated Methods)** (Impact: 9.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 54 instances
* *Async & Concurrency (weighted view):* 118
* *State Mutation (weighted view):* 213
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 147`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 50`, State Mutation `state_mutation: 105`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 32`, Async & Concurrency `concurrency: 23`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 3`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.252
  * `Betweenness (structural):` 0.00142 | `Closeness (structural):` 0.14591
  * `Imports (Out-Degree: 3):` __future__, anyio, anyio.abc, anyio.from_thread, anyio.streams.stapled, collections.abc, concurrent.futures, contextlib...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `starlette-1.0.0/tests/test_testclient.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.257)
- **Top Global Matches:** file_cluster_12: 7.257, file_cluster_15: 9.438, file_cluster_5: 9.441
- **Magnitude:** 395.38 | **LOC:** 431 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 3.219; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.4%), Complexity Load (formerly Cognitive Load) (43.2%)
- **Documentation Coverage:** 91.4894% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `app` **(Compute Cores)** (Impact: 6.3)
  * `test_use_testclient_as_contextmanager` **(Defensive Guards)** (Impact: 5.5)
    * *Intent:* """ This test asserts a number of properties that are important for an app level task_group """
  * `test_forward_follow_redirects` **(Defensive Guards)** (Impact: 4.8)
  * `current_task` **(Interface Declarations)** (Impact: 4.7)
    * *Intent:* # anyio's TaskInfo comparisons are invalid after their associated native # task object is GC'd https...
  * `test_domain_restricted_cookies` **(Parameter Forwarders)** (Impact: 3.2)
    * *Intent:* """ Test that test client discards domain restricted cookies which do not match the base_url of the ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 22 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 146
* *State Mutation (weighted view):* 89
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 171`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 79`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 47`, Async & Concurrency `concurrency: 36`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Documentation Blocks `doc: 4`, Test Assertions `test: 28`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.219
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` __future__, anyio, anyio.lowlevel, asyncio, collections.abc, contextlib, itertools, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `starlette-1.0.0/starlette/requests.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.332)
- **Top Global Matches:** file_cluster_5: 6.332, file_cluster_12: 8.783, file_cluster_7: 9.321
- **Magnitude:** 337.54 | **LOC:** 338 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **36** in-repo importer(s); it depends on **18**; blast radius 89.148; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (89.0%), Guard Balance (formerly Safety Score) (73.0%)
- **Documentation Coverage:** 96.6102% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_form` **(Stateful Encapsulated Methods)** (Impact: 15.1)
  * `stream` **(Stateful Encapsulated Methods)** (Impact: 12.3)
  * `cookie_parser` **(Compute Cores)** (Impact: 9.7)
    * *Intent:* """ This function parses a ``Cookie`` HTTP header into a dict of key/value pairs. It attempts to mim...
  * `send_push_promise` **(Generic / Templated Code)** (Impact: 7.3)
  * `url_for` **(Compute Cores)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 38 instances
* *Async & Concurrency (weighted view):* 57
* *State Mutation (weighted view):* 126
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 50`
* *Architecture:* Public / Exported Surface `api: 31`, Async & Concurrency `concurrency: 17`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 89.148
  * `Betweenness (structural):` 0.032602 | `Closeness (structural):` 0.338442
  * `Imports (Out-Degree: 8):` __future__, anyio, collections.abc, http, json, multipart.multipart, python_multipart.multipart, starlette._utils...
  * `Imported By (In-Degree: 36):` (Excluded from Brief to save tokens)

### `starlette-1.0.0/tests/test_applications.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.585)
- **Top Global Matches:** file_cluster_12: 7.585, file_cluster_0: 8.73, file_cluster_15: 8.816
- **Magnitude:** 328.52 | **LOC:** 564 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **22**; blast radius 3.219; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.7%), Connectivity (formerly Api Exposure) (12.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_middleware_stack_init` **(Defensive Guards)** (Impact: 3.4)
  * `test_app_mount` **(Defensive Guards)** (Impact: 2.7)
  * `test_middleware_factory` **(Encapsulated Accessors)** (Impact: 2.5)
  * `test_app_async_cm_lifespan` **(Defensive Guards)** (Impact: 2.4)
  * `test_app_async_gen_lifespan` **(Defensive Guards)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Async & Concurrency (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 241`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 73`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 29`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 64`, Async & Concurrency `concurrency: 36`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 67`, Test Assertions `test: 33`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.219
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` __future__, anyio.from_thread, collections.abc, contextlib, os, pathlib, pytest, starlette...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `starlette-1.0.0/tests/test_staticfiles.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.767)
- **Top Global Matches:** file_cluster_15: 7.767, file_cluster_12: 8.009, file_cluster_11: 8.617
- **Magnitude:** 327.32 | **LOC:** 631 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 3.219; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (48.9%), Guard Balance (formerly Safety Score) (43.0%), Connectivity (formerly Api Exposure) (11.2%)
- **Documentation Coverage:** 97.2603% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_staticfiles_cache_invalidation_for_deleted_file_html_mode` **(Defensive Guards)** (Impact: 3.5)
  * `test_staticfiles_html_normal` **(Defensive Guards)** (Impact: 3.3)
  * `test_staticfiles_unhandled_os_error_returns_500` **(Defensive Guards)** (Impact: 3.0)
  * `test_staticfiles_avoids_path_traversal` **(Defensive Guards)** (Impact: 3.0)
  * `test_staticfiles_html_without_index` **(Defensive Guards)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Async & Concurrency (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 241`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 182`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* File & Network I/O `io: 67`, Public / Exported Surface `api: 36`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 106`, Documentation Blocks `doc: 1`, Test Assertions `test: 47`, Resource Cleanup (close/free/dispose) `cleanup: 38`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.219
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` anyio, os, pathlib, pytest, starlette.applications, starlette.exceptions, starlette.middleware, starlette.middleware.base...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `starlette-1.0.0/starlette/middleware/base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.854)
- **Top Global Matches:** file_cluster_5: 7.854, file_cluster_12: 8.327, file_cluster_0: 10.73
- **Magnitude:** 326.94 | **LOC:** 245 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 4.114; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.2%), Guard Balance (formerly Safety Score) (68.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Many-Argument Workhorses)** (Impact: 36.2)
  * `call_next` **(Defensive Guards)** (Impact: 19.4)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 14.7)
  * `wrapped_receive` **(Stateful Encapsulated Methods)** (Impact: 14.3)
    * *Intent:* # wrapped_rcv state 1: disconnected if self._wrapped_rcv_disconnected: # we've already sent a discon...
  * `body_stream` **(Defensive Guards)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 17 instances
* *Amplified Cascading Flux:* 22 instances
* *Async & Concurrency (weighted view):* 116
* *State Mutation (weighted view):* 88
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 44`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 31`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.114
  * `Betweenness (structural):` 7.1e-05 | `Closeness (structural):` 0.026549
  * `Imports (Out-Degree: 4):` __future__, anyio, collections.abc, starlette._utils, starlette.requests, starlette.responses, starlette.types, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `starlette-1.0.0/starlette/websockets.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.11)
- **Top Global Matches:** file_cluster_5: 8.11, file_cluster_12: 8.231, file_cluster_7: 9.27
- **Magnitude:** 310.42 | **LOC:** 197 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **8**; blast radius 52.491; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.6%), Connectivity (formerly Api Exposure) (76.1%)
- **Documentation Coverage:** 88.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(Defensive Guards)** (Impact: 24.5)
    * *Intent:* """ Send ASGI websocket messages, ensuring valid state transitions. """
  * `receive` **(Compute Cores)** (Impact: 11.0)
    * *Intent:* """ Receive ASGI websocket messages, ensuring valid state transitions. """
  * `receive_json` **(Compute Cores)** (Impact: 9.3)
  * `send_json` **(Compute Cores)** (Impact: 8.4)
  * `accept` **(Generic / Templated Code)** (Impact: 6.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 22 instances
* *Async & Concurrency (weighted view):* 105
* *State Mutation (weighted view):* 78
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 34`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 35`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 52.491
  * `Betweenness (structural):` 0.001409 | `Closeness (structural):` 0.272081
  * `Imports (Out-Degree: 3):` __future__, collections.abc, enum, json, starlette.requests, starlette.responses, starlette.types, typing
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `starlette-1.0.0/starlette/middleware/cors.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.645)
- **Top Global Matches:** file_cluster_12: 8.645, file_cluster_5: 9.572, file_cluster_9: 10.001
- **Magnitude:** 293.42 | **LOC:** 180 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 3.61; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.5%), Guard Balance (formerly Safety Score) (82.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 46.2)
  * `preflight_response` **(Compute Cores)** (Impact: 28.2)
  * `send` **(Many-Argument Workhorses)** (Impact: 14.4)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 12.1)
  * `is_allowed_origin` **(Compute Cores)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 37 instances
* *Async & Concurrency (weighted view):* 45
* *State Mutation (weighted view):* 125
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 51`
* *Architecture:* Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.61
  * `Betweenness (structural):` 2.9e-05 | `Closeness (structural):` 0.00885
  * `Imports (Out-Degree: 3):` __future__, collections.abc, functools, re, starlette.datastructures, starlette.responses, starlette.types
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `starlette-1.0.0/starlette/formparsers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.817)
- **Top Global Matches:** file_cluster_12: 6.817, file_cluster_5: 6.854, file_cluster_7: 9.059
- **Magnitude:** 262.9 | **LOC:** 277 | **CtrlFlow:** 11.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 13.034; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.8%), Complexity Load (formerly Cognitive Load) (88.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Compute Cores)** (Impact: 14.7)
    * *Intent:* # Callbacks dictionary. callbacks: QuerystringCallbacks = { "on_field_start": self.on_field_start, "...
  * `parse` **(Defensive Guards)** (Impact: 11.0)
    * *Intent:* # Parse the Content-Type header to get the multipart boundary. _, params = parse_options_header(self...
  * `on_part_data` **(Type Conversions)** (Impact: 9.3)
  * `on_headers_finished` **(Defensive Guards)** (Impact: 8.3)
  * `on_part_end` **(Compute Cores)** (Impact: 4.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 30 instances
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 134
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 74`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.034
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.207106
  * `Imports (Out-Degree: 1):` __future__, collections.abc, dataclasses, enum, multipart, multipart.multipart, python_multipart, python_multipart.multipart...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `starlette-1.0.0/starlette/staticfiles.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.075)
- **Top Global Matches:** file_cluster_12: 7.075, file_cluster_15: 9.049, file_cluster_5: 9.09
- **Magnitude:** 260.06 | **LOC:** 221 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **14**; blast radius 3.718; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.4%)
- **Documentation Coverage:** 42.1053% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_response` **(Defensive Guards)** (Impact: 30.2)
    * *Intent:* """ Returns an HTTP response, given the incoming path, method and request headers. """
  * `get_directories` **(Defensive Guards)** (Impact: 13.4)
  * `is_not_modified` **(Defensive Guards)** (Impact: 12.9)
    * *Intent:* """ Given the request and response headers, return `True` if an HTTP "Not Modified" response could b...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 11.4)
  * `lookup_path` **(Defensive Guards)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 29 instances
* *Async & Concurrency (weighted view):* 50
* *State Mutation (weighted view):* 95
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 37`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.718
  * `Betweenness (structural):` 6.9e-05 | `Closeness (structural):` 0.017699
  * `Imports (Out-Degree: 5):` __future__, anyio, anyio.to_thread, email.utils, errno, importlib.util, os, starlette._utils...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `starlette-1.0.0/tests/test_datastructures.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.357)
- **Top Global Matches:** file_cluster_12: 8.357, file_cluster_13: 8.806, file_cluster_15: 9.451
- **Magnitude:** 244.48 | **LOC:** 486 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 3.219; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (14.0%), Connectivity (formerly Api Exposure) (10.3%)
- **Documentation Coverage:** 86.9565% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multidict` **(Defensive Guards)** (Impact: 5.4)
  * `test_url` **(Defensive Guards)** (Impact: 3.2)
  * `test_url_from_scope` **(Defensive Guards)** (Impact: 3.1)
  * `test_uploadfile_rolling` **(Defensive Guards)** (Impact: 2.5)
    * *Intent:* """Test that we can r/w to a SpooledTemporaryFile managed by UploadFile before and after it rolls to...
  * `test_queryparams` **(Defensive Guards)** (Impact: 2.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Async & Concurrency (weighted view):* 80
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 275`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 89`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 25`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 224`, Documentation Blocks `doc: 3`, Test Assertions `test: 32`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.219
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` io, pytest, starlette.datastructures, tempfile, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `starlette-1.0.0/starlette/middleware/gzip.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.525)
- **Top Global Matches:** file_cluster_4: 7.525, file_cluster_6: 10.683, file_cluster_15: 12.136
- **Magnitude:** 243.86 | **LOC:** 146 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 3.561; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 88.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send_with_compression` **(Compute Cores)** (Impact: 30.7)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 9.6)
  * `apply_compression` **(Parameter Forwarders)** (Impact: 4.5)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.5)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 90
* *State Mutation (weighted view):* 84
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 38`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 20`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.561
  * `Betweenness (structural):` 1.6e-05 | `Closeness (structural):` 0.00885
  * `Imports (Out-Degree: 2):` gzip, io, starlette.datastructures, starlette.types, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `starlette-1.0.0/tests/middleware/test_cors.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.188)
- **Top Global Matches:** file_cluster_15: 6.188, file_cluster_11: 7.821, file_cluster_2: 8.1
- **Magnitude:** 221.36 | **LOC:** 568 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 3.219; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (35.1%), Complexity Load (formerly Cognitive Load) (24.3%), Connectivity (formerly Api Exposure) (11.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_cors_allow_all_methods` **(Defensive Guards)** (Impact: 5.6)
  * `test_cors_allow_origin_regex` **(Defensive Guards)** (Impact: 4.9)
  * `test_cors_allow_all` **(Defensive Guards)** (Impact: 4.4)
  * `test_cors_allow_all_except_credentials` **(Defensive Guards)** (Impact: 3.9)
  * `test_cors_preflight_allow_all_methods` **(Defensive Guards)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 103
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 171`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 91`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 14`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 110`, Test Assertions `test: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.219
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` starlette.applications, starlette.middleware, starlette.middleware.cors, starlette.requests, starlette.responses, starlette.routing, tests.types
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `starlette-1.0.0/starlette/endpoints.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.111)
- **Top Global Matches:** file_cluster_5: 8.111, file_cluster_12: 9.834, file_cluster_7: 10.01
- **Magnitude:** 195.48 | **LOC:** 124 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **12**; blast radius 4.421; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (94.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 70.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decode` **(Defensive Guards)** (Impact: 19.4)
  * `dispatch` **(Defensive Guards)** (Impact: 8.1)
  * `dispatch` **(Defensive Guards)** (Impact: 7.6)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 7.2)
  * `method_not_allowed` **(Parameter Forwarders)** (Impact: 3.9)
    * *Intent:* # If we're running inside a starlette application then raise an # exception, so that the configurabl...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 16 instances
* *Async & Concurrency (weighted view):* 74
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 21`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 19`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.421
  * `Betweenness (structural):` 0.000512 | `Closeness (structural):` 0.035398
  * `Imports (Out-Degree: 8):` __future__, collections.abc, json, starlette, starlette._utils, starlette.concurrency, starlette.exceptions, starlette.requests...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `starlette-1.0.0/starlette/authentication.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 14.031)
- **Top Global Matches:** file_cluster_5: 14.031, file_cluster_4: 14.225, file_cluster_6: 14.456
- **Magnitude:** 186.78 | **LOC:** 143 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 4.235; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (99.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `requires` **(Defensive Guards)** (Impact: 39.4)
  * `decorator` **(Defensive Guards)** (Impact: 26.9)
  * `async_wrapper` **(Defensive Guards)** (Impact: 7.5)
    * *Intent:* # Handle async request/response functions.
  * `sync_wrapper` **(Defensive Guards)** (Impact: 7.5)
    * *Intent:* # Handle sync request/response functions.
  * `websocket_wrapper` **(Defensive Guards)** (Impact: 7.3)
    * *Intent:* # Handle websocket functions. (Always async)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 16
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 13`
* *Architecture:* Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.235
  * `Betweenness (structural):` 0.000141 | `Closeness (structural):` 0.017699
  * `Imports (Out-Degree: 5):` __future__, collections.abc, functools, inspect, starlette._utils, starlette.exceptions, starlette.requests, starlette.responses...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `starlette-1.0.0/starlette/middleware/wsgi.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.421)
- **Top Global Matches:** file_cluster_5: 7.421, file_cluster_7: 9.244, file_cluster_12: 9.416
- **Magnitude:** 176.16 | **LOC:** 155 | **CtrlFlow:** 11.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 4.131; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.6%), Guard Balance (formerly Safety Score) (80.3%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_environ` **(Many-Argument Workhorses)** (Impact: 18.1)
    * *Intent:* """ Builds a scope and request body into a WSGI environ object. """
  * `start_response` **(Many-Argument Workhorses)** (Impact: 7.9)
  * `__call__` **(Compute Cores)** (Impact: 6.8)
  * `wsgi` **(Generic / Templated Code)** (Impact: 4.6)
  * `sender` **(Parameter Forwarders)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 25 instances
* *Async & Concurrency (weighted view):* 36
* *State Mutation (weighted view):* 84
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 34`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.131
  * `Betweenness (structural):` 0.000441 | `Closeness (structural):` 0.00885
  * `Imports (Out-Degree: 1):` __future__, anyio, anyio.abc, collections.abc, io, math, starlette.types, sys...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `starlette-1.0.0/starlette/formparsers.py` (PYTHON) | Magnitude: 262.9 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 203), State Mutation (state_mutation: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 63), Variable Declarations (core_var_decl: 47)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `starlette-1.0.0/tests/test_authentication.py` (PYTHON) | Magnitude: 141.28 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 214), Structural Keywords (return/def/void/export) (structural_boundaries: 151), Variable Declarations (core_var_decl: 52), snake_case Names (design_snake_case: 50)
- `starlette-1.0.0/starlette/websockets.py` (PYTHON) | Magnitude: 310.42 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 149), Structural Keywords (return/def/void/export) (structural_boundaries: 66), Async & Concurrency (concurrency: 35), Branches & Conditionals (branch: 34)
- `starlette-1.0.0/starlette/authentication.py` (PYTHON) | Magnitude: 186.78 | Delta: **0.194** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 64), Public / Exported Surface (api: 20), Branches & Conditionals (branch: 19)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `starlette-1.0.0/starlette/requests.py` -> **Severity: 3.26** (Bridge: 0.0326 * Flux: 100.0%)
- `starlette-1.0.0/starlette/types.py` -> **Severity: 1.975** (Bridge: 0.0198 * Flux: 99.9254%)
- `starlette-1.0.0/starlette/routing.py` -> **Severity: 1.357** (Bridge: 0.0136 * Flux: 100.0%)
- `starlette-1.0.0/starlette/responses.py` -> **Severity: 1.1** (Bridge: 0.011 * Flux: 100.0%)
- `starlette-1.0.0/starlette/applications.py` -> **Severity: 1.04** (Bridge: 0.0104 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `starlette-1.0.0/starlette/responses.py` -> **Severity: 26.435** (Embedded: 0.3513 * Error Risk: 75.2508%)
- `starlette-1.0.0/starlette/types.py` -> **Severity: 25.902** (Embedded: 0.37 * Error Risk: 70.0%)
- `starlette-1.0.0/starlette/requests.py` -> **Severity: 24.723** (Embedded: 0.3384 * Error Risk: 73.048%)
- `starlette-1.0.0/starlette/datastructures.py` -> **Severity: 22.984** (Embedded: 0.2618 * Error Risk: 87.7893%)
- `starlette-1.0.0/starlette/_utils.py` -> **Severity: 20.369** (Embedded: 0.2546 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `starlette-1.0.0/starlette/requests.py` -> **Severity: 8612.606** (Blast Radius: 89.148 * Doc Risk: 96.6102%)
- `starlette-1.0.0/starlette/responses.py` -> **Severity: 7839.0** (Blast Radius: 78.39 * Doc Risk: 100.0%)
- `starlette-1.0.0/starlette/datastructures.py` -> **Severity: 5146.738** (Blast Radius: 53.499 * Doc Risk: 96.2025%)
- `starlette-1.0.0/starlette/concurrency.py` -> **Severity: 4854.5** (Blast Radius: 48.545 * Doc Risk: 100.0%)
- `starlette-1.0.0/starlette/websockets.py` -> **Severity: 4649.201** (Blast Radius: 52.491 * Doc Risk: 88.5714%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 164 literal sites + 3 sites through wrappers = 167

- `rcv` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `starlette-1.0.0/tests/middleware/test_base.py`
- `_generate_faulty_stream` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `starlette-1.0.0/tests/middleware/test_base.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 4235 call pairs -- scoped 42.3%, unique 0.0%, ambiguous 23.5%, external 34.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 4220 | 42.3% | 0.0% | 23.6% | 34.1% |
| javascript | 11 | 36.4% | 0.0% | 0.0% | 63.6% |
| shell | 3 | 0.0% | 0.0% | 0.0% | 100.0% |
| html | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 66 source files by call graph, 0 headers by include count, 47 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `starlette-1.0.0/starlette/datastructures.py` | 33 (+1 possible) | 172 | 174 |
| `starlette-1.0.0/starlette/responses.py` | 23 (+2 possible) | 162 | 89 |
| `starlette-1.0.0/starlette/routing.py` | 21 (+2 possible) | 114 | 132 |
| `starlette-1.0.0/starlette/requests.py` | 19 (+5 possible) | 134 | 82 |
| `starlette-1.0.0/starlette/applications.py` | 17 | 100 | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 24 | 24 | 0 |
| anyio | 15 | 24 | 0 |
| typing_extensions | 5 | 5 | 0 |
| python_multipart | 3 | 4 | 0 |
| httpx | 2 | 2 | 0 |
| jinja2 | 2 | 2 | 0 |
| multipart | 2 | 3 | 0 |
| exceptiongroup | 1 | 1 | 0 |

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
