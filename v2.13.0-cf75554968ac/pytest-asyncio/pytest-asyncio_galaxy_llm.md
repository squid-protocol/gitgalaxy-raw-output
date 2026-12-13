# ARCHITECTURAL_BRIEF: pytest-asyncio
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
- **Scope:** 68 analyzed artifact(s), 2753 LOC.
- **Load-bearing artifact:** `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py` -- 7 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py` -- pulls in 20 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py` at magnitude 535.04 (structural weight, not risk).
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
| Total Artifacts | 102 |
| Analyzed Artifacts (Scanned) | 68 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 34 |
| Total LOC | 2753 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 66.7% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.0355 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1409 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.0714 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 58 | 2731 | 85.3% |
| PLAINTEXT | 9 | 0 | 13.2% |
| MAKEFILE | 1 | 22 | 1.5% |

## 4.1 SOURCE ENCODINGS
All 68 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 34%, Large Core Modules 32%, Declarative / Non-Code 19%, Large Core Modules (2) 4%, Large Core Modules (3) 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 59 | 86.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 9 | 13.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 34*

**Composition by Extension & Reason:**
- `.rst`: 25x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable)
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 46.8 | 2.5 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 62.6 | 33.2 | 47.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.6 | 19.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 2.4 | 0.9 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 30.0 | 6.4 | 7.1 | 3.5 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 42.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 9.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 79.4 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 4 | 1 | 0 | `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py` |
| cleanup | 28 | 6 | 0 | `pytest_asyncio-1.3.0/Makefile` |
| guards | 108 | 24 | 2 | `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py` |
| danger | 32 | 3 | 0 | `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py` |
| concurrency | 235 | 26 | 9 | `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py` |
| connectivity | 254 | 51 | 9 | `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py` |
| io | 7 | 4 | 0 | `pytest_asyncio-1.3.0/tests/test_import.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 3 | 1 | 0 | `pytest_asyncio-1.3.0/tests/test_subprocess.py` |
| time | 0 | 0 | 0 | - |
| serialization | 1 | 1 | 0 | `pytest_asyncio-1.3.0/tools/get-version.py` |
| regex | 0 | 0 | 0 | - |
| events | 0 | 0 | 0 | - |
| tests | 365 | 50 | 12 | `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py` |
| docs | 192 | 29 | 10 | `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py` |
| debt | 7 | 2 | 0 | `pytest_asyncio-1.3.0/tests/async_fixtures/test_nested.py` |
| mutation | 707 | 43 | 20 | `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py` |
| dead_code | 184 | 47 | 8 | `pytest_asyncio-1.3.0/tests/markers/test_session_scope.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pytest_asyncio-1.3.0/tests/test_import.py` (Hits: 3)
- `pytest_asyncio-1.3.0/tests/markers/test_session_scope.py` (Hits: 2)
- `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py` (Hits: 1)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **plugin.py** (`pytest_asyncio-1.3.0/pytest_asyncio/plugin.py`) — 7 inbound connections
2. **__init__.py** (`pytest_asyncio-1.3.0/pytest_asyncio/__init__.py`) — 6 inbound connections
3. **MANIFEST.in** (`pytest_asyncio-1.3.0/MANIFEST.in`) — 0 inbound connections
4. **constraints.txt** (`pytest_asyncio-1.3.0/constraints.txt`) — 0 inbound connections
5. **constraints.txt** (`pytest_asyncio-1.3.0/dependencies/pytest-min/constraints.txt`) — 0 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **plugin.py** (`pytest_asyncio-1.3.0/pytest_asyncio/plugin.py`) — 20 outbound dependencies
2. **test_class_scope.py** (`pytest_asyncio-1.3.0/tests/markers/test_class_scope.py`) — 5 outbound dependencies
3. **test_asyncio_fixture.py** (`pytest_asyncio-1.3.0/tests/test_asyncio_fixture.py`) — 5 outbound dependencies
4. **get-version.py** (`pytest_asyncio-1.3.0/tools/get-version.py`) — 5 outbound dependencies
5. **test_async_fixtures.py** (`pytest_asyncio-1.3.0/tests/async_fixtures/test_async_fixtures.py`) — 4 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `pytest_pycollect_makeitem_convert_async_functions_to_subclass` **(Many-Argument Workhorses)** (@ `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py`) -> Impact: **21.8** | LOC: 36
  * *Intent:* # The function name needs to start with "pytest_" # see https://github.com/pytest-dev/pytest/issues/11307
- `_get_marked_loop_scope` **(Stateful Encapsulated Methods)** (@ `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py`) -> Impact: **14.8** | LOC: 19
- `pytest_pyfunc_call` **(Compute Cores)** (@ `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py`) -> Impact: **13.4** | LOC: 42
  * *Intent:* """Pytest hook called before a test case is run."""
- `pytest_fixture_setup` **(Compute Cores)** (@ `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py`) -> Impact: **11.5** | LOC: 23
- `test_asyncio_mark_respects_the_loop_policy` **(I/O & Config Routines)** (@ `pytest_asyncio-1.3.0/tests/markers/test_module_scope.py`) -> Impact: **8.7** | LOC: 60
- `test_asyncio_mark_respects_the_loop_policy` **(I/O & Config Routines)** (@ `pytest_asyncio-1.3.0/tests/markers/test_package_scope.py`) -> Impact: **8.7** | LOC: 67
- `test_asyncio_mark_respects_the_loop_policy` **(I/O & Config Routines)** (@ `pytest_asyncio-1.3.0/tests/markers/test_session_scope.py`) -> Impact: **8.7** | LOC: 67
- `_fixture_synchronizer` **(Stateful Encapsulated Methods)** (@ `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py`) -> Impact: **8.6** | LOC: 11
- `_apply_contextvar_changes` **(Stateful Encapsulated Methods)** (@ `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py`) -> Impact: **8.6** | LOC: 30
- `_wrap_asyncgen_fixture` **(Stateful Encapsulated Methods)** (@ `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py`) -> Impact: **8.2** | LOC: 44

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pytest_asyncio-1.3.0/pytest_asyncio` | 2 | 550.64 | 23.39% | 0.0% |
| `pytest_asyncio-1.3.0/tests` | 17 | 495.9 | 1.08% | 0.0% |
| `pytest_asyncio-1.3.0/tests/markers` | 8 | 479.22 | 8.32% | 0.0% |
| `pytest_asyncio-1.3.0/docs/reference/markers` | 6 | 163.52 | 0.0% | 52.42% |
| `pytest_asyncio-1.3.0/docs/how-to-guides` | 7 | 137.66 | 0.79% | 51.22% |
| `pytest_asyncio-1.3.0/tests/async_fixtures` | 5 | 120.56 | 0.0% | 0.0% |
| `pytest_asyncio-1.3.0/docs` | 4 | 99.18 | 0.0% | 50.32% |
| `pytest_asyncio-1.3.0/tests/modes` | 3 | 94.8 | 1.31% | 0.0% |
| `pytest_asyncio-1.3.0/tests/hypothesis` | 2 | 39.0 | 0.0% | 0.0% |
| `pytest_asyncio-1.3.0` | 3 | 13.78 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `pytest_asyncio-1.3.0/docs/reference/decorators/pytest_asyncio_fixture_example.py` -> **99.593%** Exposure
- `pytest_asyncio-1.3.0/docs/concepts_concurrent_execution_example.py` -> **81.7574%** Exposure
- `pytest_asyncio-1.3.0/docs/concepts_module_scope_example.py` -> **81.7574%** Exposure
- `pytest_asyncio-1.3.0/docs/how-to-guides/class_scoped_loop_example.py` -> **81.7574%** Exposure
- `pytest_asyncio-1.3.0/docs/how-to-guides/module_scoped_loop_example.py` -> **81.7574%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py` -> **99.9925%** Exposure
- `pytest_asyncio-1.3.0/docs/conf.py` -> **99.1837%** Exposure
- `pytest_asyncio-1.3.0/docs/reference/markers/module_scoped_loop_strict_mode_example.py` -> **83.2018%** Exposure
- `pytest_asyncio-1.3.0/docs/how-to-guides/module_scoped_loop_example.py` -> **68.9974%** Exposure
- `pytest_asyncio-1.3.0/docs/concepts_module_scope_example.py` -> **50.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pytest_asyncio-1.3.0/tests/markers/test_session_scope.py` -> **11** Orphaned Functions | **0** Duplicates
- `pytest_asyncio-1.3.0/tests/markers/test_class_scope.py` -> **10** Orphaned Functions | **0** Duplicates
- `pytest_asyncio-1.3.0/tests/markers/test_function_scope.py` -> **10** Orphaned Functions | **0** Duplicates
- `pytest_asyncio-1.3.0/tests/async_fixtures/test_async_fixtures_contextvars.py` -> **9** Orphaned Functions | **0** Duplicates
- `pytest_asyncio-1.3.0/tests/markers/test_module_scope.py` -> **9** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `170` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.515)
- **Top Global Matches:** file_cluster_5: 6.515, file_cluster_12: 7.272, file_cluster_7: 9.589
- **Magnitude:** 535.04 | **LOC:** 897 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **20**; blast radius 95.105; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (98.5%), Guard Balance (formerly Safety Score) (62.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 75.7009% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pytest_pycollect_makeitem_convert_async_functions_to_subclass` **(Many-Argument Workhorses)** (Impact: 21.8)
    * *Intent:* # The function name needs to start with "pytest_" # see https://github.com/pytest-dev/pytest/issues/...
  * `_get_marked_loop_scope` **(Stateful Encapsulated Methods)** (Impact: 14.8)
  * `pytest_pyfunc_call` **(Compute Cores)** (Impact: 13.4)
    * *Intent:* """Pytest hook called before a test case is run."""
  * `pytest_fixture_setup` **(Compute Cores)** (Impact: 11.5)
  * `_fixture_synchronizer` **(Stateful Encapsulated Methods)** (Impact: 8.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 45 instances
* *Async & Concurrency (weighted view):* 51
* *State Mutation (weighted view):* 188
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 194`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 98`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 35`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 26`, Test Assertions `test: 30`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 95.105
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.106136
  * `Imports (Out-Degree: 0):` __future__, _pytest.fixtures, _pytest.scope, asyncio, backports.asyncio.runner, collections.abc, contextlib, contextvars...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `pytest_asyncio-1.3.0/tests/markers/test_class_scope.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.539)
