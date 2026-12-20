# ARCHITECTURAL_BRIEF: pytest-cov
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
- **Scope:** 25 analyzed artifact(s), 2425 LOC.
- **Load-bearing artifact:** `pytest_cov-7.1.0/src/pytest_cov/__init__.py` -- 2 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pytest_cov-7.1.0/src/pytest_cov/engine.py` -- pulls in 16 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pytest_cov-7.1.0/tests/test_pytest_cov.py` at magnitude 653.86 (structural weight, not risk).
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
| Analyzed Artifacts (Scanned) | 25 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 36 |
| Total LOC | 2425 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 41.0% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.0 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.3333 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 15 | 2049 | 60.0% |
| MARKDOWN | 4 | 0 | 16.0% |
| YAML | 3 | 376 | 12.0% |
| PLAINTEXT | 3 | 0 | 12.0% |

## 4.1 SOURCE ENCODINGS
All 25 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 72%, Large Core Modules (2) 12%, Declarative / Non-Code 8%, Large Core Modules (3) 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 18 | 72.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 7 | 28.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 36*

**Composition by Extension & Reason:**
- `.rst`: 20x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.ini`: 4x Excluded (Unsupported Extension: '.ini')
- `.toml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 69.3 | 15.1 | 4.8 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 75.8 | 34.0 | 47.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 9.5 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 57.3 | 12.2 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 24.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 68.0 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 24 | 5 | 2 | `pytest_cov-7.1.0/tests/test_pytest_cov.py` |
| cleanup | 8 | 2 | 0 | `pytest_cov-7.1.0/tests/test_pytest_cov.py` |
| guards | 171 | 7 | 15 | `pytest_cov-7.1.0/tests/test_pytest_cov.py` |
| danger | 26 | 5 | 5 | `pytest_cov-7.1.0/src/pytest_cov/plugin.py` |
| concurrency | 6 | 3 | 1 | `pytest_cov-7.1.0/src/pytest_cov/plugin.py` |
| connectivity | 184 | 12 | 25 | `pytest_cov-7.1.0/tests/test_pytest_cov.py` |
| io | 82 | 6 | 5 | `pytest_cov-7.1.0/tests/test_pytest_cov.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 5 | 1 | 0 | `pytest_cov-7.1.0/ci/bootstrap.py` |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 3 | 2 | 0 | `pytest_cov-7.1.0/src/pytest_cov/plugin.py` |
| events | 1 | 1 | 0 | `pytest_cov-7.1.0/.github/dependabot.yml` |
| tests | 158 | 6 | 8 | `pytest_cov-7.1.0/tests/test_pytest_cov.py` |
| docs | 60 | 6 | 10 | `pytest_cov-7.1.0/tests/test_pytest_cov.py` |
| debt | 13 | 3 | 2 | `pytest_cov-7.1.0/ci/bootstrap.py` |
| mutation | 935 | 13 | 130 | `pytest_cov-7.1.0/tests/test_pytest_cov.py` |
| dead_code | 107 | 6 | 1 | `pytest_cov-7.1.0/tests/test_pytest_cov.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 4 | 1 | 0 | `pytest_cov-7.1.0/ci/bootstrap.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pytest_cov-7.1.0/tests/test_pytest_cov.py` (Hits: 50)
- `pytest_cov-7.1.0/src/pytest_cov/engine.py` (Hits: 16)
- `pytest_cov-7.1.0/ci/bootstrap.py` (Hits: 5)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`pytest_cov-7.1.0/src/pytest_cov/__init__.py`) — 2 inbound connections
2. **engine.py** (`pytest_cov-7.1.0/src/pytest_cov/engine.py`) — 1 inbound connections
3. **plugin.py** (`pytest_cov-7.1.0/src/pytest_cov/plugin.py`) — 1 inbound connections
4. **bug_report.md** (`pytest_cov-7.1.0/.github/ISSUE_TEMPLATE/bug_report.md`) — 0 inbound connections
5. **feature_request.md** (`pytest_cov-7.1.0/.github/ISSUE_TEMPLATE/feature_request.md`) — 0 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **engine.py** (`pytest_cov-7.1.0/src/pytest_cov/engine.py`) — 16 outbound dependencies
2. **plugin.py** (`pytest_cov-7.1.0/src/pytest_cov/plugin.py`) — 15 outbound dependencies
3. **test_pytest_cov.py** (`pytest_cov-7.1.0/tests/test_pytest_cov.py`) — 13 outbound dependencies
4. **test.yml** (`pytest_cov-7.1.0/.github/workflows/test.yml`) — 5 outbound dependencies
5. **test.yml** (`pytest_cov-7.1.0/ci/templates/.github/workflows/test.yml`) — 5 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `summary` **(Many-Argument Workhorses)** (@ `pytest_cov-7.1.0/src/pytest_cov/engine.py`) -> Impact: **46.1** | LOC: 90
  * *Intent:* """Produce coverage reports."""
