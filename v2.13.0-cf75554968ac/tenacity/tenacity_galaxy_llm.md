# ARCHITECTURAL_BRIEF: tenacity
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
- **Scope:** 74 analyzed artifact(s), 3527 LOC.
- **Load-bearing artifact:** `tenacity-9.1.4/tenacity/__init__.py` -- 14 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `tenacity-9.1.4/tenacity/__init__.py` -- pulls in 23 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `tenacity-9.1.4/tests/test_tenacity.py` at magnitude 984.44 (structural weight, not risk).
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
| Total Artifacts | 89 |
| Analyzed Artifacts (Scanned) | 74 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 15 |
| Total LOC | 3527 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 83.1% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.1528 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.6315 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 13.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.7586 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| YAML | 49 | 273 | 66.2% |
| PYTHON | 21 | 3254 | 28.4% |
| PLAINTEXT | 4 | 0 | 5.4% |

## 4.1 SOURCE ENCODINGS
All 74 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 74%, Large Core Modules (3) 12%, Parameter Forwarders Files 5%, Large Core Modules (2) 4%, Declarative / Non-Code 1%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 70 | 94.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 4 | 5.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 15*

**Composition by Extension & Reason:**
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable)
- `.rst`: 4x Excluded (Unsupported Extension: '.rst')
- `.yml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 10.3 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.1 | 16.9 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 4.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.4 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 67.5 | 10.1 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 9.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 17.1 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 25.3 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 22 | 6 | 0 | `tenacity-9.1.4/tests/test_tenacity.py` |
| cleanup | 40 | 3 | 0 | `tenacity-9.1.4/tests/test_tenacity.py` |
| guards | 253 | 12 | 8 | `tenacity-9.1.4/tests/test_tenacity.py` |
| danger | 235 | 15 | 11 | `tenacity-9.1.4/tenacity/__init__.py` |
| concurrency | 156 | 13 | 3 | `tenacity-9.1.4/tests/test_asyncio.py` |
| connectivity | 375 | 19 | 9 | `tenacity-9.1.4/tests/test_tenacity.py` |
| io | 2 | 2 | 0 | `tenacity-9.1.4/.github/workflows/ci.yaml` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 14 | 2 | 0 | `tenacity-9.1.4/tests/test_tenacity.py` |
| serialization | 2 | 1 | 0 | `tenacity-9.1.4/tests/test_tenacity.py` |
| regex | 3 | 2 | 0 | `tenacity-9.1.4/tenacity/retry.py` |
| events | 4 | 4 | 0 | `tenacity-9.1.4/.github/dependabot.yml` |
| tests | 457 | 6 | 0 | `tenacity-9.1.4/tests/test_tenacity.py` |
| docs | 92 | 15 | 2 | `tenacity-9.1.4/tests/test_tenacity.py` |
| debt | 61 | 6 | 0 | `tenacity-9.1.4/tests/test_tenacity.py` |
| mutation | 1008 | 20 | 20 | `tenacity-9.1.4/tests/test_tenacity.py` |
| dead_code | 34 | 5 | 0 | `tenacity-9.1.4/tests/test_asyncio.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tenacity-9.1.4/.github/workflows/ci.yaml` (Hits: 1)
- `tenacity-9.1.4/.github/workflows/release.yml` (Hits: 1)
- `tenacity-9.1.4/.github/dependabot.yml` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`tenacity-9.1.4/tenacity/__init__.py`) — 14 inbound connections
2. **_utils.py** (`tenacity-9.1.4/tenacity/_utils.py`) — 10 inbound connections
3. **retry.py** (`tenacity-9.1.4/tenacity/retry.py`) — 6 inbound connections
4. **stop.py** (`tenacity-9.1.4/tenacity/stop.py`) — 5 inbound connections
5. **wait.py** (`tenacity-9.1.4/tenacity/wait.py`) — 4 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **__init__.py** (`tenacity-9.1.4/tenacity/__init__.py`) — 23 outbound dependencies
2. **test_tenacity.py** (`tenacity-9.1.4/tests/test_tenacity.py`) — 14 outbound dependencies
3. **__init__.py** (`tenacity-9.1.4/tenacity/asyncio/__init__.py`) — 11 outbound dependencies
4. **test_asyncio.py** (`tenacity-9.1.4/tests/test_asyncio.py`) — 9 outbound dependencies
5. **_utils.py** (`tenacity-9.1.4/tenacity/_utils.py`) — 5 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `retry` **(Defensive Guards)** (@ `tenacity-9.1.4/tenacity/__init__.py`) -> Impact: **22.5** | LOC: 35
  * *Intent:* """Wrap a function with a new `Retrying` object. :param dargs: positional arguments passed to Retrying object :param dkw: keyword arguments passed to ...
- `before_sleep_log` **(Many-Argument Workhorses)** (@ `tenacity-9.1.4/tenacity/before_sleep.py`) -> Impact: **22.3** | LOC: 43
- `__call__` **(Defensive Guards)** (@ `tenacity-9.1.4/tenacity/asyncio/__init__.py`) -> Impact: **19.1** | LOC: 24
- `__call__` **(Defensive Guards)** (@ `tenacity-9.1.4/tenacity/__init__.py`) -> Impact: **14.6** | LOC: 23
- `__call__` **(Defensive Guards)** (@ `tenacity-9.1.4/tenacity/tornadoweb.py`) -> Impact: **14.6** | LOC: 23
- `log_it` **(Compute Cores)** (@ `tenacity-9.1.4/tenacity/before_sleep.py`) -> Impact: **14.4** | LOC: 33
- `wrap` **(Defensive Guards)** (@ `tenacity-9.1.4/tenacity/__init__.py`) -> Impact: **13.8** | LOC: 22
- `__init__` **(Type Conversions)** (@ `tenacity-9.1.4/tenacity/retry.py`) -> Impact: **13.5** | LOC: 30
- `make_retry_state` **(Many-Argument Workhorses)** (@ `tenacity-9.1.4/tests/test_tenacity.py`) -> Impact: **12.7** | LOC: 31
- `test_wait_chain` **(Compute Cores)** (@ `tenacity-9.1.4/tests/test_tenacity.py`) -> Impact: **12.2** | LOC: 17

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Type Conversions**: cast- and conversion-heavy function

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `tenacity-9.1.4/tests` | 7 | 1816.14 | 19.52% | 0.0% |
| `tenacity-9.1.4/tenacity` | 10 | 972.16 | 37.26% | 20.0% |
| `tenacity-9.1.4/releasenotes/notes` | 45 | 547.76 | 1.39% | 0.41% |
| `tenacity-9.1.4/tenacity/asyncio` | 2 | 330.82 | 75.0% | 49.17% |
| `tenacity-9.1.4` | 2 | 24.16 | 0.0% | 0.0% |
| `tenacity-9.1.4/doc/source` | 1 | 22.26 | 0.0% | 0.0% |
| `tenacity-9.1.4/.github` | 1 | 15.2 | 0.0% | 0.0% |
| `tenacity-9.1.4/.github/workflows` | 2 | 7.86 | 0.0% | 0.0% |
| `tenacity-9.1.4/tenacity.egg-info` | 4 | 4.76 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `tenacity-9.1.4/tenacity/stop.py` -> **100.0%** Exposure
- `tenacity-9.1.4/tenacity/retry.py` -> **99.9912%** Exposure
- `tenacity-9.1.4/tenacity/asyncio/retry.py` -> **98.3356%** Exposure
- `tenacity-9.1.4/releasenotes/notes/wait_exponential_jitter-6ffc81dddcbaa6d3.yaml` -> **18.2426%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `tenacity-9.1.4/tenacity/before_sleep.py` -> **100.0%** Exposure
- `tenacity-9.1.4/tenacity/asyncio/__init__.py` -> **99.9979%** Exposure
- `tenacity-9.1.4/tenacity/wait.py` -> **99.9886%** Exposure
- `tenacity-9.1.4/tenacity/__init__.py` -> **99.9844%** Exposure
- `tenacity-9.1.4/tenacity/asyncio/retry.py` -> **99.9704%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tenacity-9.1.4/tests/test_asyncio.py` -> **23** Orphaned Functions | **10** Duplicates
- `tenacity-9.1.4/tests/test_tenacity.py` -> **0** Orphaned Functions | **26** Duplicates
- `tenacity-9.1.4/tenacity/retry.py` -> **0** Orphaned Functions | **8** Duplicates
- `tenacity-9.1.4/tests/test_tornado.py` -> **5** Orphaned Functions | **0** Duplicates
- `tenacity-9.1.4/tenacity/stop.py` -> **0** Orphaned Functions | **4** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `101` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `tenacity-9.1.4/tests/test_tenacity.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.56)
- **Top Global Matches:** file_cluster_12: 7.56, file_cluster_15: 9.296, file_cluster_16: 9.36
- **Magnitude:** 984.44 | **LOC:** 1807 | **CtrlFlow:** 4.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **14**; blast radius 13.794; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (66.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.5%), Complexity Load (formerly Cognitive Load) (21.7%)
- **Documentation Coverage:** 92.7114% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make_retry_state` **(Many-Argument Workhorses)** (Impact: 12.7)
  * `test_wait_chain` **(Compute Cores)** (Impact: 12.2)
  * `_make_unset_exception` **(Stateful Encapsulated Methods)** (Impact: 7.3)
  * `test_wait_random_exponential` **(I/O & Config Routines)** (Impact: 7.1)
  * `test_random_sleep` **(Type Conversions)** (Impact: 6.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 57 instances
* *State Mutation (weighted view):* 330
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 391`, Calls & Signatures With Arguments `args: 221`, Function Declarations `func_start: 203`, Class / Struct Declarations `class_start: 33`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 216`, Duplicated Logic `duplicate_logic: 26`
* *Architecture:* Public / Exported Surface `api: 166`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Documentation Blocks `doc: 24`, Test Assertions `test: 364`, Resource Cleanup (close/free/dispose) `cleanup: 25`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.794
  * `Betweenness (structural):` 0.000666 | `Closeness (structural):` 0.041096
  * `Imports (Out-Degree: 5):` contextlib, copy, datetime, fractions, logging, pickle, pytest, re...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tenacity-9.1.4/tests/test_asyncio.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.475)
