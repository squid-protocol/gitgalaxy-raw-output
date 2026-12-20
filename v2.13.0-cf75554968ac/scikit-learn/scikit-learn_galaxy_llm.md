# ARCHITECTURAL_BRIEF: scikit-learn
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/scikit-learn/scikit-learn.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1169 analyzed artifact(s), 249679 LOC.
- **Load-bearing artifact:** `sklearn/datasets/__init__.py` -- 363 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `sklearn/model_selection/tests/test_search.py` -- pulls in 44 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `sklearn/utils/estimator_checks.py` at magnitude 4020.84 (structural weight, not risk).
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
| Total Artifacts | 1788 |
| Analyzed Artifacts (Scanned) | 1169 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 619 |
| Total LOC | 249679 |
| Volatility Index | 0.003 |
| % Scanned of codebase = | 65.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2737 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.066 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 13.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.4916 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 34 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 1022 | 244959 | 87.4% |
| PLAINTEXT | 47 | 0 | 4.0% |
| YAML | 29 | 1586 | 2.5% |
| SHELL | 22 | 789 | 1.9% |
| MARKDOWN | 9 | 0 | 0.8% |
| CPP | 8 | 299 | 0.7% |
| CSS | 7 | 884 | 0.6% |
| JAVASCRIPT | 6 | 179 | 0.5% |
| MAKEFILE | 4 | 127 | 0.3% |
| JSON | 4 | 43 | 0.3% |
| XML | 4 | 8 | 0.3% |
| CSV | 4 | 372 | 0.3% |
| HTML | 2 | 307 | 0.2% |
| BATCH | 1 | 126 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 1169 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 23%, Many-Argument Workhorses Files 19%, Data / Markup / Trivial 17%, Large Core Modules (3) 12%, Large Core Modules (2) 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1110 | 95.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 56 | 4.8% |
| Static: Minified & Vendor Opaque Mass | 3 | 0.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 619*