- **Top Global Matches:** file_cluster_11: 6.539, file_cluster_13: 6.996, file_cluster_15: 7.313
- **Magnitude:** 137.22 | **LOC:** 313 | **CtrlFlow:** 5.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 12.932; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (50.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (25.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_asyncio_mark_respects_the_loop_policy` **(I/O & Config Routines)** (Impact: 7.8)
  * `test_asyncio_mark_respects_parametrized_loop_policies` **(I/O & Config Routines)** (Impact: 7.5)
  * `test_asyncio_mark_allows_combining_class_scoped_fixture_with_function_scoped_test` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_asyncio_mark_handles_missing_event_loop_triggered_by_fixture` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_asyncio_mark_provides_class_scoped_loop_to_fixtures` **(I/O & Config Routines)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 54
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 17`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 10`, Test Assertions `test: 22`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, asyncio, pytest, sys, textwrap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/tests/markers/test_session_scope.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.611)
- **Top Global Matches:** file_cluster_2: 5.611, file_cluster_15: 6.444, file_cluster_11: 6.732
- **Magnitude:** 89.12 | **LOC:** 443 | **CtrlFlow:** 3.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 12.932; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (9.1%), Connectivity (formerly Api Exposure) (8.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_asyncio_mark_respects_the_loop_policy` **(I/O & Config Routines)** (Impact: 8.7)
  * `test_asyncio_mark_respects_parametrized_loop_policies` **(I/O & Config Routines)** (Impact: 7.6)
  * `test_asyncio_mark_provides_session_scoped_loop_strict_mode` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_asyncio_mark_provides_session_scoped_loop_to_fixtures` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_asyncio_mark_allows_combining_session_scoped_fixture_with_package_scoped_test` **(I/O & Config Routines)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 21`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 11`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 14`, Test Assertions `test: 12`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, pytest, sys, textwrap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/tests/test_simple.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.432)
- **Top Global Matches:** file_cluster_13: 7.432, file_cluster_11: 8.502, file_cluster_15: 9.219
- **Magnitude:** 85.16 | **LOC:** 110 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 12.932; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (35.4%), Connectivity (formerly Api Exposure) (11.5%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_asyncio_marker_compatibility_with_xfail` **(I/O & Config Routines)** (Impact: 2.3)
  * `test_asyncio_auto_mode_compatibility_with_xfail` **(I/O & Config Routines)** (Impact: 2.3)
  * `test_asyncio_marker_with_implicit_loop_fixture` **(Annotated & Test Methods)** (Impact: 1.8)
    * *Intent:* """ Test the "asyncio" marker works on a method in a class-based test with implicit loop fixture. ""...
  * `test_no_event_loop` **(Annotated & Test Methods)** (Impact: 1.8)
  * `test_event_loop_after_fixture` **(Annotated & Test Methods)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Async & Concurrency (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 26`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 7`, Test Assertions `test: 18`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, asyncio, pytest, textwrap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/tests/markers/test_function_scope.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.768)
- **Top Global Matches:** file_cluster_2: 5.768, file_cluster_15: 6.444, file_cluster_11: 6.694
- **Magnitude:** 74.2 | **LOC:** 294 | **CtrlFlow:** 5.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 12.932; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (11.4%), Connectivity (formerly Api Exposure) (8.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_asyncio_mark_respects_parametrized_loop_policies` **(I/O & Config Routines)** (Impact: 7.8)
  * `test_asyncio_mark_respects_the_loop_policy` **(I/O & Config Routines)** (Impact: 7.5)
  * `test_asyncio_mark_provides_function_scoped_loop_to_fixtures` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_asyncio_mark_handles_missing_event_loop_triggered_by_fixture` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_asyncio_mark_does_not_duplicate_other_marks_in_auto_mode` **(I/O & Config Routines)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 14`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 11`, Test Assertions `test: 11`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, pytest, sys, textwrap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/tests/markers/test_package_scope.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.496)
- **Top Global Matches:** file_cluster_2: 5.496, file_cluster_15: 6.37, file_cluster_11: 6.662
- **Magnitude:** 72.34 | **LOC:** 357 | **CtrlFlow:** 4.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 12.932; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (9.9%), Connectivity (formerly Api Exposure) (7.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_asyncio_mark_respects_the_loop_policy` **(I/O & Config Routines)** (Impact: 8.7)
  * `test_asyncio_mark_respects_parametrized_loop_policies` **(I/O & Config Routines)** (Impact: 7.6)
  * `test_asyncio_mark_provides_package_scoped_loop_strict_mode` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_asyncio_mark_provides_package_scoped_loop_to_fixtures` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_asyncio_mark_allows_combining_package_scoped_fixture_with_module_scoped_test` **(I/O & Config Routines)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 16`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 8`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 11`, Test Assertions `test: 9`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, pytest, sys, textwrap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/tests/markers/test_module_scope.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.704)
- **Top Global Matches:** file_cluster_2: 5.704, file_cluster_15: 6.417, file_cluster_11: 6.675
- **Magnitude:** 72.14 | **LOC:** 318 | **CtrlFlow:** 5.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 12.932; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (11.1%), Connectivity (formerly Api Exposure) (8.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_asyncio_mark_respects_the_loop_policy` **(I/O & Config Routines)** (Impact: 8.7)
  * `test_asyncio_mark_respects_parametrized_loop_policies` **(I/O & Config Routines)** (Impact: 7.5)
  * `test_asyncio_mark_provides_module_scoped_loop_strict_mode` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_asyncio_mark_provides_module_scoped_loop_to_fixtures` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_asyncio_mark_allows_combining_module_scoped_fixture_with_class_scoped_test` **(I/O & Config Routines)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 13`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 11`, Test Assertions `test: 10`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, pytest, sys, textwrap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/docs/reference/markers/module_scoped_loop_strict_mode_example.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 8.182)
- **Top Global Matches:** file_cluster_11: 8.182, file_cluster_15: 9.471, file_cluster_10: 9.57
- **Magnitude:** 67.08 | **LOC:** 24 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 12.932; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (83.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_this_runs_in_same_loop` **(Defensive Guards)** (Impact: 1.6)
  * `test_remember_loop` **(Interface Declarations)** (Impact: 1.1)
  * `test_this_runs_in_same_loop` **(Defensive Guards)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Async & Concurrency (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` asyncio, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/tests/test_port_factories.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.763)
- **Top Global Matches:** file_cluster_15: 6.763, file_cluster_11: 7.782, file_cluster_2: 7.889
- **Magnitude:** 59.66 | **LOC:** 200 | **CtrlFlow:** 8.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 12.932; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (18.3%), Connectivity (formerly Api Exposure) (8.3%)
- **Documentation Coverage:** 44.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_unused_port_factory_duplicate` **(Defensive Guards)** (Impact: 6.0)
    * *Intent:* """Test correct avoidance of duplicate ports."""
  * `test_unused_udp_port_factory_duplicate` **(Defensive Guards)** (Impact: 6.0)
    * *Intent:* """Test correct avoidance of duplicate UDP ports."""
  * `mock_unused_tcp_port` **(Compute Cores)** (Impact: 4.6)
    * *Intent:* """Force some duplicate ports."""
  * `mock_unused_udp_port` **(Compute Cores)** (Impact: 4.6)
    * *Intent:* """Force some duplicate ports."""
  * `test_unused_udp_port_selects_unused_port` **(I/O & Config Routines)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 8`, Test Assertions `test: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, pytest, pytest_asyncio.plugin, textwrap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/tests/modes/test_strict_mode.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.804)
- **Top Global Matches:** file_cluster_2: 5.804, file_cluster_15: 6.011, file_cluster_11: 6.881
- **Magnitude:** 55.7 | **LOC:** 227 | **CtrlFlow:** 7.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 12.932; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (7.7%), Complexity Load (formerly Cognitive Load) (3.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_strict_mode_marked_test_unmarked_fixture_warning` **(I/O & Config Routines)** (Impact: 6.4)
  * `test_strict_mode_marked_test_unmarked_autouse_fixture_warning` **(I/O & Config Routines)** (Impact: 6.4)
    * *Intent:* # autouse is not handled in any special way currently
  * `test_strict_mode_ignores_unmarked_fixture` **(I/O & Config Routines)** (Impact: 5.7)
  * `test_strict_mode_ignores_unmarked_coroutine` **(Compute Cores)** (Impact: 5.1)
  * `test_strict_mode_method_fixture` **(I/O & Config Routines)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 8`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, pytest, textwrap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/docs/concepts_module_scope_example.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.978)
- **Top Global Matches:** file_cluster_13: 7.978, file_cluster_10: 10.022, file_cluster_11: 10.132
- **Magnitude:** 55.42 | **LOC:** 18 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 12.932; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Debt Markers (formerly Tech Debt) (81.8%), Mutation Surface (formerly State Flux) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_remember_loop` **(Annotated & Test Methods)** (Impact: 1.1)
  * `test_runs_in_a_loop` **(Annotated & Test Methods)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Async & Concurrency (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` asyncio, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/docs/how-to-guides/module_scoped_loop_example.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 8.197)
- **Top Global Matches:** file_cluster_11: 8.197, file_cluster_15: 9.581, file_cluster_10: 9.633
- **Magnitude:** 50.4 | **LOC:** 18 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 12.932; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Debt Markers (formerly Tech Debt) (81.8%), Mutation Surface (formerly State Flux) (69.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_remember_loop` **(Interface Declarations)** (Impact: 1.1)
  * `test_assert_same_loop` **(Defensive Guards)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Async & Concurrency (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` asyncio, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/tests/test_subprocess.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.882)
- **Top Global Matches:** file_cluster_13: 7.882, file_cluster_2: 9.664, file_cluster_10: 9.733
- **Magnitude:** 45.5 | **LOC:** 18 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 12.932; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.3%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_subprocess` **(Annotated & Test Methods)** (Impact: 1.3)
    * *Intent:* """Starting a subprocess should be possible."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Async & Concurrency (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 2`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, asyncio.subprocess, pytest, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/tests/async_fixtures/test_async_fixtures_contextvars.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.979)
- **Top Global Matches:** file_cluster_13: 5.979, file_cluster_2: 6.489, file_cluster_11: 7.207
- **Magnitude:** 44.9 | **LOC:** 271 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 12.932; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.2%), Connectivity (formerly Api Exposure) (7.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_isolation_against_context_changes_in_async_tests` **(Annotated & Test Methods)** (Impact: 3.0)
  * `test_var_from_generator_reset_before_previous_fixture_cleanup` **(I/O & Config Routines)** (Impact: 2.8)
  * `test_var_from_fixture_reset_before_previous_fixture_cleanup` **(I/O & Config Routines)** (Impact: 2.8)
  * `test_var_previous_value_restored_after_fixture` **(I/O & Config Routines)** (Impact: 2.7)
  * `test_var_from_sync_generator_propagates_to_async` **(I/O & Config Routines)** (Impact: 2.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 10`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 10`, Test Assertions `test: 12`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, pytest, textwrap, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/tests/async_fixtures/test_async_fixtures.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.61)
- **Top Global Matches:** file_cluster_13: 7.61, file_cluster_10: 9.86, file_cluster_11: 9.938
- **Magnitude:** 43.02 | **LOC:** 40 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 12.932; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.1%), Connectivity (formerly Api Exposure) (9.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_async_fixture` **(Annotated & Test Methods)** (Impact: 1.9)
  * `async_fixture` **(Annotated & Test Methods)** (Impact: 1.5)
  * `async_fixture_method` **(Annotated & Test Methods)** (Impact: 1.5)
  * `test_async_fixture_method` **(Annotated & Test Methods)** (Impact: 1.5)
  * `mock` **(Annotated & Test Methods)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Async & Concurrency (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 11`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, asyncio, pytest, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/tests/test_asyncio_mark.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.301)
- **Top Global Matches:** file_cluster_2: 5.301, file_cluster_11: 6.615, file_cluster_15: 6.63
- **Magnitude:** 42.96 | **LOC:** 233 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 12.932; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.8%), Connectivity (formerly Api Exposure) (8.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_asyncio_marker_fallbacks_to_configured_default_loop_scope_if_not_set` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_asyncio_marker_uses_marker_loop_scope_even_if_config_is_set` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_asyncio_mark_on_async_generator_method_emits_warning_in_strict_mode` **(I/O & Config Routines)** (Impact: 2.5)
  * `test_asyncio_mark_on_async_generator_staticmethod_emits_warning_in_strict_mode` **(I/O & Config Routines)** (Impact: 2.5)
  * `test_asyncio_mark_on_async_generator_function_emits_warning_in_strict_mode` **(I/O & Config Routines)** (Impact: 2.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 9`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 11`, Test Assertions `test: 10`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, pytest, textwrap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/tests/test_asyncio_fixture.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.318)
- **Top Global Matches:** file_cluster_13: 7.318, file_cluster_10: 9.679, file_cluster_11: 9.733
- **Magnitude:** 42.58 | **LOC:** 69 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 12.932; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (37.3%), Connectivity (formerly Api Exposure) (9.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_sync_function_uses_async_fixture` **(Annotated & Test Methods)** (Impact: 2.7)
  * `test_bare_fixture` **(Annotated & Test Methods)** (Impact: 1.6)
  * `fixture_with_name` **(Annotated & Test Methods)** (Impact: 1.6)
  * `test_fixture_with_name` **(Annotated & Test Methods)** (Impact: 1.6)
  * `fixture_with_params` **(Annotated & Test Methods)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 22`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Test Assertions `test: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, asyncio, pytest, pytest_asyncio, textwrap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/tests/test_asyncio_debug.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.733)
- **Top Global Matches:** file_cluster_13: 5.733, file_cluster_2: 6.936, file_cluster_11: 7.563
- **Magnitude:** 39.7 | **LOC:** 217 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 12.932; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.0%), Connectivity (formerly Api Exposure) (8.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_asyncio_debug_disabled_via_config_option` **(State Mutators)** (Impact: 3.2)
  * `test_asyncio_debug_enabled_via_config_option` **(State Mutators)** (Impact: 3.1)
  * `test_asyncio_debug_multiple_test_functions` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_asyncio_debug_with_async_fixtures` **(I/O & Config Routines)** (Impact: 2.8)
  * `test_asyncio_debug_with_different_loop_scopes` **(Annotated & Test Methods)** (Impact: 2.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 8`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 7`, Test Assertions `test: 13`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, pytest, textwrap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/tests/test_set_event_loop.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.638)
- **Top Global Matches:** file_cluster_13: 6.638, file_cluster_2: 6.903, file_cluster_15: 7.519
- **Magnitude:** 34.74 | **LOC:** 372 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 12.932; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.5%), Connectivity (formerly Api Exposure) (6.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_shared_loop_with_multiple_fixtures_preservation` **(Many-Argument Workhorses)** (Impact: 5.2)
  * `test_shared_loop_with_fixture_preservation` **(Many-Argument Workhorses)** (Impact: 4.5)
  * `test_original_shared_loop_is_reinstated_not_fresh_loop` **(Many-Argument Workhorses)** (Impact: 4.2)
  * `test_set_event_loop_none` **(Many-Argument Workhorses)** (Impact: 3.9)
  * `test_set_event_loop_none_class` **(State Mutators)** (Impact: 3.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 2`, Test Assertions `test: 26`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, pytest, sys, textwrap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/docs/how-to-guides/class_scoped_loop_example.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.78)
- **Top Global Matches:** file_cluster_13: 8.78, file_cluster_15: 9.058, file_cluster_11: 9.543
- **Magnitude:** 34.18 | **LOC:** 15 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 12.932; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Debt Markers (formerly Tech Debt) (81.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_remember_loop` **(Parameter Forwarders)** (Impact: 1.5)
  * `test_assert_same_loop` **(Defensive Guards)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Async & Concurrency (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` asyncio, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/docs/reference/markers/class_scoped_loop_strict_mode_example.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.78)
- **Top Global Matches:** file_cluster_13: 8.78, file_cluster_15: 9.058, file_cluster_11: 9.543
- **Magnitude:** 34.18 | **LOC:** 15 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 12.932; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Debt Markers (formerly Tech Debt) (81.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_remember_loop` **(Parameter Forwarders)** (Impact: 1.5)
  * `test_this_runs_in_same_loop` **(Defensive Guards)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Async & Concurrency (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` asyncio, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/tests/test_skips.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.759)
- **Top Global Matches:** file_cluster_2: 5.759, file_cluster_11: 6.718, file_cluster_13: 6.761
- **Magnitude:** 31.54 | **LOC:** 147 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 12.932; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.4%), Connectivity (formerly Api Exposure) (8.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_skip_in_module_does_not_skip_package` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_asyncio_strict_mode_skip` **(I/O & Config Routines)** (Impact: 2.3)
  * `test_asyncio_strict_mode_module_level_skip` **(I/O & Config Routines)** (Impact: 2.3)
  * `test_asyncio_auto_mode_skip` **(I/O & Config Routines)** (Impact: 2.2)
  * `test_asyncio_auto_mode_module_level_skip` **(I/O & Config Routines)** (Impact: 2.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 8`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, pytest, textwrap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/docs/reference/markers/class_scoped_loop_with_fixture_strict_mode_example.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.736)
- **Top Global Matches:** file_cluster_13: 7.736, file_cluster_11: 9.822, file_cluster_10: 9.9
- **Magnitude:** 29.52 | **LOC:** 18 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 12.932; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.4%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_runs_is_same_loop_as_fixture` **(Defensive Guards)** (Impact: 1.8)
  * `my_fixture` **(Annotated & Test Methods)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Async & Concurrency (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` asyncio, pytest, pytest_asyncio
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/tests/modes/test_auto_mode.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.771)
- **Top Global Matches:** file_cluster_2: 5.771, file_cluster_11: 6.713, file_cluster_13: 6.754
- **Magnitude:** 28.58 | **LOC:** 157 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 12.932; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.4%), Connectivity (formerly Api Exposure) (7.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_auto_mode_static_method_fixture` **(I/O & Config Routines)** (Impact: 2.8)
  * `test_auto_mode_cfg` **(I/O & Config Routines)** (Impact: 2.7)
  * `test_auto_mode_method_fixture` **(I/O & Config Routines)** (Impact: 2.7)
  * `test_auto_mode_async_fixture` **(I/O & Config Routines)** (Impact: 2.6)
  * `test_auto_mode_static_method` **(I/O & Config Routines)** (Impact: 2.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 7`, Test Assertions `test: 7`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, pytest, textwrap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_asyncio-1.3.0/tests/hypothesis/test_base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.389)
- **Top Global Matches:** file_cluster_13: 6.389, file_cluster_2: 8.46, file_cluster_11: 8.627
- **Magnitude:** 28.48 | **LOC:** 93 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 12.932; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.8%), Connectivity (formerly Api Exposure) (7.9%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_sync_not_auto_marked` **(I/O & Config Routines)** (Impact: 2.6)
    * *Intent:* """Assert that synchronous Hypothesis functions are not marked with asyncio"""
  * `test_async_auto_marked` **(I/O & Config Routines)** (Impact: 2.4)
  * `test_hypothesis_given_decorator_before_asyncio_mark` **(I/O & Config Routines)** (Impact: 2.3)
  * `test_mark_and_parametrize` **(Annotated & Test Methods)** (Impact: 1.9)
  * `test_mark_outer` **(Annotated & Test Methods)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Async & Concurrency (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 5`, Test Assertions `test: 10`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.932
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, hypothesis, pytest, textwrap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `pytest_asyncio-1.3.0/docs/reference/markers/function_scoped_loop_pytestmark_strict_mode_example.py` (PYTHON) | Magnitude: 17.2 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Async & Concurrency (concurrency: 4), Test Assertions (test: 3), Imports & Includes (import: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `pytest_asyncio-1.3.0/tests/test_package.py` (PYTHON) | Magnitude: 2.16 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Defensive Checks (assert/try/guards) (safety: 1)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pytest_asyncio-1.3.0/pytest_asyncio/__init__.py` -> **Severity: 0.007** (Bridge: 0.0002 * Flux: 31.0026%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py` -> **Severity: 6.628** (Embedded: 0.1061 * Error Risk: 62.4476%)
- `pytest_asyncio-1.3.0/pytest_asyncio/__init__.py` -> **Severity: 4.529** (Embedded: 0.0896 * Error Risk: 50.5714%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py` -> **Severity: 7199.534** (Blast Radius: 95.105 * Doc Risk: 75.7009%)
- `pytest_asyncio-1.3.0/docs/concepts_concurrent_execution_example.py` -> **Severity: 1293.2** (Blast Radius: 12.932 * Doc Risk: 100.0%)
- `pytest_asyncio-1.3.0/docs/concepts_function_scope_example.py` -> **Severity: 1293.2** (Blast Radius: 12.932 * Doc Risk: 100.0%)
- `pytest_asyncio-1.3.0/docs/concepts_module_scope_example.py` -> **Severity: 1293.2** (Blast Radius: 12.932 * Doc Risk: 100.0%)
- `pytest_asyncio-1.3.0/docs/how-to-guides/change_fixture_loop_example.py` -> **Severity: 1293.2** (Blast Radius: 12.932 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1007 call pairs -- scoped 6.0%, unique 0.0%, ambiguous 0.2%, external 93.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 1007 | 6.0% | 0.0% | 0.2% | 93.8% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 50 source files by call graph, 0 headers by include count, 18 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pytest_asyncio-1.3.0/pytest_asyncio/plugin.py` | 6 | 3 | 7 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 46 | 46 | 0 |
| _pytest | 1 | 2 | 0 |
| backports | 1 | 1 | 0 |
| packaging | 1 | 1 | 0 |
| pluggy | 1 | 1 | 0 |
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