- **Top Global Matches:** file_cluster_12: 7.475, file_cluster_7: 9.061, file_cluster_5: 9.611
- **Magnitude:** 632.2 | **LOC:** 493 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 9.05; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (52.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.2%)
- **Documentation Coverage:** 96.0784% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_retry_with_async_result_or` **(Defensive Guards)** (Impact: 7.1)
  * `test_retry_with_async_result_ror` **(Defensive Guards)** (Impact: 7.1)
  * `test_retry_with_async_exc` **(Defensive Guards)** (Impact: 7.0)
  * `test_retry_function_attributes` **(I/O & Config Routines)** (Impact: 5.5)
    * *Intent:* """Test that the wrapped function attributes are exposed as intended. - statistics contains the valu...
  * `test_retry_with_async_result` **(Annotated & Test Methods)** (Impact: 5.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 49 instances
* *Amplified Cascading Flux:* 25 instances
* *Async & Concurrency (weighted view):* 324
* *State Mutation (weighted view):* 104
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 170`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 54`, Duplicated Logic `duplicate_logic: 10`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* Public / Exported Surface `api: 58`, Async & Concurrency `concurrency: 79`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 2`, Test Assertions `test: 51`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` .test_tenacity, asyncio, functools, inspect, pytest, tenacity, tenacity.wait, trio...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tenacity-9.1.4/tenacity/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.409)
- **Top Global Matches:** file_cluster_5: 6.409, file_cluster_7: 9.892, file_cluster_12: 10.24
- **Magnitude:** 435.36 | **LOC:** 751 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **23**; blast radius 121.906; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (67.5%)
- **Documentation Coverage:** 90.4762% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `retry` **(Defensive Guards)** (Impact: 22.5)
    * *Intent:* """Wrap a function with a new `Retrying` object. :param dargs: positional arguments passed to Retryi...
  * `__call__` **(Defensive Guards)** (Impact: 14.6)
  * `wrap` **(Defensive Guards)** (Impact: 13.8)
  * `_post_stop_check_actions` **(Stateful Encapsulated Methods)** (Impact: 10.1)
  * `__exit__` **(Generic / Templated Code)** (Impact: 9.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 31 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 153
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 209`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 57`, State Mutation `state_mutation: 91`
* *Architecture:* Public / Exported Surface `api: 39`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 59`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 121.906
  * `Betweenness (structural):` 0.021594 | `Closeness (structural):` 0.191781
  * `Imports (Out-Degree: 10):` ._utils, .after, .asyncio, .before, .before_sleep, .nap, .retry, .stop...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `tenacity-9.1.4/tenacity/asyncio/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.446)
- **Top Global Matches:** file_cluster_5: 8.446, file_cluster_14: 10.662, file_cluster_7: 10.809
- **Magnitude:** 223.4 | **LOC:** 211 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 29.172; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Defensive Guards)** (Impact: 19.1)
  * `__anext__` **(Defensive Guards)** (Impact: 9.1)
  * `_run_wait` **(Stateful Encapsulated Methods)** (Impact: 5.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 5.2)
  * `_portable_async_sleep` **(Stateful Encapsulated Methods)** (Impact: 5.0)
    * *Intent:* # If trio is already imported, then importing it is cheap. # If trio isn't already imported, then it...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 13 instances
* *Async & Concurrency (weighted view):* 94
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 19`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 29.172
  * `Betweenness (structural):` 0.002521 | `Closeness (structural):` 0.103267
  * `Imports (Out-Degree: 6):` ..retry, .retry, asyncio, functools, sniffio, sys, tenacity, tenacity.stop...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tenacity-9.1.4/tenacity/retry.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.844)