**Composition by Extension & Reason:**
- `.rst`: 206x Excluded (Unsupported Extension: '.rst')
- `.png`: 96x Excluded (Explicitly Denied Extension: '.png')
- `.gz`: 82x Excluded (Explicitly Denied Extension: '.gz')
- `no_extension`: 56x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.py`: 47x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 1102 LOC), 1x Excluded (Machine-Generated Source Code Signature: 184 LOC)
- `.tp`: 20x Excluded (Unsupported Extension: '.tp'), 4x Unsupported Format (.tp)
- `.build`: 20x Excluded (Unsupported Extension: '.build'), 1x Unsupported Format (.build)
- `.yml`: 3x Excluded (Machine-Generated Source Code Signature: 25 LOC), 2x Excluded (Machine-Generated Source Code Signature: 31 LOC), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.lock`: 13x Excluded (Unsupported Extension: '.lock')
- `.txt`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 47 LOC), 1x Excluded (Machine-Generated Source Code Signature: 12 LOC)
- `.template`: 7x Excluded (Unsupported Extension: '.template')
- `.jpg`: 7x Excluded (Explicitly Denied Extension: '.jpg')
- `.cpp`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.sh`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.c`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.5 | 29.0 | 32.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 92.4 | 56.0 | 62.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 5.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 6.4 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 94.6 | 11.9 | 6.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.7 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 37.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 94.9 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.9 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 7.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 45.3 | 40.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 2507 | 435 | 6 | `sklearn/utils/_test_common/instance_generator.py` |
| cleanup | 3109 | 341 | 6 | `sklearn/utils/tests/test_validation.py` |
| guards | 12328 | 571 | 32 | `sklearn/utils/estimator_checks.py` |
| danger | 2877 | 474 | 7 | `sklearn/utils/validation.py` |
| concurrency | 334 | 70 | 0 | `sklearn/utils/estimator_checks.py` |
| connectivity | 10180 | 756 | 23 | `sklearn/utils/tests/test_estimator_checks.py` |
| io | 644 | 99 | 0 | `doc/templates/index.html` |
| crypto | 4 | 4 | 0 | `examples/applications/plot_out_of_core_classification.py` |
| ipc | 23 | 12 | 0 | `build_tools/check-meson-openmp-dependencies.py` |
| time | 541 | 103 | 0 | `examples/inspection/plot_partial_dependence.py` |
| serialization | 119 | 39 | 0 | `sklearn/tests/test_base.py` |
| regex | 191 | 56 | 0 | `build_tools/circle/build_doc.sh` |
| events | 53 | 21 | 0 | `build_tools/update_environments_and_lock_files.py` |
| tests | 12045 | 264 | 32 | `sklearn/metrics/tests/test_classification.py` |
| docs | 5586 | 894 | 13 | `sklearn/gaussian_process/kernels.py` |
| debt | 2605 | 497 | 7 | `sklearn/linear_model/tests/test_logistic.py` |
| mutation | 151857 | 967 | 337 | `sklearn/utils/estimator_checks.py` |
| dead_code | 5063 | 315 | 14 | `sklearn/metrics/tests/test_classification.py` |
| credential | 3 | 2 | 0 | `build_tools/github/upload_anaconda.sh` |
| threat | 2 | 2 | 0 | `sklearn/datasets/tests/test_svmlight_format.py` |
| ml_ai | 7608 | 875 | 15 | `sklearn/linear_model/_ridge.py` |
| ui | 114 | 11 | 0 | `doc/templates/index.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `doc/templates/index.html` (Hits: 198)
- `sklearn/datasets/tests/test_base.py` (Hits: 29)
- `sklearn/tree/_export.py` (Hits: 29)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`sklearn/datasets/__init__.py`) — 363 inbound connections
2. **base.py** (`sklearn/base.py`) — 302 inbound connections
3. **validation.py** (`sklearn/utils/validation.py`) — 234 inbound connections
4. **__init__.py** (`sklearn/utils/__init__.py`) — 214 inbound connections
5. **__init__.py** (`sklearn/model_selection/__init__.py`) — 210 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_search.py** (`sklearn/model_selection/tests/test_search.py`) — 44 outbound dependencies
2. **instance_generator.py** (`sklearn/utils/_test_common/instance_generator.py`) — 42 outbound dependencies
3. **test_validation.py** (`sklearn/model_selection/tests/test_validation.py`) — 38 outbound dependencies
4. **estimator_checks.py** (`sklearn/utils/estimator_checks.py`) — 38 outbound dependencies
5. **_testing.py** (`sklearn/utils/_testing.py`) — 37 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_lars_path_solver` **(Many-Argument Workhorses)** (@ `sklearn/linear_model/_least_angle.py`) -> Impact: **385.1** | LOC: 503
- `from_estimator` **(Many-Argument Workhorses)** (@ `sklearn/inspection/_plot/partial_dependence.py`) -> Impact: **353.3** | LOC: 540
- `check_array` **(Many-Argument Workhorses)** (@ `sklearn/utils/validation.py`) -> Impact: **329.1** | LOC: 421
- `_logistic_regression_path` **(Many-Argument Workhorses)** (@ `sklearn/linear_model/_logistic.py`) -> Impact: **279.6** | LOC: 460
- `fit` **(Many-Argument Workhorses)** (@ `sklearn/ensemble/_hist_gradient_boosting/gradient_boosting.py`) -> Impact: **214.8** | LOC: 563
- `sparse_enet_coordinate_descent` **(Many-Argument Workhorses)** (@ `sklearn/linear_model/_cd_fast.pyx`) -> Impact: **213.5** | LOC: 350
- `plot` **(Many-Argument Workhorses)** (@ `sklearn/inspection/_plot/partial_dependence.py`) -> Impact: **205.0** | LOC: 358
- `_ridge_regression` **(Many-Argument Workhorses)** (@ `sklearn/linear_model/_ridge.py`) -> Impact: **202.4** | LOC: 230
- `partial_dependence` **(Many-Argument Workhorses)** (@ `sklearn/inspection/_partial_dependence.py`) -> Impact: **200.7** | LOC: 409
- `fit` **(Many-Argument Workhorses)** (@ `sklearn/linear_model/_logistic.py`) -> Impact: **194.7** | LOC: 415
  * *Intent:* """Fit the model according to the given training data. Parameters ---------- X : {array-like, sparse matrix} of shape (n_samples, n_features) Training...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `sklearn/utils` | 62 | 17240.38 | 32.94% | 14.46% |
| `sklearn/linear_model` | 18 | 12608.16 | 47.45% | 12.37% |
| `sklearn/linear_model/tests` | 19 | 9729.04 | 30.67% | 0.0% |
| `sklearn/tests` | 27 | 8231.68 | 23.07% | 0.0% |
| `sklearn/utils/tests` | 44 | 8045.94 | 36.34% | 0.0% |
| `sklearn/metrics/tests` | 9 | 7070.66 | 27.25% | 0.0% |
| `sklearn` | 19 | 6744.06 | 39.14% | 27.78% |
| `sklearn/tree` | 14 | 5669.28 | 31.22% | 25.49% |
| `sklearn/cluster` | 20 | 5656.54 | 39.54% | 3.31% |
| `sklearn/metrics` | 8 | 5338.24 | 42.63% | 6.21% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `asv_benchmarks/benchmarks/decomposition.py` -> **100.0%** Exposure
- `asv_benchmarks/benchmarks/ensemble.py` -> **100.0%** Exposure
- `asv_benchmarks/benchmarks/linear_model.py` -> **100.0%** Exposure
- `sklearn/_loss/_loss.pxd` -> **100.0%** Exposure
- `sklearn/externals/_packaging/_structures.py` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `asv_benchmarks/benchmarks/cluster.py` -> **100.0%** Exposure
- `asv_benchmarks/benchmarks/common.py` -> **100.0%** Exposure
- `asv_benchmarks/benchmarks/datasets.py` -> **100.0%** Exposure
- `asv_benchmarks/benchmarks/ensemble.py` -> **100.0%** Exposure
- `asv_benchmarks/benchmarks/linear_model.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `sklearn/metrics/tests/test_classification.py` -> **116** Orphaned Functions | **0** Duplicates
- `sklearn/preprocessing/tests/test_data.py` -> **104** Orphaned Functions | **0** Duplicates
- `sklearn/utils/tests/test_validation.py` -> **98** Orphaned Functions | **2** Duplicates
- `sklearn/compose/tests/test_column_transformer.py` -> **89** Orphaned Functions | **6** Duplicates
- `sklearn/preprocessing/tests/test_encoders.py` -> **95** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `build_tools/github/upload_anaconda.sh` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `8195` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `sklearn/utils/estimator_checks.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.04)
- **Top Global Matches:** file_cluster_4: 6.04, file_cluster_15: 8.484, file_cluster_16: 8.833
- **Magnitude:** 4020.84 | **LOC:** 5485 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **38**; blast radius 0.613; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (78.1%), Guard Balance (formerly Safety Score) (68.8%), Connectivity (formerly Api Exposure) (68.6%)
- **Documentation Coverage:** 79.4118% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_array_api_input` **(Many-Argument Workhorses)** (Impact: 94.2)
  * `check_classifiers_train` **(Many-Argument Workhorses)** (Impact: 58.2)
  * `check_dataframe_column_names_consistency` **(Many-Argument Workhorses)** (Impact: 52.0)
  * `_check_transformer` **(Many-Argument Workhorses)** (Impact: 46.9)
  * `check_estimator` **(Many-Argument Workhorses)** (Impact: 45.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 601 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 2210
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 497`, Structural Keywords (return/def/void/export) `structural_boundaries: 580`, Calls & Signatures With Arguments `args: 150`, Function Declarations `func_start: 146`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 1008`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 115`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 372`, Documentation Blocks `doc: 40`, Test Assertions `test: 10`, Resource Cleanup (close/free/dispose) `cleanup: 71`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.613
  * `Betweenness (structural):` 0.001146 | `Closeness (structural):` 0.014705
  * `Imports (Out-Degree: 27):` __future__, contextlib, copy, functools, inspect, joblib, numbers, numpy...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `sklearn/linear_model/tests/test_ridge.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.981)
- **Top Global Matches:** file_cluster_15: 7.981, file_cluster_16: 8.087, file_cluster_13: 8.141
- **Magnitude:** 2107.2 | **LOC:** 2631 | **CtrlFlow:** 9.0% | **Authorship Centralization:** 75.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 0.258; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (71.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (53.9%), Complexity Load (formerly Cognitive Load) (25.2%), Connectivity (formerly Api Exposure) (9.8%)
- **Documentation Coverage:** 78.6982% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_ridge_sample_weight_consistency` **(Many-Argument Workhorses)** (Impact: 48.7)
  * `test_ridge_regression_sample_weights` **(Many-Argument Workhorses)** (Impact: 28.9)
  * `test_ridge_gcv_sample_weights` **(Many-Argument Workhorses)** (Impact: 24.3)
  * `test_regularization_limits_ridge_classifier_gcv` **(Many-Argument Workhorses)** (Impact: 23.3)
  * `test_solver_consistency` **(Many-Argument Workhorses)** (Impact: 20.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 340 instances
* *State Mutation (weighted view):* 1350
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 155`, Structural Keywords (return/def/void/export) `structural_boundaries: 273`, Calls & Signatures With Arguments `args: 90`, Function Declarations `func_start: 90`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 670`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 71`
* *Architecture:* Public / Exported Surface `api: 79`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 106`, Documentation Blocks `doc: 28`, Test Assertions `test: 252`, Resource Cleanup (close/free/dispose) `cleanup: 30`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.258
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 27):` itertools, numpy, pytest, scipy, sklearn, sklearn.base, sklearn.datasets, sklearn.exceptions...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sklearn/linear_model/_ridge.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.473)
- **Top Global Matches:** file_cluster_4: 5.473, file_cluster_16: 7.877, file_cluster_15: 8.639
- **Magnitude:** 1971.2 | **LOC:** 3052 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **47** in-repo importer(s); it depends on **21**; blast radius 1.514; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (79.4%), Complexity Load (formerly Cognitive Load) (64.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (37.4%)
- **Documentation Coverage:** 64.5833% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_ridge_regression` **(Many-Argument Workhorses)** (Impact: 202.4)
  * `fit` **(Many-Argument Workhorses)** (Impact: 114.8)
    * *Intent:* """Fit Ridge regression model with gcv. Parameters ---------- X : {ndarray, sparse matrix} of shape ...
  * `fit` **(Many-Argument Workhorses)** (Impact: 60.9)
    * *Intent:* """Fit Ridge regression model with cv. Parameters ---------- X : ndarray of shape (n_samples, n_feat...
  * `fit` **(Many-Argument Workhorses)** (Impact: 56.5)
  * `_solve_sparse_cg` **(Many-Argument Workhorses)** (Impact: 47.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 291 instances
* *State Mutation (weighted view):* 993
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 192`, Structural Keywords (return/def/void/export) `structural_boundaries: 206`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 71`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 411`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 40`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.514
  * `Betweenness (structural):` 0.001854 | `Closeness (structural):` 0.107723
  * `Imports (Out-Degree: 19):` abc, functools, numbers, numpy, scipy, scipy.sparse, sklearn.base, sklearn.exceptions...
  * `Imported By (In-Degree: 47):` (Excluded from Brief to save tokens)

### `sklearn/utils/validation.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.82)
- **Top Global Matches:** file_cluster_6: 6.82, file_cluster_4: 7.833, file_cluster_9: 15.19
- **Magnitude:** 1965.56 | **LOC:** 2942 | **CtrlFlow:** 31.1% | **Authorship Centralization:** 16.7%
- **Blast Radius:** changing it is visible to **234** in-repo importer(s); it depends on **20**; blast radius 43.043; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (65.4%)
- **Documentation Coverage:** 33.9806% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_array` **(Many-Argument Workhorses)** (Impact: 329.1)
  * `validate_data` **(Many-Argument Workhorses)** (Impact: 77.4)
  * `check_scalar` **(Many-Argument Workhorses)** (Impact: 61.9)
  * `_check_sample_weight` **(Many-Argument Workhorses)** (Impact: 56.8)
  * `_ensure_sparse_format` **(Many-Argument Workhorses)** (Impact: 55.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 214 instances
* *State Mutation (weighted view):* 662
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 295`, Structural Keywords (return/def/void/export) `structural_boundaries: 207`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 53`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 234`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 82`, Documentation Blocks `doc: 44`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 43.043
  * `Betweenness (structural):` 0.003879 | `Closeness (structural):` 0.38856
  * `Imports (Out-Degree: 9):` collections.abc, contextlib, functools, inspect, joblib, numbers, numpy, operator...
  * `Imported By (In-Degree: 234):` (Excluded from Brief to save tokens)

### `sklearn/tree/tests/test_tree.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.296)
- **Top Global Matches:** file_cluster_15: 7.296, file_cluster_13: 7.622, file_cluster_11: 7.717
- **Magnitude:** 1815.74 | **LOC:** 3074 | **CtrlFlow:** 5.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **32**; blast radius 0.264; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (68.0%), Connectivity (formerly Api Exposure) (67.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (31.8%), Complexity Load (formerly Cognitive Load) (24.2%)
- **Documentation Coverage:** 77.5934% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_min_weight_fraction_leaf` **(Many-Argument Workhorses)** (Impact: 18.9)
    * *Intent:* """Test if leaves contain at least min_weight_fraction_leaf of the training set"""
  * `check_min_weight_fraction_leaf_with_min_samples_leaf` **(Many-Argument Workhorses)** (Impact: 18.9)
  * `check_sparse_input` **(Many-Argument Workhorses)** (Impact: 13.9)
  * `test_absolute_errors_precomputation_function` **(Compute Cores)** (Impact: 12.5)
    * *Intent:* """ Test the main bit of logic of the MAE(RegressionCriterion) class (used by DecisionTreeRegressor(...
  * `test_min_impurity_decrease` **(Many-Argument Workhorses)** (Impact: 11.7)
    * *Intent:* # test if min_impurity_decrease ensure that a split is made only if # if the impurity decrease is at...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 241 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 1203
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 327`, Calls & Signatures With Arguments `args: 119`, Function Declarations `func_start: 119`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 721`, TODO / Stub Markers `planned_debt: 10`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 119`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 99`, Documentation Blocks `doc: 29`, Test Assertions `test: 222`, Resource Cleanup (close/free/dispose) `cleanup: 39`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.264
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.000855
  * `Imports (Out-Degree: 27):` copy, copyreg, io, itertools, joblib, joblib.numpy_pickle, numpy, numpy.testing...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `sklearn/preprocessing/tests/test_data.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.606)
- **Top Global Matches:** file_cluster_13: 7.606, file_cluster_15: 7.655, file_cluster_11: 7.662
- **Magnitude:** 1788.96 | **LOC:** 2840 | **CtrlFlow:** 6.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **22**; blast radius 0.258; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (66.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (53.9%), Complexity Load (formerly Cognitive Load) (37.6%), Connectivity (formerly Api Exposure) (11.4%)
- **Documentation Coverage:** 86.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_standard_scaler_constant_features` **(Many-Argument Workhorses)** (Impact: 23.7)
  * `test_normalize` **(Compute Cores)** (Impact: 17.7)
    * *Intent:* # Test normalize function # Only tests functionality not used by the tests for Normalizer. X = np.ra...
  * `test_robust_scaler_attributes` **(Defensive Guards)** (Impact: 14.8)
    * *Intent:* # check consistent type of attributes if with_centering and sparse.issparse(X): pytest.skip("RobustS...
  * `test_standard_scaler_dtype` **(Defensive Guards)** (Impact: 13.5)
    * *Intent:* # Ensure scaling does not affect dtype rng = np.random.RandomState(0) n_samples = 10 n_features = 3 ...
  * `check_normalizer` **(Compute Cores)** (Impact: 13.1)
    * *Intent:* """ Convenient checking function for `test_normalizer_l1_l2_max` and `test_normalizer_l1_l2_max_non_...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 226 instances
* *State Mutation (weighted view):* 1193
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 115`, Structural Keywords (return/def/void/export) `structural_boundaries: 342`, Calls & Signatures With Arguments `args: 112`, Function Declarations `func_start: 112`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 741`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 104`
* *Architecture:* Public / Exported Surface `api: 108`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 144`, Documentation Blocks `doc: 15`, Test Assertions `test: 236`, Resource Cleanup (close/free/dispose) `cleanup: 49`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.258
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 23):` numpy, numpy.linalg, pytest, re, scipy, sklearn, sklearn.base, sklearn.exceptions...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sklearn/metrics/_classification.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.061)
- **Top Global Matches:** file_cluster_6: 7.061, file_cluster_4: 7.857, file_cluster_9: 14.49
- **Magnitude:** 1740.28 | **LOC:** 4046 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **58** in-repo importer(s); it depends on **15**; blast radius 3.967; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (86.7%), Guard Balance (formerly Safety Score) (74.7%), Complexity Load (formerly Cognitive Load) (53.9%)
- **Documentation Coverage:** 63.4615% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `classification_report` **(Many-Argument Workhorses)** (Impact: 110.3)
  * `multilabel_confusion_matrix` **(Many-Argument Workhorses)** (Impact: 78.0)
  * `class_likelihood_ratios` **(Many-Argument Workhorses)** (Impact: 77.0)
  * `confusion_matrix` **(Many-Argument Workhorses)** (Impact: 73.5)
  * `precision_recall_fscore_support` **(Many-Argument Workhorses)** (Impact: 38.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 261 instances
* *State Mutation (weighted view):* 880
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 205`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 358`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 25`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.967
  * `Betweenness (structural):` 0.008443 | `Closeness (structural):` 0.284591
  * `Imports (Out-Degree: 11):` contextlib, math, numbers, numpy, scipy.sparse, sklearn.exceptions, sklearn.preprocessing, sklearn.utils...
  * `Imported By (In-Degree: 58):` (Excluded from Brief to save tokens)

### `sklearn/neighbors/tests/test_neighbors.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.935)
- **Top Global Matches:** file_cluster_15: 7.935, file_cluster_12: 7.967, file_cluster_13: 8.241
- **Magnitude:** 1600.32 | **LOC:** 2510 | **CtrlFlow:** 5.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 0.258; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (68.9%), Complexity Load (formerly Cognitive Load) (37.1%), Connectivity (formerly Api Exposure) (10.8%)
- **Documentation Coverage:** 80.6452% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_neighbors_metrics` **(Many-Argument Workhorses)** (Impact: 43.4)
  * `test_neigh_predictions_algorithm_agnosticity` **(Many-Argument Workhorses)** (Impact: 33.2)
  * `test_unsupervised_kneighbors` **(Many-Argument Workhorses)** (Impact: 23.5)
  * `test_valid_brute_metric_for_auto_algorithm` **(Many-Argument Workhorses)** (Impact: 16.8)
  * `test_unsupervised_radius_neighbors` **(Many-Argument Workhorses)** (Impact: 15.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 206 instances
* *State Mutation (weighted view):* 1012
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 238`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 92`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 600`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 76`
* *Architecture:* Public / Exported Surface `api: 87`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 56`, Documentation Blocks `doc: 16`, Test Assertions `test: 193`, Resource Cleanup (close/free/dispose) `cleanup: 46`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.258
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 25):` itertools, joblib, numpy, pytest, re, scipy.sparse, sklearn, sklearn.base...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sklearn/model_selection/tests/test_search.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.786)
- **Top Global Matches:** file_cluster_15: 6.786, file_cluster_11: 7.815, file_cluster_12: 7.826
- **Magnitude:** 1563.36 | **LOC:** 2973 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **44**; blast radius 0.282; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (74.0%), Guard Balance (formerly Safety Score) (56.6%), Complexity Load (formerly Cognitive Load) (37.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (31.3%)
- **Documentation Coverage:** 84.3003% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_cv_results_array_types` **(Defensive Guards)** (Impact: 18.9)
  * `test_grid_search_cv_results` **(I/O & Config Routines)** (Impact: 18.4)
  * `compare_cv_results_multimetric_with_single` **(Many-Argument Workhorses)** (Impact: 17.8)
    * *Intent:* """Compare multi-metric cv_results with the ensemble of multiple single metric cv_results from singl...
  * `test_grid_search_cv_splits_consistency` **(I/O & Config Routines)** (Impact: 13.7)
    * *Intent:* # Check if a one time iterable is accepted as a cv parameter. n_samples = 100 n_splits = 5 X, y = ma...
  * `test_search_cv_sample_weight_equivalence` **(I/O & Config Routines)** (Impact: 13.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 137 instances
* *State Mutation (weighted view):* 849
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 120`, Structural Keywords (return/def/void/export) `structural_boundaries: 492`, Calls & Signatures With Arguments `args: 149`, Function Declarations `func_start: 147`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 575`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 6`, Duplicated Logic `duplicate_logic: 9`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 145`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 207`, Documentation Blocks `doc: 27`, Test Assertions `test: 171`, Resource Cleanup (close/free/dispose) `cleanup: 40`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.282
  * `Betweenness (structural):` 0.000162 | `Closeness (structural):` 0.001711
  * `Imports (Out-Degree: 55):` collections.abc, functools, io, itertools, numpy, pandas, pickle, pytest...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `sklearn/preprocessing/_data.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.625)
- **Top Global Matches:** file_cluster_15: 6.625, file_cluster_16: 6.945, file_cluster_4: 7.167
- **Magnitude:** 1548.32 | **LOC:** 3719 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **132** in-repo importer(s); it depends on **15**; blast radius 4.496; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (76.8%), Connectivity (formerly Api Exposure) (44.6%), Complexity Load (formerly Cognitive Load) (34.5%)
- **Documentation Coverage:** 20.3704% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `partial_fit` **(Many-Argument Workhorses)** (Impact: 56.5)
    * *Intent:* """Online computation of mean and std on X for later scaling. All of X is processed as a single batc...
  * `normalize` **(Many-Argument Workhorses)** (Impact: 47.2)
    * *Intent:* """Scale input vectors individually to unit norm (vector length). Read more in the :ref:`User Guide ...
  * `scale` **(Many-Argument Workhorses)** (Impact: 39.7)
    * *Intent:* """Standardize a dataset along any axis. Center to the mean and component wise scale to unit varianc...
  * `_fit` **(Stateful Encapsulated Methods)** (Impact: 26.7)
  * `_transform_col` **(Many-Argument Workhorses)** (Impact: 25.6)
    * *Intent:* """Private function to transform a single feature."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 224 instances
* *State Mutation (weighted view):* 805
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 179`, Structural Keywords (return/def/void/export) `structural_boundaries: 194`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 357`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 48`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 60`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.496
  * `Betweenness (structural):` 0.000951 | `Closeness (structural):` 0.257617
  * `Imports (Out-Degree: 11):` numbers, numpy, scipy, scipy.special, sklearn.base, sklearn.preprocessing._encoders, sklearn.utils, sklearn.utils._array_api...
  * `Imported By (In-Degree: 132):` (Excluded from Brief to save tokens)

### `sklearn/metrics/tests/test_classification.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.478)
- **Top Global Matches:** file_cluster_15: 7.478, file_cluster_13: 8.163, file_cluster_11: 8.171
- **Magnitude:** 1544.42 | **LOC:** 3847 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 33.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **26**; blast radius 0.258; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (58.5%), Guard Balance (formerly Safety Score) (54.0%), Complexity Load (formerly Cognitive Load) (30.7%), Connectivity (formerly Api Exposure) (11.7%)
- **Documentation Coverage:** 74.5902% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_probabilistic_metrics_array_api` **(Many-Argument Workhorses)** (Impact: 21.7)
  * `test_matthews_corrcoef_against_jurman` **(Compute Cores)** (Impact: 18.8)
    * *Intent:* # Check that the multiclass matthews_corrcoef agrees with the definition # presented in Jurman, Ricc...
  * `test__check_targets` **(I/O & Config Routines)** (Impact: 13.8)
    * *Intent:* # Check that _check_targets correctly merges target types, squeezes # output and fails if input leng...
  * `test_precision_recall_f1_score_with_an_empty_prediction` **(Many-Argument Workhorses)** (Impact: 9.8)
  * `make_prediction` **(Many-Argument Workhorses)** (Impact: 9.1)
    * *Intent:* ############################################################################### # Utilities for test...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 103 instances
* *State Mutation (weighted view):* 907
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 94`, Structural Keywords (return/def/void/export) `structural_boundaries: 483`, Calls & Signatures With Arguments `args: 122`, Function Declarations `func_start: 122`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 701`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 116`
* *Architecture:* Public / Exported Surface `api: 122`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 196`, Documentation Blocks `doc: 34`, Test Assertions `test: 291`, Resource Cleanup (close/free/dispose) `cleanup: 111`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.258
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 24):` functools, itertools, numpy, pandas, pytest, re, scipy, scipy.spatial.distance...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sklearn/linear_model/_logistic.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.153)
- **Top Global Matches:** file_cluster_6: 5.153, file_cluster_4: 11.628, file_cluster_8: 12.902
- **Magnitude:** 1517.76 | **LOC:** 2355 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **91** in-repo importer(s); it depends on **25**; blast radius 1.838; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.1%), Guard Balance (formerly Safety Score) (79.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (78.1%)
- **Documentation Coverage:** 48.1481% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_logistic_regression_path` **(Many-Argument Workhorses)** (Impact: 279.6)
  * `fit` **(Many-Argument Workhorses)** (Impact: 194.7)
    * *Intent:* """Fit the model according to the given training data. Parameters ---------- X : {array-like, sparse...
  * `fit` **(Many-Argument Workhorses)** (Impact: 95.7)
    * *Intent:* """ Fit the model according to the given training data. Parameters ---------- X : {array-like, spars...
  * `_log_reg_scoring_path` **(Many-Argument Workhorses)** (Impact: 78.1)
    * *Intent:* # helper function for LogisticCV
  * `_check_solver` **(Stateful Encapsulated Methods)** (Impact: 19.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 233 instances
* *State Mutation (weighted view):* 769
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 164`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 303`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.838
  * `Betweenness (structural):` 0.006549 | `Closeness (structural):` 0.098881
  * `Imports (Out-Degree: 26):` inspect, numbers, numpy, scipy, sklearn._loss.loss, sklearn.base, sklearn.linear_model._base, sklearn.linear_model._glm.glm...
  * `Imported By (In-Degree: 91):` (Excluded from Brief to save tokens)

### `sklearn/model_selection/tests/test_validation.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.986)
- **Top Global Matches:** file_cluster_12: 6.986, file_cluster_15: 7.164, file_cluster_11: 8.003
- **Magnitude:** 1514.26 | **LOC:** 2746 | **CtrlFlow:** 5.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **38**; blast radius 0.258; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (62.2%), Complexity Load (formerly Cognitive Load) (37.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (36.5%), Connectivity (formerly Api Exposure) (11.6%)
- **Documentation Coverage:** 88.9868% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fit` **(Many-Argument Workhorses)** (Impact: 34.3)
  * `check_cross_val_predict_multilabel` **(Many-Argument Workhorses)** (Impact: 29.3)
    * *Intent:* """Check the output of cross_val_predict for 2D targets using Estimators which provide a predictions...
  * `check_cross_validate_single_metric` **(Many-Argument Workhorses)** (Impact: 25.2)
  * `test_cross_validate_failing_scorer` **(Many-Argument Workhorses)** (Impact: 22.9)
  * `check_cross_validate_multi_metric` **(Many-Argument Workhorses)** (Impact: 18.2)
    * *Intent:* # Test multimetric evaluation when scoring is a list / dict ( train_mse_scores, test_mse_scores, tra...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 151 instances
* *State Mutation (weighted view):* 859
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 363`, Calls & Signatures With Arguments `args: 128`, Function Declarations `func_start: 116`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 557`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 74`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 115`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 108`, Documentation Blocks `doc: 19`, Test Assertions `test: 146`, Resource Cleanup (close/free/dispose) `cleanup: 57`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.258
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 48):` functools, numpy, os, pandas, pytest, re, scipy.sparse, sklearn...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sklearn/decomposition/_nmf.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.4)
- **Top Global Matches:** file_cluster_4: 6.4, file_cluster_6: 8.124, file_cluster_16: 12.757
- **Magnitude:** 1512.16 | **LOC:** 2403 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **18**; blast radius 0.551; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.7%), Complexity Load (formerly Cognitive Load) (46.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (15.5%)
- **Documentation Coverage:** 34.0426% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_multiplicative_update_w` **(Many-Argument Workhorses)** (Impact: 88.4)
  * `_multiplicative_update_h` **(Many-Argument Workhorses)** (Impact: 84.3)
  * `_fit_multiplicative_update` **(Many-Argument Workhorses)** (Impact: 62.2)
  * `_minibatch_convergence` **(Stateful Encapsulated Methods)** (Impact: 48.0)
  * `_beta_divergence` **(Many-Argument Workhorses)** (Impact: 46.9)
    * *Intent:* """Compute the beta-divergence of X and dot(W, H). Parameters ---------- X : float or array-like of ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 247 instances
* *State Mutation (weighted view):* 806
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 152`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 312`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 31`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.551
  * `Betweenness (structural):` 5e-05 | `Closeness (structural):` 0.090514
  * `Imports (Out-Degree: 9):` abc, itertools, math, numbers, numpy, scipy, scipy.sparse, sklearn._config...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `sklearn/linear_model/_cd_fast.pyx` (PYTHON | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.033)
- **Top Global Matches:** file_cluster_8: 6.033, file_cluster_6: 16.941, file_cluster_3: 19.839
- **Magnitude:** 1500.68 | **LOC:** 1586 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.258; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (60.7%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sparse_enet_coordinate_descent` **(Many-Argument Workhorses)** (Impact: 213.5)
  * `enet_coordinate_descent_multi_task` **(Many-Argument Workhorses)** (Impact: 148.2)
  * `enet_coordinate_descent_gram` **(Many-Argument Workhorses)** (Impact: 139.8)
  * `enet_coordinate_descent` **(Many-Argument Workhorses)** (Impact: 131.0)
  * `R_plus_wj_Xj` **(Many-Argument Workhorses)** (Impact: 32.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 253 instances
* *State Mutation (weighted view):* 772
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 206`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 266`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 14`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.258
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` numpy, sklearn.exceptions, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sklearn/model_selection/_validation.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.133)
- **Top Global Matches:** file_cluster_6: 7.133, file_cluster_8: 12.274, file_cluster_4: 13.982
- **Magnitude:** 1463.64 | **LOC:** 2493 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **62** in-repo importer(s); it depends on **23**; blast radius 2.393; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (77.3%), Complexity Load (formerly Cognitive Load) (54.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (36.5%)
- **Documentation Coverage:** 62.963% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_fit_and_score` **(Many-Argument Workhorses)** (Impact: 186.1)
  * `learning_curve` **(Many-Argument Workhorses)** (Impact: 90.9)
  * `cross_val_predict` **(Many-Argument Workhorses)** (Impact: 85.6)
  * `cross_validate` **(Many-Argument Workhorses)** (Impact: 61.0)
  * `_score` **(Many-Argument Workhorses)** (Impact: 56.3)
    * *Intent:* """Compute the score(s) of an estimator on a given test set. Will return a dict of floats if `scorer...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 223 instances
* *State Mutation (weighted view):* 708
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 163`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 262`, TODO / Stub Markers `planned_debt: 8`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 19`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.393
  * `Betweenness (structural):` 0.001833 | `Closeness (structural):` 0.172641
  * `Imports (Out-Degree: 16):` collections, contextlib, functools, joblib, numbers, numpy, scipy.sparse, sklearn.base...
  * `Imported By (In-Degree: 62):` (Excluded from Brief to save tokens)