- `pytest_runtestloop` **(Compute Cores)** (@ `pytest_cov-7.1.0/src/pytest_cov/plugin.py`) -> Impact: **34.1** | LOC: 59
  * *Intent:* # we need to wrap pytest_runtestloop. by the time pytest_sessionfinish # runs, it's too late to set testsfailed
- `__init__` **(Stateful Encapsulated Methods)** (@ `pytest_cov-7.1.0/src/pytest_cov/plugin.py`) -> Impact: **26.4** | LOC: 39
  * *Intent:* """Creates a coverage pytest plugin. We read the rc file that coverage uses to get the data file name. This is needed since we give coverage through i...
- `pytest_terminal_summary` **(Compute Cores)** (@ `pytest_cov-7.1.0/src/pytest_cov/plugin.py`) -> Impact: **20.7** | LOC: 32
- `__call__` **(Many-Argument Workhorses)** (@ `pytest_cov-7.1.0/src/pytest_cov/plugin.py`) -> Impact: **12.7** | LOC: 9
- `pytest_load_initial_conftests` **(Compute Cores)** (@ `pytest_cov-7.1.0/src/pytest_cov/plugin.py`) -> Impact: **12.7** | LOC: 14
- `sep` **(Many-Argument Workhorses)** (@ `pytest_cov-7.1.0/src/pytest_cov/engine.py`) -> Impact: **12.4** | LOC: 25
- `start` **(Stateful Encapsulated Methods)** (@ `pytest_cov-7.1.0/src/pytest_cov/plugin.py`) -> Impact: **12.0** | LOC: 17
  * *Intent:* # worker is started in pytest hook
- `pytest_sessionstart` **(Stateful Encapsulated Methods)** (@ `pytest_cov-7.1.0/src/pytest_cov/plugin.py`) -> Impact: **9.7** | LOC: 21
  * *Intent:* """At session start determine our implementation and delegate to it."""
- `validate_report` **(Compute Cores)** (@ `pytest_cov-7.1.0/src/pytest_cov/plugin.py`) -> Impact: **9.6** | LOC: 23

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pytest_cov-7.1.0/tests` | 4 | 720.3 | 6.14% | 0.0% |
| `pytest_cov-7.1.0/src/pytest_cov` | 3 | 717.62 | 34.51% | 0.0% |
| `pytest_cov-7.1.0/ci` | 2 | 52.58 | 34.63% | 0.0% |
| `pytest_cov-7.1.0/docs` | 3 | 49.88 | 17.33% | 0.0% |
| `pytest_cov-7.1.0/.github` | 1 | 15.2 | 0.0% | 0.0% |
| `pytest_cov-7.1.0/examples/src-layout` | 1 | 13.64 | 0.0% | 0.0% |
| `pytest_cov-7.1.0/examples/adhoc-layout` | 1 | 13.12 | 0.0% | 0.0% |
| `pytest_cov-7.1.0/.github/workflows` | 1 | 11.0 | 4.93% | 0.0% |
| `pytest_cov-7.1.0/ci/templates/.github/workflows` | 1 | 8.32 | 6.38% | 0.0% |
| `pytest_cov-7.1.0/examples/adhoc-layout/example` | 1 | 5.74 | 5.52% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `pytest_cov-7.1.0/ci/bootstrap.py` -> **100.0%** Exposure
- `pytest_cov-7.1.0/docs/conf.py` -> **100.0%** Exposure
- `pytest_cov-7.1.0/src/pytest_cov/engine.py` -> **100.0%** Exposure
- `pytest_cov-7.1.0/src/pytest_cov/plugin.py` -> **100.0%** Exposure
- `pytest_cov-7.1.0/src/pytest_cov/__init__.py` -> **16.7982%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pytest_cov-7.1.0/tests/test_pytest_cov.py` -> **86** Orphaned Functions | **0** Duplicates
- `pytest_cov-7.1.0/tests/contextful.py` -> **17** Orphaned Functions | **0** Duplicates
- `pytest_cov-7.1.0/examples/adhoc-layout/example/__init__.py` -> **0** Orphaned Functions | **2** Duplicates
- `pytest_cov-7.1.0/examples/src-layout/src/example/__init__.py` -> **0** Orphaned Functions | **2** Duplicates
- `pytest_cov-7.1.0/examples/adhoc-layout/tests/test_example.py` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `64` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pytest_cov-7.1.0/tests/test_pytest_cov.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.457)
- **Top Global Matches:** file_cluster_15: 7.457, file_cluster_12: 8.042, file_cluster_13: 8.046
- **Magnitude:** 653.86 | **LOC:** 2052 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 34.957; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.4%), Complexity Load (formerly Cognitive Load) (19.9%), Connectivity (formerly Api Exposure) (11.9%)
- **Documentation Coverage:** 98.9362% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_dynamic_context` **(Many-Argument Workhorses)** (Impact: 7.6)
  * `test_contexts` **(Defensive Guards)** (Impact: 7.5)
  * `find_labels` **(Compute Cores)** (Impact: 5.6)
  * `test_dist_combine_racecondition` **(Defensive Guards)** (Impact: 5.4)
  * `test_invalid_coverage_source` **(Defensive Guards)** (Impact: 5.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 290
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 244`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 260`, Unreferenced Definitions `unreferenced_by_name: 86`
* *Architecture:* File & Network I/O `io: 50`, Public / Exported Surface `api: 94`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 120`, Documentation Blocks `doc: 25`, Test Assertions `test: 122`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 34.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` collections, coverage, glob, itertools, os, pathlib, platform, process_tests...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_cov-7.1.0/src/pytest_cov/plugin.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.323)
- **Top Global Matches:** file_cluster_12: 7.323, file_cluster_4: 7.36, file_cluster_16: 8.139
- **Magnitude:** 401.98 | **LOC:** 472 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **15**; blast radius 64.67; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.6%), Complexity Load (formerly Cognitive Load) (56.4%)
- **Documentation Coverage:** 67.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pytest_runtestloop` **(Compute Cores)** (Impact: 34.1)
    * *Intent:* # we need to wrap pytest_runtestloop. by the time pytest_sessionfinish # runs, it's too late to set ...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 26.4)
    * *Intent:* """Creates a coverage pytest plugin. We read the rc file that coverage uses to get the data file nam...
  * `pytest_terminal_summary` **(Compute Cores)** (Impact: 20.7)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 12.7)
  * `pytest_load_initial_conftests` **(Compute Cores)** (Impact: 12.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 165
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 71`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 25`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 10`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 64.67
  * `Betweenness (structural):` 0.003623 | `Closeness (structural):` 0.041667
  * `Imports (Out-Degree: 2):` .CovDisabledWarning, .CovReportWarning, .PytestCovWarning, .engine, argparse, coverage.exceptions, coverage.misc, coverage.results...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pytest_cov-7.1.0/src/pytest_cov/engine.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.774)
- **Top Global Matches:** file_cluster_12: 7.774, file_cluster_4: 8.346, file_cluster_15: 9.569
- **Magnitude:** 294.48 | **LOC:** 438 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **16**; blast radius 48.7; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.4%), Connectivity (formerly Api Exposure) (57.3%)
- **Documentation Coverage:** 57.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `summary` **(Many-Argument Workhorses)** (Impact: 46.1)
    * *Intent:* """Produce coverage reports."""
  * `sep` **(Many-Argument Workhorses)** (Impact: 12.4)
  * `start` **(Compute Cores)** (Impact: 8.4)
    * *Intent:* # Determine whether we are collocated with master. self.is_collocated = ( socket.gethostname() == se...
  * `testnodedown` **(Many-Argument Workhorses)** (Impact: 7.5)
    * *Intent:* """Collect data file name from worker."""
  * `finish` **(I/O & Config Routines)** (Impact: 5.8)
    * *Intent:* """Stop coverage and send relevant info back to the master."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 136
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 74`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 26`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 14`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 48.7
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.055556
  * `Imports (Out-Degree: 1):` .CentralCovContextWarning, .DistCovError, argparse, contextlib, coverage, coverage.data, coverage.sqldata, functools...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pytest_cov-7.1.0/tests/contextful.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.152)