- **Top Global Matches:** file_cluster_0: 7.844, file_cluster_12: 8.504, file_cluster_5: 8.518
- **Magnitude:** 161.98 | **LOC:** 283 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **4**; blast radius 31.614; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Type Conversions)** (Impact: 13.5)
  * `__call__` **(Defensive Guards)** (Impact: 9.3)
  * `__call__` **(Compute Cores)** (Impact: 9.2)
  * `__call__` **(Compute Cores)** (Impact: 7.5)
  * `__call__` **(Compute Cores)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 22`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 31.614
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.122042
  * `Imports (Out-Degree: 1):` abc, re, tenacity, typing
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `tenacity-9.1.4/tenacity/asyncio/retry.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.055)
- **Top Global Matches:** file_cluster_5: 8.055, file_cluster_7: 9.847, file_cluster_14: 10.716
- **Magnitude:** 107.42 | **LOC:** 126 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 13.182; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.3%), Guard Balance (formerly Safety Score) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Compute Cores)** (Impact: 9.2)
  * `__call__` **(Compute Cores)** (Impact: 7.3)
  * `__call__` **(Compute Cores)** (Impact: 7.3)
  * `__call__` **(Compute Cores)** (Impact: 7.3)
  * `__and__` **(Parameter Forwarders)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 29
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 10`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.182
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.070656
  * `Imports (Out-Degree: 2):` abc, tenacity, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tenacity-9.1.4/tests/test_issue_478.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.656)
- **Top Global Matches:** file_cluster_5: 7.656, file_cluster_7: 8.561, file_cluster_12: 9.347
- **Magnitude:** 107.34 | **LOC:** 118 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 9.05; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_issue` **(Defensive Guards)** (Impact: 10.8)
  * `test_async` **(Defensive Guards)** (Impact: 10.8)
  * `do_retry` **(Defensive Guards)** (Impact: 6.5)
  * `do_retry` **(Defensive Guards)** (Impact: 6.5)
  * `_do_work` **(Encapsulated Accessors)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 11`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Test Assertions `test: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` asyncio, functools, tenacity, typing, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tenacity-9.1.4/tenacity/wait.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.431)
- **Top Global Matches:** file_cluster_5: 6.431, file_cluster_12: 7.779, file_cluster_7: 8.427
- **Magnitude:** 97.0 | **LOC:** 274 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **4**; blast radius 26.229; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.7%), Connectivity (formerly Api Exposure) (58.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Compute Cores)** (Impact: 5.6)
  * `__radd__` **(Generic / Templated Code)** (Impact: 3.7)
    * *Intent:* # make it possible to use multiple waits with the built-in sum function if other == 0: # type: ignor...
  * `__call__` **(Parameter Forwarders)** (Impact: 3.6)
  * `__init__` **(Generic / Templated Code)** (Impact: 3.0)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 26.229
  * `Betweenness (structural):` 9.5e-05 | `Closeness (structural):` 0.111872
  * `Imports (Out-Degree: 2):` abc, random, tenacity, typing
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `tenacity-9.1.4/tenacity/before_sleep.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.446)
- **Top Global Matches:** file_cluster_9: 6.446, file_cluster_15: 8.972, file_cluster_16: 10.239
- **Magnitude:** 65.96 | **LOC:** 72 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 20.815; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (40.4%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `before_sleep_log` **(Many-Argument Workhorses)** (Impact: 22.3)
  * `log_it` **(Compute Cores)** (Impact: 14.4)
  * `before_sleep_nothing` **(Parameter Forwarders)** (Impact: 1.5)
    * *Intent:* """Before sleep strategy that does nothing."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 8`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 20.815
  * `Betweenness (structural):` 4.8e-05 | `Closeness (structural):` 0.103267
  * `Imports (Out-Degree: 2):` tenacity, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tenacity-9.1.4/tenacity/_utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.351)
- **Top Global Matches:** file_cluster_14: 9.351, file_cluster_5: 9.763, file_cluster_7: 10.307
- **Magnitude:** 64.38 | **LOC:** 114 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **5**; blast radius 86.13; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Connectivity (formerly Api Exposure) (55.3%), Complexity Load (formerly Cognitive Load) (54.9%)
- **Documentation Coverage:** 90.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_ordinal` **(Compute Cores)** (Impact: 10.6)
    * *Intent:* # See: https://en.wikipedia.org/wiki/English_numerals#Ordinal_numbers if pos_num == 0: return "th" e...
  * `is_coroutine_callable` **(Defensive Guards)** (Impact: 7.5)
  * `get_callback_name` **(Defensive Guards)** (Impact: 6.8)
    * *Intent:* """Get a callback fully-qualified name. If no name can be produced ``repr(cb)`` is called and return...
  * `wrap_to_async_func` **(Generic / Templated Code)** (Impact: 3.3)
  * `to_seconds` **(Type Conversions)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 8`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 86.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.159402
  * `Imports (Out-Degree: 0):` datetime, functools, inspect, sys, typing
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `tenacity-9.1.4/tenacity/stop.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.677)
- **Top Global Matches:** file_cluster_15: 6.677, file_cluster_13: 7.224, file_cluster_11: 7.795
- **Magnitude:** 57.42 | **LOC:** 131 | **CtrlFlow:** 8.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **4**; blast radius 27.768; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (99.1%), Guard Balance (formerly Safety Score) (55.5%), Connectivity (formerly Api Exposure) (51.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Parameter Forwarders)** (Impact: 3.8)
  * `__call__` **(Parameter Forwarders)** (Impact: 3.7)
  * `__call__` **(Parameter Forwarders)** (Impact: 3.6)
  * `__call__` **(Parameter Forwarders)** (Impact: 3.6)
  * `__call__` **(Annotated & Test Methods)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 8`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 27.768
  * `Betweenness (structural):` 0.00019 | `Closeness (structural):` 0.116736
  * `Imports (Out-Degree: 2):` abc, tenacity, threading, typing
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `tenacity-9.1.4/tests/test_after.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.972)
- **Top Global Matches:** file_cluster_12: 6.972, file_cluster_7: 7.914, file_cluster_5: 9.639
- **Magnitude:** 35.34 | **LOC:** 76 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 9.05; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (60.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (14.5%), Connectivity (formerly Api Exposure) (7.4%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_01_default` **(I/O & Config Routines)** (Impact: 4.1)
    * *Intent:* """Test log formatting."""
  * `test_02_custom_sec_format` **(I/O & Config Routines)** (Impact: 4.0)
    * *Intent:* """Test log formatting with custom int format.."""
  * `setUp` **(Parameter Forwarders)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 16`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 2`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .test_tenacity, logging, random, tenacity, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tenacity-9.1.4/tenacity/tornadoweb.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.391)
- **Top Global Matches:** file_cluster_7: 9.391, file_cluster_14: 9.497, file_cluster_12: 11.615
- **Magnitude:** 33.82 | **LOC:** 64 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 20.009; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Defensive Guards)** (Impact: 14.6)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 20.009
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.103267
  * `Imports (Out-Degree: 1):` sys, tenacity, tornado, tornado.concurrent, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tenacity-9.1.4/tests/test_tornado.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.158)
- **Top Global Matches:** file_cluster_12: 9.158, file_cluster_7: 9.318, file_cluster_5: 9.92
- **Magnitude:** 24.68 | **LOC:** 78 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 9.05; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.3%), Connectivity (formerly Api Exposure) (6.7%), Complexity Load (formerly Cognitive Load) (6.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_old_tornado` **(Annotated & Test Methods)** (Impact: 2.1)
  * `test_stop_after_attempt` **(Annotated & Test Methods)** (Impact: 1.8)
  * `test_retry` **(Annotated & Test Methods)** (Impact: 1.7)
  * `_retryable_coroutine` **(Encapsulated Accessors)** (Impact: 1.6)
  * `_retryable_coroutine_with_2_attempts` **(Encapsulated Accessors)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 6`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` .test_tenacity, tenacity, tornado, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tenacity-9.1.4/tenacity/after.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.67)
- **Top Global Matches:** file_cluster_0: 6.67, file_cluster_15: 6.889, file_cluster_11: 8.665
- **Magnitude:** 22.74 | **LOC:** 50 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 20.393; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.7%), Guard Balance (formerly Safety Score) (54.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (40.1%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `after_log` **(Generic / Templated Code)** (Impact: 7.0)
  * `log_it` **(Compute Cores)** (Impact: 4.8)
  * `after_nothing` **(Parameter Forwarders)** (Impact: 1.5)
    * *Intent:* """After call strategy that does nothing."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 20.393
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.103267
  * `Imports (Out-Degree: 2):` tenacity, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tenacity-9.1.4/doc/source/conf.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.229)
- **Top Global Matches:** file_cluster_2: 3.229, file_cluster_17: 5.035, file_cluster_13: 5.845
- **Magnitude:** 22.26 | **LOC:** 42 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 9.05; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.1%), Guard Balance (formerly Safety Score) (55.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` os, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tenacity-9.1.4/tenacity/before.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.649)
- **Top Global Matches:** file_cluster_0: 6.649, file_cluster_15: 7.137, file_cluster_11: 8.849
- **Magnitude:** 21.78 | **LOC:** 47 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 18.47; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.7%), Guard Balance (formerly Safety Score) (54.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (40.1%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `before_log` **(Generic / Templated Code)** (Impact: 6.1)
  * `log_it` **(Compute Cores)** (Impact: 4.8)
  * `before_nothing` **(Parameter Forwarders)** (Impact: 1.5)
    * *Intent:* """Before call strategy that does nothing."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.47
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.099442
  * `Imports (Out-Degree: 2):` tenacity, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tenacity-9.1.4/tests/test_utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.376)
- **Top Global Matches:** file_cluster_12: 7.376, file_cluster_7: 8.554, file_cluster_11: 10.129
- **Magnitude:** 21.62 | **LOC:** 42 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 9.05; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (53.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.8%), Connectivity (formerly Api Exposure) (9.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_is_coroutine_callable` **(Defensive Guards)** (Impact: 2.8)
  * `__call__` **(Parameter Forwarders)** (Impact: 1.5)
  * `__call__` **(Parameter Forwarders)** (Impact: 1.5)
  * `async_func` **(Interface Declarations)** (Impact: 1.1)
  * `sync_func` **(Interface Declarations)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` functools, tenacity
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tenacity-9.1.4/.github/dependabot.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.194)
- **Top Global Matches:** file_cluster_2: 3.194, file_cluster_17: 5.491, file_cluster_13: 6.701
- **Magnitude:** 15.2 | **LOC:** 11 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tenacity-9.1.4/releasenotes/notes/fix-async-retry-type-overloads-27f3e0c239ed6b.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.598)
- **Top Global Matches:** file_cluster_2: 2.598, file_cluster_17: 5.167, file_cluster_15: 6.425
- **Magnitude:** 14.68 | **LOC:** 10 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (5.5%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tenacity-9.1.4/releasenotes/notes/add-stop-before-delay-a775f88ac872c923.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.858)
- **Top Global Matches:** file_cluster_2: 2.858, file_cluster_17: 5.304, file_cluster_15: 6.506
- **Magnitude:** 13.64 | **LOC:** 7 | **CtrlFlow:** 28.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (5.5%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tenacity-9.1.4/releasenotes/notes/async-sleep-retrying-32de5866f5d041.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.197)
- **Top Global Matches:** file_cluster_2: 2.197, file_cluster_17: 4.973, file_cluster_13: 6.293
- **Magnitude:** 13.64 | **LOC:** 8 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tenacity-9.1.4/releasenotes/notes/no-async-iter-6132a42e52348a75.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.197)
- **Top Global Matches:** file_cluster_2: 2.197, file_cluster_17: 4.973, file_cluster_13: 6.293
- **Magnitude:** 13.64 | **LOC:** 8 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tenacity-9.1.4/releasenotes/notes/fix-retry-wrapper-attributes-f7a3a45b8e90f257.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.494)
- **Top Global Matches:** file_cluster_2: 2.494, file_cluster_17: 5.116, file_cluster_13: 6.401
- **Magnitude:** 13.12 | **LOC:** 7 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (5.1%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tenacity-9.1.4/releasenotes/notes/trio-support-retry-22bd544800cd1f36.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.494)
- **Top Global Matches:** file_cluster_2: 2.494, file_cluster_17: 5.116, file_cluster_13: 6.401
- **Magnitude:** 13.12 | **LOC:** 7 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (5.1%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `tenacity-9.1.4/tests/test_tornado.py` (PYTHON) | Magnitude: 24.68 | Delta: **0.16** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `tenacity-9.1.4/tenacity/tornadoweb.py` (PYTHON) | Magnitude: 33.82 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Imports & Includes (import: 8), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 7)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `tenacity-9.1.4/tenacity/__init__.py` -> **Severity: 2.159** (Bridge: 0.0216 * Flux: 99.9844%)
- `tenacity-9.1.4/tenacity/asyncio/__init__.py` -> **Severity: 0.252** (Bridge: 0.0025 * Flux: 99.9979%)
- `tenacity-9.1.4/tenacity/stop.py` -> **Severity: 0.019** (Bridge: 0.0002 * Flux: 99.1362%)
- `tenacity-9.1.4/tenacity/wait.py` -> **Severity: 0.009** (Bridge: 0.0001 * Flux: 99.9886%)
- `tenacity-9.1.4/tenacity/before_sleep.py` -> **Severity: 0.005** (Bridge: 0.0 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `tenacity-9.1.4/tenacity/__init__.py` -> **Severity: 15.342** (Embedded: 0.1918 * Error Risk: 80.0%)
- `tenacity-9.1.4/tenacity/_utils.py` -> **Severity: 12.752** (Embedded: 0.1594 * Error Risk: 80.0%)
- `tenacity-9.1.4/tenacity/asyncio/__init__.py` -> **Severity: 8.275** (Embedded: 0.1033 * Error Risk: 80.1276%)
- `tenacity-9.1.4/tenacity/tornadoweb.py` -> **Severity: 8.261** (Embedded: 0.1033 * Error Risk: 80.0%)
- `tenacity-9.1.4/tenacity/wait.py` -> **Severity: 7.234** (Embedded: 0.1119 * Error Risk: 64.6672%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `tenacity-9.1.4/tenacity/__init__.py` -> **Severity: 11029.592** (Blast Radius: 121.906 * Doc Risk: 90.4762%)
- `tenacity-9.1.4/tenacity/_utils.py` -> **Severity: 7751.7** (Blast Radius: 86.13 * Doc Risk: 90.0%)
- `tenacity-9.1.4/tenacity/retry.py` -> **Severity: 3161.4** (Blast Radius: 31.614 * Doc Risk: 100.0%)
- `tenacity-9.1.4/tenacity/asyncio/__init__.py` -> **Severity: 2917.2** (Blast Radius: 29.172 * Doc Risk: 100.0%)
- `tenacity-9.1.4/tenacity/stop.py` -> **Severity: 2776.8** (Blast Radius: 27.768 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 69 literal sites + 1 sites through wrappers = 70

- `_raise_key_error` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `tenacity-9.1.4/tests/test_tenacity.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1126 call pairs -- scoped 48.0%, unique 0.0%, ambiguous 3.2%, external 48.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 1126 | 48.0% | 0.0% | 3.2% | 48.8% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 20 source files by call graph, 0 headers by include count, 54 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `tenacity-9.1.4/tenacity/_utils.py` | 10 | 20 | 48 |
| `tenacity-9.1.4/tenacity/__init__.py` | 6 | 55 | 75 |
| `tenacity-9.1.4/tenacity/wait.py` | 4 | 37 | 18 |
| `tenacity-9.1.4/tenacity/retry.py` | 3 (+1 possible) | 9 | 15 |
| `tenacity-9.1.4/tenacity/stop.py` | 3 | 39 | 2 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| tornado | 3 | 4 | 0 |
| pytest | 2 | 2 | 0 |
| trio | 2 | 2 | 0 |
| setuptools | 1 | 1 | 0 |
| sniffio | 1 | 1 | 0 |
| typeguard | 1 | 1 | 0 |
| typing_extensions | 1 | 1 | 0 |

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
