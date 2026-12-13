# ARCHITECTURAL_BRIEF: virtualenv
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
- **Scope:** 165 analyzed artifact(s), 10925 LOC.
- **Load-bearing artifact:** `virtualenv-21.2.0/src/virtualenv/config/cli/parser.py` -- 22 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `virtualenv-21.2.0/tests/unit/create/test_creator.py` -- pulls in 30 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `virtualenv-21.2.0/tests/unit/create/test_creator.py` at magnitude 710.74 (structural weight, not risk).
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
| Total Artifacts | 179 |
| Analyzed Artifacts (Scanned) | 165 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 14 |
| Total LOC | 10925 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 92.2% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5182 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1968 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 7.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.4894 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 6 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 149 | 10040 | 90.3% |
| JSON | 7 | 437 | 4.2% |
| BATCH | 3 | 72 | 1.8% |
| SHELL | 2 | 183 | 1.2% |
| C | 2 | 61 | 1.2% |
| MARKDOWN | 1 | 0 | 0.6% |
| POWERSHELL | 1 | 132 | 0.6% |

## 4.1 SOURCE ENCODINGS
All 165 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 19%, Large Core Modules (2) 16%, Large Core Modules (3) 16%, Parameter Forwarders Files 12%, Encapsulated Accessors Files 12%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 164 | 99.4% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1 | 0.6% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 14*