- **Top Global Matches:** file_cluster_12: 8.152, file_cluster_13: 8.545, file_cluster_15: 9.597
- **Magnitude:** 59.74 | **LOC:** 114 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 34.957; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (26.5%), Connectivity (formerly Api Exposure) (13.2%), Complexity Load (formerly Cognitive Load) (4.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `more_data` **(Annotated & Test Methods)** (Impact: 2.9)
  * `test_06` **(Defensive Guards)** (Impact: 1.8)
  * `test_11` **(Annotated & Test Methods)** (Impact: 1.8)
  * `test_12` **(Annotated & Test Methods)** (Impact: 1.8)
  * `test_13` **(Annotated & Test Methods)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Test Assertions `test: 24`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` pytest, typing, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_cov-7.1.0/ci/bootstrap.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.036)
- **Top Global Matches:** file_cluster_15: 8.036, file_cluster_2: 9.25, file_cluster_9: 9.544
- **Magnitude:** 51.58 | **LOC:** 82 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 34.957; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (75.8%), Complexity Load (formerly Cognitive Load) (69.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 7.5)
  * `exec_in_env` **(Defensive Guards)** (Impact: 6.2)
  * `check_call` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 10 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 12`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 3`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` jinja2, os, pathlib, subprocess, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_cov-7.1.0/docs/conf.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 1.923)