### `sklearn/linear_model/tests/test_logistic.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.488)
- **Top Global Matches:** file_cluster_15: 7.488, file_cluster_13: 7.975, file_cluster_11: 8.319
- **Magnitude:** 1463.44 | **LOC:** 2880 | **CtrlFlow:** 5.7% | **Authorship Centralization:** 36.4%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **25**; blast radius 0.258; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (83.9%), Guard Balance (formerly Safety Score) (60.2%), Complexity Load (formerly Cognitive Load) (36.8%), Connectivity (formerly Api Exposure) (10.9%)
- **Documentation Coverage:** 73.0539% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_logistic_regression_array_api_compliance` **(Many-Argument Workhorses)** (Impact: 51.4)
  * `test_logistic_regression_solvers_multiclass_unpenalized` **(Many-Argument Workhorses)** (Impact: 24.1)
  * `test_multinomial_cv_iris` **(Defensive Guards)** (Impact: 22.4)
    * *Intent:* # TODO(1.12): remove deprecated use_legacy_attributes # Test that multinomial LogisticRegressionCV i...
  * `test_logistic_regression_solvers_multiclass` **(I/O & Config Routines)** (Impact: 20.3)
    * *Intent:* # FIXME: the random state is fixed in the following test because SAG fails # to converge to the same...
  * `test_logistic_regression_sample_weights` **(Many-Argument Workhorses)** (Impact: 17.2)
    * *Intent:* # TODO(1.11): remove filterwarnings with change of default scoring # TODO(1.10): remove filterwarnin...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 168 instances
* *State Mutation (weighted view):* 886
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 301`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 550`, TODO / Stub Markers `planned_debt: 49`, FIXME / HACK Markers `fragile_debt: 16`, Unreferenced Definitions `unreferenced_by_name: 78`
* *Architecture:* Public / Exported Surface `api: 79`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 117`, Documentation Blocks `doc: 24`, Test Assertions `test: 207`, Resource Cleanup (close/free/dispose) `cleanup: 53`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.258
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 32):` itertools, numpy, numpy.testing, os, pytest, re, scipy, scipy.linalg...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sklearn/metrics/tests/test_common.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.309)
- **Top Global Matches:** file_cluster_15: 7.309, file_cluster_16: 7.345, file_cluster_12: 7.726
- **Magnitude:** 1455.08 | **LOC:** 2803 | **CtrlFlow:** 6.1% | **Authorship Centralization:** 26.7%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **21**; blast radius 0.313; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (93.8%), Guard Balance (formerly Safety Score) (65.6%), Connectivity (formerly Api Exposure) (51.7%), Complexity Load (formerly Cognitive Load) (26.8%)
- **Documentation Coverage:** 89.6825% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_array_api_metric` **(Many-Argument Workhorses)** (Impact: 37.8)
  * `test_mixed_array_api_namespace_input_compliance` **(Many-Argument Workhorses)** (Impact: 29.9)
  * `test_array_api_classification_mixed_string_numeric_input` **(Many-Argument Workhorses)** (Impact: 22.8)
  * `check_sample_weight_invariance` **(Many-Argument Workhorses)** (Impact: 19.8)
  * `_check_averaging` **(Many-Argument Workhorses)** (Impact: 18.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 217 instances
* *State Mutation (weighted view):* 902
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 130`, Structural Keywords (return/def/void/export) `structural_boundaries: 175`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 67`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 468`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* Public / Exported Surface `api: 59`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 10`, Test Assertions `test: 137`, Resource Cleanup (close/free/dispose) `cleanup: 44`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.313
  * `Betweenness (structural):` 9.7e-05 | `Closeness (structural):` 0.000855
  * `Imports (Out-Degree: 18):` functools, inspect, itertools, math, numpy, pytest, re, sklearn._config...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `sklearn/linear_model/_coordinate_descent.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.872)
- **Top Global Matches:** file_cluster_4: 5.872, file_cluster_6: 9.569, file_cluster_16: 11.564
- **Magnitude:** 1350.18 | **LOC:** 3460 | **CtrlFlow:** 12.7% | **Authorship Centralization:** 16.7%
- **Blast Radius:** changing it is visible to **30** in-repo importer(s); it depends on **21**; blast radius 1.343; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (74.1%), Debt Markers (formerly Tech Debt) (71.1%), Complexity Load (formerly Cognitive Load) (69.3%)
- **Documentation Coverage:** 50.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `enet_path` **(Many-Argument Workhorses)** (Impact: 149.1)
  * `fit` **(Many-Argument Workhorses)** (Impact: 143.5)
    * *Intent:* """Fit linear model with coordinate descent. Fit is on grid of alphas and best alpha estimated by cr...
  * `_alpha_grid` **(Many-Argument Workhorses)** (Impact: 72.0)
    * *Intent:* ############################################################################### # Paths functions
  * `fit` **(Many-Argument Workhorses)** (Impact: 68.8)
    * *Intent:* """Fit model with coordinate descent. Parameters ---------- X : {ndarray, sparse matrix, sparse arra...
  * `_path_residuals` **(Many-Argument Workhorses)** (Impact: 53.9)
    * *Intent:* ############################################################################### # Functions for CV w...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 178 instances
* *State Mutation (weighted view):* 671
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 133`, Structural Keywords (return/def/void/export) `structural_boundaries: 132`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 315`, TODO / Stub Markers `planned_debt: 5`, Duplicated Logic `duplicate_logic: 10`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 22`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 27`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.343
  * `Betweenness (structural):` 0.000375 | `Closeness (structural):` 0.105521
  * `Imports (Out-Degree: 15):` abc, functools, joblib, numbers, numpy, scipy, sklearn.base, sklearn.linear_model...
  * `Imported By (In-Degree: 30):` (Excluded from Brief to save tokens)

### `sklearn/tree/_tree.pyx` (PYTHON | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.316)
- **Top Global Matches:** file_cluster_4: 6.316, file_cluster_15: 8.157, file_cluster_16: 8.591
- **Magnitude:** 1327.06 | **LOC:** 1999 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.258; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (74.6%), Complexity Load (formerly Cognitive Load) (57.4%), Connectivity (formerly Api Exposure) (42.0%)
- **Documentation Coverage:** 60.9756% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build` **(Many-Argument Workhorses)** (Impact: 70.8)
  * `_add_split_node` **(Many-Argument Workhorses)** (Impact: 52.9)
  * `build` **(Many-Argument Workhorses)** (Impact: 50.7)
  * `_cost_complexity_prune` **(Many-Argument Workhorses)** (Impact: 43.8)
  * `compute_partial_dependence` **(Many-Argument Workhorses)** (Impact: 32.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 187 instances
* *State Mutation (weighted view):* 681
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 162`, Structural Keywords (return/def/void/export) `structural_boundaries: 140`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 307`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 42`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.258
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` numpy, scipy.sparse, sklearn.utils, struct
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sklearn/metrics/pairwise.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.156)
- **Top Global Matches:** file_cluster_16: 7.156, file_cluster_9: 7.561, file_cluster_4: 7.564
- **Magnitude:** 1320.42 | **LOC:** 2679 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **69** in-repo importer(s); it depends on **27**; blast radius 4.087; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.2%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (48.7%)
- **Documentation Coverage:** 27.6923% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pairwise_distances` **(Many-Argument Workhorses)** (Impact: 46.3)
  * `_euclidean_distances` **(Many-Argument Workhorses)** (Impact: 44.2)
    * *Intent:* """Computational part of euclidean_distances Assumes inputs are already checked. If norms are passed...
  * `pairwise_distances_chunked` **(Many-Argument Workhorses)** (Impact: 42.5)
  * `_euclidean_distances_upcast` **(Many-Argument Workhorses)** (Impact: 35.4)
    * *Intent:* """Euclidean distances between X and Y. Assumes X and Y have float32 dtype. Assumes XX and YY have f...
  * `check_pairwise_arrays` **(Many-Argument Workhorses)** (Impact: 33.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 221 instances
* *State Mutation (weighted view):* 693
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 143`, Structural Keywords (return/def/void/export) `structural_boundaries: 143`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 38`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 251`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 36`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.087
  * `Betweenness (structural):` 0.005187 | `Closeness (structural):` 0.250617
  * `Imports (Out-Degree: 20):` functools, itertools, joblib, math, numbers, numpy, scipy.sparse, scipy.spatial...
  * `Imported By (In-Degree: 69):` (Excluded from Brief to save tokens)

### `sklearn/linear_model/_least_angle.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.891)
- **Top Global Matches:** file_cluster_4: 5.891, file_cluster_16: 8.462, file_cluster_15: 8.817
- **Magnitude:** 1253.34 | **LOC:** 2350 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **16**; blast radius 0.927; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.9%), Complexity Load (formerly Cognitive Load) (73.2%), Debt Markers (formerly Tech Debt) (31.0%)
- **Documentation Coverage:** 57.6923% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_lars_path_solver` **(Many-Argument Workhorses)** (Impact: 385.1)
  * `_fit` **(Many-Argument Workhorses)** (Impact: 35.1)
    * *Intent:* """Auxiliary method to fit the model using X, y as training data"""
  * `fit` **(Many-Argument Workhorses)** (Impact: 24.6)
    * *Intent:* """Fit the model using X, y as training data. Parameters ---------- X : array-like of shape (n_sampl...
  * `fit` **(Many-Argument Workhorses)** (Impact: 23.4)
    * *Intent:* """Fit the model using X, y as training data. Parameters ---------- X : array-like of shape (n_sampl...
  * `lars_path` **(Many-Argument Workhorses)** (Impact: 20.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 180 instances
* *State Mutation (weighted view):* 646
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 286`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 11`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 16`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.927
  * `Betweenness (structural):` 0.000179 | `Closeness (structural):` 0.105798
  * `Imports (Out-Degree: 11):` math, numbers, numpy, scipy, scipy.linalg.lapack, sklearn.base, sklearn.exceptions, sklearn.linear_model._base...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `sklearn/linear_model/_stochastic_gradient.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.415)
- **Top Global Matches:** file_cluster_16: 6.415, file_cluster_15: 7.383, file_cluster_4: 8.266
- **Magnitude:** 1233.4 | **LOC:** 2681 | **CtrlFlow:** 10.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **35** in-repo importer(s); it depends on **17**; blast radius 1.518; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.5%), Complexity Load (formerly Cognitive Load) (49.7%)
- **Documentation Coverage:** 52.1127% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_allocate_parameter_mem` **(Stateful Encapsulated Methods)** (Impact: 68.9)
  * `_fit` **(Stateful Encapsulated Methods)** (Impact: 41.6)
  * `_fit` **(Many-Argument Workhorses)** (Impact: 34.5)
  * `_fit` **(Many-Argument Workhorses)** (Impact: 32.8)
  * `_partial_fit` **(Many-Argument Workhorses)** (Impact: 32.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 173 instances
* *State Mutation (weighted view):* 603
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 120`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 257`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 29`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.518
  * `Betweenness (structural):` 0.000463 | `Closeness (structural):` 0.09709
  * `Imports (Out-Degree: 12):` abc, numbers, numpy, sklearn._loss._loss, sklearn.base, sklearn.exceptions, sklearn.linear_model._base, sklearn.linear_model._sgd_fast...
  * `Imported By (In-Degree: 35):` (Excluded from Brief to save tokens)

### `sklearn/ensemble/_hist_gradient_boosting/gradient_boosting.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.399)
- **Top Global Matches:** file_cluster_4: 6.399, file_cluster_16: 7.181, file_cluster_15: 8.392
- **Magnitude:** 1226.78 | **LOC:** 2380 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **34** in-repo importer(s); it depends on **25**; blast radius 1.019; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.1%), Complexity Load (formerly Cognitive Load) (62.7%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fit` **(Many-Argument Workhorses)** (Impact: 214.8)
  * `_check_categorical_features` **(Many-Argument Workhorses)** (Impact: 52.7)
    * *Intent:* """Check and validate categorical features in X Parameters ---------- X : {array-like, pandas DataFr...
  * `_check_interaction_cst` **(Stateful Encapsulated Methods)** (Impact: 22.6)
    * *Intent:* """Check and validation for interaction constraints."""
  * `_print_iteration_stats` **(Stateful Encapsulated Methods)** (Impact: 21.2)
    * *Intent:* """Print info about the current fitting iteration."""
  * `_check_early_stopping_scorer` **(Many-Argument Workhorses)** (Impact: 17.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 170 instances
* *State Mutation (weighted view):* 599
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 163`, Structural Keywords (return/def/void/export) `structural_boundaries: 153`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 259`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 35`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.019
  * `Betweenness (structural):` 0.001295 | `Closeness (structural):` 0.060662
  * `Imports (Out-Degree: 22):` abc, contextlib, functools, itertools, numbers, numpy, sklearn._loss.loss, sklearn.base...
  * `Imported By (In-Degree: 34):` (Excluded from Brief to save tokens)

### `sklearn/model_selection/tests/test_split.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.883)
- **Top Global Matches:** file_cluster_12: 7.883, file_cluster_15: 8.075, file_cluster_11: 8.338
- **Magnitude:** 1213.64 | **LOC:** 2133 | **CtrlFlow:** 6.0% | **Authorship Centralization:** 66.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **22**; blast radius 0.258; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (61.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (46.2%), Complexity Load (formerly Cognitive Load) (27.3%), Connectivity (formerly Api Exposure) (11.2%)
- **Documentation Coverage:** 96.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_group_kfold` **(Many-Argument Workhorses)** (Impact: 30.2)
  * `test_array_api_train_test_split` **(Defensive Guards)** (Impact: 9.9)
  * `test_stratified_kfold_label_invariance` **(Type Conversions)** (Impact: 9.4)
    * *Intent:* # Check that stratified kfold gives the same indices regardless of labels n_samples = 100 y = np.arr...
  * `test_stratified_shuffle_split_even` **(Defensive Guards)** (Impact: 8.5)
    * *Intent:* # Test the StratifiedShuffleSplit, indices are drawn with a # equal chance n_folds = 5 n_splits = 10...
  * `check_cv_coverage` **(Defensive Guards)** (Impact: 8.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 143 instances
* *State Mutation (weighted view):* 786
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 90`, Structural Keywords (return/def/void/export) `structural_boundaries: 323`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 82`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 500`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 76`
* *Architecture:* Public / Exported Surface `api: 79`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 149`, Documentation Blocks `doc: 4`, Test Assertions `test: 167`, Resource Cleanup (close/free/dispose) `cleanup: 56`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.258
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 19):` itertools, numpy, pandas, pytest, re, scipy, scipy.sparse, scipy.special...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `sklearn/feature_selection/tests/test_chi2.py` (PYTHON) | Magnitude: 41.98 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 18), State Mutation (state_mutation: 17)
- `sklearn/cross_decomposition/tests/test_pls.py` (PYTHON) | Magnitude: 285.06 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 428), Variable Declarations (core_var_decl: 188), State Mutation (state_mutation: 175), snake_case Names (design_snake_case: 155)
- `sklearn/_loss/tests/test_link.py` (PYTHON) | Magnitude: 114.66 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Variable Declarations (core_var_decl: 33), snake_case Names (design_snake_case: 32), State Mutation (state_mutation: 28)
- `sklearn/feature_selection/tests/test_base.py` (PYTHON) | Magnitude: 84.74 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Variable Declarations (core_var_decl: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 40), State Mutation (state_mutation: 38)
- `sklearn/linear_model/tests/test_coordinate_descent.py` (PYTHON) | Magnitude: 1129.5 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1191), Variable Declarations (core_var_decl: 642), snake_case Names (design_snake_case: 533), State Mutation (state_mutation: 475)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `examples/calibration/plot_compare_calibration.py` (PYTHON) | Magnitude: 52.0 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Variable Declarations (core_var_decl: 42), snake_case Names (design_snake_case: 41), State Mutation (state_mutation: 27)
- `examples/release_highlights/plot_release_highlights_1_5_0.py` (PYTHON) | Magnitude: 38.56 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 40), Space Indentation (indent_spaces: 24), Variable Declarations (core_var_decl: 23), State Mutation (state_mutation: 19)
- `benchmarks/bench_glmnet.py` (PYTHON) | Magnitude: 68.92 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Variable Declarations (core_var_decl: 44), snake_case Names (design_snake_case: 36), State Mutation (state_mutation: 34)
- `sklearn/feature_extraction/text.py` (PYTHON) | Magnitude: 916.38 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 813), Variable Declarations (core_var_decl: 267), snake_case Names (design_snake_case: 249), State Mutation (state_mutation: 201)
- `sklearn/tests/test_min_dependencies_readme.py` (PYTHON) | Magnitude: 138.46 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 115), State Mutation (state_mutation: 41), Variable Declarations (core_var_decl: 39), snake_case Names (design_snake_case: 32)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `sklearn/utils/tests/test_parallel.py` (PYTHON) | Magnitude: 88.18 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 96), Structural Keywords (return/def/void/export) (structural_boundaries: 67), Variable Declarations (core_var_decl: 28), snake_case Names (design_snake_case: 28)
- `sklearn/cluster/tests/test_hdbscan.py` (PYTHON) | Magnitude: 278.54 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 304), Variable Declarations (core_var_decl: 174), snake_case Names (design_snake_case: 150), State Mutation (state_mutation: 126)
- `sklearn/preprocessing/tests/test_data.py` (PYTHON) | Magnitude: 1788.96 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1749), Variable Declarations (core_var_decl: 834), State Mutation (state_mutation: 741), snake_case Names (design_snake_case: 455)
- `sklearn/utils/tests/test_stats.py` (PYTHON) | Magnitude: 360.7 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 278), Variable Declarations (core_var_decl: 112), snake_case Names (design_snake_case: 109), State Mutation (state_mutation: 91)
- `sklearn/ensemble/_hist_gradient_boosting/tests/test_bitset.py` (PYTHON) | Magnitude: 36.22 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Branches & Conditionals (branch: 8), Variable Declarations (core_var_decl: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `build_tools/shared.sh` (SHELL) | Magnitude: 50.72 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Branches & Conditionals (branch: 14), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `sklearn/datasets/tests/test_openml.py` (PYTHON) | Magnitude: 614.72 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1174), Variable Declarations (core_var_decl: 356), snake_case Names (design_snake_case: 346), Structural Keywords (return/def/void/export) (structural_boundaries: 228)
- `sklearn/datasets/tests/test_svmlight_format.py` (PYTHON) | Magnitude: 325.94 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 360), Variable Declarations (core_var_decl: 164), State Mutation (state_mutation: 147), snake_case Names (design_snake_case: 142)
- `maint_tools/update_tracking_issue.py` (PYTHON) | Magnitude: 121.24 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Variable Declarations (core_var_decl: 46), snake_case Names (design_snake_case: 46), State Mutation (state_mutation: 37)
- `benchmarks/bench_plot_fastkmeans.py` (PYTHON) | Magnitude: 108.98 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 106), State Mutation (state_mutation: 45), Variable Declarations (core_var_decl: 39), snake_case Names (design_snake_case: 35)
- `sklearn/ensemble/_hist_gradient_boosting/histogram.pyx` (PYTHON) | Magnitude: 319.04 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 294), State Mutation (state_mutation: 97), Variable Declarations (core_var_decl: 72), snake_case Names (design_snake_case: 71)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `sklearn/mixture/tests/test_gaussian_mixture.py` (PYTHON) | Magnitude: 1034.28 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1188), Variable Declarations (core_var_decl: 621), snake_case Names (design_snake_case: 567), State Mutation (state_mutation: 406)
- `sklearn/cluster/_bisect_k_means.py` (PYTHON) | Magnitude: 241.04 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 203), Variable Declarations (core_var_decl: 74), snake_case Names (design_snake_case: 69), State Mutation (state_mutation: 65)
- `sklearn/covariance/_robust_covariance.py` (PYTHON) | Magnitude: 490.08 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 362), Variable Declarations (core_var_decl: 202), snake_case Names (design_snake_case: 189), State Mutation (state_mutation: 159)
- `sklearn/inspection/_permutation_importance.py` (PYTHON) | Magnitude: 142.34 | Delta: **0.131** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 120), Variable Declarations (core_var_decl: 37), snake_case Names (design_snake_case: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 25)
- `sklearn/metrics/_regression.py` (PYTHON) | Magnitude: 562.34 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 589), Variable Declarations (core_var_decl: 232), snake_case Names (design_snake_case: 226), State Mutation (state_mutation: 120)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `examples/miscellaneous/plot_pipeline_display.py` (PYTHON) | Magnitude: 32.96 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 46), Space Indentation (indent_spaces: 40), Imports & Includes (import: 23), Classical Machine Learning (ml_traditional: 21)
- `examples/svm/plot_svm_anova.py` (PYTHON) | Magnitude: 35.66 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), State Mutation (state_mutation: 10), Space Indentation (indent_spaces: 9), Variable Declarations (core_var_decl: 9)
- `examples/miscellaneous/plot_roc_curve_visualization_api.py` (PYTHON) | Magnitude: 23.42 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9), State Mutation (state_mutation: 8)
- `examples/compose/plot_compare_reduction.py` (PYTHON) | Magnitude: 32.16 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 24), Space Indentation (indent_spaces: 18), Variable Declarations (core_var_decl: 17), State Mutation (state_mutation: 16)
- `examples/frozen/plot_frozen_examples.py` (PYTHON) | Magnitude: 24.74 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 11), Space Indentation (indent_spaces: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `examples/feature_selection/plot_feature_selection_pipeline.py` (PYTHON) | Magnitude: 21.46 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 12), State Mutation (state_mutation: 6)
- `examples/cluster/plot_kmeans_digits.py` (PYTHON) | Magnitude: 36.62 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Variable Declarations (core_var_decl: 34), snake_case Names (design_snake_case: 32), State Mutation (state_mutation: 23)
- `examples/release_highlights/plot_release_highlights_1_4_0.py` (PYTHON) | Magnitude: 55.38 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 55), snake_case Names (design_snake_case: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 42), State Mutation (state_mutation: 38)
- `examples/compose/plot_feature_union.py` (PYTHON) | Magnitude: 25.46 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 12), snake_case Names (design_snake_case: 11), State Mutation (state_mutation: 10)
- `sklearn/model_selection/__init__.py` (PYTHON) | Magnitude: 8.14 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Imports & Includes (import: 7), Classical Machine Learning (ml_traditional: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `sklearn/utils/_testing.py` (PYTHON) | Magnitude: 1026.12 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 780), Structural Keywords (return/def/void/export) (structural_boundaries: 228), Variable Declarations (core_var_decl: 215), snake_case Names (design_snake_case: 208)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `sklearn/tree/_export.py` (PYTHON) | Magnitude: 1018.18 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 694), Variable Declarations (core_var_decl: 279), snake_case Names (design_snake_case: 278), State Mutation (state_mutation: 177)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `examples/release_highlights/plot_release_highlights_1_0_0.py` (PYTHON) | Magnitude: 23.56 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Imports & Includes (import: 9), Variable Declarations (core_var_decl: 9), State Mutation (state_mutation: 8)
- `doc/conftest.py` (PYTHON) | Magnitude: 127.74 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 98), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Branches & Conditionals (branch: 23), Defensive Checks (assert/try/guards) (safety: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `sklearn/inspection/_pd_utils.py` (PYTHON) | Magnitude: 33.6 | Delta: **0.087** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Branches & Conditionals (branch: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Defensive Checks (assert/try/guards) (safety: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `.github/workflows/unit-tests.yml` -> Churn: **100.0%** | Cog Load: 8.454% | Debt: 54.334%
- `sklearn/metrics/_classification.py` -> Churn: **86.66%** | Cog Load: 53.9353% | Debt: 8.5486%
- `sklearn/linear_model/_logistic.py` -> Churn: **78.1%** | Cog Load: 81.0852% | Debt: 8.9197%
- `sklearn/utils/estimator_checks.py` -> Churn: **78.1%** | Cog Load: 65.4288% | Debt: 8.5634%
- `sklearn/inspection/_plot/decision_boundary.py` -> Churn: **76.13%** | Cog Load: 61.2568% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `sklearn/tree/tests/test_tree.py` -> **Arthur Lacote** (100.0% isolated ownership) | Magnitude: 1815.74
- `sklearn/model_selection/tests/test_validation.py` -> **Olivier Grisel** (100.0% isolated ownership) | Magnitude: 1514.26
- `sklearn/decomposition/_nmf.py` -> **Dan Schult** (100.0% isolated ownership) | Magnitude: 1512.16
- `sklearn/linear_model/_cd_fast.pyx` -> **Christian Lorentzen** (100.0% isolated ownership) | Magnitude: 1500.68
- `sklearn/tree/_tree.pyx` -> **Dan Schult** (100.0% isolated ownership) | Magnitude: 1327.06

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `sklearn/preprocessing/_discretization.py` -> **Severity: 2.716** (Bridge: 0.0272 * Flux: 100.0%)
- `sklearn/base.py` -> **Severity: 1.762** (Bridge: 0.0176 * Flux: 100.0%)
- `sklearn/neighbors/_nca.py` -> **Severity: 1.676** (Bridge: 0.0168 * Flux: 100.0%)
- `sklearn/metrics/_classification.py` -> **Severity: 0.844** (Bridge: 0.0084 * Flux: 100.0%)
- `sklearn/linear_model/_logistic.py` -> **Severity: 0.655** (Bridge: 0.0065 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `sklearn/utils/fixes.py` -> **Severity: 26.663** (Embedded: 0.3443 * Error Risk: 77.4353%)
- `sklearn/utils/validation.py` -> **Severity: 26.628** (Embedded: 0.3886 * Error Risk: 68.5305%)
- `sklearn/utils/extmath.py` -> **Severity: 26.303** (Embedded: 0.3126 * Error Risk: 84.15%)
- `sklearn/base.py` -> **Severity: 26.299** (Embedded: 0.3907 * Error Risk: 67.3096%)
- `sklearn/utils/_array_api.py` -> **Severity: 25.367** (Embedded: 0.3258 * Error Risk: 77.8636%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `sklearn/utils/_array_api.py` -> **Severity: 3024.584** (Blast Radius: 68.247 * Doc Risk: 44.3182%)
- `sklearn/_config.py` -> **Severity: 2871.774** (Blast Radius: 50.256 * Doc Risk: 57.1429%)
- `sklearn/utils/fixes.py` -> **Severity: 2326.221** (Blast Radius: 30.047 * Doc Risk: 77.4194%)
- `sklearn/utils/_param_validation.py` -> **Severity: 1829.945** (Blast Radius: 22.808 * Doc Risk: 80.2326%)
- `sklearn/exceptions.py` -> **Severity: 1547.9** (Blast Radius: 15.479 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1391 literal sites + 6 sites through wrappers = 1397
- **`panics_and_aborts`:** 1670 literal sites + 11 sites through wrappers = 1681

- `analyzer` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `sklearn/feature_extraction/tests/test_text.py`
- `_get_git_revision` (function, debug_prints, primitive): 1 call sites in 1 files -- `doc/sphinxext/github_link.py`
- `check_estimator_cloneable` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `sklearn/utils/estimator_checks.py`
- `check_estimator_repr` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `sklearn/utils/estimator_checks.py`
- `fit` (function, debug_prints, primitive): 1 call sites in 1 files -- `benchmarks/bench_hist_gradient_boosting_adult.py`
- `fit` (function, debug_prints, primitive): 1 call sites in 1 files -- `benchmarks/bench_hist_gradient_boosting_categorical_only.py`
- `fit` (function, debug_prints, primitive): 1 call sites in 1 files -- `benchmarks/bench_hist_gradient_boosting_higgsboson.py`
- `get_loss` (function, debug_prints, primitive): 1 call sites in 1 files -- `benchmarks/bench_rcv1_logreg_convergence.py`
- `json_urlread` (function, debug_prints, primitive): 1 call sites in 1 files -- `build_tools/circle/list_versions.py`
- `json_urlread` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `build_tools/circle/list_versions.py`
- `setup_compose` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `doc/conftest.py`
- `setup_grid_search` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `doc/conftest.py`
*(+4 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 69032 call pairs -- scoped 37.1%, unique 0.0%, ambiguous 8.6%, external 54.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 68806 | 37.2% | 0.0% | 8.7% | 54.1% |
| shell | 163 | 15.3% | 0.0% | 0.0% | 84.7% |
| javascript | 59 | 1.7% | 0.0% | 1.7% | 96.6% |
| cpp | 4 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 745 source files by call graph, 7 headers by include count, 417 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `sklearn/utils/_fast_dict.pyx` | 333 (+3 possible) | 585 | 1118 |
| `sklearn/utils/validation.py` | 233 | 1080 | 2316 |
| `sklearn/datasets/_samples_generator.py` | 199 | 692 | 552 |
| `sklearn/base.py` | 193 (+97 possible) | 362 | 567 |
| `sklearn/utils/_testing.py` | 174 (+6 possible) | 1220 | 281 |

| Header | Files that include it |
|---|---|
| `sklearn/svm/src/liblinear/_cython_blas_helpers.h` | 2 |
| `sklearn/svm/src/libsvm/_svm_cython_blas_helpers.h` | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| numpy | 692 | 778 | 0 |
| matplotlib | 301 | 364 | 0 |
| scipy | 259 | 353 | 0 |
| pytest | 241 | 241 | 0 |
| pandas | 73 | 74 | 0 |
| joblib | 54 | 56 | 0 |
| seaborn | 11 | 11 | 0 |
| mpl_toolkits | 9 | 9 | 0 |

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