**Composition by Extension & Reason:**
- `.whl`: 5x Excluded (Unsupported Extension: '.whl')
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.toml`: 2x Excluded (Unsupported Extension: '.toml')
- `.csh`: 1x Excluded (Saturation: Line 8 exceeds 500 chars)
- `.nu`: 1x Excluded (Unsupported Extension: '.nu')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 31.8 | 23.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 91.7 | 50.5 | 56.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 2.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 10.0 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 94.3 | 25.3 | 9.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 99.8 | 1.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 45.4 | 16.8 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 14.9 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 68.9 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 482 | 78 | 7 | `virtualenv-21.2.0/tests/unit/create/test_creator.py` |
| cleanup | 154 | 49 | 3 | `virtualenv-21.2.0/tasks/make_zipapp.py` |
| guards | 948 | 104 | 17 | `virtualenv-21.2.0/tests/unit/seed/wheels/test_periodic_update.py` |
| danger | 681 | 101 | 13 | `virtualenv-21.2.0/src/virtualenv/create/via_global_ref/builtin/cpython/mac_os.py` |
| concurrency | 180 | 36 | 4 | `virtualenv-21.2.0/src/virtualenv/util/lock.py` |
| connectivity | 1018 | 134 | 15 | `virtualenv-21.2.0/tests/unit/create/test_creator.py` |
| io | 209 | 56 | 4 | `virtualenv-21.2.0/tests/unit/create/test_creator.py` |
| crypto | 2 | 2 | 0 | `virtualenv-21.2.0/src/virtualenv/app_data/via_disk_folder.py` |
| ipc | 78 | 27 | 1 | `virtualenv-21.2.0/tests/unit/create/test_creator.py` |
| time | 84 | 4 | 0 | `virtualenv-21.2.0/tests/unit/seed/wheels/test_periodic_update.py` |
| serialization | 15 | 9 | 0 | `virtualenv-21.2.0/tests/unit/create/test_creator.py` |
| regex | 9 | 6 | 0 | `virtualenv-21.2.0/src/virtualenv/create/via_global_ref/builtin/cpython/common.py` |
| events | 69 | 24 | 1 | `virtualenv-21.2.0/src/virtualenv/seed/wheels/periodic_update.py` |
| tests | 555 | 44 | 9 | `virtualenv-21.2.0/tests/unit/create/test_creator.py` |
| docs | 170 | 64 | 3 | `virtualenv-21.2.0/src/virtualenv/app_data/base.py` |
| debt | 56 | 17 | 1 | `virtualenv-21.2.0/tasks/make_zipapp.py` |
| mutation | 4731 | 136 | 66 | `virtualenv-21.2.0/tests/unit/create/test_creator.py` |
| dead_code | 240 | 47 | 5 | `virtualenv-21.2.0/tests/unit/create/test_creator.py` |
| credential | 6 | 6 | 0 | `virtualenv-21.2.0/src/virtualenv/create/via_global_ref/builtin/cpython/common.py` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.5**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `virtualenv-21.2.0/tests/unit/create/test_creator.py` (Hits: 31)
- `virtualenv-21.2.0/tasks/make_zipapp.py` (Hits: 12)
- `virtualenv-21.2.0/tests/unit/test_util.py` (Hits: 12)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **parser.py** (`virtualenv-21.2.0/src/virtualenv/config/cli/parser.py`) — 22 inbound connections
2. **creator.py** (`virtualenv-21.2.0/src/virtualenv/create/creator.py`) — 21 inbound connections
3. **__init__.py** (`virtualenv-21.2.0/src/virtualenv/run/__init__.py`) — 21 inbound connections
4. **info.py** (`virtualenv-21.2.0/src/virtualenv/info.py`) — 18 inbound connections
5. **via_template.py** (`virtualenv-21.2.0/src/virtualenv/activation/via_template.py`) — 14 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_creator.py** (`virtualenv-21.2.0/tests/unit/create/test_creator.py`) — 30 outbound dependencies
2. **periodic_update.py** (`virtualenv-21.2.0/src/virtualenv/seed/wheels/periodic_update.py`) — 24 outbound dependencies
3. **via_app_data.py** (`virtualenv-21.2.0/src/virtualenv/seed/embed/via_app_data/via_app_data.py`) — 22 outbound dependencies
4. **make_zipapp.py** (`virtualenv-21.2.0/tasks/make_zipapp.py`) — 20 outbound dependencies
5. **test_periodic_update.py** (`virtualenv-21.2.0/tests/unit/seed/wheels/test_periodic_update.py`) — 20 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `test_create_no_seed` **(Many-Argument Workhorses)** (@ `virtualenv-21.2.0/tests/unit/create/test_creator.py`) -> Impact: **79.6** | LOC: 110
- `_run_do_update` **(Many-Argument Workhorses)** (@ `virtualenv-21.2.0/src/virtualenv/seed/wheels/periodic_update.py`) -> Impact: **69.6** | LOC: 70
- `test_base_bootstrap_via_pip_invoke` **(Many-Argument Workhorses)** (@ `virtualenv-21.2.0/tests/unit/seed/embed/test_pip_invoke.py`) -> Impact: **45.5** | LOC: 77
- `periodic_update` **(Many-Argument Workhorses)** (@ `virtualenv-21.2.0/src/virtualenv/seed/wheels/periodic_update.py`) -> Impact: **43.9** | LOC: 37
- `write_packages_to_zipapp` **(Many-Argument Workhorses)** (@ `virtualenv-21.2.0/tasks/make_zipapp.py`) -> Impact: **38.6** | LOC: 38
- `get_dependencies` **(Compute Cores)** (@ `virtualenv-21.2.0/tasks/make_zipapp.py`) -> Impact: **34.9** | LOC: 40
- `run` **(I/O & Config Routines)** (@ `virtualenv-21.2.0/tasks/upgrade_wheels.py`) -> Impact: **34.8** | LOC: 95
- `_builtin_change_mach_o` **(Stateful Encapsulated Methods)** (@ `virtualenv-21.2.0/src/virtualenv/create/via_global_ref/builtin/cpython/mac_os.py`) -> Impact: **33.3** | LOC: 128
- `for_interpreter` **(Defensive Guards)** (@ `virtualenv-21.2.0/src/virtualenv/run/plugin/creators.py`) -> Impact: **29.3** | LOC: 32
- `_sources_can_be_applied` **(Stateful Encapsulated Methods)** (@ `virtualenv-21.2.0/src/virtualenv/create/via_global_ref/builtin/via_global_self_do.py`) -> Impact: **29.0** | LOC: 20

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `virtualenv-21.2.0/tasks` | 5 | 994.52 | 67.68% | 26.22% |
| `virtualenv-21.2.0/src/virtualenv/seed/wheels` | 5 | 869.0 | 61.49% | 0.0% |
| `virtualenv-21.2.0/tests/unit/activation` | 10 | 780.12 | 16.89% | 0.0% |
| `virtualenv-21.2.0/tests/unit/create` | 3 | 749.16 | 19.65% | 0.0% |
| `virtualenv-21.2.0/src/virtualenv/create/via_global_ref/builtin/cpython` | 4 | 561.92 | 40.2% | 2.4% |
| `virtualenv-21.2.0/tests/unit/seed/wheels` | 5 | 530.64 | 46.28% | 0.0% |
| `virtualenv-21.2.0/src/virtualenv/create` | 5 | 507.82 | 48.8% | 0.0% |
| `virtualenv-21.2.0/src/virtualenv/create/via_global_ref` | 5 | 387.46 | 49.93% | 0.0% |
| `virtualenv-21.2.0/tests` | 2 | 378.28 | 20.98% | 0.0% |
| `virtualenv-21.2.0/tests/unit/seed/embed` | 3 | 356.58 | 70.85% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `virtualenv-21.2.0/tasks/__main__zipapp.py` -> **99.9849%** Exposure
- `virtualenv-21.2.0/src/virtualenv/util/lock.py` -> **98.8393%** Exposure
- `virtualenv-21.2.0/src/virtualenv/create/via_global_ref/builtin/graalpy/__init__.py` -> **94.8113%** Exposure
- `virtualenv-21.2.0/src/virtualenv/seed/embed/via_app_data/via_app_data.py` -> **60.8539%** Exposure
- `virtualenv-21.2.0/tasks/make_zipapp.py` -> **31.0999%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `virtualenv-21.2.0/src/virtualenv/__main__.py` -> **100.0%** Exposure
- `virtualenv-21.2.0/src/virtualenv/activation/python/activate_this.py` -> **100.0%** Exposure
- `virtualenv-21.2.0/src/virtualenv/activation/via_template.py` -> **100.0%** Exposure
- `virtualenv-21.2.0/src/virtualenv/app_data/__init__.py` -> **100.0%** Exposure
- `virtualenv-21.2.0/src/virtualenv/config/cli/parser.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `virtualenv-21.2.0/tests/unit/create/test_creator.py` -> **33** Orphaned Functions | **0** Duplicates
- `virtualenv-21.2.0/tests/unit/seed/wheels/test_periodic_update.py` -> **22** Orphaned Functions | **0** Duplicates
- `virtualenv-21.2.0/tests/unit/discovery/test_discovery.py` -> **12** Orphaned Functions | **0** Duplicates
- `virtualenv-21.2.0/tests/unit/activation/test_batch.py` -> **5** Orphaned Functions | **6** Duplicates
- `virtualenv-21.2.0/tests/unit/create/via_global_ref/builtin/cpython/test_cpython3_win.py` -> **11** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `8` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1037` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `virtualenv-21.2.0/tests/unit/create/test_creator.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.016)
- **Top Global Matches:** file_cluster_12: 8.016, file_cluster_15: 9.321, file_cluster_16: 9.729
- **Magnitude:** 710.74 | **LOC:** 817 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **30**; blast radius 2.755; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (64.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.5%), Concurrency Surface (formerly Concurrency) (13.3%)
- **Documentation Coverage:** 90.5882% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_create_no_seed` **(Many-Argument Workhorses)** (Impact: 79.6)
  * `test_python_path` **(Type Conversions)** (Impact: 26.6)
  * `test_zip_importer_can_import_setuptools` **(Type Conversions)** (Impact: 12.4)
    * *Intent:* """We're patching the loaders so might fail on r/o loaders, such as zipimporter on CPython<3.8"""
  * `test_prompt_set` **(Defensive Guards)** (Impact: 11.9)
  * `test_fail_gracefully_if_no_method_supported` **(Type Conversions)** (Impact: 11.8)
    * *Intent:* """Test that virtualenv fails gracefully when no creation method is supported."""
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 8 instances
* *Amplified Cascading Flux:* 91 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 362
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 98`, Structural Keywords (return/def/void/export) `structural_boundaries: 188`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 44`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 12`, State Mutation `state_mutation: 180`, Unreferenced Definitions `unreferenced_by_name: 33`
* *Architecture:* File & Network I/O `io: 31`, Public / Exported Surface `api: 41`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 78`, Documentation Blocks `doc: 4`, Test Assertions `test: 75`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.755
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` __future__, ast, collections, difflib, gc, itertools, json, logging...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `virtualenv-21.2.0/src/virtualenv/seed/wheels/periodic_update.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.755)
- **Top Global Matches:** file_cluster_5: 7.755, file_cluster_7: 10.191, file_cluster_12: 10.277
- **Magnitude:** 507.2 | **LOC:** 459 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **24**; blast radius 8.421; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.8%), Guard Balance (formerly Safety Score) (83.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_run_do_update` **(Many-Argument Workhorses)** (Impact: 69.6)
  * `periodic_update` **(Many-Argument Workhorses)** (Impact: 43.9)
  * `trigger_update` **(Many-Argument Workhorses)** (Impact: 27.6)
  * `use` **(Compute Cores)** (Impact: 16.1)
  * `_run_manual_upgrade` **(Many-Argument Workhorses)** (Impact: 13.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 68 instances
* *State Mutation (weighted view):* 223
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 87`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.421
  * `Betweenness (structural):` 0.008366 | `Closeness (structural):` 0.104065
  * `Imports (Out-Degree: 8):` .bundle, __future__, collections.abc, datetime, itertools, json, logging, os...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `virtualenv-21.2.0/tasks/make_zipapp.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 10.404)