- **Top Global Matches:** file_cluster_2: 1.923, file_cluster_17: 4.786, file_cluster_13: 5.831
- **Magnitude:** 47.88 | **LOC:** 51 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.957; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.4%), Complexity Load (formerly Cognitive Load) (52.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 1`
* *Risk/State:* State Mutation `state_mutation: 24`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` os
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_cov-7.1.0/src/pytest_cov/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.508)
- **Top Global Matches:** file_cluster_2: 5.508, file_cluster_13: 6.233, file_cluster_17: 6.256
- **Magnitude:** 21.16 | **LOC:** 42 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 117.581; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.3%), Mutation Surface (formerly State Flux) (16.8%), Connectivity (formerly Api Exposure) (9.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 7`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 117.581
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.09375
  * `Imports (Out-Degree: 0):` pytest
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pytest_cov-7.1.0/.github/dependabot.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.194)
- **Top Global Matches:** file_cluster_2: 3.194, file_cluster_17: 5.491, file_cluster_13: 6.701
- **Magnitude:** 15.2 | **LOC:** 14 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_cov-7.1.0/examples/src-layout/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.232)
- **Top Global Matches:** file_cluster_2: 3.232, file_cluster_17: 4.837, file_cluster_13: 5.461
- **Magnitude:** 13.64 | **LOC:** 9 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.957; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` setuptools
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_cov-7.1.0/examples/adhoc-layout/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.367)
- **Top Global Matches:** file_cluster_2: 3.367, file_cluster_17: 4.893, file_cluster_13: 5.491
- **Magnitude:** 13.12 | **LOC:** 8 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.957; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` setuptools
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_cov-7.1.0/.github/workflows/test.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.186)
- **Top Global Matches:** file_cluster_2: 5.186, file_cluster_11: 5.208, file_cluster_17: 6.8
- **Magnitude:** 11.0 | **LOC:** 259 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 34.957; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (9.6%), Complexity Load (formerly Cognitive Load) (4.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `install dependencies` **(I/O & Config Routines)** (Impact: 1.4)
  * `Install dependencies` **(I/O & Config Routines)** (Impact: 1.2)
  * `Examples` **(I/O & Config Routines)** (Impact: 1.2)
  * `test` **(Interface Declarations)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* File & Network I/O `io: 3`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` cache@v5, checkout@v5, checkout@v6, setup-python@v6, v1
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_cov-7.1.0/ci/templates/.github/workflows/test.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 4.957)
- **Top Global Matches:** file_cluster_11: 4.957, file_cluster_2: 5.411, file_cluster_15: 6.767
- **Magnitude:** 8.32 | **LOC:** 125 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 34.957; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (11.4%), Complexity Load (formerly Cognitive Load) (6.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `install dependencies` **(I/O & Config Routines)** (Impact: 1.4)
  * `Install dependencies` **(I/O & Config Routines)** (Impact: 1.2)
  * `Examples` **(I/O & Config Routines)** (Impact: 1.2)
  * `test` **(Interface Declarations)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* File & Network I/O `io: 3`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` cache@v5, checkout@v5, checkout@v6, setup-python@v6, v1
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_cov-7.1.0/examples/adhoc-layout/example/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.626)
- **Top Global Matches:** file_cluster_15: 6.626, file_cluster_2: 7.71, file_cluster_11: 7.743
- **Magnitude:** 5.74 | **LOC:** 14 | **CtrlFlow:** 28.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.957; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (34.1%), Complexity Load (formerly Cognitive Load) (5.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add` **(Parameter Forwarders)** (Impact: 1.8)
  * `add` **(Parameter Forwarders)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` platform
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_cov-7.1.0/examples/src-layout/src/example/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.626)
- **Top Global Matches:** file_cluster_15: 6.626, file_cluster_2: 7.71, file_cluster_11: 7.743
- **Magnitude:** 5.74 | **LOC:** 14 | **CtrlFlow:** 28.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.957; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (34.1%), Complexity Load (formerly Cognitive Load) (6.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add` **(Parameter Forwarders)** (Impact: 1.8)
  * `add` **(Parameter Forwarders)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` platform
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_cov-7.1.0/tests/conftest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.724)
- **Top Global Matches:** file_cluster_15: 5.724, file_cluster_11: 6.868, file_cluster_2: 7.114
- **Magnitude:** 3.54 | **LOC:** 3 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pytest_configure` **(Parameter Forwarders)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_cov-7.1.0/tests/helper.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 4.012)
- **Top Global Matches:** file_cluster_11: 4.012, file_cluster_2: 6.856, file_cluster_15: 7.071
- **Magnitude:** 3.16 | **LOC:** 4 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_stuff` **(Interface Declarations)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_cov-7.1.0/examples/adhoc-layout/tests/test_example.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 8.413)
- **Top Global Matches:** file_cluster_11: 8.413, file_cluster_15: 8.454, file_cluster_2: 8.482
- **Magnitude:** 2.18 | **LOC:** 7 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.957; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_add` **(Defensive Guards)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` example
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_cov-7.1.0/examples/src-layout/tests/test_example.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 8.413)
- **Top Global Matches:** file_cluster_11: 8.413, file_cluster_15: 8.454, file_cluster_2: 8.482
- **Magnitude:** 2.18 | **LOC:** 7 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.957; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_add` **(Defensive Guards)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` example
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_cov-7.1.0/.github/ISSUE_TEMPLATE/bug_report.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 32 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_cov-7.1.0/.github/ISSUE_TEMPLATE/feature_request.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 19 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_cov-7.1.0/.github/ISSUE_TEMPLATE/support_request.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 41 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_cov-7.1.0/SECURITY.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 6 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_cov-7.1.0/ci/requirements.txt` (PLAINTEXT | Tier 2)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 5 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_cov-7.1.0/docs/requirements.txt` (PLAINTEXT | Tier 2)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 4 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytest_cov-7.1.0/docs/spelling_wordlist.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 12 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `pytest_cov-7.1.0/examples/adhoc-layout/tests/test_example.py` (PYTHON) | Magnitude: 2.18 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Defensive Checks (assert/try/guards) (safety: 2), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1)
- `pytest_cov-7.1.0/examples/src-layout/tests/test_example.py` (PYTHON) | Magnitude: 2.18 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Defensive Checks (assert/try/guards) (safety: 2), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `pytest_cov-7.1.0/src/pytest_cov/plugin.py` (PYTHON) | Magnitude: 401.98 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 315), Variable Declarations (core_var_decl: 96), snake_case Names (design_snake_case: 94), Structural Keywords (return/def/void/export) (structural_boundaries: 92)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `pytest_cov-7.1.0/.github/workflows/test.yml` (YAML) | Magnitude: 11.0 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 247), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Calls & Signatures With Arguments (args: 8), Imports & Includes (import: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pytest_cov-7.1.0/src/pytest_cov/plugin.py` -> **Severity: 0.362** (Bridge: 0.0036 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pytest_cov-7.1.0/src/pytest_cov/__init__.py` -> **Severity: 4.527** (Embedded: 0.0938 * Error Risk: 48.2864%)
- `pytest_cov-7.1.0/src/pytest_cov/engine.py` -> **Severity: 3.911** (Embedded: 0.0556 * Error Risk: 70.4008%)
- `pytest_cov-7.1.0/src/pytest_cov/plugin.py` -> **Severity: 2.901** (Embedded: 0.0417 * Error Risk: 69.6285%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pytest_cov-7.1.0/src/pytest_cov/plugin.py` -> **Severity: 4388.319** (Blast Radius: 64.67 * Doc Risk: 67.8571%)
- `pytest_cov-7.1.0/ci/bootstrap.py` -> **Severity: 3495.7** (Blast Radius: 34.957 * Doc Risk: 100.0%)
- `pytest_cov-7.1.0/examples/adhoc-layout/example/__init__.py` -> **Severity: 3495.7** (Blast Radius: 34.957 * Doc Risk: 100.0%)
- `pytest_cov-7.1.0/examples/adhoc-layout/tests/test_example.py` -> **Severity: 3495.7** (Blast Radius: 34.957 * Doc Risk: 100.0%)
- `pytest_cov-7.1.0/examples/src-layout/src/example/__init__.py` -> **Severity: 3495.7** (Blast Radius: 34.957 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 9 literal sites + 5 sites through wrappers = 14

- `check_call` (function, debug_prints, primitive): 5 call sites in 1 files -- `pytest_cov-7.1.0/ci/bootstrap.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 707 call pairs -- scoped 5.2%, unique 0.0%, ambiguous 4.2%, external 90.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 707 | 5.2% | 0.0% | 4.2% | 90.5% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 13 source files by call graph, 0 headers by include count, 12 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pytest_cov-7.1.0/src/pytest_cov/engine.py` | 2 | 27 | 4 |
| `pytest_cov-7.1.0/src/pytest_cov/plugin.py` | 1 | 1 | 2 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 4 | 4 | 0 |
| coverage | 3 | 7 | 0 |
| setuptools | 2 | 2 | 0 |
| jinja2 | 1 | 1 | 0 |
| process_tests | 1 | 1 | 0 |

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