- **Top Global Matches:** file_cluster_5: 10.404, file_cluster_7: 11.771, file_cluster_12: 11.86
- **Magnitude:** 397.88 | **LOC:** 301 | **CtrlFlow:** 28.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 2.755; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write_packages_to_zipapp` **(Many-Argument Workhorses)** (Impact: 38.6)
  * `get_dependencies` **(Compute Cores)** (Impact: 34.9)
  * `run` **(Defensive Guards)** (Impact: 22.9)
  * `_get_wheel` **(Stateful Encapsulated Methods)** (Impact: 12.4)
  * `get_wheels_for_support_versions` **(Callbacks & Closures)** (Impact: 12.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 62 instances
* *State Mutation (weighted view):* 202
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 78`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 11`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.755
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, argparse, collections, collections.abc, email, io, json, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `virtualenv-21.2.0/tests/conftest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.56)
- **Top Global Matches:** file_cluster_12: 7.56, file_cluster_5: 9.257, file_cluster_7: 10.223
- **Magnitude:** 372.08 | **LOC:** 372 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 2.755; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (73.9%), Connectivity (formerly Api Exposure) (51.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (42.0%)
- **Documentation Coverage:** 88.4058% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_check_os_environ_stable` **(Type Conversions)** (Impact: 21.1)
  * `pytest_collection_modifyitems` **(Compute Cores)** (Impact: 19.9)
  * `coverage_env` **(Stateful Encapsulated Methods)** (Impact: 11.9)
    * *Intent:* """Enable coverage report collection on the created virtual environments by injecting the coverage p...
  * `link` **(Stateful Encapsulated Methods)** (Impact: 11.3)
  * `_link` **(Stateful Encapsulated Methods)** (Impact: 11.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 176
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 70`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 31`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 3`, Test Assertions `test: 28`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.755
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` __future__, _winapi, contextlib, coverage, functools, logging, os, pathlib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `virtualenv-21.2.0/tests/unit/seed/wheels/test_periodic_update.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.274)
- **Top Global Matches:** file_cluster_12: 7.274, file_cluster_7: 9.445, file_cluster_5: 9.672
- **Magnitude:** 363.62 | **LOC:** 707 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 2.755; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (80.2%), Guard Balance (formerly Safety Score) (52.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (7.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_do_update_first` **(Stateful Encapsulated Methods)** (Impact: 19.8)
  * `test_manual_upgrade` **(Stateful Encapsulated Methods)** (Impact: 10.4)
  * `test_pick_periodic_update` **(Defensive Guards)** (Impact: 7.4)
  * `test_trigger_update_no_debug` **(Many-Argument Workhorses)** (Impact: 7.2)
  * `_download_wheel` **(Stateful Encapsulated Methods)** (Impact: 6.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 199
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 152`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 157`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 24`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 80`, Test Assertions `test: 67`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.755
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` __future__, collections, contextlib, datetime, io, itertools, json, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `virtualenv-21.2.0/src/virtualenv/create/via_global_ref/builtin/cpython/mac_os.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.644)
- **Top Global Matches:** file_cluster_5: 9.644, file_cluster_7: 10.376, file_cluster_14: 10.659
- **Magnitude:** 288.58 | **LOC:** 291 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **16**; blast radius 3.072; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.6%)
- **Documentation Coverage:** 86.9565% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_builtin_change_mach_o` **(Stateful Encapsulated Methods)** (Impact: 33.3)
  * `mach_o_change` **(Many-Argument Workhorses)** (Impact: 24.6)
    * *Intent:* """Replace a given name (what) in any LC_LOAD_DYLIB command found in the given binary with a new nam...
  * `do_file` **(Compute Cores)** (Impact: 14.9)
  * `create` **(Defensive Guards)** (Impact: 12.1)
  * `do_macho` **(Many-Argument Workhorses)** (Impact: 11.2)
    * *Intent:* # Read Mach-O header (the magic number is assumed read by the caller) _cpu_type, _cpu_sub_type, _fil...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 26 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 101
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 49`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 27`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.072
  * `Betweenness (structural):` 0.000424 | `Closeness (structural):` 0.030488
  * `Imports (Out-Degree: 5):` .common, .cpython3, __future__, abc, collections.abc, io, logging, os...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `virtualenv-21.2.0/src/virtualenv/create/creator.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.982)
- **Top Global Matches:** file_cluster_5: 6.982, file_cluster_7: 8.399, file_cluster_12: 8.453
- **Magnitude:** 244.64 | **LOC:** 290 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **19**; blast radius 42.646; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.7%), Connectivity (formerly Api Exposure) (77.6%)
- **Documentation Coverage:** 68.1818% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_env_debug_info` **(Many-Argument Workhorses)** (Impact: 23.7)
  * `validate_dest` **(Defensive Guards)** (Impact: 23.2)
    * *Intent:* """No path separator in the path, valid chars and must be write-able."""
  * `set_pyenv_cfg` **(Type Conversions)** (Impact: 9.2)
  * `run` **(Compute Cores)** (Impact: 6.1)
  * `debug` **(Encapsulated Accessors)** (Impact: 4.5)
    * *Intent:* # Mercurial - does not support the .hgignore file inside a subdirectory directly, but only if includ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 114
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 52`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 23`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 42.646
  * `Betweenness (structural):` 0.016777 | `Closeness (structural):` 0.21495
  * `Imports (Out-Degree: 7):` .pyenv_cfg, __future__, abc, argparse, ast, collections, json, logging...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `virtualenv-21.2.0/src/virtualenv/seed/embed/via_app_data/pip_install/base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.69)
- **Top Global Matches:** file_cluster_5: 7.69, file_cluster_7: 9.54, file_cluster_12: 9.608
- **Magnitude:** 235.82 | **LOC:** 215 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **14**; blast radius 4.44; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_uninstall_dist` **(Stateful Encapsulated Methods)** (Impact: 19.7)
  * `_console_scripts` **(Stateful Encapsulated Methods)** (Impact: 10.7)
  * `_uninstall_previous_version` **(Stateful Encapsulated Methods)** (Impact: 10.2)
  * `_dist_info` **(Stateful Encapsulated Methods)** (Impact: 9.2)
  * `install` **(Stateful Encapsulated Methods)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 124
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 58`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 9`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.44
  * `Betweenness (structural):` 0.000842 | `Closeness (structural):` 0.018293
  * `Imports (Out-Degree: 4):` __future__, abc, configparser, distlib.scripts, itertools, logging, os, pathlib...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `virtualenv-21.2.0/tests/unit/activation/conftest.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.422)
- **Top Global Matches:** file_cluster_12: 6.422, file_cluster_7: 9.35, file_cluster_15: 9.397
- **Magnitude:** 219.86 | **LOC:** 261 | **CtrlFlow:** 9.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 2.755; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (63.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (40.1%), Complexity Load (formerly Cognitive Load) (40.0%)
- **Documentation Coverage:** 90.4762% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Defensive Guards)** (Impact: 13.8)
  * `get_version` **(Stateful Encapsulated Methods)** (Impact: 9.8)
  * `norm_path` **(Type Conversions)** (Impact: 7.8)
    * *Intent:* # python may return Windows short paths, normalize if not isinstance(path, Path): path = Path(path) ...
  * `env` **(Compute Cores)** (Impact: 7.4)
  * `activation_tester` **(Stateful Encapsulated Methods)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 106
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 56`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 18`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 2`, Test Assertions `test: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.755
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, ctypes, os, os.path, pathlib, pytest, re, subprocess...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `virtualenv-21.2.0/tasks/__main__zipapp.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.768)
- **Top Global Matches:** file_cluster_5: 7.768, file_cluster_7: 8.945, file_cluster_14: 10.1
- **Magnitude:** 219.32 | **LOC:** 189 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 2.755; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Complexity Load (formerly Cognitive Load) (90.2%), Guard Balance (formerly Safety Score) (85.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_register_distutils_finder` **(Stateful Encapsulated Methods)** (Impact: 21.4)
  * `iterator` **(Compute Cores)** (Impact: 14.6)
  * `_load` **(Stateful Encapsulated Methods)** (Impact: 10.9)
  * `resources` **(Generic / Templated Code)** (Impact: 7.5)
  * `get_data` **(Compute Cores)** (Impact: 5.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 88
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 40`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 21`, Imports & Includes `import: 16`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.755
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, collections.abc, distlib.resources, functools, importlib.abc, importlib.machinery, importlib.metadata, importlib.util...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `virtualenv-21.2.0/src/virtualenv/create/via_global_ref/builtin/cpython/cpython3.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.103)
- **Top Global Matches:** file_cluster_5: 6.103, file_cluster_12: 8.193, file_cluster_7: 8.887
- **Magnitude:** 207.94 | **LOC:** 221 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **17**; blast radius 5.854; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.4%), Connectivity (formerly Api Exposure) (61.8%)
- **Documentation Coverage:** 89.6552% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `executables` **(Compute Cores)** (Impact: 15.3)
  * `dll_and_pyd` **(Compute Cores)** (Impact: 11.3)
  * `_shared_libpython` **(Stateful Encapsulated Methods)** (Impact: 9.2)
  * `shim` **(Compute Cores)** (Impact: 9.2)
  * `sources` **(Generic / Templated Code)** (Impact: 5.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 94
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 36`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 17`, Imports & Includes `import: 19`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.854
  * `Betweenness (structural):` 0.003024 | `Closeness (structural):` 0.029825
  * `Imports (Out-Degree: 9):` .common, __future__, abc, collections.abc, fnmatch, itertools, operator, pathlib...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `virtualenv-21.2.0/src/virtualenv/create/via_global_ref/builtin/ref.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.605)
- **Top Global Matches:** file_cluster_16: 7.605, file_cluster_12: 7.688, file_cluster_0: 7.871
- **Magnitude:** 193.44 | **LOC:** 182 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **10**; blast radius 15.775; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.4%), Complexity Load (formerly Cognitive Load) (51.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Compute Cores)** (Impact: 14.8)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 9.5)
  * `run` **(Defensive Guards)** (Impact: 8.4)
  * `__init__` **(Generic / Templated Code)** (Impact: 8.4)
  * `can_run` **(Encapsulated Accessors)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 36`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 16`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.775
  * `Betweenness (structural):` 0.001596 | `Closeness (structural):` 0.0801
  * `Imports (Out-Degree: 4):` __future__, abc, collections, collections.abc, os, pathlib, stat, typing...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `virtualenv-21.2.0/src/virtualenv/seed/embed/via_app_data/via_app_data.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.966)
- **Top Global Matches:** file_cluster_5: 7.966, file_cluster_12: 8.483, file_cluster_7: 9.639
- **Magnitude:** 189.82 | **LOC:** 161 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **22**; blast radius 2.755; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.7%), Complexity Load (formerly Cognitive Load) (73.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_seed_wheels` **(Stateful Encapsulated Methods)** (Impact: 27.0)
  * `_get` **(Stateful Encapsulated Methods)** (Impact: 19.3)
  * `run` **(Stateful Encapsulated Methods)** (Impact: 17.2)
  * `add_parser_arguments` **(Many-Argument Workhorses)** (Impact: 9.5)
  * `installer_class` **(Generic / Templated Code)** (Impact: 7.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 92
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 36`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.755
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` .pip_install.base, .pip_install.copy, .pip_install.symlink, __future__, argparse, collections.abc, contextlib, logging...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `virtualenv-21.2.0/src/virtualenv/config/cli/parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.389)
- **Top Global Matches:** file_cluster_5: 8.389, file_cluster_7: 9.257, file_cluster_14: 9.96
- **Magnitude:** 187.92 | **LOC:** 159 | **CtrlFlow:** 25.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **9**; blast radius 46.811; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.8%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 73.0769% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_fix_default` **(Stateful Encapsulated Methods)** (Impact: 23.5)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 13.4)
  * `_get_help_string` **(Stateful Encapsulated Methods)** (Impact: 7.3)
  * `parse_known_args` **(Generic / Templated Code)** (Impact: 6.8)
  * `set_src` **(Many-Argument Workhorses)** (Impact: 5.1)
    * *Intent:* """Set an option value and record where it came from. :param key: the option name :param value: the ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 92
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 34`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 46.811
  * `Betweenness (structural):` 0.008417 | `Closeness (structural):` 0.236373
  * `Imports (Out-Degree: 3):` __future__, argparse, collections, collections.abc, os, typing, virtualenv.config.convert, virtualenv.config.env_var...
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `virtualenv-21.2.0/tests/unit/seed/embed/test_bootstrap_link_via_app_data.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.427)
- **Top Global Matches:** file_cluster_12: 7.427, file_cluster_7: 9.523, file_cluster_5: 9.795
- **Magnitude:** 180.52 | **LOC:** 265 | **CtrlFlow:** 11.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 2.755; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (68.5%), Guard Balance (formerly Safety Score) (55.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (15.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_seed_link_via_app_data` **(Many-Argument Workhorses)** (Impact: 24.4)
  * `test_base_bootstrap_link_via_app_data_no` **(Defensive Guards)** (Impact: 14.7)
  * `_run_parallel_threads` **(Stateful Encapsulated Methods)** (Impact: 8.0)
  * `read_only_dir` **(Type Conversions)** (Impact: 7.8)
  * `test_app_data_parallel_fail` **(Defensive Guards)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 93
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 51`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Test Assertions `test: 25`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.755
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` __future__, contextlib, os, pathlib, pytest, pytest_mock, python_discovery, stat...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `virtualenv-21.2.0/tasks/upgrade_wheels.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 13.183)
- **Top Global Matches:** file_cluster_8: 13.183, file_cluster_6: 14.0, file_cluster_4: 20.546
- **Magnitude:** 171.64 | **LOC:** 158 | **CtrlFlow:** 30.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 2.755; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.7%), Complexity Load (formerly Cognitive Load) (78.8%), Concurrency Surface (formerly Concurrency) (69.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(I/O & Config Routines)** (Impact: 34.8)
  * `collect_package_versions` **(Generic / Templated Code)** (Impact: 4.7)
  * `download` **(Parameter Forwarders)** (Impact: 3.0)
  * `fmt_version` **(Generic / Templated Code)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 38 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 114
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 38`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 11`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.755
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, collections, os, pathlib, shutil, subprocess, sys, tempfile...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `virtualenv-21.2.0/src/virtualenv/create/via_global_ref/builtin/via_global_self_do.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.892)
- **Top Global Matches:** file_cluster_5: 6.892, file_cluster_12: 7.958, file_cluster_0: 10.351
- **Magnitude:** 140.26 | **LOC:** 136 | **CtrlFlow:** 30.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **12**; blast radius 8.412; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.5%)
- **Documentation Coverage:** 82.6087% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_sources_can_be_applied` **(Stateful Encapsulated Methods)** (Impact: 29.0)
  * `create` **(Compute Cores)** (Impact: 21.0)
  * `can_create` **(Compute Cores)** (Impact: 7.4)
    * *Intent:* """By default, all built-in methods assume that if we can describe it we can create it."""
  * `__init__` **(Encapsulated Accessors)** (Impact: 4.2)
  * `sources` **(Generic / Templated Code)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 18`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 12`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.412
  * `Betweenness (structural):` 0.005253 | `Closeness (structural):` 0.057165
  * `Imports (Out-Degree: 9):` .builtin_way, __future__, abc, collections.abc, pathlib, python_discovery, typing, virtualenv.config.cli.parser...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `virtualenv-21.2.0/src/virtualenv/seed/embed/base_embed.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.83)
- **Top Global Matches:** file_cluster_12: 8.83, file_cluster_9: 9.024, file_cluster_5: 9.499
- **Magnitude:** 139.24 | **LOC:** 151 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 3.374; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add_parser_arguments` **(Many-Argument Workhorses)** (Impact: 23.0)
  * `__init__` **(Compute Cores)** (Impact: 15.4)
  * `__repr__` **(Compute Cores)** (Impact: 10.6)
  * `distribution_to_versions` **(Generic / Templated Code)** (Impact: 6.0)
  * `distributions` **(Generic / Templated Code)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 12`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.374
  * `Betweenness (structural):` 0.000112 | `Closeness (structural):` 0.01372
  * `Imports (Out-Degree: 4):` __future__, abc, argparse, logging, pathlib, python_discovery, typing, virtualenv.app_data.base...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `virtualenv-21.2.0/src/virtualenv/seed/wheels/acquire.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.955)
- **Top Global Matches:** file_cluster_5: 7.955, file_cluster_12: 8.491, file_cluster_7: 10.49
- **Magnitude:** 137.44 | **LOC:** 151 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **11**; blast radius 7.679; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.7%), Complexity Load (formerly Cognitive Load) (61.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_wheel` **(Many-Argument Workhorses)** (Impact: 25.6)
  * `find_compatible_in_house` **(Compute Cores)** (Impact: 20.9)
  * `download_wheel` **(Many-Argument Workhorses)** (Impact: 10.3)
  * `_find_downloaded_wheel` **(Stateful Encapsulated Methods)** (Impact: 10.3)
  * `pip_wheel_env_run` **(Generic / Templated Code)** (Impact: 4.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 11`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.679
  * `Betweenness (structural):` 0.002698 | `Closeness (structural):` 0.079037
  * `Imports (Out-Degree: 4):` .bundle, .periodic_update, .util, __future__, logging, operator, pathlib, subprocess...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `virtualenv-21.2.0/src/virtualenv/seed/wheels/util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.413)
- **Top Global Matches:** file_cluster_5: 7.413, file_cluster_12: 8.12, file_cluster_7: 9.352
- **Magnitude:** 132.86 | **LOC:** 126 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **5**; blast radius 19.958; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (82.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `support_py` **(Type Conversions)** (Impact: 22.1)
  * `discover_wheels` **(Compute Cores)** (Impact: 16.3)
  * `from_path` **(Compute Cores)** (Impact: 7.1)
  * `as_version_tuple` **(Type Conversions)** (Impact: 4.7)
  * `as_version_spec` **(Annotated & Test Methods)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 19`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 17`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 19.958
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.095763
  * `Imports (Out-Degree: 0):` __future__, operator, pathlib, typing, zipfile
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `virtualenv-21.2.0/src/virtualenv/activation/bash/activate.sh` (SHELL | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.207)
- **Top Global Matches:** file_cluster_7: 9.207, file_cluster_12: 9.65, file_cluster_5: 11.154
- **Magnitude:** 127.76 | **LOC:** 133 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (79.1%), Guard Balance (formerly Safety Score) (77.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deactivate` **(Defensive Guards)** (Impact: 15.2)
  * `pydoc` **(State Mutators)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 68
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.755
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `virtualenv-21.2.0/src/virtualenv/create/via_global_ref/_virtualenv.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.664)
- **Top Global Matches:** file_cluster_7: 8.664, file_cluster_5: 9.314, file_cluster_14: 9.514
- **Magnitude:** 124.98 | **LOC:** 129 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 2.755; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.8%), Guard Balance (formerly Safety Score) (82.1%), Complexity Load (formerly Cognitive Load) (65.0%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_spec` **(Many-Argument Workhorses)** (Impact: 20.0)
    * *Intent:* # Guard against race conditions during file rewrite by checking if _DISTUTILS_PATCH is defined. # Th...
  * `parse_config_files` **(Compute Cores)** (Impact: 8.6)
  * `patch_dist` **(Compute Cores)** (Impact: 6.8)
    * *Intent:* """Distutils allows user to configure some arguments via a configuration file: https://docs.python.o...
  * `exec_module` **(Defensive Guards)** (Impact: 4.0)
  * `load_module` **(Defensive Guards)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 19 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 63
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 3`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.755
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, collections.abc, contextlib, functools, importlib.machinery, importlib.util, os, sys...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `virtualenv-21.2.0/tests/unit/seed/embed/test_pip_invoke.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.939)
- **Top Global Matches:** file_cluster_8: 8.939, file_cluster_6: 18.25, file_cluster_3: 20.759
- **Magnitude:** 124.08 | **LOC:** 94 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 2.755; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (76.1%), Guard Balance (formerly Safety Score) (72.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (1.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_base_bootstrap_via_pip_invoke` **(Many-Argument Workhorses)** (Impact: 45.5)
  * `_execute` **(Stateful Encapsulated Methods)** (Impact: 14.7)
  * `_load_embed_wheel` **(Encapsulated Accessors)** (Impact: 2.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 59
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 23`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.755
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, itertools, pytest, shutil, sys, virtualenv.run, virtualenv.seed.embed.pip_invoke, virtualenv.seed.wheels.bundle...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `virtualenv-21.2.0/src/virtualenv/util/lock.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.758)
- **Top Global Matches:** file_cluster_5: 6.758, file_cluster_12: 9.444, file_cluster_7: 9.555
- **Magnitude:** 123.08 | **LOC:** 189 | **CtrlFlow:** 8.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **11**; blast radius 6.557; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `acquire` **(Defensive Guards)** (Impact: 8.7)
  * `release` **(Compute Cores)** (Impact: 7.4)
  * `_lock_file` **(Stateful Encapsulated Methods)** (Impact: 4.8)
    * *Intent:* # multiple processes might be trying to get a first lock... so we cannot check if this directory exi...
  * `_del_lock` **(Encapsulated Accessors)** (Impact: 4.5)
  * `_create_lock` **(Encapsulated Accessors)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 19`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.557
  * `Betweenness (structural):` 0.000599 | `Closeness (structural):` 0.068788
  * `Imports (Out-Degree: 1):` __future__, abc, collections.abc, contextlib, filelock, logging, os, pathlib...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `virtualenv-21.2.0/tests/unit/activation/test_batch.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.2)
- **Top Global Matches:** file_cluster_12: 7.2, file_cluster_7: 8.582, file_cluster_5: 9.389
- **Magnitude:** 121.08 | **LOC:** 164 | **CtrlFlow:** 5.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 2.755; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (60.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (22.9%), Connectivity (formerly Api Exposure) (7.8%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_batch_tkinter_generation` **(Defensive Guards)** (Impact: 8.9)
    * *Intent:* # GIVEN class MockInterpreter: os = "nt" interpreter = MockInterpreter() interpreter.tcl_lib = tcl_l...
  * `test_batch_output` **(Stateful Encapsulated Methods)** (Impact: 8.0)
  * `test_batch` **(C Struct Operations)** (Impact: 7.3)
  * `quote` **(Compute Cores)** (Impact: 5.4)
  * `quote` **(Compute Cores)** (Impact: 5.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 44`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 15`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 2`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.755
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, argparse, pytest, virtualenv.activation
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `virtualenv-21.2.0/src/virtualenv/run/plugin/seeders.py` (PYTHON) | Magnitude: 18.46 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9)
- `virtualenv-21.2.0/src/virtualenv/run/plugin/discovery.py` (PYTHON) | Magnitude: 41.34 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Variable Declarations (core_var_decl: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 18), snake_case Names (design_snake_case: 17)
- `virtualenv-21.2.0/src/virtualenv/app_data/__init__.py` (PYTHON) | Magnitude: 55.02 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 34), State Mutation (state_mutation: 12), Imports & Includes (import: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `virtualenv-21.2.0/tests/unit/seed/wheels/test_bundle.py` (PYTHON) | Magnitude: 43.46 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 36), State Mutation (state_mutation: 13), Variable Declarations (core_var_decl: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `virtualenv-21.2.0/tests/unit/create/via_global_ref/test_api.py` (PYTHON) | Magnitude: 2.7 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Test Assertions (test: 2), Imports & Includes (import: 2), Space Indentation (indent_spaces: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `virtualenv-21.2.0/src/virtualenv/create/via_global_ref/builtin/ref.py` (PYTHON) | Magnitude: 193.44 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 125), Structural Keywords (return/def/void/export) (structural_boundaries: 53), State Mutation (state_mutation: 36), Branches & Conditionals (branch: 32)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `virtualenv-21.2.0/src/virtualenv/seed/wheels/embed/__init__.py` (PYTHON) | Magnitude: 23.56 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 9), State Mutation (state_mutation: 7), Variable Declarations (core_var_decl: 7)
- `virtualenv-21.2.0/src/virtualenv/activation/__init__.py` (PYTHON) | Magnitude: 17.34 | Delta: **0.137** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Imports & Includes (import: 8), Space Indentation (indent_spaces: 7), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `virtualenv-21.2.0/src/virtualenv/create/via_global_ref/venv.py` (PYTHON) | Magnitude: 112.62 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 49), State Mutation (state_mutation: 21), Branches & Conditionals (branch: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `virtualenv-21.2.0/tests/unit/create/via_global_ref/_test_race_condition_helper.py` (PYTHON) | Magnitude: 34.66 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7)
- `virtualenv-21.2.0/src/virtualenv/app_data/na.py` (PYTHON) | Magnitude: 48.3 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 36), Space Indentation (indent_spaces: 36), Public / Exported Surface (api: 18), Calls & Signatures With Arguments (args: 15)
- `virtualenv-21.2.0/tasks/release.py` (PYTHON) | Magnitude: 102.24 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Variable Declarations (core_var_decl: 26), snake_case Names (design_snake_case: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 21)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `virtualenv-21.2.0/src/virtualenv/run/__init__.py` -> **Severity: 2.609** (Bridge: 0.0261 * Flux: 99.9999%)
- `virtualenv-21.2.0/src/virtualenv/create/creator.py` -> **Severity: 1.678** (Bridge: 0.0168 * Flux: 100.0%)
- `virtualenv-21.2.0/src/virtualenv/config/cli/parser.py` -> **Severity: 0.842** (Bridge: 0.0084 * Flux: 100.0%)
- `virtualenv-21.2.0/src/virtualenv/seed/wheels/periodic_update.py` -> **Severity: 0.837** (Bridge: 0.0084 * Flux: 100.0%)
- `virtualenv-21.2.0/src/virtualenv/app_data/__init__.py` -> **Severity: 0.621** (Bridge: 0.0062 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `virtualenv-21.2.0/src/virtualenv/config/cli/parser.py` -> **Severity: 20.522** (Embedded: 0.2364 * Error Risk: 86.8218%)
- `virtualenv-21.2.0/src/virtualenv/create/creator.py` -> **Severity: 17.131** (Embedded: 0.215 * Error Risk: 79.696%)
- `virtualenv-21.2.0/src/virtualenv/info.py` -> **Severity: 16.822** (Embedded: 0.2255 * Error Risk: 74.5911%)
- `virtualenv-21.2.0/src/virtualenv/app_data/base.py` -> **Severity: 15.707** (Embedded: 0.239 * Error Risk: 65.7143%)
- `virtualenv-21.2.0/src/virtualenv/util/path/_sync.py` -> **Severity: 14.412** (Embedded: 0.2098 * Error Risk: 68.7083%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `virtualenv-21.2.0/src/virtualenv/info.py` -> **Severity: 5055.3** (Blast Radius: 50.553 * Doc Risk: 100.0%)
- `virtualenv-21.2.0/src/virtualenv/config/cli/parser.py` -> **Severity: 3420.803** (Blast Radius: 46.811 * Doc Risk: 73.0769%)
- `virtualenv-21.2.0/src/virtualenv/config/convert.py` -> **Severity: 3109.54** (Blast Radius: 44.422 * Doc Risk: 70.0%)
- `virtualenv-21.2.0/src/virtualenv/create/creator.py` -> **Severity: 2907.681** (Blast Radius: 42.646 * Doc Risk: 68.1818%)
- `virtualenv-21.2.0/src/virtualenv/util/path/_sync.py` -> **Severity: 2346.1** (Blast Radius: 23.461 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 36 literal sites + 1 sites through wrappers = 37
- **`panics_and_aborts`:** 113 literal sites + 3 sites through wrappers = 116

- `non_write_able` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `virtualenv-21.2.0/src/virtualenv/create/creator.py`
- `release_changelog` (function, debug_prints, primitive): 1 call sites in 1 files -- `virtualenv-21.2.0/tasks/release.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 3329 call pairs -- scoped 29.1%, unique 0.0%, ambiguous 8.2%, external 62.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 3293 | 29.4% | 0.0% | 8.3% | 62.3% |
| shell | 17 | 5.9% | 0.0% | 0.0% | 94.1% |
| powershell | 13 | 7.7% | 0.0% | 0.0% | 92.3% |
| c | 6 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 128 source files by call graph, 0 headers by include count, 37 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `virtualenv-21.2.0/src/virtualenv/run/__init__.py` | 18 | 66 | 69 |
| `virtualenv-21.2.0/tasks/__main__zipapp.py` | 16 | 26 | 32 |
| `virtualenv-21.2.0/src/virtualenv/config/ini.py` | 15 | 20 | 55 |
| `virtualenv-21.2.0/src/virtualenv/create/pyenv_cfg.py` | 12 (+1 possible) | 18 | 11 |
| `virtualenv-21.2.0/src/virtualenv/util/path/_sync.py` | 11 | 16 | 7 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| python_discovery | 41 | 41 | 0 |
| pytest | 37 | 37 | 0 |
| pytest_mock | 4 | 4 | 0 |
| packaging | 3 | 4 | 0 |
| distlib | 2 | 2 | 0 |
| platformdirs | 2 | 2 | 0 |
| setuptools | 2 | 2 | 0 |
| _virtualenv_test | 1 | 1 | 0 |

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
